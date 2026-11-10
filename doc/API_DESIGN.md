# API Design Specification — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **Backend Framework** | Python 3.12 + FastAPI (OpenAPI 3.1 auto-generated at `/docs`) |
| **Base Prefix** | `/api/v1` |
| **Consumed By** | Next.js 15 Server Components & Client Components |
| **Related Docs** | [TRD.md](./TRD.md) · [LLD.md](./LLD.md) · [DATABASE_DESIGN.md](./DATABASE_DESIGN.md) · [UI_WIREFRAME.md](./UI_WIREFRAME.md) |

---

## 1. Conventions, Headers & Error Envelope

- **Content-Type:** `application/json; charset=utf-8` (except SSE `text/event-stream` and Markdown export `text/markdown`).
- **Rate Limit Headers (returned on rate-limited endpoints):**
  - `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- **Standard Error Envelope:**
  ```json
  {
    "error": {
      "code": "REPO_NOT_FOUND",
      "message": "Repository 'octocat/does-not-exist' does not exist or is private.",
      "details": { "owner": "octocat", "repo": "does-not-exist" },
      "request_id": "req_8c4e1b29"
    }
  }
  ```

### Standard Error Codes
| HTTP Status | `error.code` | Description |
| :--- | :--- | :--- |
| `400` | `INVALID_REQUEST` | Malformed JSON or invalid query parameters |
| `404` | `REPO_NOT_FOUND` / `REPORT_NOT_FOUND` / `JOB_NOT_FOUND` | Public GitHub repo missing/private, or report/job UUID missing |
| `422` | `INVALID_GITHUB_URL` / `EMPTY_REPOSITORY` | Non-GitHub URL, SSRF violation, or empty repository with zero commits |
| `429` | `RATE_LIMIT_EXCEEDED` / `REANALYZE_COOLDOWN` | Client IP limit exceeded or 5-minute refresh cooldown active |
| `502` | `GITHUB_UPSTREAM_ERROR` / `LLM_UPSTREAM_ERROR` | Upstream GitHub API or LLM provider failure after retries |
| `503` | `GITHUB_RATE_LIMITED` | Backend GitHub token quota exhausted; returns `Retry-After` |

---

## 2. Endpoint Inventory

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `POST` | `/api/v1/analyses` | Submit GitHub URL; resolves cache or queues async analysis job |
| `GET` | `/api/v1/analyses/{job_id}` | Poll current job status, stage, and progress |
| `GET` | `/api/v1/analyses/{job_id}/stream` | Server-Sent Events (SSE) real-time pipeline progress stream |
| `GET` | `/api/v1/reports` | Paginated, filterable list of analyzed repositories |
| `GET` | `/api/v1/reports/{owner}/{repo}` | Fetch full intelligence report (latest or `?commit_sha=`) |
| `GET` | `/api/v1/reports/{report_id}/files` | Search/filter analyzed `file_insights` for a report |
| `GET` | `/api/v1/reports/{report_id}/export` | Download report as `markdown` or `json` |
| `POST` | `/api/v1/reports/{report_id}/chat` | Grounded "Ask the Repo" Q&A (supports SSE streaming) |
| `GET` | `/api/v1/reports/{report_id}/chat/{session_id}` | Retrieve past messages for a chat session |
| `POST` | `/api/v1/compare` | Side-by-side comparison payload for 2–3 repositories |
| `GET` | `/api/v1/health` | Service readiness (PostgreSQL ping, worker heartbeat, GitHub quota) |

---

## 3. Detailed Endpoint Contracts

### 3.1 Submit Repository Analysis — `POST /api/v1/analyses`
**Rate Limit:** `10` fresh analyses / hour / IP (cache hits do not consume fresh analysis quota).

**Request Body:**
```json
{
  "url": "https://github.com/tiangolo/fastapi",
  "branch": null,
  "force_refresh": false
}
```

**Response `200 OK` (Cache Hit):**
```json
{
  "status": "CACHED",
  "job_id": null,
  "report_id": "2c8d3f6a-4f10-4f7a-9b81-59be21f02a4b",
  "owner": "tiangolo",
  "repo": "fastapi",
  "commit_sha": "8d4c1e9b2a17f5e0c3...",
  "report_url": "/repo/tiangolo/fastapi",
  "stream_url": null
}
```

**Response `202 Accepted` (Queued or Attached to In-Flight Job):**
```json
{
  "status": "QUEUED",
  "job_id": "9f11a442-6a21-4e7b-8c13-112233445566",
  "report_id": null,
  "owner": "tiangolo",
  "repo": "fastapi",
  "commit_sha": "8d4c1e9b2a17f5e0c3...",
  "report_url": "/repo/tiangolo/fastapi",
  "stream_url": "/api/v1/analyses/9f11a442-6a21-4e7b-8c13-112233445566/stream"
}
```

---

### 3.2 Poll Job Status — `GET /api/v1/analyses/{job_id}`
**Response `200 OK`:**
```json
{
  "job_id": "9f11a442-6a21-4e7b-8c13-112233445566",
  "owner": "tiangolo",
  "repo": "fastapi",
  "branch": "master",
  "commit_sha": "8d4c1e9b2a17f5e0c3...",
  "status": "RUNNING",
  "current_stage": "STATIC_ANALYSIS",
  "progress_pct": 55,
  "error": null,
  "report_id": null,
  "events": [
    { "id": 101, "stage": "VALIDATING", "progress_pct": 5, "message": "Verified public repository", "created_at": "2026-11-10T06:15:00Z" },
    { "id": 102, "stage": "FETCHING_TELEMETRY", "progress_pct": 20, "message": "Fetched 90d commit, PR & issue telemetry", "created_at": "2026-11-10T06:15:02Z" },
    { "id": 103, "stage": "FETCHING_TREE", "progress_pct": 35, "message": "Ranked 1,420 files; downloaded top 45 high-signal modules", "created_at": "2026-11-10T06:15:04Z" }
  ]
}
```

---

### 3.3 Live SSE Progress Stream — `GET /api/v1/analyses/{job_id}/stream`
- **Headers:** `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`.
- Replays existing `job_events` first (supporting `Last-Event-ID`), then streams live events via PostgreSQL `LISTEN/NOTIFY` until `COMPLETED` or `FAILED`, plus `: heartbeat` comments every `15s`.

**SSE Event Stream Sample:**
```text
id: 103
event: stage_update
data: {"stage":"FETCHING_TREE","status":"RUNNING","progress_pct":35,"message":"Selected 45 key files (48,200 tokens)"}

id: 104
event: stage_update
data: {"stage":"AI_SYNTHESIS","status":"RUNNING","progress_pct":80,"message":"Evaluating architecture & code quality"}

id: 105
event: completed
data: {"stage":"COMPLETED","status":"COMPLETED","progress_pct":100,"report_id":"2c8d3f6a-...","report_url":"/repo/tiangolo/fastapi"}
```

---

### 3.4 Retrieve Full Intelligence Report — `GET /api/v1/reports/{owner}/{repo}`
**Query Parameters:** `commit_sha` (optional), `branch` (optional).

**Response `200 OK`:**
```json
{
  "report_id": "2c8d3f6a-4f10-4f7a-9b81-59be21f02a4b",
  "commit_sha": "8d4c1e9b2a17f5e0c3...",
  "branch": "master",
  "created_at": "2026-11-10T06:15:18Z",
  "expires_at": "2026-11-17T06:15:18Z",
  "data_completeness": "full",
  "repository": {
    "owner": "fastapi",
    "name": "fastapi",
    "full_name": "fastapi/fastapi",
    "html_url": "https://github.com/fastapi/fastapi",
    "description": "FastAPI framework, high performance, easy to learn, fast to code, ready for production",
    "primary_language": "Python",
    "license_spdx": "MIT",
    "is_archived": false,
    "stars_count": 78400,
    "forks_count": 6720,
    "open_issues_count": 412,
    "last_pushed_at": "2026-11-09T19:22:00Z"
  },
  "scores": {
    "overall": 91.5,
    "code_quality": 90.0,
    "repo_health": 93.0,
    "grade": "A+",
    "verdict": "Exemplary Architecture & Active Production Maintenance"
  },
  "explanation": {
    "executive_summary": "FastAPI is a modern Python web framework...",
    "project_purpose": "Enables rapid development of type-safe REST and async APIs...",
    "target_audience": ["Backend Python Engineers", "ML/AI API Teams"],
    "key_features": ["Automatic OpenAPI schema generation", "Pydantic v2 data validation", "Async ASGI routing"],
    "tech_stack": {
      "languages": [{ "name": "Python", "share_pct": 97.4 }],
      "frameworks": ["Starlette", "Pydantic"],
      "tooling": ["pytest", "ruff", "mypy", "GitHub Actions"]
    },
    "architecture_overview": "Built atop Starlette for ASGI routing and Pydantic for validation...",
    "architecture_mermaid": "flowchart TD\n  Client --> ASGI[\"Starlette ASGI\"]\n  ASGI --> Router[\"APIRouter\"]\n  Router --> Dep[\"Dependency Injector\"]",
    "entry_points": [
      { "file_path": "fastapi/applications.py", "role": "Core FastAPI application class and ASGI lifecycle" }
    ]
  },
  "code_quality": {
    "score": 90.0,
    "breakdown": {
      "modularity": { "score": 89.0, "static_score": 88.0, "llm_score": 89.8, "weight": 0.25, "summary": "..." },
      "readability": { "score": 93.0, "static_score": 91.0, "llm_score": 94.6, "weight": 0.20, "summary": "..." },
      "testing": { "score": 92.0, "static_score": 95.0, "llm_score": 89.5, "weight": 0.20, "summary": "..." },
      "error_handling": { "score": 87.0, "static_score": 86.0, "llm_score": 87.8, "weight": 0.15, "summary": "..." },
      "maintainability": { "score": 89.0, "static_score": 90.0, "llm_score": 88.2, "weight": 0.20, "summary": "..." }
    },
    "strengths": [
      { "title": "Comprehensive Type Annotations", "detail": "...", "file_paths": ["fastapi/routing.py"] }
    ],
    "weaknesses": [
      { "title": "Large Routing Module", "detail": "routing.py exceeds 1,000 LOC...", "file_paths": ["fastapi/routing.py"] }
    ],
    "recommendations": [
      { "priority": "medium", "category": "modularity", "title": "Split OpenAPI parameter resolver helpers", "rationale": "...", "file_paths": ["fastapi/dependencies/utils.py"] }
    ]
  },
  "repo_health": {
    "score": 93.0,
    "breakdown": {
      "maintenance_activity": { "score": 96.0, "weight": 0.25, "summary": "Frequent commits within 24h" },
      "issue_pr_responsiveness": { "score": 88.0, "weight": 0.20, "summary": "Active triage & PR merges" },
      "community_adoption": { "score": 98.0, "weight": 0.15, "summary": "Broad contributor base" },
      "documentation_onboarding": { "score": 95.0, "weight": 0.20, "summary": "Complete docs, license & contributing guide" },
      "security_ci_hygiene": { "score": 89.0, "weight": 0.20, "summary": "GitHub Actions CI + Dependabot + Security policy" }
    },
    "flags": [],
    "telemetry": {
      "commits_30d": 42,
      "commits_90d": 138,
      "unique_contributors_90d": 29,
      "top_contributor_share_pct": 34.5,
      "bus_factor": 4,
      "open_issues": 412,
      "closed_issues_90d": 210,
      "median_issue_close_hours": 36.2,
      "open_prs": 94,
      "merged_prs_90d": 165,
      "median_pr_merge_hours": 28.4,
      "has_readme": true,
      "has_license": true,
      "has_contributing": true,
      "has_code_of_conduct": true,
      "has_security_policy": true,
      "has_ci_workflows": true,
      "has_tests": true,
      "has_lockfile": true,
      "release_count": 85,
      "latest_release_tag": "0.115.0",
      "latest_release_at": "2026-11-01T10:00:00Z"
    }
  },
  "top_file_insights": [
    {
      "file_path": "fastapi/applications.py",
      "language": "Python",
      "loc": 1120,
      "sloc": 845,
      "complexity_score": 4.2,
      "importance_rank": 95,
      "role_summary": "Defines the FastAPI entrypoint class, middleware registration, and ASGI __call__.",
      "issues_found": [],
      "quality_rating": "excellent"
    }
  ]
}
```

---

### 3.5 List & Filter Analyzed Reports — `GET /api/v1/reports`
**Query Parameters:**
- `q` (search by `full_name` or `description`)
- `language` (e.g., `Python`, `TypeScript`)
- `min_score` (`0–100`)
- `grade` (`A+`, `A`, `B`, `C`, `D`, `F`)
- `sort` (`recent` | `overall_score` | `stars` | `health_score` | `quality_score`)
- `page` (`>= 1`, default `1`), `page_size` (`1..50`, default `12`)

**Response `200 OK`:**
```json
{
  "items": [
    {
      "report_id": "...",
      "full_name": "fastapi/fastapi",
      "description": "...",
      "primary_language": "Python",
      "stars_count": 78400,
      "overall_score": 91.5,
      "code_quality_score": 90.0,
      "repo_health_score": 93.0,
      "grade": "A+",
      "verdict": "Exemplary Architecture & Active Production Maintenance",
      "created_at": "2026-11-10T06:15:18Z"
    }
  ],
  "pagination": { "page": 1, "page_size": 12, "total_items": 48, "total_pages": 4 }
}
```

---

### 3.6 Grounded "Ask the Repo" Q&A — `POST /api/v1/reports/{report_id}/chat`
**Rate Limit:** `60` messages / hour / IP.

**Request Body:**
```json
{
  "session_id": null,
  "question": "How does FastAPI validate request bodies using Pydantic?",
  "stream": true
}
```

**SSE Response Stream (`stream=true`):**
```text
event: session
data: {"session_id":"4d9e8a12-..."}

event: delta
data: {"text":"FastAPI delegates request body validation to Pydantic models resolved via "}

event: delta
data: {"text":"`get_dependant` and `solve_dependencies` in `fastapi/dependencies/utils.py`..."}

event: done
data: {"message_id":"77aa9911-...","citations":[{"file_path":"fastapi/dependencies/utils.py","start_line":512,"end_line":585,"symbol_name":"solve_dependencies"}]}
```

---

### 3.7 Compare Repositories — `POST /api/v1/compare`
**Request Body:**
```json
{
  "repositories": ["fastapi/fastapi", "pallets/flask", "litestar-org/litestar"]
}
```
*(Requires 2 to 3 analyzed repositories; returns `404` listing any un-analyzed repo so the Next.js UI can offer a 1-click "Analyze Missing Repo" trigger.)*

**Response `200 OK`:** Array of normalized report summaries, dimension vectors (`quality_breakdown`, `health_breakdown`), telemetry comparison table, and winner highlights per category.

---

### 3.8 Export Report — `GET /api/v1/reports/{report_id}/export?format=markdown`
- `format=markdown` → returns `Content-Type: text/markdown; charset=utf-8` with `Content-Disposition: attachment; filename="fastapi-fastapi-report.md"`.
- `format=json` → returns canonical structured JSON report with `Content-Disposition: attachment`.

---

### 3.9 Health Check — `GET /api/v1/health`
**Response `200 OK`:**
```json
{
  "status": "healthy",
  "database": { "connected": true, "latency_ms": 2.4 },
  "worker": { "active_workers": 2, "queued_jobs": 1 },
  "github_api": { "rate_limit_remaining": 4892, "reset_at": "2026-11-10T07:00:00Z" }
}
```

