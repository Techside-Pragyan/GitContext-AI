# User Stories & Acceptance Criteria — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **Personas** | `P1` Senior Developer · `P2` Onboarding Engineer · `P3` Engineering Manager · `P4` OSS Scout / Evaluator |
| **Related Docs** | [PRD.md](./PRD.md) · [UI_WIREFRAME.md](./UI_WIREFRAME.md) · [API_DESIGN.md](./API_DESIGN.md) · [MASTER_TODO.md](./MASTER_TODO.md) |

---

## Epic Overview

| Epic ID | Epic Title | User Stories |
| :--- | :--- | :--- |
| **EP-01** | Repository Submission, Validation & Live Progress | `US-01` – `US-04` |
| **EP-02** | Project Comprehension & Architecture Exploration | `US-05` – `US-07` |
| **EP-03** | Code Quality Assessment & Refactoring Guidance | `US-08` – `US-09` |
| **EP-04** | Repository Health & Ecosystem Risk Evaluation | `US-10` – `US-11` |
| **EP-05** | Grounded "Ask the Repo" Q&A | `US-12` – `US-13` |
| **EP-06** | History, Comparison & Export Workflows | `US-14` – `US-16` |

---

## EP-01: Repository Submission, Validation & Live Progress

### `US-01`: Submit Any GitHub URL Format
- **As a** Developer (`P1`), **I want** to paste a full GitHub link, branch tree link, or `owner/repo` shorthand **so that** I can start an analysis without manually reformatting the URL.
- **Priority:** `Must Have` | **Points:** `3`
- **Acceptance Criteria:**
  - **Given** I am on the landing page `/`
  - **When** I submit `https://github.com/fastapi/fastapi`, `https://github.com/fastapi/fastapi.git`, `https://github.com/fastapi/fastapi/tree/master`, or `fastapi/fastapi`
  - **Then** the UI normalizes the input and sends `POST /api/v1/analyses`, returning `200` (cached) or `202` (queued).
  - **Given** I enter a non-GitHub URL (e.g. `http://localhost:8080/foo` or invalid syntax)
  - **When** I submit the form
  - **Then** inline client validation blocks submission and `POST /api/v1/analyses` rejects SSRF attempts with `422 INVALID_GITHUB_URL`.

### `US-02`: Instant Cached Report Resolution
- **As a** Developer (`P1`), **I want** repeat submissions for an unchanged repository commit to return instantly **so that** I don't wait for redundant AI processing.
- **Priority:** `Must Have` | **Points:** `3`
- **Acceptance Criteria:**
  - **Given** an unexpired report exists in PostgreSQL `analysis_reports` matching the repo's current `HEAD` `commit_sha`
  - **When** I submit the repo with `force_refresh: false`
  - **Then** `POST /api/v1/analyses` responds with `200 OK` (`status: "CACHED"`) in `< 400ms` and redirects me straight to `/repo/[owner]/[repo]`.

### `US-03`: Real-Time SSE Progress Tracking
- **As an** Onboarding Engineer (`P2`), **I want** to watch live progress stages as the backend fetches, parses, and synthesizes the repo **so that** I know what is happening during a 20-second scan.
- **Priority:** `Must Have` | **Points:** `5`
- **Acceptance Criteria:**
  - **Given** a new analysis job is queued (`202 Accepted`)
  - **When** I land on `/analyze/[jobId]`
  - **Then** the browser subscribes to `GET /api/v1/analyses/{job_id}/stream` and renders stage updates (`VALIDATING`, `FETCHING_TELEMETRY`, `FETCHING_TREE`, `STATIC_ANALYSIS`, `AI_SYNTHESIS`, `PERSISTING`, `COMPLETED`) with percentage bar updates and auto-navigates to `/repo/[owner]/[repo]` on `100%`.

### `US-04`: Deduplicated Concurrent Submissions & Error Recovery
- **As a** Developer (`P1`), **I want** duplicate clicks or concurrent team requests for the same repo to attach to the active job and show helpful error states if a repo is private or empty **so that** work is not duplicated or stuck.
- **Priority:** `Should Have` | **Points:** `3`
- **Acceptance Criteria:**
  - **Given** a job for `owner/repo` at `commit_sha` is already `QUEUED` or `RUNNING`
  - **When** a second user submits the same repo
  - **Then** the backend returns the existing `job_id` instead of spawning a duplicate worker run.
  - **Given** the repository is private or deleted (`404`)
  - **Then** `/analyze/[jobId]` displays a clear `REPO_NOT_FOUND` explanation without crashing.

---

## EP-02: Project Comprehension & Architecture Exploration

### `US-05`: Executive Summary, Purpose & Stack Identification
- **As an** Onboarding Engineer (`P2`), **I want** a plain-English summary of what the project does, who uses it, its key features, and detected tech stack **so that** I grasp the codebase in under 2 minutes.
- **Priority:** `Must Have` | **Points:** `5`
- **Acceptance Criteria:**
  - **Given** an analysis completes
  - **When** I open the `Overview` tab on `/repo/[owner]/[repo]`
  - **Then** I see Executive Summary, Target Audience, Core Features, Language distribution percentages, Frameworks, and Key Entry Points linked to real repository paths.

### `US-06`: Visual Architecture Diagram
- **As an** Onboarding Engineer (`P2`), **I want** an interactive Mermaid architecture flowchart showing how modules interact **so that** I can visualize the control and data flow.
- **Priority:** `Must Have` | **Points:** `5`
- **Acceptance Criteria:**
  - **Given** the `Architecture & Files` tab is selected
  - **When** `architecture_mermaid` is rendered with `securityLevel: 'strict'`
  - **Then** a crisp zoomable SVG diagram renders alongside the written architecture overview, and if LLM Mermaid syntax fails validation during ingestion, a deterministic directory flowchart fallback is displayed instead.

### `US-07`: Searchable File Insights Explorer
- **As an** Onboarding Engineer (`P2`), **I want** to search and sort the analyzed source files by path, SLOC, complexity, and AI role summary **so that** I know which files to read first.
- **Priority:** `Should Have` | **Points:** `3`
- **Acceptance Criteria:**
  - **Given** I am on the `Architecture & Files` tab
  - **When** I type a filename filter or sort by `complexity_score` or `importance_rank`
  - **Then** the `file_insights` table filters smoothly and displays SLOC, language, complexity rating, and role summary per file.

---

## EP-03: Code Quality Assessment & Refactoring Guidance

### `US-08`: Hybrid 0–100 Code Quality Score & 5-Axis Radar
- **As an** Engineering Manager (`P3`), **I want** to see a transparent breakdown of Code Quality across Modularity, Readability, Testing, Error Handling, and Maintainability **so that** I can understand why a repository earned its score.
- **Priority:** `Must Have` | **Points:** `5`
- **Acceptance Criteria:**
  - **Given** I open the `Code Quality` tab
  - **Then** a 5-axis Recharts Radar Chart and dimension table show each dimension's final score, static baseline score, LLM score, weight percentage, and qualitative explanation.

### `US-09`: Evidence-Grounded Strengths, Smells & Refactoring Plan
- **As an** Engineering Manager (`P3`), **I want** strengths, weaknesses, and prioritized refactoring recommendations backed by real file paths **so that** engineers can act on findings immediately.
- **Priority:** `Must Have` | **Points:** `5`
- **Acceptance Criteria:**
  - **Given** recommendations are generated by the LLM
  - **When** `grounding.py` validates the output before saving to PostgreSQL
  - **Then** 100% of displayed `file_paths` exist in the fetched repository file tree, and recommendations can be filtered by `High`, `Medium`, and `Low` priority on the UI.

---

## EP-04: Repository Health & Ecosystem Risk Evaluation

### `US-10`: Quantitative Health Score & Telemetry KPIs
- **As an** OSS Scout (`P4`), **I want** objective commit frequency, issue resolution speed, PR merge velocity, and release recency metrics **so that** I never confuse GitHub stars with active maintenance.
- **Priority:** `Must Have` | **Points:** `5`
- **Acceptance Criteria:**
  - **Given** I open the `Repo Health` tab
  - **Then** I see deterministic sub-scores across all 5 health dimensions plus KPI cards for 30d/90d commits, 90d unique contributors, median issue close hours, median PR merge hours, and latest release tag.

### `US-11`: Bus Factor, License & Hygiene Risk Flags
- **As a** Senior Developer (`P1`), **I want** explicit warning flags for archived repos, single-maintainer bus factor (`>85%` top contributor share), missing license, or missing CI/tests **so that** I avoid risky dependencies.
- **Priority:** `Must Have` | **Points:** `3`
- **Acceptance Criteria:**
  - **Given** a repository has `is_archived = true`, `has_license = false`, `has_ci_workflows = false`, or `top_contributor_share_pct > 85`
  - **When** the deterministic `health_scorer.py` runs
  - **Then** explicit warning badges appear in the Health Flags banner on both the Header/Overview and `Repo Health` tab.

---

## EP-05: Grounded "Ask the Repo" Q&A

### `US-12`: Streaming Grounded Q&A with File/Line Citations
- **As an** Onboarding Engineer (`P2`), **I want** to ask natural-language questions about how specific logic works in the repository and receive cited answers **so that** I can inspect the exact source lines.
- **Priority:** `Must Have` | **Points:** `8`
- **Acceptance Criteria:**
  - **Given** I open the `Ask AI` tab on `/repo/[owner]/[repo]`
  - **When** I submit a question (e.g., *"How is authentication handled?"*)
  - **Then** FastAPI queries PostgreSQL `code_chunks` via `tsvector` GIN ranking, streams the LLM answer via SSE, persists the turn in `chat_messages`, and renders clickable `[file_path : Lstart-Lend]` citation pills linking to GitHub line anchors.

### `US-13`: Honest Uncertainty When Context Is Missing
- **As a** Developer (`P1`), **I want** the Q&A assistant to clearly say when a file or symbol wasn't found in the indexed chunks **so that** it doesn't fabricate implementation details.
- **Priority:** `Should Have` | **Points:** `3`
- **Acceptance Criteria:**
  - **Given** a user asks about a component absent from `code_chunks` (e.g., an unindexed binary or unrelated framework)
  - **Then** the assistant states what was checked in the indexed repository context and avoids inventing file paths or functions.

---

## EP-06: History, Comparison & Export Workflows

### `US-14`: Filterable Repository History Archive
- **As an** OSS Scout (`P4`), **I want** to search and filter previously analyzed repositories by language, grade, and minimum score **so that** I can rediscover well-engineered projects.
- **Priority:** `Should Have` | **Points:** `3`
- **Acceptance Criteria:**
  - **Given** I visit `/history`
  - **When** I filter by `language=Python`, `min_score=80`, and `sort=overall_score`
  - **Then** `GET /api/v1/reports` returns matching paginated cards that link directly to cached `/repo/[owner]/[repo]` pages.

### `US-15`: Side-by-Side Repository Comparison
- **As an** OSS Scout (`P4`), **I want** to compare 2–3 repositories side by side across quality, health, and telemetry **so that** I can pick the best library for my project.
- **Priority:** `Should Have` | **Points:** `5`
- **Acceptance Criteria:**
  - **Given** I navigate to `/compare` and enter 2 or 3 repository slugs
  - **When** all are analyzed (or I trigger quick analysis for an un-analyzed slug)
  - **Then** `POST /api/v1/compare` renders overlaid quality/health charts, side-by-side KPI metrics, and category winners.

### `US-16`: Export Report as Markdown or JSON & Trigger Re-Analyze
- **As an** Engineering Manager (`P3`), **I want** to download any report as Markdown or JSON and force a re-analysis after major commits **so that** I can share audits in PRs/wikis and keep scores up to date.
- **Priority:** `Must Have` | **Points:** `3`
- **Acceptance Criteria:**
  - **Given** I am viewing `/repo/[owner]/[repo]`
  - **When** I click `Export -> Markdown` or `Export -> JSON`
  - **Then** `GET /api/v1/reports/{report_id}/export` downloads a cleanly formatted `.md` or `.json` file.
  - **When** I click `Re-analyze` after the 5-minute cooldown
  - **Then** `POST /api/v1/analyses` is called with `force_refresh: true` and runs a fresh pipeline job.

