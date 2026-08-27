# Tech Writing Workflows

_A portfolio of documentation systems, workflow-first thinking, and the architecture of visible knowledge._

---

## Manifesto

Most technical documentation is built backward. We lead with the content — the article, the guide, the README — and hope the workflow that produced it is self-evident. It never is. Readers see the polished surface and never learn why certain decisions were made, what trade-offs were considered, or how the thing is actually maintained. That gap between what's written and how it works is where confusion, frustration, and wasted time live.

This portfolio reverses that priority. Here, the workflows come first — the systems, the pipelines, the automation, the review conventions — and the content is evidence that those workflows exist and produce reliable results. Docs-as-Code isn't a slogan here; it's the operating assumption that documentation is a software artifact with version control, review gates, testable outputs, and a maintainable structure. Everything that was previously invisible — decision logs, template choices, contributor handoffs, build pipelines — gets documented, versioned, and made legible. Lead with the workflow, and the content will justify itself.

**Stop leading with content. Lead with workflows. Build public, executable evidence.**

---

## Portfolio Projects

Each project is a standalone repository with its own README, code, and evidence. Together they form a coherent argument: documentation work becomes legible when you build it as a system, not a deliverable.

### 1. [docs-linting-pipeline](./docs-linting-pipeline/)

**What it does:** A GitHub Actions workflow that lints markdown files for required frontmatter, broken internal links, and missing headers. A Python linter script runs locally or in CI, exits with code 1 on failure and code 0 on success, and posts PR comments when linting fails.

**What it proves:** Documentation quality can be automated. Rules-based checks — frontmatter compliance, link validity, structural requirements — shouldn't reach human reviewers. They should be caught by a machine, before review, every time.

**Key files:** `lint.py`, `.github/workflows/lint.yml`, `docs/` (with one deliberately broken file for demo)

---

### 2. [docs-workflow-blueprint](./docs-workflow-blueprint/)

**What it does:** Before-and-after Mermaid flowcharts showing a 6-reviewer, 10-day bottleneck process versus a 2-reviewer, 2-day streamlined process with automated gates. Includes implementation plan, metrics framework, roles and responsibilities, PR template, and issue templates.

**What it proves:** Documentation review processes can be redesigned. The bottleneck isn't inherent — it's a choice. Six reviewers checking six narrow slices sequentially is worse than two reviewers with clear scopes and an automated linter as the first gate. The blueprint shows how to make the transition and how to measure whether it worked.

**Key files:** `README.md` (with Mermaid diagrams), `docs/implementation-plan.md`, `docs/metrics.md`, `docs/roles-and-responsibilities.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `ISSUE_TEMPLATE.md`

---

### 3. [docs-cycle-time-metrics](./docs-cycle-time-metrics/)

**What it does:** A Python script that fetches merged PR data from any public GitHub repository via the API, calculates cycle time metrics (average time to merge, rework edits, PR size distribution, top contributors by cycle time), and outputs a terminal dashboard. A second script simulates the impact of process improvements — templates, linting, and reduced reviewer count — with a "What-If" dashboard and business case.

**What it proves:** Documentation cycle time is measurable, and the impact of process improvement is quantifiable. The script turns "our docs take too long" into "our docs take 4.2 days on average, with 2.3 rework edits per PR, and we can model a 56% reduction by adopting these three levers." The simulation shows 2,868 days of annual capacity gain from the combined impact.

**Key files:** `analyze_pr_cycle.py`, `simulate_improvement.py`, `requirements.txt`, `README.md`

---

### 4. [release-notes-automator](./release-notes-automator/)

**What it does:** A Python bot that fetches merged PRs since the last release tag via the GitHub API, categorizes them by label (enhancement → New Features, bugfix → Bug Fixes, breaking-change → Breaking Changes, documentation → Documentation), extracts titles and descriptions, and generates formatted `RELEASE_NOTES.md`. A GitHub Action workflow triggers on tag push, runs the bot, creates a GitHub Release with the notes attached, and posts to Slack/Discord webhooks.

**What it proves:** A 3-hour manual process can become a 30-second automated output. Release notes stop being a separate task and become a byproduct of shipping. The automation doesn't just save time — it makes release notes consistent, complete, and regenerable.

**Key files:** `release_bot.py`, `.github/workflows/release.yml`, `sample_release_notes.md`, `demo.md`

---

### 5. [docs-prioritization-engine](./docs-prioritization-engine/)

**What it does:** A Python script that analyzes support ticket data (CSV), categorizes tickets into documentation topics via keyword matching, scores them by urgency (high=3, medium=2, low=1), and generates a prioritized backlog report. A Jupyter notebook provides visual charts, topic clustering via Jaccard similarity, and a before/after impact simulation showing projected ticket reduction from documentation.

**What it proves:** Documentation prioritization can be data-driven. Instead of writing based on intuition or the loudest customer, you can look at actual support demand, identify which topics have the most tickets and the highest urgency, and write documentation where it will reduce the most user pain. The engine doesn't write a single word — it tells you what to write and why.

**Key files:** `prioritize.py`, `sample_data/tickets.csv`, `analysis.ipynb`, `backlog_report.md`

---

## Why This Portfolio Exists

Technical writing has been chasing clarity for decades, but too much of the work remains implicit — learned through apprenticeship, lost when people leave, and reinvented when new teams form. The result is documentation that reads well but doesn't survive contact with reality.

This portfolio exists because I believe that's a solvable problem. Not by writing better prose — though that matters — but by making the *work of documentation* as legible as the documentation itself. Every project in this portfolio is a deliberate choice to surface something that would otherwise stay invisible:

- **The linting pipeline** surfaces the quality checks that should happen before review, but usually don't.
- **The workflow blueprint** surfaces the review bottlenecks that slow down publication, but usually go unexamined.
- **The cycle time metrics** surface the time cost of the current process, but usually go unmeasured.
- **The release notes automator** surfaces the manual work that recurs every release, but usually gets accepted as "just how it is."
- **The prioritization engine** surfaces the support demand that should drive documentation priorities, but usually gets ignored in favor of intuition.

The goal isn't perfect documentation. It's *legible* documentation — the kind where a new contributor can see how things work, where a reviewer can trace why something was written the way it was, and where the process itself becomes documentation.

---

## Portfolio Summary

| Project | Language | Lines | Key Capability |
|---------|----------|-------|----------------|
| docs-linting-pipeline | Python | 589 | Automated markdown quality gates |
| docs-workflow-blueprint | Mermaid / Markdown | 662 | Before/after workflow redesign |
| docs-cycle-time-metrics | Python | 1,000 | PR cycle time analysis + simulation |
| release-notes-automator | Python | 894 | Automated release notes from PRs |
| docs-prioritization-engine | Python | 1,276 | Support-ticket-driven doc prioritization |

**Total: 5 repositories, 6 executable tools, 4,421 lines of evidence.**

---

## Before Our Interview

I'd rather spend our time talking about problems worth solving than scrambling to explain how I work in the middle of a conversation. So before we meet, I've put together a portfolio of the workflows and systems I build and believe in — the stuff that usually stays invisible until someone asks.

**[Read the portfolio](./README.md)** and come with questions. If something here sparks a thread — a workflow you'd like to adapt, a documentation problem you're wrestling with, or a system you think is missing — we'll have a better conversation for it. If nothing here is relevant, that's useful information too, and we'll go somewhere else.

When you're ready, [book a time that works for you](#) — I'll have the context loaded and we can skip the intro.

---

*Documentation is what's left when the meeting ends and nobody wrote anything down. Let's change that.*
