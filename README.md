# Synthia — Multi-Agent Research System

<p align="center">
  <strong>A source-grounded multi-agent web platform for literature reviews, computational experiments, and structured research drafting.</strong><br>
  Ask a question, supply documents or datasets, monitor each agent step in real time, and verify every citation before export.
</p>

<p align="center">
  <a href="https://github.com/NguyenChien536/Multi-Agent-Research-System/actions/workflows/ci.yml?query=branch%3Amain"><img alt="CI · main" src="https://github.com/NguyenChien536/Multi-Agent-Research-System/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/NguyenChien536/Multi-Agent-Research-System/actions/workflows/ci.yml?query=branch%3Adevelop"><img alt="CI · develop" src="https://github.com/NguyenChien536/Multi-Agent-Research-System/actions/workflows/ci.yml/badge.svg?branch=develop"></a>
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-Orchestrator-1C3C3C?style=flat-square">
  <img alt="Next.js 15" src="https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="pgvector" src="https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white">
</p>

> [!IMPORTANT]
> **Status &amp; Verification Boundary:** Synthia is packaged as a **local Docker demo release**, not a public production service. Automated CI validates code, migrations, Docker builds, and end-to-end runtime behavior using mock providers. Live paper quality and real provider execution depend on your configured API keys and quotas. Generated drafts **require human verification** and never replace human authors or peer review.

---

## Interface Preview

<p align="center">
  <img src="assets/readme/landing-page.png" alt="Synthia editorial landing page showing three dedicated research pathways" width="100%">
  <br>
  <em>Landing page: choose between Literature Review, Computational Empirical, or Fieldwork / User Data workflows with bilingual EN/VI support.</em>
</p>

<p align="center">
  <img src="assets/readme/research-workspace.jpg" alt="Synthia research workspace with draft sections and linked source citation" width="100%">
  <br>
  <em>Research workspace captured during a smoke-test run with synthetic fixture data: manuscript view, live agent monitor, Q&amp;A assistant, and traceable source evidence.</em>
</p>

<p align="center">
  <img src="assets/readme/ieee-layout-synthetic.png" alt="Two-column publication export preview generated from synthetic test inputs" width="560">
  <br>
  <em>Export layout verification rendered from synthetic fixture inputs (two-column format with diagram, plot, table, and references — not a real submitted study).</em>
</p>

---

## System Architecture

```mermaid
flowchart LR
    U[User / Browser] --> UI[Next.js 15 Web UI]
    UI --> API[FastAPI Gateway<br/>Auth · Ownership · Tasks]
    API --> DB[(PostgreSQL + pgvector<br/>State · Sources · Evidence)]
    API --> Q[(Redis Broker)]
    Q --> W[Celery Worker]
    W --> G[LangGraph Orchestrator]
    G --> A[Supervisor · Researcher · Analyst<br/>Writer · Critic]
    A --> T[OpenAlex · Crossref · Tavily<br/>BYOK Chat Model API]
    G --> DB
    W --> Q
    Q --> UI
```

- **FastAPI** handles authentication, ownership checks, encrypted user API keys, file uploads, and task creation.
- **Redis &amp; Celery** execute long-running research jobs outside HTTP request lifecycles without blocking waiting tasks.
- **LangGraph** coordinates specialized roles: **Supervisor** (planning), **Researcher** (source retrieval), **Evidence Analyst** (claim grounding), **Writer** (draft synthesis), and **Critic** (internal review gate — not independent peer review). **Methodologist** and **Data Analyst** join when required by the research mode.
- **PostgreSQL + pgvector** stores checkpoints, sources, evidence links, agent run logs, and draft revisions. Strict call, token, time, and cost limits prevent runaway loops.

---

## Three Research Modes

| Mode | When to Use | Output &amp; Guardrails |
|---|---|---|
| **Literature Review** (`REVIEW`) | Synthesize published studies for a research question | Searches, stores, and cross-checks academic sources; produces a structured draft with inline citations and gaps. Does not claim formal systematic-review status or prove new hypotheses. |
| **Computational Empirical** (`EMPIRICAL_COMPUTATIONAL`) | Tabular CSV data evaluated with a supported routine | Executes `tabular_regression_v1`, persists dataset, baseline, metrics, plots, and experiment journal before drafting. Does **not** execute arbitrary AI-generated Python code. |
| **Fieldwork / User Data** (`EMPIRICAL_HUMAN`) | Surveys, lab studies, or field observations | Proposes a protocol and pauses without occupying a worker until the user uploads real collected data and provenance. Does not recruit participants, obtain ethics approval, or independently verify uploaded datasets. |

Synthetic sample inputs for all three workflows are available under [`examples/demo`](examples/demo). Drafts containing all sections can still carry `NEEDS_REVIEW` status as an explicit verification signal.

---

## Quick Start (Docker Desktop — Recommended)

**Prerequisites:** Docker Desktop (Linux containers), PowerShell, Git. For real runs, prepare a chat-model API key (OpenAI or any OpenAI-compatible provider). OpenAlex and Crossref metadata search work without a key.

```powershell
git clone https://github.com/NguyenChien536/Multi-Agent-Research-System.git
cd Multi-Agent-Research-System

.\scripts\release.ps1 -Action init      # First run only: generates isolated secrets
.\scripts\release.ps1 -Action deploy    # Builds images, migrates DB, starts & checks health
.\scripts\release.ps1 -Action status    # Prints the active URL (default http://127.0.0.1:3080)
```

For subsequent runs:
- `.\scripts\release.ps1 -Action start` — start pinned images without rebuilding.
- `.\scripts\release.ps1 -Action stop` — stop containers while preserving database, accounts, and research workspaces.
- `.\scripts\release.ps1 -Action logs` — inspect API and worker logs.
- `.\scripts\release.ps1 -Action backup` — back up database and artifacts outside Git (keep `APP_SECRET_KEY` to decrypt saved provider keys).
- **Do not run `docker compose down -v` on demo data you want to keep.**

### Using the Web App
1. Register or sign in, open **Settings → AI connection**, pick a provider, enter your API key and exact model ID, and save (keys are encrypted in the backend and never displayed again).
2. Click **New Research**, enter a question, choose a mode/depth/length/citation style, and optionally attach PDFs or CSV data.
3. Track execution in **Agent Monitor**, approve plans if requested, and inspect **Scientific Paper**, **Sources**, **Evidence &amp; Citations**, and **Experiments &amp; Journal**.
4. Verify all claims and export as Markdown, Word (`.docx`), or supported artifact bundles.

---

## Local Development &amp; CI Pipeline

```powershell
.\scripts\dev.ps1 -Action init       # Isolated dev DB, Redis, secrets, and volumes
.\scripts\dev.ps1 -Action start      # UI :3000 · API Docs :8000/api/v1/docs
.\scripts\dev.ps1 -Action status
.\scripts\dev.ps1 -Action stop

cd frontend
npm ci
npm test
npm run build
```

GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) enforces **Branch policy**, **Backend syntax**, **Backend tests** (isolated PostgreSQL + `pgvector` + Redis), **Frontend build &amp; tests**, **Compose build**, and **Release runtime** smoke verification with mock providers.

To run an end-to-end smoke script against a live configured instance (consumes provider quota):
```powershell
.\scripts\smoke-demo.ps1 -ApiBaseUrl http://127.0.0.1:3080/api/v1 -FrontendUrl http://127.0.0.1:3080
```

---

## Repository Structure

| Path | Responsibility |
|---|---|
| `backend/app/api/v1/endpoints/` | Auth, tasks, sources, reports, model settings, and file uploads |
| `backend/app/agents/` | LangGraph workflow, shared state, and specialized agent roles |
| `backend/app/services/`, `backend/app/tools/` | Budgets, provider adapters, academic/web search, evidence grounding, experiments, exports |
| `backend/app/prompts/templates/` | Role prompts separated from orchestration logic |
| `backend/app/models/`, `backend/alembic/` | SQLAlchemy models and Alembic migrations |
| `frontend/src/app/`, `frontend/src/components/` | Next.js pages, workspace, live monitor, and reusable UI components |
| `docker-compose.yml`, `scripts/` | Unified `dev`/`prod` Compose definition, release &amp; backup scripts |
| `examples/demo/` | Synthetic inputs for all three research modes |

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for branch naming, PR requirements, and release rules. Requirements are tracked in [`SRS ATI.md`](SRS%20ATI.md).

---

## Operational Notes &amp; Limitations

- **Academic grounding:** Retrieving a URL does not prove a source supports a claim; citations and uploaded user datasets still require human review.
- **Provider quotas:** Free-tier chat APIs may return `429`/`503` or truncate output. Cost counters shown in the UI are **estimates**, not provider invoices.
- **Security boundary:** Local demo only — no public HTTPS endpoint, no arbitrary AI-generated code sandbox, and no guarantee of journal acceptance.

## Author

**Nguyễn Đình Chiến** — IT Student @ Hanoi University · [GitHub](https://github.com/NguyenChien536) · [LinkedIn](https://www.linkedin.com/in/%C4%91%C3%ACnh-chi%E1%BA%BFn-nguy%E1%BB%85n-48548a343/)
