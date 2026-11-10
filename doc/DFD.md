# Data Flow Diagram (DFD) — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **Stack Context** | Next.js UI → Python FastAPI + Async Worker → PostgreSQL + GitHub API + LLM Provider |
| **Related Docs** | [HLD.md](./HLD.md) · [LLD.md](./LLD.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) · [API_DESIGN.md](./API_DESIGN.md) |

---

## 1. DFD Notation & External Entities

| Symbol / Role | Name | Description |
| :--- | :--- | :--- |
| **External Entity** | `Developer / User` | Interacts with Next.js frontend to submit GitHub URLs, view reports, compare repos, export files, and ask Q&A |
| **External Entity** | `GitHub API` | External REST v3 & GraphQL v4 endpoints providing repository metadata, trees, file blobs, commits, issues, and PR telemetry |
| **External Entity** | `LLM Provider` | External AI model endpoint (OpenAI / Anthropic / Gemini) synthesizing project explanation, quality critique, and grounded Q&A |
| **Data Store `D1`** | `PostgreSQL: Repositories & Reports` | Tables `repositories`, `analysis_reports`, `file_insights`, `repository_health_snapshots` |
| **Data Store `D2`** | `PostgreSQL: Job Queue & Events` | Tables `analysis_jobs`, `job_events`, `rate_limit_buckets` |
| **Data Store `D3`** | `PostgreSQL: Indexed Chunks & Chat` | Tables `code_chunks` (with `tsvector` GIN index), `chat_sessions`, `chat_messages` |

---

## 2. Level 0 — Context Diagram

Shows the top-level boundary of **GitContext-AI** and all external interactions.

```mermaid
flowchart LR
    User["External: Developer / User"]
    GitHub["External: GitHub REST & GraphQL API"]
    LLM["External: LLM Inference API"]
    System["0.0 GitContext-AI Platform\n(Next.js + Python FastAPI + PostgreSQL)"]

    User -->|"GitHub Repo URL, Filter Params,\nQ&A Questions, Export Requests"| System
    System -->|"Live SSE Progress Stream,\nIntelligence Report, Scores,\nCited Q&A Answers, MD/JSON Export"| User

    System -->|"Normalized owner/repo, GraphQL Queries,\nTree & Blob Requests"| GitHub
    GitHub -->|"Metadata, Commit/PR/Issue Telemetry,\nFile Tree, Raw Source Content"| System

    System -->|"Ranked Source Context + Static Metrics,\nRetrieved Code Chunks + User Question"| LLM
    LLM -->|"Structured JSON Insights,\nMermaid Diagram, Cited Q&A Stream"| System
```

---

## 3. Level 1 — Core System Processes & Data Stores

Decomposes `0.0 GitContext-AI` into 6 core operational processes communicating across PostgreSQL data stores.

```mermaid
flowchart TD
    User["Developer / User (Next.js Browser)"]
    GitHub["GitHub REST & GraphQL API"]
    LLM["LLM Inference Provider"]

    P1["1.0 Request Gateway & URL Validator\n(FastAPI Router + Rate Limiter)"]
    P2["2.0 Ingestion & Cache Resolver\n(Branch/SHA Lookup + Job Dispatcher)"]
    P3["3.0 Telemetry & Source Harvester\n(GitHub GraphQL + Tree/Blob Fetcher)"]
    P4["4.0 Static Analyzer & Deterministic Scorer\n(AST/tree-sitter + Health Formulas)"]
    P5["5.0 AI Synthesis & Chunk Indexer\n(Prompt Builder + LLM + Validator)"]
    P6["6.0 Query, Export & Grounded Q&A Engine\n(Report Reader + RAG Chat + Compare)"]

    D1[("D1: PostgreSQL\nRepositories & Reports")]
    D2[("D2: PostgreSQL\nJob Queue & Events")]
    D3[("D3: PostgreSQL\nCode Chunks & Chat")]

    User -->|"POST /analyses, GET /reports, POST /chat"| P1
    P1 -->|"Check IP Rate Limit"| D2
    P1 -->|"Validated Repo Target"| P2
    P1 -->|"Report Read / Compare / Chat Query"| P6

    P2 -->|"Lookup Cached Report by SHA"| D1
    P2 -->|"Check HEAD Commit SHA"| GitHub
    GitHub -->|"Resolved Commit SHA & Visibility"| P2
    P2 -->|"Insert Queued Job + Initial Event"| D2
    P2 -->|"Stream SSE Job Status"| User

    D2 -->|"Claim Queued Job (SKIP LOCKED)"| P3
    P3 -->|"Fetch Telemetry, Tree & Top-Ranked Files"| GitHub
    GitHub -->|"Commits, Issues, PRs, Tree & Code Blobs"| P3
    P3 -->|"Upsert Repo Identity"| D1
    P3 -->|"Emit Stage Events"| D2

    P3 -->|"Raw File Blobs + GitHub Telemetry"| P4
    P4 -->|"Compute Health Metrics & AST Complexity"| D1
    P4 -->|"Emit Static Stage Events"| D2

    P4 -->|"Ranked Code Context + Static Metrics"| P5
    P5 -->|"Structured Synthesis Prompt"| LLM
    LLM -->|"Validated JSON Report + Architecture Mermaid"| P5
    P5 -->|"Persist Final Report & File Insights"| D1
    P5 -->|"Persist Indexed Code Chunks (tsvector)"| D3
    P5 -->|"Mark Job Completed + Notify SSE"| D2

    P6 -->|"Read Report, Health Snapshot, Compare"| D1
    P6 -->|"Full-Text Search Chunks & Save Chat"| D3
    P6 -->|"Grounded Q&A Prompt"| LLM
    LLM -->|"Streamed Cited Answer"| P6
    P6 -->|"JSON Report, MD/JSON Export, SSE Chat"| User
```

---

## 4. Level 2 — Detailed Analysis Worker Pipeline (`Processes 3.0, 4.0, 5.0`)

Explodes the asynchronous Python background worker pipeline from job claim to final report persistence.

```mermaid
flowchart TD
    D2[("D2: analysis_jobs & job_events")]
    GitHub["GitHub API"]
    LLM["LLM API"]
    D1[("D1: repositories, analysis_reports,\nfile_insights, health_snapshots")]
    D3[("D3: code_chunks")]

    W1["3.1 Job Claimer\n(SELECT ... FOR UPDATE SKIP LOCKED)"]
    W2["3.2 GraphQL Telemetry Collector\n(Repo Info, 90d Commits, Issues, PRs, Releases)"]
    W3["3.3 Tree Scanner & Priority Ranker\n(Filter Binary/Ignored, Score Top 45 Files)"]
    W4["3.4 Concurrent Blob Downloader\n(Async httpx Pool, Max 250KB/file)"]

    W5["4.1 AST & Syntax Parser\n(tree-sitter / Python ast: LOC, Complexity, Docstrings)"]
    W6["4.2 Deterministic Health Calculator\n(Activity, Responsiveness, Bus Factor, CI/Docs)"]
    W7["4.3 Static Quality Baseline Calculator\n(Modularity, Tests, Linter Configs, Tech Debt)"]

    W8["5.1 Token Budget Packer\n(tiktoken Cap: 60k Tokens + XML Delimiters)"]
    W9["5.2 Dual-Pass or Structured LLM Synthesizer\n(Project Purpose + Mermaid + Quality Rubric)"]
    W10["5.3 Grounding & Schema Validator\n(Verify Cited File Paths Exist in Tree + Compute Final Grade)"]
    W11["5.4 Code Chunker & PostgreSQL Persister\n(Split Files into Line-Bounded Chunks + Commit Tx)"]

    D2 -->|"Claim Pending Job"| W1
    W1 --> W2
    W2 <-->|"GraphQL Query"| GitHub
    W2 -->|"Telemetry Metrics"| W6
    W2 --> W3
    W3 <-->|"Recursive Git Tree"| GitHub
    W3 -->|"Ranked File Paths"| W4
    W4 <-->|"Parallel Raw Content Fetch"| GitHub

    W4 -->|"Source Files"| W5
    W4 -->|"All Selected Text"| W11
    W5 -->|"Per-File AST Metrics"| W7
    W5 -->|"Parsed File Summaries"| W8
    W7 -->|"Static Quality Sub-Scores"| W8
    W6 -->|"Health Score & Flags"| W10

    W8 -->|"Bounded Prompt Payload"| W9
    W9 <-->|"Structured JSON Response"| LLM
    W9 -->|"AI Explanation, Mermaid, Quality Notes"| W10
    W7 -->|"Static Quality Sub-Scores"| W10
    W10 -->|"Validated Report + File Insights + Health Snapshot"| D1
    W11 -->|"Indexed Chunks (file_path, lines, tsv)"| D3
    W10 -->|"Update Job COMPLETED + Emit Final Event"| D2
```

---

## 5. Level 2 — Grounded "Ask the Repo" Q&A Flow (`Process 6.0`)

```mermaid
flowchart LR
    User["User (Ask AI Tab)"]
    API["6.1 Chat Endpoint\n(POST /reports/:id/chat)"]
    History[("D3: chat_sessions &\nchat_messages")]
    Index[("D3: code_chunks\nGIN(tsv)")]
    Meta[("D1: analysis_reports")]
    LLM["LLM Streaming API"]

    User -->|"User Question + session_id"| API
    API -->|"Load Report Summary & Architecture"| Meta
    API -->|"Fetch Last 6 Conversation Turns"| History
    API -->|"Extract Keywords & Run websearch_to_tsquery"| Index
    Index -->|"Top 8 Ranked Code Chunks\n(file_path, start_line, end_line, snippet)"| API
    API -->|"System Rules + Summary + Top Chunks + Question"| LLM
    LLM -->|"Streamed Answer Tokens + File Citations"| API
    API -->|"Persist User Msg & Assistant Response + Citations"| History
    API -->|"SSE Token Stream to UI"| User
```

---

## 6. Data Dictionary (Key Flows)

| Flow Name | Origin → Destination | Payload Structure / Key Fields |
| :--- | :--- | :--- |
| **Normalized Repo Request** | `P1` → `P2` | `{ owner, repo, requested_branch, force_refresh, client_ip }` |
| **Job Queue Record** | `P2` → `D2` | `{ job_id, repository_id, resolved_commit_sha, status, current_stage, progress_pct }` |
| **SSE Job Event** | `D2` → `User` | `{ event_id, stage, progress_pct, message, report_url? }` |
| **Telemetry Snapshot** | `W2` → `W6` → `D1` | `{ commits_30d, commits_90d, bus_factor, top_contributor_share_pct, median_issue_close_hours, median_pr_merge_hours, has_ci_workflows, has_tests }` |
| **Ranked File Context** | `W3/W5` → `W8` | List of `{ path, language, rank_score, loc, complexity, functions, raw_snippet }` capped at `60,000` tokens |
| **Validated Report** | `W10` → `D1` | `{ overall_score, code_quality_score, repo_health_score, grade, executive_summary, tech_stack, architecture_mermaid, quality_breakdown, health_breakdown, recommendations }` |
| **Indexed Code Chunk** | `W11` → `D3` | `{ report_id, file_path, symbol_name, start_line, end_line, content, token_count, tsv }` |
| **Cited Chat Answer** | `LLM` → `API` → `User` | `{ message_id, answer_markdown, citations: [{ file_path, start_line, end_line, relevance_note }] }` |

