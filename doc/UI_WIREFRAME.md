# UI / UX & Wireframes — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Document Version** | 1.0.0 |
| **Frontend Framework** | Next.js 15 (App Router, React 19, TypeScript, Tailwind CSS, Recharts, Mermaid.js) |
| **Related Docs** | [PRD.md](./PRD.md) · [LLD.md](./LLD.md) · [API_DESIGN.md](./API_DESIGN.md) · [USER_STORIES.md](./USER_STORIES.md) |

---

## 1. Visual Design System & UX Principles

### 1.1 Aesthetic Direction
- **Theme:** High-contrast Developer Dark Mode default (`#0B0F19` slate-navy canvas, `#111827` surface cards, `#1F2937` borders) with crisp Light Mode toggle support.
- **Typography:** `Inter` / `Geist Sans` for UI copy; `JetBrains Mono` for repository slugs, commit SHAs, file paths, and code citations.
- **Semantic Score Palette:**
  - `85 – 100` (`A+` / `A`): Emerald `#10B981`
  - `70 – 84` (`B`): Cyan/Blue `#38BDF8`
  - `55 – 69` (`C`): Amber `#F59E0B`
  - `0 – 54` (`D` / `F`): Rose `#F43F5E`

### 1.2 Global Navigation Shell (`app/layout.tsx`)
- Top sticky header (`64px`): Brand logo `GitContext-AI`, quick search bar (`Analyze another repo...`), links to `Explore / History` (`/history`), `Compare` (`/compare`), Theme Toggle, and GitHub link.

---

## 2. Page Wireframes

### 2.1 Landing Page (`/`)
**Goal:** Instant URL submission, zero friction, and clear demonstration of the 3 core intelligence pillars.

```text
+------------------------------------------------------------------------------+
| [Logo] GitContext-AI                 [History]   [Compare]   [Theme Toggle]  |
+------------------------------------------------------------------------------+
|                                                                              |
|         Understand Any GitHub Repository in Seconds with AI                  |
|   Paste any public GitHub URL to uncover what the project does,              |
|   how cleanly the code is engineered, and how healthy maintenance is.        |
|                                                                              |
|  +----------------------------------------------------+  +----------------+  |
|  | https://github.com/fastapi/fastapi                 |  | Analyze Repo > |  |
|  +----------------------------------------------------+  +----------------+  |
|  [ ] Force fresh analysis (skip cached commit snapshot)                      |
|                                                                              |
|  Try an example: [fastapi/fastapi]  [vercel/next.js]  [shadcn-ui/ui]         |
|                                                                              |
+------------------------------------------------------------------------------+
|  +----------------------+  +----------------------+  +--------------------+  |
|  | 1. What It Does      |  | 2. Code Quality      |  | 3. Repo Health     |  |
|  | Purpose, stack,      |  | 0-100 hybrid static  |  | Commits, bus factor|  |
|  | architecture map &   |  | + AI audit with file |  | issue/PR speed &   |
|  | cited Q&A assistant  |  | refactor pointers    |  | CI/security checks |
|  +----------------------+  +----------------------+  +--------------------+  |
+------------------------------------------------------------------------------+
|  Recent Public Analyses                                      [View All ->]   |
|  +------------------------+ +------------------------+ +------------------+  |
|  | fastapi/fastapi   [A+] | | pallets/flask     [A]  | | astral-sh/uv [A+]|  |
|  | Python · 78.4k stars   | | Python · 68.1k stars   | | Rust · 29k stars |  |
|  | Quality 90 | Health 93 | | Quality 87 | Health 86 | | Qual 92 | Hlth 95|  |
|  +------------------------+ +------------------------+ +------------------+  |
+------------------------------------------------------------------------------+
```

---

### 2.2 Live Streaming Analysis Progress View (`/analyze/[jobId]`)
**Goal:** Maintain user confidence during `10s–45s` ingestion via real-time SSE stage updates.

```text
+------------------------------------------------------------------------------+
| <- Back to Home       Analyzing: tiangolo/fastapi (commit 8d4c1e9)           |
+------------------------------------------------------------------------------+
|                                                                              |
|    [========================= 65% ===========================            ]   |
|    Current Step: Generating AI Architecture & Code Quality Insights...       |
|                                                                              |
|    (v) 1. Repository Validated         (0.8s)  Public · Python · 1,420 files |
|    (v) 2. GitHub Telemetry Fetched     (1.9s)  138 commits/90d · 29 contribs |
|    (v) 3. Smart File Tree & AST Scan   (3.4s)  Ranked & parsed top 45 files  |
|    (*) 4. AI Synthesis & Scoring       (...)   Packing 48.2k tokens...       |
|    ( ) 5. Indexing Chunks & Saving             Preparing Q&A search index    |
|                                                                              |
|  +------------------------------------------------------------------------+  |
|  | Live Pipeline Log                                                      |  |
|  | 06:15:01  [INFO] Verified branch 'master' HEAD -> 8d4c1e9b             |  |
|  | 06:15:03  [INFO] Health telemetry score computed: 93.0 / 100           |  |
|  | 06:15:05  [INFO] AST scan complete: avg complexity 3.4, test ratio 28% |  |
|  +------------------------------------------------------------------------+  |
|                                                                              |
|  (On failure: Clear Error Banner + Reason + [Retry Analysis] button)         |
+------------------------------------------------------------------------------+
```

---

### 2.3 Intelligence Report Dashboard (`/repo/[owner]/[repo]`)

#### Persistent Top Summary Header & Tab Navigation
```text
+------------------------------------------------------------------------------+
| fastapi / fastapi  [MIT]  [Python]  * 78.4k  Forks 6.7k  Commit: 8d4c1e9     |
| "FastAPI framework, high performance, easy to learn, ready for production"   |
|                                                                              |
| +---------------+ +---------------+ +---------------+  [Re-analyze] [Export v]|
| | OVERALL  91.5 | | QUALITY  90.0 | | HEALTH   93.0 |  [Compare +] [Copy URL]|
| |  Grade:  A+   | |  [===o====]   | |  [====o===]   |                        |
| +---------------+ +---------------+ +---------------+                        |
| Verdict: Exemplary Architecture & Active Production Maintenance              |
+------------------------------------------------------------------------------+
| [ Overview ]  [ Code Quality ]  [ Repo Health ]  [ Architecture & Files ]  [ Ask AI ]
+------------------------------------------------------------------------------+
```

#### Tab 1: `Overview` (What the Project Does)
```text
+----------------------------------------------------+ +-----------------------+
| Executive Summary & Purpose                        | | Detected Tech Stack   |
| FastAPI is a modern, high-performance Python web   | | Languages:            |
| framework for building APIs based on standard      | |  [Python 97.4%]       |
| Python type hints...                               | | Frameworks:           |
|                                                    | |  [Starlette][Pydantic]|
| Target Audience                                    | | Tooling & CI:         |
| - Backend Python Engineers  - ML/AI API Developers | |  [pytest][ruff][mypy] |
+----------------------------------------------------+ +-----------------------+
| Core Capabilities & Key Features                   | | Key Entry Points      |
| * Automatic OpenAPI 3.1 & Swagger UI generation    | | > fastapi/applicat... |
| * Pydantic v2 runtime validation & serialization   | | > fastapi/routing.py  |
| * Native async ASGI request & WebSocket handling   | | > fastapi/params.py   |
+----------------------------------------------------+ +-----------------------+
| Quick Strengths & Risks Snapshot                                             |
| (+) Strong type-safety and modular router/dependency separation              |
| (!) Large core modules (routing.py > 1k LOC) warrant selective splitting     |
+------------------------------------------------------------------------------+
```

#### Tab 2: `Code Quality` (How Well the Code Is Written)
```text
+----------------------------------+ +-----------------------------------------+
| 5-Axis Quality Radar (Recharts)  | | Weighted Dimension Breakdown            |
|                                  | | Modularity (25%)      [89] Static 88/AI 90|
|         Modularity               | | Readability (20%)     [93] Static 91/AI 95|
|         /        \               | | Testing (20%)         [92] Static 95/AI 90|
|  Maintain.      Readability      | | Error Handling (15%)  [87] Static 86/AI 88|
|     |              |             | | Maintainability (20%) [89] Static 90/AI 88|
|   Error  ------  Testing         | |                                         |
+----------------------------------+ +-----------------------------------------+
| Prioritized Refactoring Recommendations               Filter: [All|High|Med] |
| +--------------------------------------------------------------------------+ |
| | [MEDIUM] Split OpenAPI parameter resolver helpers                        | |
| | File: fastapi/dependencies/utils.py                                      | |
| | Rationale: Reduces cyclomatic branching inside get_dependant().          | |
| +--------------------------------------------------------------------------+ |
| Strengths & Code Smells (2-column evidence cards citing verified file paths) |
+------------------------------------------------------------------------------+
```

#### Tab 3: `Repo Health` (How Healthy the Repository Is)
```text
+------------------------------------------------------------------------------+
| Health Flags Banner (only shown if warnings triggered, e.g. Bus Factor Risk) |
| (v) Active Maintenance · Healthy Bus Factor (4) · CI/CD Verified             |
+------------------------------------------------------------------------------+
| Metric Cards (4-column KPI Grid)                                             |
| +-----------------+ +-----------------+ +----------------+ +---------------+ |
| | Commits (30/90d)| | Bus Factor      | | Issue Close    | | PR Merge Speed| |
| |   42  /  138    | | 4 (Top: 34.5%)  | | Median: 36.2h  | | Median: 28.4h | |
| +-----------------+ +-----------------+ +----------------+ +---------------+ |
+------------------------------------------------------------------------------+
| Health Sub-Score Bars            | | Community & Hygiene Checklist           |
| Maintenance Activity (25%)  [96] | | [v] README.md       [v] LICENSE (MIT)   |
| Issue/PR Response (20%)     [88] | | [v] CONTRIBUTING.md [v] CODE_OF_CONDUCT |
| Community Adoption (15%)    [98] | | [v] SECURITY.md     [v] GitHub Actions  |
| Docs & Onboarding (20%)     [95] | | [v] Automated Tests [v] Pinned Deps     |
| Security & CI (20%)         [89] | | Latest Release: v0.115.0 (9 days ago)   |
+------------------------------------------------------------------------------+
```

#### Tab 4: `Architecture & Files`
```text
+------------------------------------------------------------------------------+
| Interactive Architecture Diagram (Mermaid SVG)          [Zoom +] [Zoom -] [<>]|
| +--------------------------------------------------------------------------+ |
| |   [Client] --> [Starlette ASGI] --> [APIRouter] --> [Dependency Solver]  | |
| +--------------------------------------------------------------------------+ |
| Narrative: "Requests enter via FastAPI.__call__ delegating to Starlette..."  |
+------------------------------------------------------------------------------+
| Analyzed Files Explorer         Search: [Search path...]   Sort: [Rank v]    |
| +--------------------------------------------------------------------------+ |
| | Path                        | Lang   | SLOC | Complexity | Rating | Role | |
| | fastapi/applications.py     | Python |  845 | 4.2 (Low)  | Excel. | Core | |
| | fastapi/routing.py          | Python | 1104 | 7.8 (Med)  | Good   | Rout | |
| +--------------------------------------------------------------------------+ |
+------------------------------------------------------------------------------+
```

#### Tab 5: `Ask AI` (Grounded Repository Q&A)
```text
+------------------------------------------------------------------------------+
| Ask Anything About fastapi/fastapi              [Clear Session]              |
| Suggested: [How does DI work?] [Where is OpenAPI generated?] [How to test?]  |
+------------------------------------------------------------------------------+
| User: How does FastAPI validate request bodies using Pydantic?               |
|                                                                              |
| GitContext-AI:                                                               |
| FastAPI resolves request body fields into Pydantic ModelField definitions    |
| inside `get_dependant` and validates payloads in `solve_dependencies`...     |
|                                                                              |
| Sources Cited:                                                               |
| [fastapi/dependencies/utils.py : L512-585]  [fastapi/routing.py : L210-285]  |
+------------------------------------------------------------------------------+
| [ Ask a question grounded in repository code...                  ] [Send ->] |
+------------------------------------------------------------------------------+
```

---

### 2.4 Repository Comparison (`/compare`) & History (`/history`)
- **`/compare`:** Input up to 3 repository slugs (`repo1`, `repo2`, `repo3`), displays side-by-side overlaid Radar Chart, KPI delta matrix (Overall, Quality, Health, Commits/90d, Bus Factor, Test Presence, CI, License), and "Best in Category" trophy badges.
- **`/history`:** Search bar + Filter chips (`Language`, `Min Score`, `Grade`) + Sort dropdown (`Most Recent`, `Highest Score`, `Most Stars`) rendering responsive cards linking straight to `/repo/[owner]/[repo]`.

---

## 3. UI States & Accessibility Checklist

- **Loading / Skeleton States:** SSR pages render immediate shell skeletons; tab switches avoid full page reload.
- **Error States:** Clear inline hints for malformed URLs, friendly empty state with CTA for private/non-existent repos, and countdown timer when rate limits (`429`) trigger.
- **Accessibility:** Keyboard `Tab` / `ArrowLeft` / `ArrowRight` support for the 5 report tabs (`role="tablist"`), ARIA labels on circular SVG score gauges, and text descriptions accompanying every color-coded badge.

