# EasyApply — AI Job-Application Assistant

> Upload a resume once. EasyApply turns it into a structured, versioned profile, matches it against any job posting with **explainable, evidence-graded verdicts**, writes a **grounded tailored resume**, and pre-fills application forms from a Chrome extension. You review everything before it is submitted.

[![CI](https://github.com/karrisubhash/easyapply/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/karrisubhash/easyapply/actions/workflows/ci.yml)
[![Staging](https://img.shields.io/badge/Staging-live-46E3B7?logo=render&logoColor=black)](https://easyapply-staging-yw0r.onrender.com)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](#tech-stack)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](#tech-stack)
[![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)](#tech-stack)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](#tech-stack)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](#live-demo-staging)
[![API tests](https://img.shields.io/badge/pytest-2,700%2B_tests-0A9EDC?logo=pytest&logoColor=white)](#testing)

**Live (staging):** https://easyapply-staging-yw0r.onrender.com — see [Live demo](#live-demo-staging) for what to expect.

---

## The problem

Applying for jobs means copying the same resume into dozens of forms, guessing which skills a posting actually requires, and rewriting the resume for each role. AI tools that rewrite resumes tend to invent experience, and their "match scores" can't be checked.

## What it does

1. **Upload a resume** (PDF or DOCX). A background worker extracts it and proposes a **draft profile**; you edit and confirm it, and confirmed versions are immutable.
2. **Save a job posting** — pasted into the web app or captured by the Chrome extension. Its requirements are extracted, each with the place in the posting it came from.
3. **Match** a confirmed profile version against the job. Every requirement gets a verdict and the evidence behind it; there is no opaque score.
4. **Tailor** a resume for that job. Every line is checked against the profile, and the `.docx` is only released when the grounding check passes.
5. **Apply** with the extension, which proposes answers for the application form and fills only the empty fields you tick. It never submits.

### Key features

| Capability | How it works |
|---|---|
| **Resume Intelligence** | Uploads are validated and extracted page by page (pypdf / python-docx, Tesseract OCR fallback for scanned pages), then structured into a **draft profile version** with per-field provenance. The default structurer is deterministic; an LLM structurer can be switched on. |
| **Job Intelligence** | A posting is parsed into required and preferred requirements, each recording where in the posting it was found. Deterministic by default, with an optional LLM structurer. |
| **Explainable matching** | A **deterministic** engine with no LLM in the scoring path. Requirements are normalized (skills vocabulary, morphology, negation, geography) and each verdict cites graded evidence, from "listed as a skill and demonstrated in paid work" down to "mentioned only in a project". |
| **Grounded tailoring** | The default generator *selects* sentences from the confirmed profile instead of writing new ones. A grounding validator rejects any claim it can't trace back to the source, and only an approved run can be downloaded as `.docx`. |
| **Chrome extension (MV3)** | On Greenhouse and Lever postings: captures the job, shows its requirements and your match, starts tailoring, and proposes form answers with a confidence level. It fills only the text fields you tick, only when they are empty, never answers sensitive questions, and never submits. |
| **Async processing** | Resume processing runs on workers with database leases, lease renewal, a reaper and retry classification, so a killed worker costs one attempt and never loses the document. Tailoring has its own queue, so a stuck resume cannot starve it. |
| **Security** | Microsoft Entra sign-in (OIDC + PKCE), an HttpOnly session, a 60-second signed assertion from the web tier to the API, loopback-only hosts, and cross-site write refusal on both tiers. |

## Screenshots

Captured from a local run (development identity, AI stages off) using the invented sample resume in [`services/api/evaluation/datasets/resume_profile_v1/`](services/api/evaluation/datasets/resume_profile_v1/) and an invented job posting.

**Explainable match** — every requirement gets a verdict and the profile evidence behind it, including what is missing.

![Match result: requirement coverage and per-requirement evidence](docs/screenshots/match-result.png)

**Grounded tailored resume** — built only from the confirmed profile version; the `.docx` download unlocks after every line passes the grounding check.

![Tailored resume review with grounding status and download](docs/screenshots/tailored-resume.png)

**Resume review with provenance** — each extracted field quotes the page it came from; anything the parser could not place is listed instead of guessed.

![Parsed resume with page-level provenance quotes](docs/screenshots/resume-review.png)

## Live demo (staging)

**https://easyapply-staging-yw0r.onrender.com** — a free-tier Render deployment described by [`render.yaml`](render.yaml). It is a staging environment, not production.

- **Sign-in is required.** Staging signs in against a Microsoft Entra ID tenant without self-service sign-up ([staging notes](docs/staging-deployment.md)), so visitors without an invited account see only the sign-in page.
- **It sleeps when idle.** The first request after a quiet period can take a minute or more while the free instance starts.
- **The AI stages are off.** Staging runs the deterministic structurers and the deterministic tailor (`*_AI_ENABLED=false`); no model is called.

**Staging topology:** one Docker container ([`Dockerfile`](Dockerfile)) runs Next.js on the public port and FastAPI on loopback only. Postgres is reachable only on Render's private network, and documents are stored in Postgres (`STORAGE_BACKEND=database`) because the free tier has no persistent disk. See [`docs/staging-deployment.md`](docs/staging-deployment.md).

## Architecture

```mermaid
flowchart LR
    subgraph clients["Clients"]
        U["Browser<br/>(web UI)"]
        X["Chrome extension · MV3<br/>Greenhouse · Lever"]
    end

    subgraph web["Next.js 15 · apps/web"]
        AUTH["Auth routes<br/>/api/auth/*"]
        PROXY["API proxy<br/>/api/backend/*<br/>admission + identity"]
    end

    subgraph api["FastAPI · services/api"]
        ROUTES["REST API /api/v1<br/>host + cross-site guard"]
        JOB["Job structuring<br/>(in request)"]
        MATCH["Deterministic matching<br/>(in request)"]
        RQ["Resume processing queue<br/>thread pool + lease reaper"]
        TQ["Tailoring queue<br/>thread pool"]
    end

    subgraph data["Persistence"]
        DB[("PostgreSQL<br/>Alembic migrations")]
        STORE[("Document storage<br/>filesystem or Postgres")]
    end

    U -- "HttpOnly session cookie" --> PROXY
    U --> AUTH
    X -- "same session cookie<br/>(3 allow-listed writes)" --> PROXY
    AUTH <-- "OIDC + PKCE<br/>(AUTH_MODE=entra)" --> ENTRA["Microsoft Entra ID"]
    PROXY -- "dev identity header, or<br/>60 s signed assertion" --> ROUTES

    ROUTES --> JOB
    ROUTES --> MATCH
    ROUTES -- "enqueue run id" --> RQ
    ROUTES -- "enqueue run id" --> TQ

    api --> data
    W["python -m app.worker<br/>(optional standalone resume worker)"] -. "claims runs" .-> DB

    JOB -. "optional" .-> LLM["LLM providers · off by default<br/>Anthropic · OpenRouter (tailoring only)"]
    RQ -. "optional" .-> LLM
    TQ -. "optional" .-> LLM
```

- **One door to the API.** Both the web UI and the extension call the Next.js proxy (`/api/backend/*`), which admits the request, decides who it is for and forwards it. Neither client ever holds an API credential. The extension's writes are limited to saving a job, starting a match and starting a tailoring run, and only for extension ids listed in `PROXY_ALLOWED_EXTENSION_IDS`.
- **Fast paths stay in the request.** Saving a job structures it before the response, and matching is computed in the request: both are deterministic text processing.
- **Slow paths are queued.** A resume upload or a tailoring request returns once its run is committed, and an in-process thread pool picks it up. For resumes the run table *is* the queue: leases and the reaper recover a run after a crash, and `RESUME_QUEUE_BACKEND=external` hands runs to a separate `python -m app.worker` process instead.
- **LLMs are optional and behind adapters.** `RESUME_AI_ENABLED`, `JOB_AI_ENABLED` and `TAILORING_AI_ENABLED` are all `false` by default. When enabled, the resume and job stages call Anthropic Claude with schema-constrained output; tailoring can use Anthropic or OpenRouter.

## Tech stack

| Layer | Technology |
|---|---|
| API | Python, FastAPI, Pydantic, SQLAlchemy, Alembic, PostgreSQL, PyJWT |
| Documents | pypdf, python-docx, pypdfium2, pytesseract (Tesseract OCR) |
| AI (optional) | Anthropic SDK and an OpenRouter adapter (httpx), JSON-schema-constrained structured output |
| Web | Next.js 15, React 19, TypeScript, Tailwind CSS 4, Radix UI, TanStack Query, react-hook-form |
| Shared contract | TypeScript types generated from the API's OpenAPI schema (`openapi-typescript`) |
| Extension | Chrome Manifest V3, TypeScript, esbuild |
| Testing | pytest, Vitest, Testing Library, MSW, Playwright (+ axe accessibility checks) |
| Deploy | Docker, Render Blueprint |

## Repository layout

```
easyapply/
├── services/api/        # FastAPI: app/api/v1 (profile, resume, jobs, matches, tailoring, operations),
│                        #   app/services, app/models, alembic/, tests/, evaluation/ (benchmark datasets)
├── apps/web/            # Next.js web app, API proxy and sign-in; Vitest + Playwright e2e
├── apps/extension/      # Chrome MV3 extension (Greenhouse/Lever adapters, form classifier, autofill)
├── packages/shared/     # OpenAPI-generated TypeScript API types + shared UI wording
├── docs/                # design docs: matching, tailoring, auth, async processing, staging
├── deploy/staging/      # container start script, Render setup helper, staging smoke checks
├── Dockerfile           # single-container staging image (Next.js + FastAPI)
└── render.yaml          # Render Blueprint
```

## Quick start

### Everything in Docker

```bash
docker compose up --build          # PostgreSQL, the API (migrates on start) and the web app
# web: http://localhost:3000 · API docs: http://127.0.0.1:8000/docs
docker compose down -v             # stop, and delete its database and documents
```

[`docker-compose.yml`](docker-compose.yml) runs the development identity with the AI stages off, so there is no sign-in and no API key. Its ports are published on `127.0.0.1` only; set `EASYAPPLY_DB_PORT`, `EASYAPPLY_API_PORT` or `EASYAPPLY_WEB_PORT` if 5432, 8000 or 3000 is taken. The web container serves a production build (`next start`); for live reload, run the API and web app on your machine as below.

### On your machine

You need **PostgreSQL**, **Python 3.13** and **Node 22** (the versions the Docker image uses; [`docs/development.md`](docs/development.md) asks for Node 20+). Tesseract on `PATH` is optional and only needed to OCR scanned PDFs. No API key is needed: the AI stages are off by default.

```bash
# 0. PostgreSQL: use a local install, or only the compose file's database
#    (user postgres, password postgres, database easyapply, 127.0.0.1:5432)
docker compose up -d db

# 1. API (terminal 1)
cd services/api
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env               # set DATABASE_URL, e.g. postgresql+psycopg://postgres:postgres@localhost:5432/easyapply
alembic upgrade head               # the schema is built by migrations only
uvicorn app.main:app --reload      # http://127.0.0.1:8000/docs

# 2. Web app (terminal 2, repo root)
npm install
npm run dev                        # http://127.0.0.1:3000 (listens on loopback only)
```

Start the API first; the web app answers 502 "The EasyApply API is unreachable" until it is up. By default (`AUTH_MODE=development`) every request is the development user `DEV_USER_EMAIL`, so no sign-in is needed locally. Windows (PowerShell) commands, auth modes and security notes are in [`docs/development.md`](docs/development.md).

**Chrome extension:** add `PROXY_ALLOWED_EXTENSION_IDS=jjhciekcmhmngciccfgignmmlgjknakk` to `apps/web/.env.local` and restart the web app, run `npm run build --workspace @easyapply/extension`, then load `apps/extension/dist` as an unpacked extension in `chrome://extensions`. Full steps: [`apps/extension/README.md`](apps/extension/README.md).

### Key environment variables

| Variable | Where | Purpose |
|---|---|---|
| `DATABASE_URL` | `services/api/.env` | PostgreSQL connection (`postgresql+psycopg://…`) |
| `AUTH_MODE` | API: `development` · `entra`<br/>web: `development` · `dev-session` · `entra` | How identity is decided; the two tiers must agree (`dev-session` is web-only, with the API left in `development`) |
| `ENVIRONMENT` | API | `development` · `test` · `production` (production refuses the development identity) |
| `STORAGE_BACKEND` | API | `filesystem` (default, `RESUME_STORAGE_ROOT`) or `database` |
| `RESUME_AI_ENABLED`, `JOB_AI_ENABLED`, `TAILORING_AI_ENABLED` | API | Enable the LLM stages (all `false` by default) |
| `*_AI_PROVIDER` / `*_AI_MODEL` | API | `anthropic` for every stage; `openrouter` for tailoring only |
| `API_BASE_URL` | web | Where the proxy finds the API (default `http://127.0.0.1:8000`) |
| `SESSION_SECRET` | web | ≥ 32 chars, for the `dev-session` and `entra` modes |

The full, commented lists are in [`services/api/.env.example`](services/api/.env.example) and [`apps/web/.env.example`](apps/web/.env.example).

## API overview

All product routes are under `/api/v1` and scoped to the signed-in user (another user's id answers 404). Interactive OpenAPI docs: `http://127.0.0.1:8000/docs`.

| Method | Path | Purpose |
|---|---|---|
| POST · GET | `/profile` | Create · read the caller's profile |
| POST · GET | `/profile/versions` | Start a draft version · list versions |
| GET | `/profile/versions/current` | The current confirmed version |
| GET | `/profile/versions/{version_number}` | One version |
| PUT | `/profile/versions/{version_number}/snapshot` | Edit a draft |
| POST | `/profile/versions/{version_number}/confirm` | Confirm a draft (immutable from then on) |
| POST | `/profile/versions/{version_number}/make-current` | Make a confirmed version the current one |
| POST · GET | `/resumes` | Upload a PDF/DOCX and queue processing · list uploads |
| GET | `/resumes/{document_id}` | Document, processing status and stage events |
| GET | `/resumes/{document_id}/result` | The structured reading, for review |
| POST | `/resumes/{document_id}/reprocess` | Process again as a new run |
| POST · GET | `/jobs` | Save a posting (idempotent; structured in the request) · list jobs |
| GET | `/jobs/{job_id}` | One job |
| GET | `/jobs/{job_id}/requirements` | Structured requirements, with where each was found |
| POST | `/jobs/{job_id}/reprocess` | Structure again as a new run |
| POST · GET | `/jobs/{job_id}/matches` | Match a confirmed profile version · list matches |
| GET | `/matches/{match_id}` | Verdicts and evidence per requirement |
| POST · GET | `/jobs/{job_id}/tailored-resumes` | Start a tailoring run (queued) · list runs for the job |
| GET | `/tailored-resumes` | All of the caller's tailoring runs |
| GET | `/tailored-resumes/{run_id}` | The generated document and every grounding finding |
| GET | `/tailored-resumes/{run_id}/artifact` | Download the `.docx` (approved runs only) |
| GET | `/internal/resume-processing/attention` · `/documents/{document_id}` · `/runs/{run_id}` | Operator-only processing health; ids, counts and codes, never resume content |
| GET | `/health` · `/health/ready` (no `/api/v1` prefix) | Liveness · readiness (database, migration head, workers) |

The web app adds its own routes: `/api/backend/*` (the proxy), `/api/auth/sign-in` · `callback` · `session` · `sign-out`, and `/api/health` · `/api/health/ready`.

## Testing

```bash
cd services/api && pytest                                 # API suite (needs PostgreSQL)
npm run test --workspace @easyapply/web                   # web unit/component tests (Vitest)
npm run test:e2e --workspace @easyapply/web               # Playwright against the real stack
npm run test --workspace @easyapply/extension             # extension unit + flow tests (Vitest)
npm run test:browser --workspace @easyapply/extension     # the built extension in Chromium
```

Counts from a local run on 2026-11-28: pytest collects **2,796** tests, and the web and extension Vitest suites pass **649** and **546** tests.

- `pytest` drops and recreates a separate `<your database>_test` database from the migrations on every run, so your development data is never touched (the database user needs permission to create databases).
- `test:e2e` builds its own `easyapply_e2e` database, storage root and production build on ports 8100/3100/3101. It expects the API virtualenv at `services/api/.venv`; point it at your PostgreSQL server with `E2E_DATABASE_URL` (unset, it uses `postgres`/`postgres` on `localhost:5432`, as `docker compose up -d db` provides).
- The frozen evaluation datasets are checked out byte for byte on every OS (`.gitattributes`), because one benchmark test compares a dataset file's SHA-256; no `core.autocrlf` setting is needed on Windows. A clone made before that rule refreshes them once: delete `services/api/evaluation/datasets`, then `git checkout -- services/api/evaluation/datasets`.
- Evaluation datasets and runners for matching, job structuring and tailoring live in [`services/api/evaluation/`](services/api/evaluation/README.md).

## Documentation

| Topic | Document |
|---|---|
| Local setup, auth modes, security notes | [`docs/development.md`](docs/development.md) |
| Resume ingestion pipeline | [`docs/resume-intelligence.md`](docs/resume-intelligence.md), [`docs/async-resume-processing.md`](docs/async-resume-processing.md) |
| Job structuring | [`docs/job-intelligence.md`](docs/job-intelligence.md) |
| Matching engine | [`docs/matching.md`](docs/matching.md) |
| Tailoring and grounding | [`docs/resume-tailoring.md`](docs/resume-tailoring.md), [`docs/llm-tailoring.md`](docs/llm-tailoring.md), [`docs/tailoring-quality.md`](docs/tailoring-quality.md) |
| Authentication | [`docs/authentication.md`](docs/authentication.md) |
| Chrome extension | [`docs/chrome-extension.md`](docs/chrome-extension.md) |
| Staging deployment | [`docs/staging-deployment.md`](docs/staging-deployment.md) |
| Full technical reference | [`PROJECT.md`](PROJECT.md) |

## Credits

Designed and built by Subhash Karri. Code review by Charan Vuda.

## Roadmap

- Extension adapters for job sites beyond Greenhouse and Lever.
- A versioned evaluation set for tailoring quality.
- Production infrastructure (Azure, Terraform) after staging validation.
