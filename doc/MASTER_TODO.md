# Master Implementation TODO — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **Target Stack** | **Frontend:** Next.js 15 (TypeScript) · **Backend:** Python 3.12 (FastAPI) · **Database:** PostgreSQL 16 |
| **Related Docs** | [PRD.md](./PRD.md) · [TRD.md](./TRD.md) · [HLD.md](./HLD.md) · [LLD.md](./LLD.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) · [API_DESIGN.md](./API_DESIGN.md) · [UI_WIREFRAME.md](./UI_WIREFRAME.md) · [USER_STORIES.md](./USER_STORIES.md) |

---

## Phase 0 — Monorepo Scaffold & Local Infrastructure
- [ ] **P0-01:** Initialize project directory structure (`backend/`, `frontend/`, `docker-compose.yml`, `.env.example`, `.gitignore`) matching [LLD.md](./LLD.md).
- [ ] **P0-02:** Configure `docker-compose.yml` with `postgres:16-alpine` (healthcheck + named volume), `backend-api`, `backend-worker`, and `frontend`.
- [ ] **P0-03:** Set up Python toolchain in `backend/pyproject.toml` (`fastapi`, `uvicorn[standard]`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `pydantic-settings`, `httpx`, `tree-sitter`, `tree-sitter-language-pack`, `tiktoken`, `ruff`, `mypy`, `pytest`, `pytest-asyncio`, `respx`).
- [ ] **P0-04:** Bootstrap Next.js 15 App Router TypeScript project in `frontend/` (`tailwindcss`, `lucide-react`, `recharts`, `mermaid`, `zod`, `dompurify`, `vitest`, `@playwright/test`).
- [ ] **P0-05:** Create `.env.example` documenting `DATABASE_URL`, `GITHUB_TOKEN`, `LLM_PROVIDER`, `LLM_MODEL`, `LLM_API_KEY`, `NEXT_PUBLIC_API_BASE_URL`, `REPORT_TTL_DAYS=7`.

---

## Phase 1 — PostgreSQL Database & Data Access Layer
- [ ] **P1-01:** Implement `backend/app/core/config.py` and `backend/app/core/database.py` (`AsyncEngine`, `async_sessionmaker`, PostgreSQL `LISTEN/NOTIFY` connection helpers).
- [ ] **P1-02:** Create SQLAlchemy 2.0 ORM models in `backend/app/models/` matching every table, enum, constraint, and index in [DATABASE_DESIGN.md](./DATABASE_DESIGN.md):
  - `repositories`
  - `analysis_jobs` & `job_events`
  - `analysis_reports` & `repository_health_snapshots`
  - `file_insights` & `code_chunks` (with generated `tsvector` column + GIN index)
  - `chat_sessions` & `chat_messages`
  - `rate_limit_buckets`
- [ ] **P1-03:** Configure Alembic (`backend/alembic/`) and generate initial migration `0001_initial_schema.py`; verify `alembic upgrade head` against clean PostgreSQL 16.
- [ ] **P1-04:** Implement repository layer (`backend/app/repositories/`) for CRUD, cache lookup by `(repository_id, commit_sha)`, `SKIP LOCKED` job claiming, stale-lock reaping, and `code_chunks` `websearch_to_tsquery` retrieval.

---

## Phase 2 — GitHub Harvester & Static Analysis Engine (Python)
- [ ] **P2-01:** Build strict URL sanitizer & SSRF guard (`services/url_parser.py`) supporting full URLs, `.git`, `/tree/{branch}`, and `owner/repo` shorthand (`US-01`).
- [ ] **P2-02:** Build async GitHub GraphQL + REST client (`services/github_client.py`) with HTTP/2 pooling, `Retry-After` backoff, `HEAD` commit SHA resolver, GraphQL telemetry query, and recursive tree + concurrent blob downloader (`max 10` concurrent).
- [ ] **P2-03:** Implement deterministic file filter & 5-tier priority ranker (`services/file_ranker.py`) capping ingestion at top `45` high-signal files (`<= 256KB` each) and skipping binaries/lockfiles/vendor directories.
- [ ] **P2-04:** Implement non-executing AST/syntax analyzer (`services/static_analyzer.py`) using Python `ast` + `tree-sitter` to extract `loc`, `sloc`, `function_count`, `complexity_score`, docstring coverage, test ratio, CI/lint configs, and anti-pattern signals.
- [ ] **P2-05:** Implement deterministic `health_scorer.py` computing 0–100 Health Score across the 5 weighted dimensions + explicit warning flags (`Archived`, `Bus Factor >85%`, `Stale`, `No License`, `No CI`, `No Tests`) (`US-10`, `US-11`).
- [ ] **P2-06:** Unit-test `url_parser`, `file_ranker`, `static_analyzer`, and `health_scorer` with fixture payloads and mocked GitHub responses via `respx`.

---

## Phase 3 — LLM Orchestrator, Grounding & Code Quality Scoring
- [ ] **P3-01:** Define strict Pydantic v2 output schemas (`schemas/llm_output.py`) for project explanation, tech stack, Mermaid diagram, quality rubric sub-scores, strengths/weaknesses, and refactoring recommendations.
- [ ] **P3-02:** Implement `services/token_packer.py` using `tiktoken` (`<= 60k` input tokens) and `<untrusted_repo_file path="...">` prompt-injection isolation boundaries.
- [ ] **P3-03:** Implement pluggable LLM adapter (`services/llm/`) supporting OpenAI / Anthropic / Gemini structured JSON outputs with retry-and-repair loop.
- [ ] **P3-04:** Implement `services/quality_scorer.py` blending `45%` static baseline + `55%` LLM rubric across the 5 Code Quality dimensions, plus `overall_score` (`50/50`) and Grade/Verdict mapping (`US-08`).
- [ ] **P3-05:** Implement `services/grounding.py` to validate every cited `file_path` against the fetched tree allow-list and validate/repair Mermaid syntax with deterministic directory-graph fallback (`US-06`, `US-09`).
- [ ] **P3-06:** Implement `services/chunker.py` splitting analyzed files into line-bounded, symbol-aware chunks persisted to `code_chunks` (`US-12`).

---

## Phase 4 — FastAPI Endpoints, Async Worker & Grounded Q&A
- [ ] **P4-01:** Implement `backend/app/worker.py` running `LISTEN job_queue` + `FOR UPDATE SKIP LOCKED` claim loop, orchestrating Stages `VALIDATING` → `COMPLETED`, emitting `job_events` + `NOTIFY`, and running a 60s stale-lock reaper.
- [ ] **P4-02:** Implement sliding-window PostgreSQL rate limiter (`core/rate_limit.py`) and standard JSON error handlers (`API_DESIGN.md`).
- [ ] **P4-03:** Implement analysis submission & SSE endpoints (`api/v1/analyses.py`): `POST /analyses` (with cache hit & active-job deduplication), `GET /analyses/{job_id}`, and `GET /analyses/{job_id}/stream` supporting `Last-Event-ID` (`US-01`–`US-04`).
- [ ] **P4-04:** Implement report, search, compare, and export endpoints (`api/v1/reports.py`, `api/v1/compare.py`): `GET /reports`, `GET /reports/{owner}/{repo}`, `GET /reports/{id}/files`, `GET /reports/{id}/export?format=markdown|json`, `POST /compare` (`US-14`–`US-16`).
- [ ] **P4-05:** Implement Grounded Q&A service & endpoints (`services/chat_service.py`, `api/v1/chat.py`): PostgreSQL `tsvector` chunk search + streaming SSE citations + honest missing-context fallback (`US-12`, `US-13`).
- [ ] **P4-06:** Implement `GET /api/v1/health` reporting DB latency, active worker status, and GitHub remaining rate limit.
- [ ] **P4-07:** Write FastAPI integration tests covering cache hits, SSE stream lifecycle, grounding enforcement, export formats, comparison, and rate limiting.

---

## Phase 5 — Next.js 15 Frontend Implementation
- [ ] **P5-01:** Build global app shell (`app/layout.tsx`), design tokens, dark/light theme toggle, top navigation bar, and typed API client (`lib/api-client.ts`, `lib/types.ts`, `lib/validators.ts`).
- [ ] **P5-02:** Implement Landing Page (`app/page.tsx`) with `RepoUrlInput`, quick-try repo pills, 3-pillar explainer cards, and recent analyses grid (`US-01`).
- [ ] **P5-03:** Implement Live Progress Page (`app/analyze/[jobId]/page.tsx`) with `EventSource` SSE listener, 5-step milestone checklist, live event log, error/retry panel, and auto-redirect on completion (`US-03`, `US-04`).
- [ ] **P5-04:** Implement Report Dashboard (`app/repo/[owner]/[repo]/page.tsx`) with persistent score header (`ScoreGauge`, grade badge, Re-analyze, Export MD/JSON, Compare+, Share URL) and keyboard-accessible 5-tab layout (`UI_WIREFRAME.md`):
  - `Overview` tab (Summary, Audience, Features, Stack pills, Entry points) (`US-05`)
  - `Code Quality` tab (`BreakdownRadar`, dimension bars, strengths/smells, priority-filtered refactoring list) (`US-08`, `US-09`)
  - `Repo Health` tab (Health flags banner, telemetry KPI cards, community/CI/security checklist) (`US-10`, `US-11`)
  - `Architecture & Files` tab (Sandboxed `MermaidDiagram` with zoom/pan + `FileInsightsTable` search/sort) (`US-06`, `US-07`)
  - `Ask AI` tab (`AskRepoChat` streaming SSE client + clickable GitHub file/line citation pills) (`US-12`, `US-13`)
- [ ] **P5-05:** Implement Repository History Archive (`app/history/page.tsx`) with debounced search, language/grade/min-score filters, and pagination (`US-14`).
- [ ] **P5-06:** Implement Side-by-Side Comparison Workspace (`app/compare/page.tsx`) for 2–3 repositories with overlaid charts, KPI comparison table, and 1-click analyze CTA for missing repos (`US-15`).

---

## Phase 6 — Quality Assurance, Security Audit & Release Readiness
- [ ] **P6-01:** Run security verification checklist: SSRF URL tests, prompt-injection delimiter tests, Mermaid `securityLevel: 'strict'` + DOMPurify SVG XSS tests, and secret-leak check in Next.js client bundle.
- [ ] **P6-02:** Run Playwright E2E suite testing happy path (`/` → `/analyze/[jobId]` → `/repo/[owner]/[repo]` → Q&A → Export → Compare → History) against mocked/seeded backend.
- [ ] **P6-03:** Run `ruff check`, `mypy`, `pytest` (backend) and `tsc --noEmit`, `eslint`, `vitest`, `next build` (frontend) cleanly with zero errors.
- [ ] **P6-04:** Benchmark cached read latency (`< 300ms` p95) and fresh analysis latency across small, medium, and large real-world GitHub repositories.
- [ ] **P6-05:** Update root [README.md](../README.md) with architecture overview, local Docker quickstart, and environment configuration instructions.

