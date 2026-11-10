# Database Design (PostgreSQL 16) — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **RDBMS Engine** | PostgreSQL 16+ (with `pgcrypto` for `gen_random_uuid()`, native `JSONB`, `tsvector` + `GIN`, `FOR UPDATE SKIP LOCKED`) |
| **Migration Tool** | Alembic (managed from `backend/alembic/`) |
| **Related Docs** | [HLD.md](./HLD.md) · [LLD.md](./LLD.md) · [API_DESIGN.md](./API_DESIGN.md) · [DFD.md](./DFD.md) |

---

## 1. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    REPOSITORIES ||--o{ ANALYSIS_JOBS : "queues"
    REPOSITORIES ||--o{ ANALYSIS_REPORTS : "snapshots"
    ANALYSIS_JOBS ||--o{ JOB_EVENTS : "emits"
    ANALYSIS_JOBS ||--o| ANALYSIS_REPORTS : "produces"
    ANALYSIS_REPORTS ||--o| REPOSITORY_HEALTH_SNAPSHOTS : "records"
    ANALYSIS_REPORTS ||--o{ FILE_INSIGHTS : "analyzes"
    ANALYSIS_REPORTS ||--o{ CODE_CHUNKS : "indexes"
    ANALYSIS_REPORTS ||--o{ CHAT_SESSIONS : "scopes"
    CHAT_SESSIONS ||--o{ CHAT_MESSAGES : "contains"

    REPOSITORIES {
        uuid id PK
        bigint github_id UK
        varchar owner
        varchar name
        varchar full_name UK
        text html_url
        varchar default_branch
        varchar primary_language
        varchar license_spdx
        boolean is_fork
        boolean is_archived
        integer stars_count
        integer forks_count
        integer watchers_count
        integer open_issues_count
        timestamptz last_pushed_at
    }

    ANALYSIS_JOBS {
        uuid id PK
        uuid repository_id FK
        text requested_url
        varchar target_branch
        varchar resolved_commit_sha
        job_status status
        job_stage current_stage
        smallint progress_pct
        boolean force_refresh
        smallint attempt_count
        varchar locked_by
        timestamptz locked_at
        timestamptz created_at
    }

    JOB_EVENTS {
        bigint id PK
        uuid job_id FK
        job_stage stage
        job_status status
        text message
        jsonb metadata
        timestamptz created_at
    }

    ANALYSIS_REPORTS {
        uuid id PK
        uuid repository_id FK
        uuid job_id FK
        varchar commit_sha
        varchar branch
        numeric overall_score
        numeric code_quality_score
        numeric repo_health_score
        varchar grade
        text verdict
        text executive_summary
        jsonb tech_stack
        jsonb quality_breakdown
        jsonb health_breakdown
        jsonb recommendations
        timestamptz expires_at
    }

    REPOSITORY_HEALTH_SNAPSHOTS {
        uuid id PK
        uuid report_id FK
        integer commits_30d
        integer commits_90d
        integer unique_contributors_90d
        numeric top_contributor_share_pct
        integer bus_factor
        integer open_issues
        integer closed_issues_90d
        numeric median_issue_close_hours
        integer open_prs
        integer merged_prs_90d
        numeric median_pr_merge_hours
        boolean has_readme
        boolean has_license
        boolean has_ci_workflows
        boolean has_tests
    }

    FILE_INSIGHTS {
        uuid id PK
        uuid report_id FK
        text file_path
        varchar language
        integer loc
        integer sloc
        numeric complexity_score
        integer importance_rank
        text role_summary
        jsonb issues_found
        varchar quality_rating
    }

    CODE_CHUNKS {
        uuid id PK
        uuid report_id FK
        text file_path
        varchar symbol_name
        integer start_line
        integer end_line
        text content
        integer token_count
        tsvector tsv
    }

    CHAT_SESSIONS {
        uuid id PK
        uuid report_id FK
        varchar title
        timestamptz created_at
    }

    CHAT_MESSAGES {
        uuid id PK
        uuid session_id FK
        varchar role
        text content
        jsonb citations
        integer token_usage
        timestamptz created_at
    }
```

---

## 2. Full PostgreSQL DDL Specification

### 2.1 Extensions & Custom Enum Types

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TYPE job_status AS ENUM (
    'QUEUED',
    'RUNNING',
    'COMPLETED',
    'FAILED'
);

CREATE TYPE job_stage AS ENUM (
    'VALIDATING',
    'FETCHING_TELEMETRY',
    'FETCHING_TREE',
    'STATIC_ANALYSIS',
    'AI_SYNTHESIS',
    'PERSISTING',
    'COMPLETED',
    'FAILED'
);

CREATE TYPE chat_role AS ENUM (
    'user',
    'assistant',
    'system'
);
```

### 2.2 Core Tables

#### 1. `repositories`
Canonical identity and latest GitHub summary stats for every analyzed repository.

```sql
CREATE TABLE repositories (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    github_id         BIGINT UNIQUE,
    owner             VARCHAR(100) NOT NULL,
    name              VARCHAR(150) NOT NULL,
    full_name         VARCHAR(255) NOT NULL,
    html_url          TEXT NOT NULL,
    description       TEXT,
    default_branch    VARCHAR(120) NOT NULL DEFAULT 'main',
    primary_language  VARCHAR(80),
    license_spdx      VARCHAR(60),
    is_fork           BOOLEAN NOT NULL DEFAULT FALSE,
    is_archived       BOOLEAN NOT NULL DEFAULT FALSE,
    stars_count       INTEGER NOT NULL DEFAULT 0,
    forks_count       INTEGER NOT NULL DEFAULT 0,
    watchers_count    INTEGER NOT NULL DEFAULT 0,
    open_issues_count INTEGER NOT NULL DEFAULT 0,
    size_kb           INTEGER NOT NULL DEFAULT 0,
    topics            JSONB NOT NULL DEFAULT '[]'::jsonb,
    last_pushed_at    TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_repositories_full_name_ci UNIQUE (full_name)
);

CREATE INDEX idx_repositories_owner_name_lower
    ON repositories (LOWER(owner), LOWER(name));
CREATE INDEX idx_repositories_primary_language
    ON repositories (primary_language)
    WHERE primary_language IS NOT NULL;
```

#### 2. `analysis_jobs`
Dual-purpose job tracking and PostgreSQL `FOR UPDATE SKIP LOCKED` async queue.

```sql
CREATE TABLE analysis_jobs (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id       UUID REFERENCES repositories(id) ON DELETE SET NULL,
    requested_url       TEXT NOT NULL,
    owner               VARCHAR(100) NOT NULL,
    repo_name           VARCHAR(150) NOT NULL,
    target_branch       VARCHAR(120),
    resolved_commit_sha VARCHAR(64),
    status              job_status NOT NULL DEFAULT 'QUEUED',
    current_stage       job_stage NOT NULL DEFAULT 'VALIDATING',
    progress_pct        SMALLINT NOT NULL DEFAULT 0 CHECK (progress_pct BETWEEN 0 AND 100),
    force_refresh       BOOLEAN NOT NULL DEFAULT FALSE,
    error_code          VARCHAR(64),
    error_message       TEXT,
    attempt_count       SMALLINT NOT NULL DEFAULT 0,
    max_attempts        SMALLINT NOT NULL DEFAULT 3,
    locked_by           VARCHAR(120),
    locked_at           TIMESTAMPTZ,
    next_run_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    started_at          TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Fast queue polling index for idle workers
CREATE INDEX idx_analysis_jobs_queue_poll
    ON analysis_jobs (next_run_at, created_at)
    WHERE status = 'QUEUED';

-- Fast stale-lock reaper index
CREATE INDEX idx_analysis_jobs_stale_locks
    ON analysis_jobs (locked_at)
    WHERE status = 'RUNNING';

-- Deduplicate active in-flight jobs for same repo + commit
CREATE UNIQUE INDEX uq_inflight_repo_commit
    ON analysis_jobs (LOWER(owner), LOWER(repo_name), COALESCE(resolved_commit_sha, ''))
    WHERE status IN ('QUEUED', 'RUNNING');
```

#### 3. `job_events`
Append-only audit and SSE stream replay log.

```sql
CREATE TABLE job_events (
    id          BIGSERIAL PRIMARY KEY,
    job_id      UUID NOT NULL REFERENCES analysis_jobs(id) ON DELETE CASCADE,
    stage       job_stage NOT NULL,
    status      job_status NOT NULL,
    progress_pct SMALLINT NOT NULL CHECK (progress_pct BETWEEN 0 AND 100),
    message     TEXT NOT NULL,
    metadata    JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_job_events_job_id_id
    ON job_events (job_id, id ASC);
```

#### 4. `analysis_reports`
Complete synthesized report keyed by `(repository_id, commit_sha, branch)`.

```sql
CREATE TABLE analysis_reports (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id         UUID NOT NULL REFERENCES repositories(id) ON DELETE CASCADE,
    job_id                UUID UNIQUE REFERENCES analysis_jobs(id) ON DELETE SET NULL,
    commit_sha            VARCHAR(64) NOT NULL,
    branch                VARCHAR(120) NOT NULL,
    overall_score         NUMERIC(5,2) NOT NULL CHECK (overall_score BETWEEN 0 AND 100),
    code_quality_score    NUMERIC(5,2) NOT NULL CHECK (code_quality_score BETWEEN 0 AND 100),
    repo_health_score     NUMERIC(5,2) NOT NULL CHECK (repo_health_score BETWEEN 0 AND 100),
    grade                 VARCHAR(4) NOT NULL,
    verdict               VARCHAR(160) NOT NULL,
    executive_summary     TEXT NOT NULL,
    project_purpose       TEXT NOT NULL,
    target_audience       JSONB NOT NULL DEFAULT '[]'::jsonb,
    tech_stack            JSONB NOT NULL DEFAULT '{}'::jsonb,
    architecture_overview TEXT NOT NULL,
    architecture_mermaid  TEXT NOT NULL,
    key_features          JSONB NOT NULL DEFAULT '[]'::jsonb,
    entry_points          JSONB NOT NULL DEFAULT '[]'::jsonb,
    quality_breakdown     JSONB NOT NULL,
    health_breakdown      JSONB NOT NULL,
    health_flags          JSONB NOT NULL DEFAULT '[]'::jsonb,
    strengths             JSONB NOT NULL DEFAULT '[]'::jsonb,
    weaknesses            JSONB NOT NULL DEFAULT '[]'::jsonb,
    recommendations       JSONB NOT NULL DEFAULT '[]'::jsonb,
    tree_summary          JSONB NOT NULL DEFAULT '{}'::jsonb,
    data_completeness     VARCHAR(20) NOT NULL DEFAULT 'full',
    llm_model             VARCHAR(100) NOT NULL,
    prompt_version        VARCHAR(32) NOT NULL DEFAULT 'v1',
    token_usage           JSONB NOT NULL DEFAULT '{}'::jsonb,
    analysis_duration_ms  INTEGER NOT NULL DEFAULT 0,
    expires_at            TIMESTAMPTZ NOT NULL,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_reports_repo_created
    ON analysis_reports (repository_id, created_at DESC);
CREATE INDEX idx_reports_repo_sha_expires
    ON analysis_reports (repository_id, commit_sha, expires_at DESC);
CREATE INDEX idx_reports_overall_score
    ON analysis_reports (overall_score DESC);
CREATE INDEX idx_reports_tech_stack_gin
    ON analysis_reports USING GIN (tech_stack);
```

#### 5. `repository_health_snapshots`
Exact raw GitHub telemetry used to calculate the deterministic Health Score.

```sql
CREATE TABLE repository_health_snapshots (
    id                        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id                 UUID NOT NULL UNIQUE REFERENCES analysis_reports(id) ON DELETE CASCADE,
    commits_30d               INTEGER NOT NULL DEFAULT 0,
    commits_90d               INTEGER NOT NULL DEFAULT 0,
    unique_contributors_90d   INTEGER NOT NULL DEFAULT 0,
    top_contributor_share_pct NUMERIC(5,2) NOT NULL DEFAULT 0,
    bus_factor                INTEGER NOT NULL DEFAULT 1,
    open_issues               INTEGER NOT NULL DEFAULT 0,
    closed_issues_90d         INTEGER NOT NULL DEFAULT 0,
    median_issue_close_hours  NUMERIC(10,2),
    open_prs                  INTEGER NOT NULL DEFAULT 0,
    merged_prs_90d            INTEGER NOT NULL DEFAULT 0,
    median_pr_merge_hours     NUMERIC(10,2),
    has_readme                BOOLEAN NOT NULL DEFAULT FALSE,
    has_license               BOOLEAN NOT NULL DEFAULT FALSE,
    has_contributing          BOOLEAN NOT NULL DEFAULT FALSE,
    has_code_of_conduct       BOOLEAN NOT NULL DEFAULT FALSE,
    has_security_policy       BOOLEAN NOT NULL DEFAULT FALSE,
    has_ci_workflows          BOOLEAN NOT NULL DEFAULT FALSE,
    has_tests                 BOOLEAN NOT NULL DEFAULT FALSE,
    has_lockfile              BOOLEAN NOT NULL DEFAULT FALSE,
    release_count             INTEGER NOT NULL DEFAULT 0,
    latest_release_tag        VARCHAR(100),
    latest_release_at         TIMESTAMPTZ,
    raw_metrics               JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at                TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

#### 6. `file_insights`
Per-file static AST telemetry and LLM architectural role annotations.

```sql
CREATE TABLE file_insights (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id        UUID NOT NULL REFERENCES analysis_reports(id) ON DELETE CASCADE,
    file_path        TEXT NOT NULL,
    language         VARCHAR(60) NOT NULL,
    loc              INTEGER NOT NULL DEFAULT 0,
    sloc             INTEGER NOT NULL DEFAULT 0,
    function_count   INTEGER NOT NULL DEFAULT 0,
    complexity_score NUMERIC(6,2) NOT NULL DEFAULT 1.0,
    importance_rank  INTEGER NOT NULL DEFAULT 0,
    role_summary     TEXT,
    issues_found     JSONB NOT NULL DEFAULT '[]'::jsonb,
    quality_rating   VARCHAR(20) NOT NULL DEFAULT 'good',
    CONSTRAINT uq_file_insights_report_path UNIQUE (report_id, file_path)
);

CREATE INDEX idx_file_insights_report_rank
    ON file_insights (report_id, importance_rank DESC);
```

#### 7. `code_chunks`
Line-bounded code segments with automatic weighted `tsvector` generation for "Ask the Repo" retrieval.

```sql
CREATE TABLE code_chunks (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id   UUID NOT NULL REFERENCES analysis_reports(id) ON DELETE CASCADE,
    file_path   TEXT NOT NULL,
    symbol_name VARCHAR(200),
    start_line  INTEGER NOT NULL,
    end_line    INTEGER NOT NULL,
    content     TEXT NOT NULL,
    token_count INTEGER NOT NULL DEFAULT 0,
    tsv         TSVECTOR GENERATED ALWAYS AS (
        setweight(to_tsvector('english', COALESCE(file_path, '') || ' ' || COALESCE(symbol_name, '')), 'A')
        || setweight(to_tsvector('english', COALESCE(content, '')), 'B')
    ) STORED
);

CREATE INDEX idx_code_chunks_report_id ON code_chunks (report_id);
CREATE INDEX idx_code_chunks_tsv_gin   ON code_chunks USING GIN (tsv);
```

#### 8. `chat_sessions` & `chat_messages`
Grounded Q&A history per report.

```sql
CREATE TABLE chat_sessions (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id  UUID NOT NULL REFERENCES analysis_reports(id) ON DELETE CASCADE,
    title      VARCHAR(160) NOT NULL DEFAULT 'Repository Q&A',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_chat_sessions_report ON chat_sessions (report_id, created_at DESC);

CREATE TABLE chat_messages (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id  UUID NOT NULL REFERENCES chat_sessions(id) ON DELETE CASCADE,
    role        chat_role NOT NULL,
    content     TEXT NOT NULL,
    citations   JSONB NOT NULL DEFAULT '[]'::jsonb,
    token_usage JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_chat_messages_session_created
    ON chat_messages (session_id, created_at ASC);
```

#### 9. `rate_limit_buckets`
Lightweight PostgreSQL sliding-window IP counter so rate limiting survives restarts without Redis.

```sql
CREATE TABLE rate_limit_buckets (
    bucket_key    VARCHAR(180) PRIMARY KEY,
    window_start  TIMESTAMPTZ NOT NULL,
    request_count INTEGER NOT NULL DEFAULT 1
);

CREATE INDEX idx_rate_limit_window ON rate_limit_buckets (window_start);
```

---

## 3. Queue Claim & `LISTEN/NOTIFY` Pattern

Workers claim pending jobs atomically using PostgreSQL `SKIP LOCKED`:

```sql
WITH next_job AS (
    SELECT id
    FROM analysis_jobs
    WHERE status = 'QUEUED'
      AND next_run_at <= NOW()
    ORDER BY created_at ASC
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE analysis_jobs j
SET status        = 'RUNNING',
    locked_by     = :worker_id,
    locked_at     = NOW(),
    started_at    = COALESCE(started_at, NOW()),
    attempt_count = attempt_count + 1,
    updated_at    = NOW()
FROM next_job
WHERE j.id = next_job.id
RETURNING j.*;
```

When `POST /api/v1/analyses` inserts a new job (or worker appends to `job_events`), it fires:
- `NOTIFY job_queue, '<job_id>';` — wakes idle workers immediately (`< 5ms` dispatch latency).
- `NOTIFY job_events_<job_id_hex>, '<event_id>';` — wakes SSE stream handlers immediately without tight DB polling.

---

## 4. JSONB Payload Shapes (Examples)

- **`quality_breakdown`**:
  ```json
  {
    "modularity": { "score": 84.0, "static_score": 82.0, "llm_score": 85.6, "weight": 0.25, "summary": "Clean service/router split" },
    "readability": { "score": 79.0, "static_score": 74.0, "llm_score": 83.1, "weight": 0.20, "summary": "Consistent typing; sparse module docstrings" },
    "testing": { "score": 71.0, "static_score": 65.0, "llm_score": 75.9, "weight": 0.20, "summary": "Good unit tests; missing SSE E2E tests" },
    "error_handling": { "score": 86.0, "static_score": 88.0, "llm_score": 84.4, "weight": 0.15, "summary": "Typed exception handlers across routes" },
    "maintainability": { "score": 82.0, "static_score": 85.0, "llm_score": 79.5, "weight": 0.20, "summary": "Ruff + mypy configured; low avg complexity" }
  }
  ```
- **`recommendations`**:
  ```json
  [
    {
      "priority": "high",
      "category": "testing",
      "title": "Add integration tests for webhook retry path",
      "rationale": "Retry loops lack branch coverage and risk silent drops.",
      "file_paths": ["backend/app/services/worker.py"]
    }
  ]
  ```

---

## 5. Retention & Pruning Strategy

- **Expired Reports:** Keep historical reports for trend history, or purge old `code_chunks` for reports older than `30 days` that haven't been chatted with recently (`DELETE FROM code_chunks WHERE report_id IN (...)`) to reclaim index space while keeping lightweight report summaries intact.
- **Job Events & Rate Buckets:** Daily background maintenance trims `rate_limit_buckets` older than `2 hours` and `job_events` for terminal jobs older than `14 days`.

