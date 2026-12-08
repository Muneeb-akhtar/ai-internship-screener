# Architecture

How the AI Internship Screener is put together. For commands and rules see
[CLAUDE.md](../CLAUDE.md); for day-to-day server work see [OPERATIONS.md](OPERATIONS.md).

## 1. Components

```
                         ┌──────────── AWS EC2 (Docker Compose) ─────────────┐
Internet ──443──▶ Caddy ─┼─▶ screener-api (FastAPI + LangGraph)  ──┐          │
                         │      /interview /recordings /hr/review   │          │
                         │      /health /whatsapp /elevenlabs       ├─▶ Postgres 16
                         └─▶ n8n  (/webhook/vapi-end-of-call only) ─┘   ├ db n8n
                                    │                                   └ db screener
Owner PC ──SSH tunnel──▶ n8n editor (127.0.0.1:5678, never public)
n8n ──▶ Google Sheets, Gmail          screener-api ──▶ LLM, Google Calendar, Vapi API
Nightly 02:00 PKT: pg_dump of both DBs ──▶ S3 (IAM role, upload-only)
```

| Container | Role |
|---|---|
| `postgres` | One server, two databases with their own users: `n8n` (workflows, credentials, executions) and `screener` (LangGraph checkpoints, `evaluations` audit table, `interview_links`) |
| `screener-api` | FastAPI app: interview page, link creation, the LangGraph agent, calendar booking, signed HR and recording links |
| `n8n` | Orchestration: polls the Sheet, sends emails, receives the Vapi webhook, calls the API, writes results back |
| `caddy` (prod profile) | The only public entry. Automatic Let's Encrypt HTTPS, HSTS, and an allow-list of routes; everything else is 404 |
| `caddy-dev` + `tunnel` (dev `tunnel` profile) | Cloudflare quick tunnel with the same allow-list, for testing webhooks locally |

External services: **Vapi** (browser voice call, recording, end-of-call report), **Gemini**
(default LLM; Claude/OpenAI switchable), **Google** Sheets, Gmail, Calendar (OAuth on the HR
account), **DuckDNS** (domain), **AWS** (EC2, Elastic IP, S3, IAM), **GitHub Actions** (CI).

## 2. End-to-end data flow

1. **HR adds a row** to the Sheet with `status = New`.
2. **Workflow 1** (every 5 min) finds `New` rows, calls `POST /interview-links` (API key) and emails
   the link. Status → `Invited`.
3. **Candidate opens `/interview/{token}`**: AI disclosure, consent notice, mic check, then the Vapi
   Web SDK starts the call with candidate metadata. The assistant asks fixed, role-specific questions.
4. **Vapi end-of-call report** → `POST /webhook/vapi-end-of-call` on n8n (checked against
   `X-Vapi-Secret`, else 401). **Workflow 2** sets status `Called` and calls `POST /evaluate`.
5. **The LangGraph agent** scores the transcript and decides (section 3). The API returns the
   decision, scores, summary, `sheet_status`, interview slot, Meet link, drafted messages and,
   for borderline cases, signed review links.
6. **Workflow 5** writes the result into the Sheet and sends the emails for that outcome.
7. **Borderline:** HR clicks Approve or Reject in the email → `GET /hr/review/...` shows a confirm
   page → `POST` decides (so link scanners can't trigger it) → **workflow 3** calls
   `POST /review/{thread_id}`, which resumes the paused graph, then runs workflow 5 again.
8. **Workflow 6** (hourly) sends one reminder after 24 h if the link was never opened, and marks
   expired links `No response`.

### API endpoints

| Route | Auth | Public via Caddy |
|---|---|---|
| `GET /health` | none | yes |
| `GET /interview/{token}`, `POST /interview/{token}/events` | token in URL (random, 72 h expiry, max 2 call starts) | yes |
| `GET/POST /hr/review/{thread_id}` | HMAC-signed link, 7 days | yes |
| `GET /recordings/{call_id}` | HMAC-signed link, 14 days; redirects to a fresh presigned Vapi URL | yes |
| `GET/POST /whatsapp/webhook`, `POST /elevenlabs/post-call` | Meta / ElevenLabs signatures (inactive features) | yes |
| `POST /interview-links`, `GET /candidates/{id}/interview-status` | `X-API-Key` | no |
| `POST /evaluate`, `POST /review/{thread_id}`, `GET /evaluations/{thread_id}` | `X-API-Key` | no |
| `GET /auth/ping`, `/docs` | `X-API-Key` / none | no |

## 3. The LangGraph decision agent

Code: `screener-api/app/agent/`. State is persisted by the Postgres checkpointer; the thread id is
`<candidate_id>-<sha256(call_id)[:8]>`, so a retried webhook maps to the same thread (no duplicate
evaluations or bookings) and a crashed run resumes from its last checkpoint.

```
check_transcript ─(call < 60 s or < 40 candidate words)─▶ incomplete
      │
extract_answers (LLM, structured) ─(no consent)─▶ incomplete
      │
score (LLM → Pydantic: communication, technical, problem_solving, motivation 0–10,
      │      available, confidence 0–1, reasoning, summary)
self_check ─ confidence < 0.7 and first attempt ─▶ score (one retry)
      ├─ not available or total < 20 ─▶ reject (LLM-drafted kind message, template fallback)
      ├─ 20–27, or still low confidence ─▶ request_review ─▶ human_review (interrupt(), waits for HR)
      │                                                         ├─ APPROVE ─▶ shortlist
      │                                                         └─ REJECT  ─▶ reject
      └─ ≥ 28 ─▶ shortlist (next free 30-min slot, working days 10:00–17:00 PKT,
                            Google Calendar event with Meet link)
```

- Thresholds live in `nodes.py` (`REJECT_BELOW`, `SHORTLIST_FROM`, `MIN_CONFIDENCE`, `MIN_CALL_SECONDS`,
  `MIN_CANDIDATE_WORDS`) and are applied in Python, never by the LLM.
- Flags such as `low_confidence` and `asked_for_human` travel with the result and reach HR.
- `request_review` drafts the HR message **before** the interrupt, because a node's updates are only
  checkpointed when it finishes.
- LLM calls (`app/llm.py`) retry with backoff and fall back to `LLM_FALLBACK_MODEL`.
- Calendar (`tools/calendar.py`): free/busy → `find_free_slot` → `events.insert` with a Meet
  `createRequest`. The event id comes from the thread id (409 → reuse the existing event). Without
  `secrets/google-token.json` the API falls back to `LocalScheduler` (no real booking).
- Every evaluation is written to the `evaluations` audit table (scores, score history, answers, decision).

## 4. n8n workflows

Generated by `scripts/n8n_workflows.py` (deterministic node ids, CI checks the exports are fresh).
Secrets come from `$env.*` or n8n's encrypted credentials, never from the JSON.
Credentials used: **`Google Sheets (screener)`** and **`Gmail (screener)`**.

| # | Name | Trigger | Does |
|---|---|---|---|
| 1 | Invite new candidates | every 5 min | Read `New` rows → create link → email invite → `Invited` (or `Invite failed`) |
| 2 | Vapi end-of-call → evaluate | webhook `vapi-end-of-call` (+ `voice-call-ended` from the API) | Verify secret → `Called` → `POST /evaluate` → workflow 5 |
| 3 | HR review reply → resume agent | webhook `hr-review` (from the API) | `POST /review/{thread_id}` → workflow 5; 404/409 handled |
| 4 | Inbound WhatsApp messages | webhook `whatsapp-inbound` | Replies to inbound WhatsApp (inactive channel) |
| 5 | Process evaluation result | sub-workflow | Update the Sheet, email candidate and HR per outcome, re-invite once after an incomplete call |
| 6 | Reminders and expiry | every hour | One reminder after 24 h unopened → `Reminded`; expired link → `No response` |

Workflow 5 must be activated **before** the workflows that call it (n8n 2.x); `activate` does this.

## 5. Google Sheet

Tab `Candidates`, row 1 headers, in this order:

`candidate_id, name, phone, email, role, status, interview_link, call_time, score, ai_summary,
decision, interview_datetime, meet_link, updated_at, thread_id, flags`

HR fills `candidate_id, name, email, role` (and `phone`) and sets `status = New`; the system fills the rest.
`scripts/n8n_workflows.py check-sheet` validates the headers. The Sheet id is `GOOGLE_SHEET_ID` in `.env`
(on the server: `/opt/screener/.env`).

### Status flow

```
New ─▶ Invited ─▶ (Reminded) ─▶ Called ─┬▶ Scheduled      (shortlisted + Meet booked)
                                        ├▶ Shortlisted    (shortlisted, no booking)
                                        ├▶ Rejected
                                        ├▶ Human Review ─▶ Scheduled | Rejected (after HR clicks)
                                        └▶ Incomplete ─▶ Re-invited ─▶ … (a second incomplete → HR follow-up)
Side exits: Invite failed · No response (link expired) · Error (API call failed)
```

## 6. Deployment (AWS)

- Region `ap-south-1` (Mumbai). EC2 t3.small, Ubuntu 24.04, 30 GiB gp3, 2 GB swap, Elastic IP,
  DuckDNS domain `muneeb-screener.duckdns.org`. App lives in `/opt/screener`.
- Compose: `docker compose -f docker-compose.yml -f docker-compose.prod.yml --profile prod`.
  Memory limits for n8n (900M) and the API (700M). TZ `Asia/Karachi`.
- Security group `screener-sg`: 22 from the owner's IP only, 80/443 from anywhere. UFW mirrors it.
- **CI** (`.github/workflows/ci.yml`): ruff + pytest, Docker image build, compose config validation
  (dev and prod), Caddyfile validation, shellcheck, n8n export freshness.
- **CD is pull-based** (`deploy/auto-deploy.sh`, cron every 5 min): fetch `origin/main`; deploy only when
  every GitHub check run for that SHA succeeded; `up -d --build`; health-check `https://<domain>/health`;
  roll back and remember the bad SHA on failure. Log: `/opt/screener/backups/deploy.log`.
  No cloud keys in GitHub, SSH stays restricted.
- **Backups** (`deploy/backup.sh`, cron 02:00 PKT): `pg_dump` of both databases → S3
  `screener-backups-muneeb/postgres/` through the instance's IAM role (`s3:PutObject` only),
  7 local copies, S3 lifecycle expiry. `deploy/restore.sh` restores.

## 7. Security model

- Public surface is the Caddy allow-list only. `/evaluate`, `/review`, `/docs` and the n8n editor are
  unreachable from the internet; the editor binds to the server's `127.0.0.1:5678` (SSH tunnel).
- Machine-to-machine calls use the `X-API-Key` shared secret; the Vapi webhook uses `X-Vapi-Secret`;
  Meta and ElevenLabs webhooks verify HMAC signatures.
- Candidate, HR and recording links are random or HMAC-signed and expire. HR decisions need a POST.
- The browser only gets the restricted Vapi **public** key; the private key stays server-side.
- Google OAuth scopes are limited (`calendar.events`, `calendar.freebusy` for the API; Sheets and Gmail
  inside n8n). Secrets live only in `.env` and `secrets/` (git-ignored, mounted read-only).
- Transcripts are treated as untrusted data in every prompt.
