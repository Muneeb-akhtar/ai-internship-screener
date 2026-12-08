# CLAUDE.md

Guidance for Claude (and any other AI or human contributor) working in this repository.
Read this first, then [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the system fits
together and [docs/OPERATIONS.md](docs/OPERATIONS.md) for running and fixing the live server.

## What this is

**AI Internship Screener**: an agentic system that screens internship candidates end to end.
HR adds a row to a Google Sheet. n8n invites the candidate by email, the candidate does a
5-minute browser voice interview with a Vapi assistant ("Ayla"), a **LangGraph** agent scores
the transcript against a fixed rubric, and the system either books a Google Meet interview
(strong), asks HR to decide with one click (borderline) or sends a kind rejection (weak).

**Core principle: the AI only shortlists, HR makes every hiring decision.** Every candidate gets
the same questions and rubric, and every score and decision is logged. Keep it that way.

- Owner: Muneeb (GitHub `Muneeb-akhtar`). Public repo, MIT license. v1.0.0 released 2026-10-14.
- Live: `https://muneeb-screener.duckdns.org` on one AWS EC2 instance (Mumbai, `ap-south-1`).
- Owner's PC: Windows, repo at `D:\AI Internship Screener`, Docker Desktop, Python 3.12.
  Give the owner **PowerShell** commands.

## Stack

| Area | Tools |
|---|---|
| API + agent | Python 3.12, FastAPI, LangGraph (Postgres checkpointer), LangChain, Pydantic, structlog |
| LLM | Gemini by default (`gemini-3.8-flash`, fallback `gemini-3.5-flash`); Claude or OpenAI via `LLM_PROVIDER` |
| Voice | Vapi Web SDK (browser call), Deepgram nova-3 `en-IN` transcription |
| Automation | n8n 2.42.6 self-hosted, 6 workflows generated from `scripts/n8n_workflows.py` |
| Google | Sheets (candidate list), Gmail (all emails), Calendar (free/busy + Meet events) |
| Data | Postgres 16: database `n8n` and database `screener` (checkpoints, audit log, interview links) |
| Infra | Docker Compose, Caddy 2.11.7 (auto HTTPS), EC2 t3.small, S3 backups, DuckDNS |
| CI/CD | GitHub Actions (`.github/workflows/ci.yml`) + pull-based deploy (`deploy/auto-deploy.sh`) |
| Switched off | Meta WhatsApp Cloud API and ElevenLabs WhatsApp calls (code kept, `NOTIFY_CHANNELS=email`, `VOICE_PROVIDER=vapi`) |

## Repository layout

| Path | What |
|---|---|
| `screener-api/app/main.py` | FastAPI app, `/health`, `/evaluate`, `/review/{thread_id}`, `/evaluations/{thread_id}` |
| `screener-api/app/agent/` | LangGraph agent: `state.py`, `nodes.py` (thresholds at the top), `graph.py`, `prompts.py`, `service.py` |
| `screener-api/app/interview/` | Interview links (`links.py`), fixed question bank (`questions.py`), candidate page routes |
| `screener-api/app/tools/calendar.py` | Free-slot finder + Google Calendar/Meet booking (`LocalScheduler` fallback) |
| `screener-api/app/hr_review.py` | Signed one-click HR Approve/Reject links (`/hr/review/...`) |
| `screener-api/app/recordings.py` | Signed, expiring call-recording links (`/recordings/{call_id}`) |
| `screener-api/app/whatsapp.py`, `voice/elevenlabs.py` | WhatsApp webhook + ElevenLabs calling (inactive) |
| `screener-api/app/templates/` | `interview.html` (Vapi page), `hr_review.html`, `message.html` |
| `screener-api/tests/` | pytest suite with a mocked LLM; transcripts in `tests/fixtures/transcripts/` |
| `scripts/n8n_workflows.py` | **Source of truth for the n8n workflows** (build, push, activate, check-sheet) |
| `n8n/workflows/*.json` | Generated exports. Never hand-edit; CI fails if stale |
| `scripts/` | `vapi.py`, `google_auth.py`, `dev_tunnel.py`, `init-env.ps1`, `try-evaluate.ps1`, `whatsapp.py`, `elevenlabs.py` |
| `vapi/` | Assistant prompt and config, synced to Vapi by `scripts/vapi.py sync` |
| `deploy/` | `setup-ec2.sh`, `auto-deploy.sh`, `backup.sh`, `restore.sh`, `export-local.ps1`, deploy guide |
| `docker-compose.yml` (+ `.dev.yml`, `.prod.yml`) | Base stack + dev (127.0.0.1 ports, hot reload, tunnel) + prod (Caddy, limits) |
| `Caddyfile`, `Caddyfile.dev` | Allow-list of public routes |
| `PROGRESS.md` | Build log with dated decisions and gotchas. Append to it after significant work |

## Commands

Local (PowerShell, from the repo root):

```powershell
.\scripts\init-env.ps1                                   # first time only: creates .env with random secrets
# Safe local run: API + database only (see the double-invite rule below)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build postgres screener-api
Invoke-RestMethod http://localhost:8000/health
.\scripts\try-evaluate.ps1 -Sample borderline            # strong | borderline | weak
.\scripts\try-evaluate.ps1 -Review <thread_id> -Decision APPROVE
```

Tests and lint (also what CI runs):

```powershell
cd screener-api; .\.venv\Scripts\Activate.ps1
pytest -q                     # mocked LLM, no API keys, ~5 s
ruff check . ; ruff format --check .
```

n8n workflows (edit the Python, never the JSON):

```powershell
$py = ".\screener-api\.venv\Scripts\python.exe"
& $py scripts\n8n_workflows.py build      # regenerate n8n/workflows/*.json (commit them)
& $py scripts\n8n_workflows.py push       # create/update in a running n8n (needs N8N_API_KEY)
& $py scripts\n8n_workflows.py activate   # push + activate
```

Deploy: merge to `main`. The server polls every 5 minutes, deploys only when **all** CI check runs
passed for that commit, health-checks `https://<domain>/health` and rolls back on failure.
There is no manual deploy step. Server operations are in [docs/OPERATIONS.md](docs/OPERATIONS.md).

## Conventions

- Python 3.12, type hints everywhere, Pydantic models for API and LLM structured output,
  structlog logging, `ruff` (line length 100, rules E F I B UP). Pinned deps in `requirements*.txt`;
  `pyproject.toml` holds tool config only.
- Simple, commented code that explains the concept (the owner is learning from it).
- Score thresholds are applied by deterministic Python in `agent/nodes.py`
  (`REJECT_BELOW=20`, `SHORTLIST_FROM=28`, `MIN_CONFIDENCE=0.7`), never by the LLM.
- Messages with facts (dates, links, scores) are templates; only rejection text is LLM-drafted,
  with a template fallback.
- Transcripts are untrusted input (prompt-injection guard) and speech-recognition output:
  a possibly misheard answer lowers **confidence**, not the score.
- External calls retry with backoff; `/evaluate` is idempotent per Vapi `call_id`; calendar event ids
  are derived from the thread id. Keep new work idempotent.
- New public routes must be added to **both** `Caddyfile` and `Caddyfile.dev`; everything else stays private.
- Shell scripts use LF line endings and must pass `shellcheck -S warning`.
- Build in phases and stop after each one so the owner can test. Log the outcome in `PROGRESS.md`.

## Safety rules (read before running anything)

1. **Never commit secrets.** `.env`, `.env.*`, `secrets/`, `*.pem`, dumps and `deploy/bundle/` are git-ignored.
   Do not paste key, token or password values into code, docs, commits, PRs or chat. `.env.example` holds placeholders only.
2. **Double invites.** The live server's n8n polls the same Google Sheet every 5 minutes. Never start the
   full local stack (local n8n with active workflows) while the server is running: both would invite the
   same candidates. Locally, start only `postgres screener-api` unless the owner explicitly says otherwise.
3. **`try-evaluate.ps1 -Sample strong` books a real Google Calendar event** (with a Meet link) in HR's
   calendar when `secrets/google-token.json` is present. `borderline` and `weak` do not book anything.
4. **`N8N_ENCRYPTION_KEY` must never change**, or n8n can no longer decrypt its saved credentials.
5. Don't expose `/evaluate`, `/review`, `/docs` or the n8n editor publicly. The editor is reached only
   through an SSH tunnel.
6. Ask the owner before anything that costs money, touches production data, sends real emails,
   or needs the owner's accounts (AWS, Google, Vapi, Meta).
7. The repo is public: no personal data (emails, phone numbers, home IP, account ids) in commits.
