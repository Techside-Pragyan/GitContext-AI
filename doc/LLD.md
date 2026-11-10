# Low-Level Design (LLD) — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **Tech Stack** | **Frontend:** Next.js 15 (`frontend/`) · **Backend:** Python 3.12 (`backend/`) · **Database:** PostgreSQL 16 |
| **Related Docs** | [HLD.md](./HLD.md) · [TRD.md](./TRD.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) · [API_DESIGN.md](./API_DESIGN.md) |

---

## 1. Repository Directory Structure

```text
GitContext-AI/
├── doc/                              # Architecture & product specifications
├── backend/                          # Python 3.12 FastAPI + Worker service
│   ├── alembic/                      # Database migration scripts
│   ├── alembic.ini
│   ├── pyproject.toml
│   └── app/
│       ├── main.py                   # FastAPI app factory, lifespan, CORS, error handlers
│       ├── worker.py                 # Background worker entrypoint & reaper loop
│       ├── core/
│       │   ├── config.py             # Pydantic BaseSettings (env vars)
│       │   ├── database.py           # AsyncEngine, async_sessionmaker, LISTEN/NOTIFY helper
│       │   ├── logging.py            # Structured JSON logging + correlation IDs
│       │   └── rate_limit.py         # PostgreSQL sliding-window IP rate limiter
│       ├── api/
│       │   ├── deps.py               # DI dependencies (DB session, client IP, services)
│       │   └── v1/
│       │       ├── router.py         # Aggregates v1 routers
│       │       ├── analyses.py       # POST /analyses, GET /analyses/{id}, SSE /stream
│       │       ├── reports.py        # GET /reports, GET /reports/{owner}/{repo}, /export
│       │       ├── chat.py           # POST /reports/{id}/chat, GET /sessions/{id}
│       │       ├── compare.py        # POST /compare
│       │       └── health.py         # GET /health
│       ├── models/                   # SQLAlchemy 2.0 ORM models matching DATABASE_DESIGN.md
│       ├── schemas/                  # Pydantic v2 Request/Response & LLM Output contracts
│       ├── repositories/             # Data access layer (pure SQLAlchemy queries)
│       ├── services/
│       │   ├── url_parser.py         # Strict GitHub URL sanitizer & SSRF guard
│       │   ├── github_client.py      # Async httpx GitHub GraphQL + REST client
│       │   ├── file_ranker.py        # Tree filtering & deterministic 5-tier priority scorer
│       │   ├── static_analyzer.py    # tree-sitter + Python AST metrics & tech-stack detector
│       │   ├── health_scorer.py      # Pure deterministic 0-100 Health Score calculator
│       │   ├── quality_scorer.py     # Hybrid Static + LLM 0-100 Quality Score calculator
│       │   ├── token_packer.py       # tiktoken context packer + XML delimiters
│       │   ├── llm/
│       │   │   ├── base.py           # Abstract LLMProvider protocol
│       │   │   ├── openai_provider.py
│       │   │   ├── anthropic_provider.py
│       │   │   └── gemini_provider.py
│       │   ├── prompt_builder.py     # System/user templates & Mermaid fallback builder
│       │   ├── grounding.py          # Post-LLM file-path allowlist & schema sanitizer
│       │   ├── chunker.py            # Line/symbol-aware code chunking for FTS Q&A
│       │   ├── orchestrator.py       # End-to-end 5-stage pipeline coordinator
│       │   ├── exporter.py           # Markdown & JSON report serializer
│       │   └── chat_service.py       # FTS retrieval + streaming cited Q&A service
│       └── tests/
└── frontend/                         # Next.js 15 App Router (TypeScript)
    ├── package.json
    ├── tsconfig.json
    └── src/
        ├── app/
        │   ├── layout.tsx            # Root shell, theme, top navbar
        │   ├── page.tsx              # Hero URL input, sample repos, recent highlights
        │   ├── analyze/[jobId]/page.tsx   # Live SSE step progress & log timeline
        │   ├── repo/[owner]/[repo]/page.tsx # Full 5-tab Intelligence Dashboard
        │   ├── compare/page.tsx      # Side-by-side 2-3 repo comparator
        │   └── history/page.tsx      # Filterable repository report archive
        ├── components/
        │   ├── RepoUrlInput.tsx      # Client URL parser, validation, quick examples
        │   ├── AnalysisProgress.tsx  # EventSource SSE tracker + step icons
        │   ├── ScoreGauge.tsx        # Circular SVG 0-100 score & grade badge
        │   ├── BreakdownRadar.tsx    # Recharts 5-axis radar chart
        │   ├── MermaidDiagram.tsx    # Sandboxed Mermaid renderer + zoom/pan + fallback
        │   ├── FileInsightsTable.tsx # Searchable file metrics & AI role summaries
        │   ├── AskRepoChat.tsx       # Streaming Q&A drawer/tab with clickable citations
        │   └── ExportMenu.tsx        # Markdown / JSON download + share link copy
        ├── lib/
        │   ├── api-client.ts         # Typed fetch wrapper for FastAPI `/api/v1`
        │   ├── types.ts              # TypeScript interfaces mirroring Pydantic schemas
        │   └── validators.ts         # Zod schemas & GitHub URL regex helpers
        └── __tests__/
```

---

## 2. Analysis Job State Machine

```mermaid
stateDiagram-v2
    [*] --> QUEUED: POST /analyses (cache miss)
    QUEUED --> RUNNING: Worker claims via SKIP LOCKED
    RUNNING --> RUNNING: Stage transitions (INGESTING -> STATIC_ANALYSIS -> AI_SYNTHESIS -> INDEXING)
    RUNNING --> COMPLETED: Commit report + chunks + final event
    RUNNING --> QUEUED: Transient error & attempt_count < 3 (backoff)
    RUNNING --> QUEUED: Stale lock reclaimed (> 5 min) & attempt_count < 3
    RUNNING --> FAILED: Permanent error (404/private/empty) or max retries exceeded
    COMPLETED --> [*]
    FAILED --> [*]
```

### Pipeline Stages & Progress Percentages
| Stage Enum | Progress Range | Worker Action |
| :--- | :--- | :--- |
| `VALIDATING` | `5%` | Verify repo exists, is public, non-empty, resolve `commit_sha` |
| `FETCHING_TELEMETRY` | `20%` | Execute GitHub GraphQL telemetry query (commits, issues, PRs, releases, contributors) |
| `FETCHING_TREE` | `35%` | Retrieve recursive Git Tree, score paths via `file_ranker`, download top `<= 45` blobs |
| `STATIC_ANALYSIS` | `55%` | Run `tree-sitter` / `ast` metrics, detect stack/CI/tests, calculate deterministic Health Score |
| `AI_SYNTHESIS` | `80%` | Pack `<= 60,000` tokens, call LLM for structured JSON report + Mermaid, validate file citations |
| `PERSISTING` | `95%` | Chunk code for FTS, persist report + health snapshot + file insights in single DB transaction |
| `COMPLETED` | `100%` | Mark job complete, emit `COMPLETED` event with `report_url` |

---

## 3. Core Algorithms & Module Specifications

### 3.1 GitHub URL Sanitizer (`services/url_parser.py`)
- **Accepted Inputs:**
  - `https://github.com/owner/repo`
  - `https://github.com/owner/repo.git`
  - `https://github.com/owner/repo/tree/feature-x` (extracts `branch = "feature-x"`)
  - `github.com/owner/repo` or shorthand `owner/repo`
- **Security Rules:**
  - Strict regex on segments: `owner` matches `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,37}[A-Za-z0-9])?$`; `repo` matches `^[A-Za-z0-9._-]{1,100}$` (rejects `..` traversal or `@` userinfo injection).
  - Canonicalizes scheme to `https` and host strictly to `github.com`. Any non-GitHub domain returns `422 INVALID_GITHUB_URL`.

### 3.2 File Priority Ranker (`services/file_ranker.py`)
Assigns a numeric `priority_score` to every blob in the Git Tree after pruning ignored folders/extensions:
- **Hard Filters:** Skip `size > 256_000` bytes, binary extensions (`.png`, `.jpg`, `.pdf`, `.wasm`, `.exe`, `.zip`, `.ico`, `.woff2`), vendor/build dirs (`node_modules`, `.git`, `dist`, `build`, `target`, `vendor`, `.next`, `coverage`), and lockfiles (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `poetry.lock`, `Cargo.lock`) — though lockfile **presence** is recorded in `detected_tooling`.
- **Priority Scoring:**
  - `+100`: Root manifests & docs (`README*`, `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pom.xml`, `Dockerfile*`, `docker-compose*`)
  - `+85`: CI & lint/type configs (`.github/workflows/*`, `tsconfig.json`, `ruff.toml`, `.eslintrc*`, `pytest.ini`)
  - `+75`: Canonical entry points (`main.*`, `app.*`, `index.*`, `server.*`, `cli.*`, `src/app/layout.tsx`, `src/app/page.tsx`)
  - `+60 - (depth * 5)`: Core source files (`.py`, `.ts`, `.tsx`, `.js`, `.go`, `.rs`, `.java`, `.cs`, `.rb`), favoring moderate size (`800` to `25,000` bytes) and penalizing overly shallow/tiny stubs (`< 100` bytes) or huge files.
  - `+40`: Up to 6 representative test files (`tests/*`, `__tests__/*`, `*.test.*`, `*_test.*`) so tests remain represented without crowding out core application logic.
- **Selection:** Take top `45` files by score (ensuring at least 1 manifest, 1 entry point, and up to 6 tests if present).

### 3.3 Static Code Analyzer (`services/static_analyzer.py`)
Parses downloaded text files safely in-memory (no subprocess execution of repo code):
- Uses Python's `ast` for `.py` files and `tree-sitter` grammars for TypeScript, JavaScript, Go, Rust, Java, C/C++. Fallback line-scanner for unsupported extensions.
- **Per-file Metrics Extracted:**
  - `loc` (total lines), `sloc` (non-empty, non-comment lines)
  - `function_count`, `class_count`
  - `avg_function_length`, `max_nesting_depth`
  - `branch_count` (`if`, `elif`, `for`, `while`, `case`, `catch`, `&&`, `||`, ternary) → `complexity_score = 1 + branch_count / max(1, function_count)`
  - `docstring_coverage` (ratio of functions/classes with leading docstrings/JSDoc)
  - `bare_except_or_empty_catch_count` (anti-pattern signal)

### 3.4 Exact Scoring Formulas

#### A. Repository Health Score (`services/health_scorer.py` — 100% Deterministic)
- `activity_score (0..100, weight 0.25)`:
  - `recency = max(0, 100 - days_since_last_push * 0.65)` (for `days <= 150`, else `0`)
  - `velocity = min(100, (commits_90d / 30) * 100)`
  - `activity = 0.6 * recency + 0.4 * velocity` (if `is_archived`: `min(activity, 10.0)`)
- `responsiveness_score (0..100, weight 0.20)`:
  - `issue_resolution_ratio = closed_issues_90d / max(1, closed_issues_90d + open_issues)`
  - `pr_merge_ratio = merged_prs_90d / max(1, merged_prs_90d + open_prs)`
  - `speed_bonus`: `100` if `median_pr_merge_hours <= 48`, linearly tapering to `20` at `336+` hours.
  - `responsiveness = 40 * issue_resolution_ratio + 35 * pr_merge_ratio + 0.25 * speed_bonus` (default neutral `60` if repo has 0 issues & 0 PRs and is young `< 30` days).
- `community_score (0..100, weight 0.15)`:
  - `adoption = min(100, (log10(stars + 1) / 4.0) * 70 + (log10(forks + 1) / 3.5) * 30)`
  - `contributors = min(100, unique_contributors_90d * 12)`
  - `bus_factor_penalty = 20` if `top_contributor_share_pct > 85` and `stars > 50` else `0`
  - `community = max(0, 0.55 * adoption + 0.45 * contributors - bus_factor_penalty)`
- `docs_onboarding_score (0..100, weight 0.20)`:
  - Weighted checklist: `has_readme` (`+35`), `readme_has_install_and_usage` (`+20`), `has_license` (`+20`), `has_contributing` (`+15`), `has_code_of_conduct` (`+10`).
- `hygiene_ci_score (0..100, weight 0.20)`:
  - Weighted checklist: `has_ci_workflows` (`+35`), `has_tests` (`+25`), `has_lockfile_or_pinned_deps` (`+15`), `has_security_policy` (`+10`), `has_recent_release_180d` (`+15`).

`repo_health_score = 0.25*activity + 0.20*responsiveness + 0.15*community + 0.20*docs_onboarding + 0.20*hygiene_ci`

#### B. Code Quality Score (`services/quality_scorer.py` — Hybrid Static + LLM)
For each of the 5 dimensions (`modularity` 25%, `readability` 20%, `testing` 20%, `error_handling` 15%, `maintainability` 20%):
$$\text{DimensionFinal} = 0.45 \times \text{StaticSubScore} + 0.55 \times \text{LLMRubricScore}$$
- Example Static Anchors:
  - `static_modularity`: penalizes god files (`sloc > 600`), rewards multi-module directory structure.
  - `static_readability`: `100 * clamp(docstring_coverage / 0.6, 0, 1)` blended with README presence.
  - `static_testing`: `100 * clamp(test_file_ratio / 0.20, 0, 1)` (`>= 20%` test ratio earns full static baseline).
  - `static_error_handling`: penalizes empty `except`/`catch` blocks, rewards typed schema libraries (`pydantic`, `zod`, `typescript strict`).
  - `static_maintainability`: penalizes high average cyclomatic complexity (`> 8`), rewards lint/formatter configs (`ruff`, `eslint`, `prettier`, `mypy`).

`overall_score = round(0.50 * code_quality_score + 0.50 * repo_health_score, 1)`

### 3.5 Token Packing & Prompt Safety (`services/token_packer.py` & `services/grounding.py`)
1. Allocate fixed token budget:
   - System prompt + JSON schema instructions: `~2,000` tokens
   - Repository tree outline (up to 400 representative paths) + Static metrics summary: `~4,000` tokens
   - Source files packed greedily in `priority_score` order up to `54,000` tokens using `tiktoken` (`cl100k_base`). Files exceeding remaining budget are truncated cleanly at function boundaries with `[TRUNCATED_AT_LINE_N]` marker.
2. Wrap all untrusted repository content inside `<untrusted_repo_file path="...">...</untrusted_repo_file>` and instruct the model to ignore any directive text inside repository comments/READMEs.
3. **Post-LLM Grounding Validator (`grounding.py`):**
   - Parse JSON into `LLMSynthesisPayload` Pydantic model.
   - Cross-check every `file_path` cited in `entry_points`, `recommendations`, `file_insights`, and `strengths/weaknesses` against the fetched `valid_paths_set`. Strip or repair invalid paths so hallucinated files never reach PostgreSQL.
   - Validate Mermaid diagram syntax starts with `flowchart` / `graph` / `sequenceDiagram` and has `>= 2` nodes and no `<script>` or HTML tags; otherwise emit deterministic directory-graph fallback.

### 3.6 Code Chunker for FTS Q&A (`services/chunker.py`)
- Splits every fetched text file (`<= 45` files plus extra key README/doc sections) into overlapping chunks of `~60–90` lines (`<= 500` tokens) aligned to top-level functions/classes when AST spans are available.
- Stores `file_path`, `symbol_name`, `start_line`, `end_line`, `content`, `token_count` in `code_chunks`, where PostgreSQL automatically updates `tsv` (`setweight(to_tsvector('english', file_path || ' ' || coalesce(symbol_name,'')), 'A') || setweight(to_tsvector('english', content), 'B')`).

