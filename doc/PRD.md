# Product Requirements Document (PRD) — GitContext-AI

| Metadata | Details |
| :--- | :--- |
| **Product Name** | GitContext-AI |
| **Version** | 1.0.0 |
| **Status** | Approved for Architecture & Implementation |
| **Tech Stack** | **Frontend:** Next.js (TypeScript) · **Backend:** Python (FastAPI) · **Database:** PostgreSQL |
| **Related Docs** | [TRD.md](./TRD.md) · [USER_STORIES.md](./USER_STORIES.md) · [HLD.md](./HLD.md) · [UI_WIREFRAME.md](./UI_WIREFRAME.md) |

---

## 1. Executive Summary

**GitContext-AI** is an intelligent developer analytics and repository comprehension platform. By submitting any public GitHub repository URL, users receive a structured, evidence-backed intelligence report answering three fundamental engineering questions:

1. **What does this project do?** — Executive summary, domain purpose, feature inventory, technology stack, architecture visualization, key entry points, and interactive grounded Q&A.
2. **How well is the code written?** — Hybrid static analysis + AI engineering review producing a **0–100 Code Quality Score** across modularity, readability, testing, error handling, and maintainability, backed by specific file paths and actionable refactoring recommendations.
3. **How healthy is the repository?** — Quantitative and qualitative **0–100 Repository Health Score** measuring commit velocity, issue/PR responsiveness, contributor concentration (bus factor), documentation completeness, and CI/CD & security hygiene.

---

## 2. Problem Statement

Developers, engineering leaders, technical recruiters, and open-source evaluators frequently inspect unfamiliar GitHub repositories to decide whether to adopt a dependency, contribute to a project, evaluate candidate work, or onboard onto a codebase. Today, doing this manually is slow and fragmented:
- READMEs are often outdated, overly promotional, or missing architectural context.
- GitHub stars are a vanity metric that masks abandoned maintenance, single-maintainer bus factors, or fragile code quality.
- Reading dozens of source files manually across unfamiliar languages takes hours.

GitContext-AI compresses hours of manual due diligence into a sub-minute, verifiable, shareable report.

---

## 3. Target Personas

| Persona | Primary Goal | Key Pain Point | Value from GitContext-AI |
| :--- | :--- | :--- | :--- |
| **P1: Staff / Senior Developer** | Evaluate a library or tool before adding it as a dependency | Stars don't reveal unmaintained PRs, lack of tests, or spaghetti architecture | Objective Health Score + test/CI verification + bus factor warning |
| **P2: Onboarding Engineer** | Understand a new codebase quickly on day one | No clear map of entry points, data flow, and folder responsibilities | AI Project Explanation + Mermaid architecture diagram + File Explorer insights |
| **P3: Engineering Manager / Tech Lead** | Audit repository hygiene and code quality trends across repos | Manual code audits are inconsistent and time-consuming | Standardized 0–100 Quality & Health rubric + prioritized refactoring checklist |
| **P4: Technical Evaluator / OSS Scout** | Compare candidate projects or competing open-source alternatives | Hard to compare two repos apples-to-apples | Side-by-Side Repository Comparison view + exportable Markdown/JSON reports |

---

## 4. Product Goals & Non-Goals

### 4.1 Goals (v1.0 MVP)
- **Zero-Friction Input:** Accept full GitHub URLs (`https://github.com/owner/repo`), tree/branch URLs, `.git` suffixes, or shorthand `owner/repo`.
- **Real-Time Transparency:** Stream live analysis stages (metadata fetch, file tree scan, static parsing, AI synthesis, scoring) via Server-Sent Events (SSE) so users never stare at an opaque spinner.
- **Evidence-Grounded Output:** Every quality praise, anti-pattern, or architectural claim must cite real repository file paths or measured metrics—never hallucinated file names.
- **Deterministic + AI Hybrid Scoring:** Compute reproducible scores (0–100) using transparent weights stored alongside raw telemetry in PostgreSQL.
- **Fast Repeat Reads:** Cache completed reports per `(repository, commit_sha)` in PostgreSQL so repeat visits load in `< 300ms` unless the user triggers a fresh re-analysis.
- **Grounded "Ask the Repo" Q&A:** Allow users to ask follow-up questions scoped to indexed repository code chunks with file-and-line citations.
- **Side-by-Side Comparison & Export:** Compare up to 3 repositories and export reports in Markdown or JSON.

### 4.2 Non-Goals (Out of Scope for v1.0)
- Private GitHub repository OAuth ingestion (planned for v2.0).
- Executing arbitrary repository code or running untrusted test suites inside sandboxes.
- Automated PR creation / auto-fixing code directly on GitHub.
- Multi-VCS support (GitLab, Bitbucket) in v1.0 (architecture remains extensible).

---

## 5. Functional Requirements

### 5.1 Repository Ingestion & Validation (`FR-01`)
- **FR-01.1:** Parse and normalize GitHub repository identifiers (`owner/repo`, optional branch/ref) and reject invalid, malformed, or non-GitHub URLs with clear inline validation.
- **FR-01.2:** Verify repository existence, visibility (`public`), default branch, latest `HEAD` commit SHA, and size constraints via GitHub REST/GraphQL APIs.
- **FR-01.3:** Deduplicate concurrent or identical `(owner, repo, commit_sha)` analysis requests; return cached report immediately when valid, or attach to an in-flight job.
- **FR-01.4:** Enforce graceful handling of very large repositories (e.g., `> 500 MB` or `> 10,000` files) using priority-ranked file sampling (manifests, entry points, CI configs, core modules, tests) rather than failing or blowing LLM token limits.

### 5.2 Project Comprehension Engine (`FR-02`)
- **FR-02.1:** Generate a plain-English **Executive Summary** (what problem it solves, who it is for, how it works).
- **FR-02.2:** Detect and categorize the **Technology Stack** (languages with byte/LOC distribution, frameworks, databases, build tools, CI/CD, containerization).
- **FR-02.3:** Extract **Core Features** and **Key Entry Points** (`main.py`, `src/app/page.tsx`, `Dockerfile`, CLI commands, API routers).
- **FR-02.4:** Generate a valid **Mermaid Architecture Diagram** (`flowchart TD` / `flowchart LR`) illustrating major modules and data flow.

### 5.3 Code Quality Analysis (`FR-03`)
- **FR-03.1:** Run deterministic static inspection (AST / `tree-sitter` / regex fallback) to measure file sizes, cyclomatic complexity proxies, function length distribution, comment/docstring density, lint/type config presence (`ruff`, `mypy`, `eslint`, `tsconfig`), and test-to-source ratio.
- **FR-03.2:** Combine static metrics with LLM deep-code inspection on top-ranked source files to compute a **0–100 Code Quality Score** weighted across 5 dimensions:
  - Structure & Modularity (**25%**)
  - Readability & Documentation (**20%**)
  - Testing & Verification Presence (**20%**)
  - Error Handling & Defensive Coding (**15%**)
  - Maintainability & Tech Debt Signals (**20%**)
- **FR-03.3:** Output categorized **Strengths**, **Code Smells / Risks**, and **Prioritized Refactoring Recommendations** (`High` / `Medium` / `Low` impact) referencing exact file paths.

### 5.4 Repository Health Assessment (`FR-04`)
- **FR-04.1:** Fetch GitHub telemetry: commit cadence (30d / 90d), contributor distribution (bus factor & top-contributor share), issue open/close volume and median resolution time, PR merge velocity, release cadence, license SPDX, community files (`README`, `CONTRIBUTING`, `CODE_OF_CONDUCT`, `SECURITY.md`), and GitHub Actions CI workflows.
- **FR-04.2:** Compute a **0–100 Repository Health Score** across 5 weighted dimensions:
  - Maintenance Activity & Commit Recency (**25%**)
  - Issue & PR Responsiveness (**20%**)
  - Community & Adoption Signals (**15%**)
  - Documentation & Onboarding Readiness (**20%**)
  - Security, CI/CD & Dependency Hygiene (**20%**)
- **FR-04.3:** Surface explicit **Health Flags** (e.g., `Archived`, `Single Maintainer Bus Factor`, `Stale > 180 days`, `No License`, `No CI Pipeline`, `High Unanswered Issues`).

### 5.5 Composite Verdict & Grading (`FR-05`)
- **FR-05.1:** Compute an **Overall Score** (`0.50 * Code Quality Score + 0.50 * Repository Health Score`) and map it to a letter grade (`A+`, `A`, `B`, `C`, `D`, `F`) with a 1-sentence verdict badge (e.g., *"Production-Ready & Well-Maintained"*, *"Promising Codebase, Stale Maintenance"*).

### 5.6 Interactive Report Dashboard & Exploration (`FR-06`)
- **FR-06.1:** Present tabbed views: `Overview`, `Code Quality`, `Repo Health`, `Architecture & Files`, and `Ask AI`.
- **FR-06.2:** Provide a searchable directory/file insight explorer showing language, LOC, complexity badge, and AI role summary for analyzed files.
- **FR-06.3:** Allow users to trigger **Force Re-Analyze** when the upstream `HEAD` commit advances.
- **FR-06.4:** Allow exporting any report as clean **Markdown** (`.md`) or structured **JSON** (`.json`).

### 5.7 Grounded "Ask the Repo" Q&A (`FR-07`)
- **FR-07.1:** Index analyzed repository files and documentation into searchable chunks in PostgreSQL.
- **FR-07.2:** Support conversational Q&A scoped strictly to the analyzed repository, streaming answers with clickable file path and line-range citations.

### 5.8 Repository History & Comparison (`FR-08`)
- **FR-08.1:** Maintain a searchable, filterable history of analyzed repositories (filter by primary language, min overall score, grade, sort by recent/score/stars).
- **FR-08.2:** Provide a `/compare` workspace comparing 2–3 analyzed repositories side-by-side across quality dimensions, health dimensions, activity velocity, and tech stack.

---

## 6. Non-Functional Requirements Summary

| Category | Target Requirement |
| :--- | :--- |
| **Cached Report Latency** | `< 300 ms` (p95) from Next.js SSR/API to PostgreSQL read |
| **Fresh Analysis Time** | `< 25 s` for small/medium repos (`< 300` files); `< 60 s` for large repos (`> 1,000` files) |
| **Progress Feedback** | First SSE progress event within `< 1.5 s` of job submission |
| **Reliability & Idempotency** | Duplicate requests for the same `(repo, commit_sha)` share one job; partial stage failures degrade gracefully instead of crashing the whole report |
| **Security** | Read-only shallow/sparse tree fetch or API fetch; zero execution of cloned repository code; SSRF protection allowing only `github.com` / `api.github.com`; prompt-injection mitigation wrapping untrusted repo text in strict delimiters |
| **Accessibility** | WCAG 2.1 AA contrast, keyboard-navigable tabs, screen-reader labels on charts & gauges |

---

## 7. Success Metrics (KPIs)

- **Analysis Completion Rate:** `>= 98%` of valid public GitHub repositories complete with full report output.
- **Citation Grounding Accuracy:** `100%` of file paths referenced in Quality Recommendations exist in the repository's fetched tree (enforced by backend post-validation).
- **Cache Hit Ratio:** `>= 40%` on popular repositories via `(repository_id, commit_sha)` deduplication.
- **Time-to-First-Insight:** `< 5 s` until Stage 1 metadata & initial overview render during live streaming.

