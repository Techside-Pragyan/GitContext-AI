# High-Level Design (HLD) — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **Tech Stack** | **Frontend:** Next.js 15 · **Backend:** Python 3.12 (FastAPI + Async Worker) · **Database:** PostgreSQL 16 |
| **Related Docs** | [PRD.md](./PRD.md) · [TRD.md](./TRD.md) · [DFD.md](./DFD.md) · [LLD.md](./LLD.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) · [API_DESIGN.md](./API_DESIGN.md) |

---

## 1. System Architecture Overview

GitContext-AI follows a **decoupled three-tier modular architecture** backed by a single unified **PostgreSQL 16** engine for persistence, full-text search, and asynchronous job coordination:

1. **Presentation Layer (Next.js 15 App Router — TypeScript):**
   - Renders SEO-friendly SSR report views for cached repositories.
   - Hosts interactive dashboards (Quality Radar, Health Gauges, Mermaid Architecture Viewer, File Explorer, Compare View, and Streaming "Ask AI" Q&A).
   - Consumes Python FastAPI REST endpoints and SSE streams.
2. **Application & Intelligence Layer (Python 3.12 — FastAPI + Background Worker):**
   - **API Server Process:** Stateless FastAPI service handling URL validation, rate limiting, cache checks, report queries, export formatting, SSE streaming, and Q&A orchestration.
   - **Worker Process Pool:** Independent Python asyncio workers claiming queued analysis jobs from PostgreSQL via `FOR UPDATE SKIP LOCKED`, executing GitHub ingestion, AST static parsing, deterministic scoring, and structured LLM synthesis.
3. **Data & Search Layer (PostgreSQL 16):**
   - Stores canonical repository metadata, durable job queues, stage event logs, complete intelligence reports, health telemetry snapshots, and `tsvector`-indexed code chunks for RAG Q&A.

```mermaid
flowchart TB
    subgraph Client["Client Tier (Browser)"]
        UI["Next.js React UI\n(Tailwind, Recharts, Mermaid.js, EventSource)"]
    end

    subgraph Frontend["Frontend Server (Next.js 15 SSR)"]
        SSR["App Router Server Components\n& Route Handlers"]
    end

    subgraph Backend["Backend Tier (Python 3.12)"]
        API["FastAPI Web Service\n(REST + SSE Streaming + Rate Limiter)"]
        Worker["Python Analysis Worker Pool\n(GitHub Harvester + AST + Scorer + LLM Orchestrator)"]
    end

    subgraph Data["Data Tier (PostgreSQL 16)"]
        PG[("PostgreSQL 16\nRelational + JSONB + SKIP LOCKED Queue + GIN FTS")]
    end

    subgraph External["External APIs"]
        GH["GitHub REST v3 & GraphQL v4 API"]
        LLM["LLM Provider API\n(OpenAI / Anthropic / Gemini)"]
    end

    UI <-->|"HTTPS / SSR / Client Fetch"| SSR
    UI <-->|"SSE Stream (/analyses/:id/stream, /chat)"| API
    SSR <-->|"Internal HTTP / REST JSON"| API

    API <-->|"asyncpg Connection Pool"| PG
    Worker <-->|"SKIP LOCKED + LISTEN/NOTIFY"| PG

    API -->|"Lightweight HEAD SHA Check"| GH
    API <-->|"Grounded Q&A Stream"| LLM
    Worker <-->|"Metadata, Tree, Blobs"| GH
    Worker <-->|"Structured Synthesis Prompt"| LLM
```

---

## 2. Core Component Responsibilities

| Component | Runtime | Responsibilities |
| :--- | :--- | :--- |
| **Next.js App Router** | Node.js 22+ | Landing page, SSR report pre-fetching, live SSE progress subscriber, responsive dashboard tabs, client-side Mermaid safe SVG rendering, Markdown/JSON export triggers |
| **FastAPI Gateway** | Python 3.12 + Uvicorn | Input validation, SSRF domain allow-listing, IP sliding-window rate limiting, cache resolution by `(repo, commit_sha)`, SSE event tailing, grounded Q&A retrieval & streaming |
| **Job Dispatcher & Queue** | PostgreSQL + Python | Idempotent job creation, deduplicating simultaneous requests for the same `(repo, commit_sha)`, `LISTEN/NOTIFY` wakeup for zero-latency worker pickup |
| **GitHub Harvester** | Python `httpx` | Single-shot GraphQL telemetry fetch, recursive Git Tree retrieval, priority file ranking, bounded concurrent blob download (`max 45` files) |
| **Static Code Analyzer** | Python `tree-sitter` + `ast` | Non-executing syntax parsing: function/class extraction, cyclomatic complexity proxies, docstring density, test/CI/linter detection |
| **Scoring Engine** | Python Pure Logic | Deterministic 0–100 Health Score + Hybrid Static/LLM Code Quality Score + Grade/Verdict computation |
| **LLM Orchestrator** | Python Adapter | Token-budgeted prompt construction (`<= 60k` tokens), XML untrusted-code isolation, Pydantic JSON validation, file-path hallucination guard |
| **Grounded Q&A Engine** | Python + PostgreSQL FTS | Keyword extraction → `tsvector` GIN chunk retrieval → prompt grounding with clickable file/line citations |

---

## 3. Key Execution Flows (Sequence Diagrams)

### 3.1 Repository Submission, Cache Check & Live SSE Streaming

```mermaid
sequenceDiagram
    actor User as Developer (Browser)
    participant Next as Next.js App
    participant API as FastAPI Server
    participant GH as GitHub API
    participant DB as PostgreSQL 16
    participant Worker as Python Worker

    User->>Next: Submit "https://github.com/fastapi/fastapi"
    Next->>API: POST /api/v1/analyses { url, force_refresh }
    API->>API: Validate URL & Check IP Rate Limit
    API->>GH: Lightweight HEAD Commit SHA & Visibility Check
    GH-->>API: 200 OK (commit_sha="abc123", default_branch="master", public=true)

    API->>DB: Query valid cached report for (repo, "abc123")
    alt Cache Hit (force_refresh=false & not expired)
        DB-->>API: Existing report_id + repo slug
        API-->>Next: 200 OK { status: "cached", report_url: "/repo/fastapi/fastapi" }
        Next-->>User: Instant redirect to /repo/fastapi/fastapi
    else Cache Miss or Expired or In-Flight
        API->>DB: Insert/Reuse analysis_jobs (QUEUED) + NOTIFY job_queue
        API-->>Next: 202 Accepted { job_id, stream_url }
        Next->>User: Navigate to /analyze/[job_id]
        Next->>API: GET /api/v1/analyses/{job_id}/stream (SSE)

        Worker->>DB: Claim job (FOR UPDATE SKIP LOCKED)
        Worker->>GH: GraphQL Telemetry + Recursive Tree + Top 45 Files
        Worker->>DB: Insert job_events (INGESTING -> STATIC_ANALYSIS)
        API-->>Next: SSE Event (35% - Static Code Inspection)

        Worker->>Worker: AST Parsing + Deterministic Health & Static Quality
        Worker->>DB: Insert job_events (AI_SYNTHESIS)
        API-->>Next: SSE Event (65% - Generating AI Architecture & Quality Review)

        Worker->>Worker: Token Budget Packing + LLM Call + Grounding Validation
        Worker->>DB: Tx Commit (analysis_reports, file_insights, health_snapshot, code_chunks, job=COMPLETED)
        API-->>Next: SSE Event (100% - COMPLETED, report_url)
        Next-->>User: Auto-navigate to /repo/fastapi/fastapi
    end
```

### 3.2 Grounded "Ask the Repo" Q&A Sequence

```mermaid
sequenceDiagram
    actor User as Developer
    participant UI as Next.js Chat Panel
    participant API as FastAPI Chat Route
    participant DB as PostgreSQL (FTS)
    participant LLM as LLM Streaming API

    User->>UI: "How does dependency injection resolution work?"
    UI->>API: POST /api/v1/reports/{id}/chat { session_id, question }
    API->>DB: Load report summary + last 6 messages
    API->>DB: SELECT top 8 code_chunks WHERE report_id=$1 ORDER BY ts_rank(tsv, query) DESC
    DB-->>API: Matching chunks (file_path, start_line, end_line, content)
    API->>LLM: Stream Prompt (Strict Grounding + Report Context + 8 Chunks + History + Question)
    loop Token Stream
        LLM-->>API: Token delta
        API-->>UI: SSE data: { type: "delta", text }
    end
    API->>API: Parse & validate cited file_paths against report chunks
    API->>DB: Persist user + assistant messages with citations JSONB
    API-->>UI: SSE data: { type: "done", citations: [...] }
```

---

## 4. Architectural Decisions & Trade-offs

| Decision | Choice | Alternative Rejected | Rationale |
| :--- | :--- | :--- | :--- |
| **Job Queue Backend** | PostgreSQL `FOR UPDATE SKIP LOCKED` + `LISTEN/NOTIFY` | Mandatory Redis + Celery | Keeps required stack strictly Python + Next.js + PostgreSQL; ACID consistency between job state and report insertion; zero extra infra for local/medium load; easily swappable behind queue interface later |
| **Repo Content Acquisition** | GitHub GraphQL + Git Trees + Concurrent Raw Fetch (with sparse git clone fallback) | Full `git clone` for every request | Avoids downloading hundreds of MBs of git history & binaries; typically completes tree + top 45 files in `1.5s–3.5s` |
| **Code Retrieval for Q&A** | PostgreSQL `tsvector` GIN FTS + Symbol/Path boost | External Vector DB (Pinecone/Qdrant) | Zero extra infrastructure; exact symbol & filename matching often outperforms naive embeddings on code; optional `pgvector` column ready if semantic vector search is added later |
| **Scoring Model** | Deterministic Health + Hybrid Static/LLM Quality | Pure LLM subjective 0–100 score | Pure LLM scores fluctuate wildly across runs; deterministic formulas + AST metrics anchor scores reproducibly |
| **Real-Time Progress** | Server-Sent Events (SSE) | WebSockets or Client Polling | Unidirectional progress & token streaming fits HTTP/2 SSE natively without stateful WebSocket sticky sessions |

---

## 5. Scalability, Resilience & Deployment Topology

### 5.1 Horizontal Scaling Path
- **Stateless FastAPI Replicas:** Multiple Uvicorn/Gunicorn workers behind Nginx/Cloud Load Balancer; SSE reads directly from PostgreSQL `job_events` + `LISTEN/NOTIFY`.
- **Worker Concurrency:** Scale Python worker replicas independently of web API pods based on queue depth (`analysis_jobs WHERE status = 'QUEUED'`).
- **Connection Pooling:** `PgBouncer` in transaction mode (or tuned SQLAlchemy pool `pool_size=20, max_overflow=10` per pod) when scaling replicas.

### 5.2 Graceful Degradation Rules
- If **GitHub GraphQL rate limit** hits or fails on deep PR history, fall back to REST `/repos` + `/commits` and mark partial telemetry flags cleanly (`data_completeness: "partial"`).
- If **Mermaid output** from LLM fails syntax validation, fall back to a deterministic module-level dependency flowchart synthesized directly from detected directory structure so the UI never displays a broken diagram error.
- If **Worker crashes mid-job**, a heartbeat/reaper task resets jobs where `status = 'RUNNING' AND locked_at < NOW() - INTERVAL '5 minutes'` up to `3` attempts before transitioning to `FAILED` with an actionable error code.

### 5.3 Containerized Deployment (Local & Production)
- `frontend`: Next.js standalone production image (`port 3000`)
- `backend-api`: Python FastAPI Uvicorn server (`port 8000`)
- `backend-worker`: Python async worker process (`python -m app.worker`) sharing codebase & image with `backend-api`
- `postgres`: PostgreSQL 16 Alpine (`port 5432`, persistent volume)

