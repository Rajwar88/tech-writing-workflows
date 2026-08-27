# Tech Writing Workflows — Portfolio Report

_A summary of the complete documentation workflows portfolio: 5 sub-projects, 6 executable tools, and the philosophy that ties them together._

---

## Philosophy

**Stop leading with content. Lead with workflows. Build public, executable evidence.**

Most technical documentation is built backward. We lead with the content and hope the workflow that produced it is self-evident. It never is. This portfolio reverses that priority: the workflows come first, and the content is evidence that those workflows exist and produce reliable results.

Every project in this portfolio is a deliberate choice to surface something that would otherwise stay invisible — a quality gate that should run before review, a review bottleneck that slows publication, a cycle time cost that goes unmeasured, a manual task that recurs every release, a support demand signal that should drive documentation priorities.

---

## Portfolio Structure

```
tech-writing-workflows/
├── README.md                          # Portfolio overview + manifesto + project listings
├── CALENDLY.md                        # Pre-meeting briefing for interview scheduling
├── docs-linting-pipeline/            # [sub-project]
├── docs-workflow-blueprint/          # [sub-project]
├── docs-cycle-time-metrics/          # [sub-project]
├── release-notes-automator/          # [sub-project]
└── docs-prioritization-engine/       # [sub-project]
```

Each sub-project is a standalone repository with its own README, code, and evidence. Together they form a coherent argument: documentation work becomes legible when you build it as a system, not a deliverable.

---

## Project Inventory

### 1. docs-linting-pipeline

**Path:** `/mnt/c/Users/rajwa/docs-linting-pipeline/`

**What it is:** A GitHub Actions workflow and Python linter that checks markdown files for required frontmatter (title, description, version), broken internal links, and missing headers.

**What it proves:** Documentation quality checks can be automated. Rules-based checks shouldn't reach human reviewers — they should be caught by a machine before review, every time.

**Key files:**
- `lint.py` — The linter (stdlib-only, zero dependencies)
- `.github/workflows/lint.yml` — GitHub Action (runs on PR + push to main)
- `docs/` — 4 markdown files (1 deliberately broken for demo)
- `README.md` — Philosophy, usage, sample output

**Status:** ✅ Tested — linter correctly catches 2 missing fields in `api.md`, exits with code 1; passes on clean files with code 0.

**Lines of code:** 630 (across 10 files)

---

### 2. docs-workflow-blueprint

**Path:** `/mnt/c/Users/rajwa/docs-workflow-blueprint/`

**What it is:** Before-and-after Mermaid flowcharts showing a 6-reviewer, 10-day bottleneck process versus a 2-reviewer, 2-day streamlined process with automated gates. Includes implementation plan, metrics framework, roles and responsibilities, PR template, and issue templates.

**What it proves:** Documentation review processes can be redesigned. The bottleneck isn't inherent — it's a choice. Six reviewers checking six narrow slices sequentially is worse than two reviewers with clear scopes and an automated linter as the first gate.

**Key files:**
- `README.md` — Portfolio overview with Mermaid diagrams and "How to Use This Blueprint" section
- `docs/implementation-plan.md` — 5-phase transition plan (6-10 weeks)
- `docs/metrics.md` — Efficiency, quality, and process health metrics
- `docs/roles-and-responsibilities.md` — Author, linter, content reviewer, final reviewer, process owner
- `.github/PULL_REQUEST_TEMPLATE.md` — PR checklist with linter checkbox
- `ISSUE_TEMPLATE.md` — Bug, feature, and process improvement templates

**Status:** ✅ Complete — diagrams render, all templates present, implementation plan covers risks and mitigations.

**Lines of code:** 674 (across 6 files)

---

### 3. docs-cycle-time-metrics

**Path:** `/mnt/c/Users/rajwa/docs-cycle-time-metrics/`

**What it is:** A Python script that fetches merged PR data from any public GitHub repository via the API, calculates cycle time metrics (average time to merge, rework edits, PR size distribution, top contributors by cycle time), and outputs a terminal dashboard. A second script simulates the impact of process improvements with a "What-If" dashboard and business case.

**What it proves:** Documentation cycle time is measurable, and the impact of process improvement is quantifiable. The script turns "our docs take too long" into numbers. The simulation shows 2,868 days of annual capacity gain from the combined impact of templates + linting + reduced reviewers (56% cycle reduction).

**Key files:**
- `analyze_pr_cycle.py` — PR data fetcher and cycle time calculator (stdlib-only)
- `simulate_improvement.py` — What-If simulation dashboard
- `requirements.txt` — Python dependencies
- `README.md` — Philosophy, usage, interpretation, business case

**Status:** ✅ Tested — both scripts run in demo mode, output matches sample data, simulation shows 56% combined reduction.

**Lines of code:** 1,012 (across 4 files)

---

### 4. release-notes-automator

**Path:** `/mnt/c/Users/rajwa/release-notes-automator/`

**What it does:** A Python bot that fetches merged PRs since the last release tag via the GitHub API, categorizes them by label (enhancement → New Features, bugfix → Bug Fixes, breaking-change → Breaking Changes, documentation → Documentation), extracts titles and descriptions, and generates formatted `RELEASE_NOTES.md`. A GitHub Action workflow triggers on tag push, runs the bot, creates a GitHub Release with the notes attached, and posts to Slack/Discord webhooks.

**What it proves:** A 3-hour manual process can become a 30-second automated output. Release notes stop being a separate task and become a byproduct of shipping. The automation makes release notes consistent, complete, and regenerable.

**Key files:**
- `release_bot.py` — The bot (stdlib-only, zero dependencies)
- `.github/workflows/release.yml` — GitHub Action (tag-triggered, creates release, posts to webhooks)
- `sample_release_notes.md` — Realistic sample output (8 PRs, 4 categories)
- `demo.md` — Before/after story: 3 hours → 30 seconds

**Status:** ✅ Tested — bot runs in demo mode, generates output that matches `sample_release_notes.md` exactly (verified via diff).

**Lines of code:** 906 (across 5 files)

---

### 5. docs-prioritization-engine

**Path:** `/mnt/c/Users/rajwa/docs-prioritization-engine/`

**What it does:** A Python script that analyzes support ticket data (CSV), categorizes tickets into documentation topics via keyword matching, scores them by urgency (high=3, medium=2, low=1), and generates a prioritized backlog report. A Jupyter notebook provides visual charts, topic clustering via Jaccard similarity, and a before/after impact simulation showing projected ticket reduction from documentation.

**What it proves:** Documentation prioritization can be data-driven. Instead of writing based on intuition or the loudest customer, you can look at actual support demand, identify which topics have the most tickets and the highest urgency, and write documentation where it will reduce the most user pain. The engine doesn't write a single word — it tells you what to write and why.

**Key files:**
- `prioritize.py` — The engine (stdlib-only, zero dependencies)
- `sample_data/tickets.csv` — 50 sample tickets across 5 categories
- `analysis.ipynb` — Jupyter notebook (13 cells: loading, matching, charts, clustering, simulation, takeaways)
- `backlog_report.md` — Generated prioritization report
- `backlog_data.json` — Structured JSON data

**Status:** ✅ Tested — 50/50 tickets matched to topics, zero unmatched, report generated, top 3: API Reference (13 tickets, score 34), Authentication Guide (13, score 30), Installation Tutorial (10, score 24).

**Lines of code:** 1,339 (across 6 files)

---

## Aggregate Statistics

| Metric | Value |
|--------|-------|
| Sub-projects | 5 |
| Total repositories | 6 (portfolio + 5 projects) |
| Executable tools | 6 (lint.py, release_bot.py, prioritize.py, analyze_pr_cycle.py, simulate_improvement.py, analysis.ipynb) |
| Total lines of code + docs | ~4,561 |
| Languages | Python (5 tools), Mermaid (diagrams), Markdown (all READMEs) |
| External dependencies | 0 — all tools are stdlib-only |
| GitHub Actions workflows | 2 (lint.yml, release.yml) |
| Sample/demo data | 3 (tickets.csv, sample_release_notes.md, demo PR data in analyze_pr_cycle.py) |

---

## The Argument the Portfolio Makes

Each project addresses a different aspect of the same problem: documentation work is invisible until something goes wrong.

1. **docs-linting-pipeline** — Quality checks are invisible until a reviewer wastes time on something a machine could have caught.
2. **docs-workflow-blueprint** — Review bottlenecks are invisible until a PR sits for 10 days waiting for 6 approvals.
3. **docs-cycle-time-metrics** — Cycle time is invisible until you measure it and realize your process is costing 400 days of in-flight work.
4. **release-notes-automator** — Manual release notes are invisible until you add up 72 hours a year spent on them.
5. **docs-prioritization-engine** — Support demand signals are invisible until you categorize tickets and see that 13 of them are asking for the same API documentation.

The portfolio doesn't just describe these problems. It provides executable evidence for each one: tools that run, scripts that produce output, diagrams that render, simulations that model impact, and sample data that demonstrates the failure mode.

---

## How to Use This Portfolio

### For an interview

1. Read the [portfolio README](./README.md) — the manifesto and project descriptions.
2. Pick 1-2 projects that resonate with the role or problem space.
3. Run the tools in demo mode to see the output.
4. Come with questions about the philosophy, the implementation choices, or the gaps.

### For a team adoption

1. Start with the project that addresses your biggest pain point.
2. Run it against your actual data (support tickets, PR history, release process).
3. Use the output to make a case for process change.
4. Move to the next project once the first one is proven.

### For a consulting engagement

1. Use the workflow blueprint to map the current state.
2. Use the cycle time metrics to establish a baseline.
3. Use the linting pipeline to automate quality checks.
4. Use the release notes automator to eliminate manual release work.
5. Use the prioritization engine to drive documentation priorities from support data.

---

## Repository Status

All repositories are initialized with git and have initial commits.

| Repository | Latest Commit | Files | Status |
|------------|---------------|-------|--------|
| tech-writing-workflows | 53a4fb9 | 2 | ✅ Active |
| docs-linting-pipeline | a72df43 | 10 | ✅ Complete |
| docs-workflow-blueprint | 393827d | 6 | ✅ Complete |
| docs-cycle-time-metrics | 72aee7f | 4 | ✅ Complete |
| release-notes-automator | 19413ab | 5 | ✅ Complete |
| docs-prioritization-engine | d5ffb4e | 6 | ✅ Complete |

---

*Documentation is what's left when the meeting ends and nobody wrote anything down. This portfolio is the argument for changing that — backed by executable evidence, not just opinions.*
