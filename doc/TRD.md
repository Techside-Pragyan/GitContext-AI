# Technical Requirements Document (TRD) — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **Tech Stack** | **Frontend:** Next.js 15 (App Router, TypeScript) · **Backend:** Python 3.12 (FastAPI) · **Database:** PostgreSQL 16 |
| **Related Docs** | [PRD.md](./PRD.md) · [HLD.md](./HLD.md) · [LLD.md](./LLD.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) · [API_DESIGN.md](./API_DESIGN.md) |

---

## 1. Purpose & Architectural Constraints

This document defines the concrete technical stack, runtime constraints, integration protocols, performance SLAs, security safeguards, and operational requirements for **GitContext-AI**.

### 1.1 Mandatory Technology Stack
1. **Frontend:** **Next.js 15** (App Router) with React 19, TypeScript (`strict: true`), Tailwind CSS v4, Recharts, and Mermaid.js.
2. **Backend:** **Python 3.12+** using **FastAPI** (ASGI via Uvicorn), Pydantic v2, SQLAlchemy 2.0 (async engine with `asyncpg`), Alembic, and an async Python background worker pool.
3. **Database:** **PostgreSQL 16+** as the unified system of record for repository metadata, analysis reports, static metrics, full-text indexed code chunks (`tsvector` + GIN), chat logs, and a durable `FOR UPDATE SKIP LOCKED` job queue (eliminating mandatory external brokers for single-node/initial deployments).

---

## 2. Technology Selection & Dependencies

### 2.1 Backend (Python 3.12+)
| Capability | Library / Tool | Technical Rationale |
| :--- | :--- | :--- |
| **Web / API Framework** | `fastapi` + `uvicorn[standard]` | Native `async/await`, OpenAPI 3.1 schema generation, first-class SSE via `StreamingResponse` |
| **Validation & Settings** | `pydantic` v2 + `pydantic-settings` | Strict typed validation of GitHub payloads, LLM JSON schemas, and env config |
| **ORM & Migrations** | `sqlalchemy[asyncio]` + `asyncpg` + `alembic` | High-throughput non-blocking Postgres driver, clean schema versioning |
| **GitHub Integration** | `httpx` (HTTP/2 async) | Concurrent REST v3 + GraphQL v4 fetching of repo tree, blobs, commits, issues, PRs |
| **Static Parsing / AST** | `tree-sitter` + `tree-sitter-language-pack` + stdlib `ast` | Multi-language AST function/class extraction, complexity & docstring measurement without executing repo code |
| **Tokenization & Chunking** | `tiktoken` | Accurate LLM context window budgeting and deterministic chunk splitting |
| **LLM Provider Abstraction** | `openai` / `anthropic` / `google-genai` (adapter pattern) | Configurable provider/model via env vars with structured JSON output enforcement & retry backoff |
| **Testing & Lint** | `pytest`, `pytest-asyncio`, `respx`, `ruff`, `mypy` | Fast unit/integration tests with HTTP mocks, strict type safety |

### 2.2 Frontend (Next.js 15 / TypeScript)
| Capability | Library / Tool | Technical Rationale |
| :--- | :--- | :--- |
| **Framework** | `next` 15 (App Router) + React 19 | Server Components for SEO/fast cached report SSR; Client Components for interactive charts & SSE |
| **Styling & Components** | `tailwindcss` + `lucide-react` | Consistent dark/light engineering dashboard aesthetic with responsive layout |
| **Data Visualization** | `recharts` + `mermaid` (sandboxed render) | Radar/bar charts for 5D Quality & Health breakdowns; safe SVG architecture diagram rendering |
| **Live Updates** | Native `EventSource` / `fetch` stream | Real-time SSE progress consumption from FastAPI `/analyses/{job_id}/stream` |
| **Validation & Testing** | `zod`, `vitest`, `@playwright/test` | Client payload validation, unit tests, and E2E verification |

### 2.3 Database (PostgreSQL 16+)
| Feature | Usage in GitContext-AI |
| :--- | :--- |
| **Relational Tables + Foreign Keys** | Canonical `repositories`, `analysis_jobs`, `analysis_reports`, `file_insights`, `repository_health_snapshots` |
| **JSONB + GIN Indexes** | Flexible structured sub-objects (`tech_stack`, `quality_breakdown`, `health_breakdown`, `recommendations`, `citations`) |
| **Durable Job Queue (`SKIP LOCKED`)** | `analysis_jobs` table polled with `SELECT ... FOR UPDATE SKIP LOCKED` + `LISTEN/NOTIFY` wakeup |
| **Full-Text Search (`tsvector`)** | `code_chunks.tsv` generated column indexed via GIN for fast lexical retrieval in "Ask the Repo" Q&A (optional `pgvector` upgrade path for hybrid semantic search) |

---

## 3. Repository Ingestion & Token Budgeting Strategy

Analyzing arbitrary GitHub repositories requires strict bounding so large monorepos do not exhaust API rate limits, memory, or LLM context windows.

### 3.1 Ingestion Constraints
- **Repository Fetching Method:** Primary ingestion uses **GitHub Git Trees API** (`GET /repos/{owner}/{repo}/git/trees/{sha}?recursive=1`) + selective parallel blob/raw content downloads (`max_concurrency = 10`). For very large trees where GitHub sets `truncated: true`, fall back to shallow `git clone --depth=1 --filter=blob:none` (sparse checkout without executing hooks: `-c core.hooksPath=/dev/null`).
- **Hard Size Safeguards:**
  - Max single source file inspected: `250 KB` (larger minified/generated files skipped).
  - Max files selected for deep static + AI context: `45` high-signal files (capped at **`60,000` input tokens** total for primary synthesis).
  - Max total repository tree entries stored/scanned: `50,000` paths.
- **Ignored Artifacts:** `node_modules/`, `.git/`, `dist/`, `build/`, `venv/`, `__pycache__/`, lockfiles (`package-lock.json`, `poetry.lock`, `yarn.lock` — noted for presence only, never fed raw to LLM), binary assets, and `.min.js`/`.map` files.

### 3.2 Deterministic File Priority Ranking (`rank_score`)
Files are scored before fetching contents so the LLM always sees the highest-signal code:
1. **Tier 1 (Weight 100):** Manifests & docs (`README.md`, `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Dockerfile`, `docker-compose.yml`).
2. **Tier 2 (Weight 85):** CI/CD & tooling configs (`.github/workflows/*.yml`, `tsconfig.json`, `ruff.toml`, `.eslintrc*`).
3. **Tier 3 (Weight 75):** Application entry points (`main.py`, `app.py`, `src/index.ts`, `src/app/layout.tsx`, `cmd/*/main.go`).
4. **Tier 4 (Weight 60):** Core source modules ranked by structural centrality (shallow path depth inside `src/`/`app/`/`lib/`, moderate LOC `40–500`, high internal import fan-in).
5. **Tier 5 (Weight 40):** Representative test files (`tests/`, `__tests__/`, `*.spec.ts`, `test_*.py`) to verify real test quality vs. stub tests.

---

## 4. Quantitative Scoring Engine Specifications

All scores range from **`0.0` to `100.0`** (rounded to integer on UI badges). To prevent LLM drift or hallucinated scoring, **GitContext-AI uses a Hybrid Weighted Model**:

### 4.1 Code Quality Score (`0–100`)
Each dimension blends deterministic static metrics (`40%`–`60%` weight within dimension) with structured LLM rubric scores (`0–100` validated by Pydantic):
- **Structure & Modularity (`0.25`)**: Directory separation, cyclic/god-file avoidance (files `> 600` LOC penalized), clean separation of domain vs. transport layers.
- **Readability & Documentation (`0.20`)**: Docstring/JSDoc ratio on public functions/classes, naming clarity, README architectural alignment.
- **Testing & Verification (`0.20`)**: Presence of test files (`test_file_ratio`), assertion density, CI test execution steps.
- **Error Handling & Defensive Coding (`0.15`)**: Explicit exception handling, input validation schemas (Pydantic/Zod/types), absence of bare `except:` or swallowed errors.
- **Maintainability & Tech Debt (`0.20`)**: Linter/formatter/type-check strictness config, cyclomatic complexity average, `TODO/FIXME` density, duplication signals.

### 4.2 Repository Health Score (`0–100`)
Computed **100% deterministically** from GitHub telemetry in `repository_health_snapshots` (so health numbers are completely reproducible and auditable):
- **Maintenance Activity (`0.25`)**: Commit count in last 30d/90d + recency decay curve (`0` days since push = full base, `> 180` days decays sharply, `archived = true` caps dimension at `10`).
- **Issue & PR Responsiveness (`0.20`)**: Ratio of closed issues & merged PRs (90d) to open backlog + median time-to-close / time-to-merge benchmarks.
- **Community & Adoption (`0.15`)**: Logarithmic scale of stars/forks + active unique contributors (90d) + bus-factor adjustment (`top_contributor_share > 80%` applies bus-factor warning & penalty).
- **Documentation & Onboarding (`0.20`)**: Binary & quality checks for `README.md`, `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, setup instructions.
- **Security, CI & Dependency Hygiene (`0.20`)**: Presence of `.github/workflows`, Dependabot/Renovate config, `SECURITY.md`, pinned dependencies/lockfile, recent releases.

### 4.3 Grade Scale
| Overall Score (`0.5 * Quality + 0.5 * Health`) | Letter Grade | Verdict Tier |
| :--- | :--- | :--- |
| `90 – 100` | `A+` | Exemplary & Production-Ready |
| `80 – 89` | `A` | Strong Engineering & Healthy Maintenance |
| `70 – 79` | `B` | Solid Foundation with Minor Gaps |
| `55 – 69` | `C` | Functional but Needs Refactoring / Activity |
| `40 – 54` | `D` | High Tech Debt or Stale Maintenance |
| `0 – 39` | `F` | Critical Risk / Abandoned / Unverified |

---

## 5. GitHub API Rate Limits & Caching Strategy

- **Authenticated GitHub Token:** Backend requires `GITHUB_TOKEN` (PAT or GitHub App installation token) providing `5,000` REST requests/hour and `5,000` GraphQL points/hour (vs. `60/hr` unauthenticated).
- **GraphQL Consolidation:** Use a single GraphQL query where possible to fetch repo metadata, default branch `HEAD` OID, license, recent commits, PR/issue counts, and release tags in **1 API call** instead of 8+ REST calls.
- **ETag / Conditional Caching:** Store `commit_sha` on `analysis_reports`. Before starting a new pipeline run, check the lightweight branch HEAD SHA (`1` API call). If a completed report exists for `(repository_id, commit_sha)` and `expires_at > NOW()` and `force_refresh == false`, immediately serve the cached report (`0` LLM tokens spent).
- **Default Report TTL:** `7 days` (`expires_at = created_at + 7 days`), with manual **Re-analyze** allowed if cooldown (`5 minutes` per repo) has elapsed.

---

## 6. Security & Safety Requirements

1. **Zero Arbitrary Code Execution:** Never `import`, `eval()`, `npm install`, or execute cloned repository files or build scripts. All static inspection uses AST/syntax-tree parsing only.
2. **SSRF Prevention:** Strict URL parser allowing ONLY `https://github.com/<valid_owner>/<valid_repo>` matching `^[A-Za-z0-9_.-]+$`. Block IP literals, private network ranges, redirects outside `github.com`, and file schemes.
3. **Prompt Injection Defense:** Source files and READMEs from untrusted repos are wrapped in isolated XML/delimiter tags (`<untrusted_repo_content path="...">...</untrusted_repo_content>`) with explicit system instructions forbidding instruction override, and LLM outputs are strictly validated via Pydantic schemas + path allow-list verification against the actual fetched file tree.
4. **Mermaid XSS Protection:** Render Mermaid diagrams on the Next.js frontend with `securityLevel: 'strict'` and DOMPurify sanitization on generated SVG.
5. **API Abuse Protection:** Sliding-window rate limiting per client IP (`10` fresh analysis submissions/hour, `60` Q&A messages/hour, `120` read requests/minute).
6. **Secret Management:** `GITHUB_TOKEN`, `LLM_API_KEY`, and `DATABASE_URL` live strictly in backend environment variables and are never exposed to Next.js client bundles (`NEXT_PUBLIC_*` only holds public API base URL).

---

## 7. Performance, Reliability & Observability

- **SLAs:**
  - `GET /api/v1/reports/{owner}/{repo}` (cached): `< 300 ms` p95.
  - `POST /api/v1/analyses`: `< 400 ms` p95 (validation + queue enqueue).
  - End-to-end fresh analysis (median repo ~150 files): `< 25 s`.
- **Resilient Retries:**
  - GitHub `429` / secondary rate-limit: exponential backoff respecting `Retry-After` header (max 3 attempts).
  - LLM transient timeout / invalid JSON: structured retry with repair prompt (max 2 attempts).
  - Worker crash recovery: stale `locked_at > 5 minutes` jobs automatically reclaimed up to `max_attempts = 3`.
- **Observability:**
  - Structured JSON logs (`structlog` / Python `logging`) carrying `correlation_id`, `job_id`, `repo_full_name`, `stage`, `duration_ms`, and `llm_tokens_used`.
  - `/api/v1/health` exposes DB latency, active worker count, and GitHub remaining rate limit.

