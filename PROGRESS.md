# Project progress log

Running record of the build so any new session (human or AI) can pick up where we left off.
**Rule:** build in phases and stop after each one so the owner can test before moving on.

## Status
| Phase | Status |
|---|---|
| 1. Scaffold + local Docker | ✅ **Done.** All 3 containers healthy, endpoints + DBs verified (2026-10-09) |
| 2. LangGraph agent | ✅ **Built + verified** with real Gemini and Postgres (2026-10-10). ⏳ Owner to test |
| 3. Vapi interview page + assistant prompt | ✅ **Done.** Real browser interview → transcript → agent decision verified (2026-10-11) |
| 4. Google Calendar tool | ✅ **Done.** Real free/busy + events with Meet links in hr-account's calendar (2026-10-11) |
| 5. n8n workflows + Meta WhatsApp Cloud API | 🟡 n8n flows live (email channel). **WhatsApp dropped by owner (2026-10-12)**: Meta blocks the new account (no card + no business verification). WhatsApp/ElevenLabs code kept, switched off |
| 6. AWS EC2 deployment | ✅ **Live (2026-10-13):** https://muneeb-screener.duckdns.org (EC2 t3.small, Mumbai, HTTPS, nightly S3 backups) |
| 7. CI/CD + README polish | ✅ **Public repo** https://github.com/Muneeb-akhtar/ai-internship-screener, CI green, GitOps auto-deploy (2026-10-13). ⏳ Owner records the demo video |

## Log
### 2026-10-09: environment setup + Phase 1
- Docker Desktop failed with "Virtual Machine Platform not enabled". Enabled the
  `Microsoft-Windows-Subsystem-Linux` + `VirtualMachinePlatform` features and installed
  WSL 3.0.1 (`wsl --install --no-distribution --web-download`; the Store download kept resetting).
  **A Windows restart is required** before Docker works.
- Installed Python 3.12.10 (user scope, `%LOCALAPPDATA%\Programs\Python\Python312`).
- Built Phase 1: compose stack (postgres 16, n8n 2.42.6, screener-api, caddy behind the `prod`
  profile), dev override, Postgres init script (separate `n8n` + `screener` DBs/users),
  FastAPI `/health` + `/auth/ping`, settings, API-key security, structlog, 5 pytest tests,
  `.env.example`, `scripts/init-env.ps1` (already run, so `.env` exists), `git init` (staged, not committed).

- After the first restart, WSL2 still said "virtualization is not enabled". The features were
  Enabled, but the BCD `hypervisorlaunchtype` setting was unset and the `vmcompute` service was
  missing. Ran `bcdedit /set hypervisorlaunchtype auto` and re-ran the VMP enable → **restart #2 needed**.
  If it still fails: disable VirtualMachinePlatform, restart, re-enable it, restart again.

- **Real root cause:** the restarts were plain "Restart", which skips pending servicing. A
  cumulative update (KB5129195, build 26100.9457) was pending and the WSL/VMP feature installs
  were queued behind it, so their files (`vmcompute.exe`, `lxss.sys`) were never laid down.
  "Update and restart" fixed it. **Lesson: if a feature says Enabled but its files are missing,
  check for pending updates (`dism /online /get-packages` → "Install Pending").**
- Phase 1 verified: postgres, n8n and screener-api all healthy; `/health` → ok/db ok;
  `/auth/ping` 200 with key, 401 without; `n8n` + `screener` DBs exist with their own owners;
  n8n migrated 148 tables. Turned off uvicorn's access log (it duplicated our structured log).
- Note: the Windows time zone is set to Pacific Standard Time (the clock itself is correct).
  The containers use Asia/Karachi, so the project isn't affected.

### 2026-10-10: Gemini API key
- Created the key in AI Studio (project `ai-internship-screener`, free tier) and saved it in `.env`.
- Tested it: `gemini-2.5-*` returns 404 ("no longer available to new users").
  `gemini-3.8-flash`, `gemini-3.5-flash`, `gemini-3.5-flash-lite` and `gemini-3.1-flash-lite` work.
  → **Default model for Phase 2: `gemini-3.8-flash`.**

### 2026-10-10: Phase 2, the LangGraph Screening Decision Agent
- Phase 1 committed as `6aadc14` (local git only, no remote yet).
- Built: `app/agent/{state,prompts,nodes,graph,service}.py`, `app/llm.py` (Gemini/Claude/OpenAI
  switch, retry + fallback model), `app/audit.py` (`evaluations` table), `app/schemas.py`,
  `app/tools/calendar.py` (pure `find_free_slot` + `LocalScheduler`; Google comes in Phase 4),
  endpoints `/evaluate`, `/review/{thread_id}`, `/evaluations/{thread_id}`, `scripts/try-evaluate.ps1`.
- Graph: check_transcript → extract_answers → score ⇄ self_check → reject | request_review →
  human_review (interrupt) | shortlist. Plus an `incomplete` branch for short calls or no consent.
- Additions beyond the brief, chosen deliberately:
  - A `check_transcript` guard runs before any LLM call (call < 60 s or < 40 candidate words → incomplete).
  - No consent → incomplete. Asking for a human → `asked_for_human` flag.
  - Still low confidence after the one retry → human_review (flag `low_confidence`), so the AI never auto-decides when unsure.
  - A separate `request_review` node drafts the HR message *before* the interrupt (a node's updates are only checkpointed when it finishes).
  - Messages with facts (dates, links, scores) are templates; only the rejection text is LLM-drafted (with a template fallback).
  - `/evaluate` is idempotent per Vapi `call_id`, and resumes from the checkpoint after a crash.
  - Prompts treat the transcript as untrusted (prompt-injection guard).
- Verified:
  - 40 unit tests with a mocked LLM pass; ruff is clean.
  - Live Gemini on the 3 transcripts: strong 36/40 → shortlist, borderline 22–23/40 → human_review, weak 5–7/40 → reject.
  - Docker + Postgres: the borderline evaluation paused, **the API container was restarted**, then APPROVE resumed it from the checkpoint → Scheduled. Audit rows and checkpoints confirmed.
- Issues found and fixed:
  - `gemini-3.8-flash` returned "503 high demand" → added a fallback model (`gemini-3.5-flash`).
  - Multi-statement SQL fails with prepared statements → run one statement at a time.
  - ISO datetimes lose the "PKT" name → re-attach the zone when formatting.
  - PowerShell 5.1 `Get-Content` adds hidden properties to the JSON → read with `[IO.File]`.

### 2026-10-10: Phase 3, the Vapi voice interview
- Phase 2 committed as `8717037`. Checked the Vapi Web SDK 2.7.1 types (start(assistantId, overrides),
  variableValues, metadata, end-of-call report → `artifact.transcript`, `server.headers` for auth).
- Built:
  - `vapi/assistant-prompt.md` (voice system prompt), `vapi/assistant.json` (consent in `firstMessage`,
    google/gemini-3.5-flash, Vapi voice "Clara", deepgram nova-3, 420 s max, recording on, endCall tool), `vapi/README.md`.
  - `app/interview/`: `questions.py` (fixed questions per role keyword), `links.py` (Postgres `interview_links`
    table: random 32-character token, 72 h expiry, opened/started/evaluated timestamps, max 2 call starts),
    `routes.py` (`POST /interview-links`, `GET /candidates/{id}/interview-status`, `GET /interview/{token}`,
    `POST /interview/{token}/events`).
  - Templates `interview.html` (Vapi SDK via the jsDelivr ESM build, mic check, captions, timer) and `message.html`.
  - `/evaluate` now accepts `interview_token`: 403 if it belongs to another candidate, and marks the link
    completed (except for incomplete calls, so the link's second attempt stays available).
  - `scripts/vapi.py`: `sync` (assistant from repo files → Vapi API, writes VAPI_ASSISTANT_ID), `link`, `calls`,
    `evaluate --call` (does by hand what n8n will do).
- Security choice: the browser and Vapi metadata are untrusted. The token is verified against the DB, the public
  key is restricted in the Vapi dashboard, and the private key never reaches the container or the browser.
- Verified: 49 tests pass (9 new). On Docker: created a link, the page returns 503 "not configured" without
  Vapi keys, and the status endpoint and `interview_links` row are correct.

### 2026-10-11: Phase 3 real-call testing
- Created the Vapi account (5 credits) and the keys in `.env`. `vapi.py sync` created the assistant
  `c746333d-…` ("Internship Screener - Ayla").
- Vapi's API is behind Cloudflare, which blocks the `Python-urllib` User-Agent (error 1010) → `vapi.py` now sends its own.
- Calls 1 and 2 ended with `silence-timed-out` after 3 min and 95 s. Analysing the stereo recording
  (`artifact.presignedStereoUrl`; channel 0 = candidate) showed the candidate's speech at −45 to −75 dBFS
  with gaps of digital silence: a quiet built-in laptop mic plus speaker echo, with Chrome's default
  noise suppression and echo cancellation cutting the voice.
- Fixes:
  - Deepgram `en-IN` + keyterms + endpointing 300, `startSpeakingPlan.waitSeconds` 1.2, `silenceTimeoutSeconds` 40.
  - Vapi's smart denoising is off (it suppressed quiet speech).
  - The page opens the mic itself (echo cancellation on, noise suppression off, auto gain on) and passes the track via
    `new Vapi(key, undefined, undefined, { audioSource: track })`. Added a pre-call mic test meter and picker.
  - Vapi emits `error` on a normal server-side hangup → the page now waits for `call-end`.
- **Call 3: 288 s, `customer-ended-call`, $0.38, full transcript.** Ayla followed the script (consent, fixed
  questions, no hints, answered the FAQ only from the given facts, deferred an unknown question to HR).
  `vapi.py evaluate` → 19/40 (C6 T6 P1 M6, available, confidence 0.90) → **reject**. The link was marked completed.
- Note: 19/40 is one point under the human-review band. The candidate skipped one question and was
  auto-rejected. That's correct per the brief's rule, but worth an owner decision (see next steps).

- Vapi moved to the owner's **hr@example.com** account: new keys, `vapi.py sync` recreated the assistant
  (`2b225229-…`) from the repo files, and a new link page was verified. The old owner-account assistant is unused.

- **Fairness finding (call 4 on the new account, 220 s):** Deepgram misheard words ("computer science" →
  "the purpose science", "work culture" → "Walmart", mutable/immutable garbled). The scorer took them as the
  candidate's errors (technical 2/10 → auto-reject 11/40). Fix: the prompts now say it's ASR output; possible
  transcription errors lower **confidence**, not the score → human review. More keyterms. HR messages and
  the audit log carry a recording link (the Vapi dashboard call page; raw recording URLs are private). Re-run of the
  same call: confidence 0.60 twice → human_review + `low_confidence` + recording link. Commit `1487711`.

- Recording links: Vapi's dashboard has no per-call URL and raw recordings are private, so `/recordings/<call_id>`
  serves signed HMAC links that expire after 14 days and redirect to a fresh presigned audio URL (Vapi private key
  now in the container, server-side only). Verified live: audio/wav; a tampered link → 403. Commit `7f4c4ce`.

### 2026-10-11: Phase 4, Google Calendar
- OAuth (Desktop client) on **hr@example.com**, in the project `ai-internship-screener` (`<gcp-project-id>`),
  with no billing. Calendar API enabled, consent screen External/Testing, owner added as a test user.
  Scopes: `calendar.events` + `calendar.freebusy` only. Files: `secrets/google-oauth-client.json`, `secrets/google-token.json`
  (git-ignored, mounted read-only at /run/secrets).
- `GoogleCalendarScheduler`: free/busy → `find_free_slot` → `events.insert` with a hangoutsMeet `createRequest`
  (`conferenceDataVersion=1`). The event id is derived from the thread id (idempotent; 409 → fetch the existing event).
  Retries on 403/429/5xx, waits for a pending Meet link, and an asyncio lock prevents double booking. The API falls
  back to `LocalScheduler` without a token.
- Gotcha: `docker compose up -d` doesn't recreate an unchanged container, so a new secret file needs
  `docker compose restart screener-api` (the scheduler is chosen at startup).
- Verified live: the strong sample → shortlist → event Mon 12 Oct 10:00 PKT with a real Meet link; the same call_id again →
  same event (no duplicate); a 2nd candidate → 10:30 (real busy time respected). 63 tests.
- ⚠️ The consent screen is in **Testing** mode → Google expires the refresh token after 7 days. Publish the app
  (Audience → Publish app) to avoid re-running `scripts/google_auth.py` every week.
- Test events created: "Interview: Sara Khan (TEST)" 10:00 and "Interview: Ali Raza (TEST)" 10:30 on Mon 12 Oct.

### 2026-10-11: Phase 5 (in progress)
- A. Dev tunnel: a Cloudflare quick tunnel (`--profile tunnel`) → `caddy-dev` exposes ONLY `/interview/*`, `/recordings/*`,
  `/whatsapp/webhook`, `/health` and the n8n `/webhook/vapi-end-of-call`. `scripts/dev_tunnel.py` writes the URL into
  `.env` (PUBLIC_BASE_URL, N8N_WEBHOOK_URL), recreates the API and n8n, and re-syncs the Vapi webhook. Verified from the internet.
- B. `/whatsapp/webhook` in the API: GET verification, an HMAC check of X-Hub-Signature-256 on the raw body, HR-only
  APPROVE/REJECT parsing, dedupe, and background forwarding to n8n (`hr-review`, `whatsapp-inbound`). 69 tests.
- C. `scripts/n8n_workflows.py` builds and pushes 6 workflows via the n8n public API (exports in `n8n/workflows/`). WhatsApp is sent
  with the HTTP Request node → Graph API (`$env` token). Templates used: `screening_invite(name, role, link)`,
  `screening_update(name, text)`, `hr_alert(text)`. The Sheet tab is `Candidates`, with 2 extra columns `thread_id`, `flags`.
- Waiting on the owner: n8n owner account + N8N_API_KEY, the Meta app (test number, verified recipient), Google Sheet + Sheets/Gmail
  APIs enabled, then connecting the n8n Google credentials.

### 2026-10-11/12: WhatsApp blocked → email channel; ElevenLabs built; WhatsApp dropped
- The Meta app, permanent System User token, webhook (signature-verified, inbound "hi" received → n8n replied) and templates
  were all created. But WABA health = `can_send_message: BLOCKED`: 141006 (no payment method) + 141010 (business not verified).
  Error 131031 on delivery. Meta APIs can't fix these for a non-partner app; only the owner can add a card and verify.
- Added an **email channel** (`NOTIFY_CHANNELS`) + **one-click signed HR Approve/Reject links** (`/hr/review/...`, GET = confirm
  page, POST = decide). Built the **ElevenLabs WhatsApp calling** integration (`VOICE_PROVIDER=elevenlabs`, `/voice/whatsapp-call`,
  `/elevenlabs/post-call` with the SDK-identical signature check), but it needs the same Meta account → blocked.
- **Owner decision 2026-10-12: leave WhatsApp.** `.env`: `NOTIFY_CHANNELS=email`, `VOICE_PROVIDER=vapi`. All code stays (switchable).
- Free Cloudflare quick tunnels die every few hours → links in older emails break. Real fix: Phase 6 (own domain).

### 2026-10-12: Phase 6 deploy kit
- `docker-compose.prod.yml`: Caddy (prod profile) is the only public entry. The n8n editor binds to the server's 127.0.0.1:5678
  (SSH tunnel), `N8N_EDITOR_BASE_URL=http://localhost:5678/` so Google OAuth works through the tunnel, memory limits for t3.small.
- `Caddyfile` (prod): the same allow-list as dev + HSTS/nosniff headers. Caddy pinned to 2.11.7.
- `deploy/setup-ec2.sh` (Docker official repo, 2 GB swap, UFW 22/80/443, unattended-upgrades, AWS CLI, Asia/Karachi),
  `backup.sh` (pg_dump both DBs → S3 via IAM role, 7 local copies, S3 lifecycle 14 days), `restore.sh`,
  `export-local.ps1` (git archive + DB dumps + secrets + `.env.server` with production overrides), `deploy/README.md` (12 steps).
- Verified: prod compose config, `caddy validate`, ShellCheck (info-only), and a real dump → restore round trip into a fresh Postgres
  (6 workflows, 2 credentials, 11 evaluations, 9 links, 77 checkpoints, correct owners). Scripts are LF in git and on disk.
- Important: stop the local stack before the server starts (both would poll the same Sheet → double invites).

### 2026-10-13: Phase 6 deployed
- AWS account <aws-account-id> (free plan, $120 credits until 2027-01-25), root MFA (an authenticator app; the first QR secret was
  exposed in a screenshot → the owner re-did MFA with a new key). Region ap-south-1 (Mumbai).
- Resources: key pair `screener-key` (RSA, `~/.ssh/screener-key.pem`), S3 `screener-backups-muneeb` (private, lifecycle 30 days),
  IAM role `screener-ec2-role` + inline `backup-upload-only` (s3:PutObject on postgres/* only, verified: upload OK, list denied),
  SG `screener-sg` (22 from <your-home-ip>/32, 80/443 anywhere), EC2 `i-0acc359e579884299` t3.small Ubuntu 24.04 30 GiB gp3,
  Elastic IP **16.4.82.248**, DuckDNS **muneeb-screener.duckdns.org**.
- Migration: local n8n stopped (no double polling of the Sheet) → bundle (git archive + pg_dump + secrets + .env.server) →
  restore → stack up. Let's Encrypt cert issued by Caddy. 6 active workflows, 11 evaluations, Google Calendar scheduler and
  Gemini all OK on the server. Vapi webhook → https://muneeb-screener.duckdns.org/webhook/vapi-end-of-call (unsigned → 401).
  First backup is in S3; cron at 02:00 PKT.
- Fixes found while deploying: `.env` copied from Windows had CRLF; `source .env` breaks on values with spaces →
  backup.sh/restore.sh now read only the needed keys via `env_get`.
- If SSH stops working, the home IP probably changed → edit the SSH rule in `screener-sg` to "My IP".

### 2026-10-13: Phase 7, public repo + CI/CD
- Before publishing: scanned ALL git history. No keys/tokens were ever committed. Personal data (emails, phone, home IP,
  AWS/GCP/Meta ids) was scrubbed from every commit with `git filter-repo --replace-text` (backup bundle kept locally).
- `.github/workflows/ci.yml`: ruff + pytest (mocked LLM), Docker image build, compose dev/prod validation, Caddyfile
  validation, shellcheck, n8n-export freshness (made the generator deterministic: node ids from uuid5). Linted with actionlint.
- Deployment is **pull-based**: `deploy/auto-deploy.sh` (cron */5 on the server) deploys `origin/main` only when ALL GitHub
  check runs for that SHA succeeded, health-checks `https://DOMAIN/health`, rolls back on failure and remembers the bad SHA.
  No AWS keys in GitHub, SSH stays restricted. Deviation from the brief (ECR + SSH push): chosen for security and zero setup.
- README (diagrams, screenshots, highlights, security), `docs/DEMO.md` (video script + free recording tools), `docs/PORTFOLIO.md`
  (resume bullets + LinkedIn post), MIT license. Candidate-facing text says email instead of WhatsApp.

### 2026-10-14: v1.0.0 released — project complete
- Release https://github.com/Muneeb-akhtar/ai-internship-screener/releases/tag/v1.0.0. CI green on main; live site healthy.
- The owner's home IP changed → SSH is blocked by `screener-sg` (site + auto-deploy unaffected). To SSH: set the rule to "My IP".

### 2026-12-08: n8n Google credentials expired; project docs
- n8n's Google OAuth credentials (`Google Sheets (screener)`, `Gmail (screener)`) had expired, which caused
  2,000+ failed workflow runs until they were reconnected through the SSH-tunnelled editor on 2026-12-08.
  Root cause: the OAuth app is still in Testing mode (7-day refresh tokens). Fix steps: `docs/OPERATIONS.md`.
- Added `CLAUDE.md`, `docs/ARCHITECTURE.md` and `docs/OPERATIONS.md` so new sessions have the full picture.

### Next steps (optional, owner)
1. Owner records the 2–3 min demo video (docs/DEMO.md), uploads it unlisted → put the link in README.
2. Owner: Budget alert + optionally regenerate the DuckDNS token.
3. Open decision: near-threshold rejects → human review?
3. Owner decision: should near-threshold rejects (e.g. 17–19) or any skipped question go to human review?
2. Owner: rotate the Vapi private key (it was shared in chat).
3. Owner: publish the OAuth app (avoid the 7-day token expiry); delete the 2 TEST events if wanted.
4. Phase 5: n8n workflows + Meta WhatsApp Cloud API + public tunnel.

## Decisions made
- The repo root is `D:\AI Internship Screener` itself; the Compose project name is `ai-screener`.
- Dependencies are in `requirements.txt` / `requirements-dev.txt` (pinned); `pyproject.toml` holds tool config only.
- One Postgres server with two databases (least privilege per service).
- Dev ports bind to 127.0.0.1 only. The API's hot reload uses polling (`WATCHFILES_FORCE_POLLING`) because of Windows bind mounts.
- Secrets are hex strings from `init-env.ps1`. `N8N_ENCRYPTION_KEY` must never change.

## Spec summary (from the original brief)
**Flow:** HR adds candidates to a Google Sheet (columns: candidate_id, name, phone, email, role,
status, interview_link, call_time, score, ai_summary, decision, interview_datetime, meet_link,
updated_at) → n8n finds status "New" → WhatsApp invite via **Meta WhatsApp Cloud API** (not
Twilio) with a unique link → status "Invited" → candidate opens `/interview/{token}` (FastAPI page
using the **Vapi Web SDK** browser call, with candidate_id as metadata) → Vapi agent: discloses it
is an AI and that the call is recorded, asks for consent, then 4–5 entry-level questions
(communication, technical, problem solving, motivation, availability) → Vapi end-of-call report →
n8n webhook → `POST /evaluate` → status "Called".

**LangGraph agent:** `extract_answers` → `score` (Pydantic structured output: communication,
technical, problem_solving, motivation 0–10 each; available bool; confidence 0–1; reasoning) →
`self_check` (if confidence < 0.7, re-score once) → route on the total out of 40: not available or
< 20 → `reject`; 20–27 → `human_review` (`interrupt()`, HR replies APPROVE/REJECT, n8n calls
`POST /review/{thread_id}`); ≥ 28 → `shortlist` (find the next free 30-minute slot on working
days, 10:00–17:00 Asia/Karachi, within the next 5 working days; create a Calendar event with a
Meet link; draft messages). Postgres checkpointer. Returns decision, scores, summary, datetime,
meet link and messages.

**n8n:** update the Sheet; send WhatsApp + email to the candidate and HR (HR's copy includes the
AI summary and scores); send rejection messages.
**Edge cases:** if the link isn't opened, send one reminder after 24h; if the call is dropped or
too short, mark it "Incomplete" and send a new link once; if the candidate asks for a human,
flag it for HR.
**Principle:** the AI only shortlists. HR decides. Every candidate gets the same questions and
rubric, and everything is logged.

**Stack:** Vapi, Meta WhatsApp Cloud API, n8n (Docker), Python 3.12 / FastAPI / LangGraph /
LangChain / Pydantic, Gemini by default (switchable to Claude/OpenAI via env), Postgres 16,
Caddy, LangSmith (optional), Docker Compose on AWS EC2 Ubuntu 24.04 + DuckDNS, GitHub Actions →
ECR → SSH deploy.

**Rules:** no secrets in git; shared-secret header on every endpoint; verify Meta signatures;
type hints, Pydantic, structured logging, retries for external APIs; simple, commented code that
explains concepts; PowerShell commands; ask before anything that costs money or needs the
owner's accounts.
