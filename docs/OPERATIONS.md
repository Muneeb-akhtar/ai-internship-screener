# Operations runbook

Short, practical notes for running and fixing the live system. Architecture is in
[ARCHITECTURE.md](ARCHITECTURE.md); first-time server setup is in [deploy/README.md](../deploy/README.md).

## Quick facts

| What | Where |
|---|---|
| Live site | `https://muneeb-screener.duckdns.org` (health: `/health`) |
| Server | AWS EC2 t3.small, `ap-south-1` (Mumbai), Elastic IP `16.4.82.248`, user `ubuntu` |
| App directory | `/opt/screener` (git checkout of `main`, plus git-ignored `.env`, `secrets/`, `backups/`) |
| SSH key (owner's PC) | `~/.ssh/screener-key.pem` |
| Security group | `screener-sg` (SSH 22 from the owner's IP only) |
| Google Sheet id | `GOOGLE_SHEET_ID` in `/opt/screener/.env` (tab `Candidates`) |
| n8n credentials | `Google Sheets (screener)`, `Gmail (screener)` |
| Deploy log | `/opt/screener/backups/deploy.log` · Backup log: `/opt/screener/backups/backup.log` |
| Backups | S3 bucket `screener-backups-muneeb`, prefix `postgres/`, nightly 02:00 PKT |

Never paste secret values (keys, tokens, passwords) into docs, tickets or chat.

## Connect to the server

```powershell
ssh -i ~/.ssh/screener-key.pem ubuntu@16.4.82.248
```

**SSH times out?** The home IP probably changed. AWS console → EC2 → Security groups →
`screener-sg` → Edit inbound rules → SSH rule source = **My IP** → Save. The site and
auto-deploy keep working while SSH is blocked.

## Open the n8n editor (SSH tunnel only)

```powershell
ssh -i ~/.ssh/screener-key.pem -L 5678:localhost:5678 ubuntu@16.4.82.248
```

Keep that window open and browse **http://localhost:5678**. This is the server's n8n (not a local
one). The editor is never exposed publicly. Stop any local n8n first, or port 5678 will clash.

## Everyday commands (on the server)

```bash
cd /opt/screener
C="docker compose -f docker-compose.yml -f docker-compose.prod.yml --profile prod"
$C ps                         # everything should be healthy
$C logs -f --tail 100 screener-api
$C logs -f --tail 100 n8n
$C restart screener-api       # e.g. after replacing a file in secrets/
tail -n 50 backups/deploy.log
grep -E '^GOOGLE_SHEET_ID=' .env   # which Sheet the server uses (prints the id, which is not a secret key)
```

Deploying code: push or merge to `main`. Within ~5 minutes of CI going green the server deploys,
health-checks and rolls back on failure. A rolled-back commit is skipped until a newer commit arrives.

## Incident: Google credentials expired in n8n

**Symptom:** many failed executions in n8n (Executions list), new candidates stay `New`, no emails go out.
Workflow 1 runs every 5 minutes and workflow 6 hourly, so an expired Google token piles up failures fast.
On 2026-12-08 this had produced **2,000+ failed runs** before it was fixed.

**Fix:**
1. Open the n8n editor through the SSH tunnel (above).
2. Overview → **Credentials** → open **`Google Sheets (screener)`** → **Reconnect / Sign in with Google**
   using the HR Google account → Save. Repeat for **`Gmail (screener)`**.
3. Open workflow **1 - Invite new candidates** → *Execute workflow* once and check it succeeds.
4. Check the Sheet: `New` rows should move to `Invited` within 5 minutes.

**Why it happens:** the Google OAuth app is in **Testing** mode, where Google expires refresh tokens
after 7 days. Publishing the app (Google Cloud console → Google Auth Platform → Audience →
**Publish app**) stops the weekly expiry. The API's Calendar token (`secrets/google-token.json`) has
the same cause; refresh it with `scripts/google_auth.py` on the PC, copy it to `/opt/screener/secrets/`
and `restart screener-api`. Check it with `python scripts/google_auth.py --check`.

## Incident: double invites

**Cause:** a local n8n with active workflows and the server's n8n both poll the same Sheet.
**Rule:** when working locally, start only the API and database:

```powershell
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build postgres screener-api
```

If a local n8n is running, stop it: `docker compose -f docker-compose.yml -f docker-compose.dev.yml stop n8n`.

## Testing safely

- `.\scripts\try-evaluate.ps1 -Sample borderline` or `-Sample weak`: safe, no booking.
- `.\scripts\try-evaluate.ps1 -Sample strong`: **books a real Google Calendar event** with a Meet link
  in HR's calendar when the Google token is present. Delete the test event afterwards.
- `pytest -q` in `screener-api/` uses a mocked LLM and touches nothing external.

## Other checks

| Problem | Check |
|---|---|
| Site down | `Invoke-RestMethod https://muneeb-screener.duckdns.org/health`; on the server `$C ps` and API logs. If the instance was stopped, start it in EC2 (IP and domain stay the same) |
| Candidate finished the call but nothing happened | n8n Executions for workflow 2; Vapi webhook URL must be `https://<domain>/webhook/vapi-end-of-call` (`python3 scripts/vapi.py sync` on the server resets it) |
| HR clicked Approve, nothing happened | Workflow 3 executions; link older than 7 days; a 409 means the candidate was already decided |
| Row shows `Error` | The `/evaluate` call failed; see workflow 2 execution and API logs, then re-run with `scripts/vapi.py evaluate --call <call_id>` |
| Deploy not happening | `backups/deploy.log`: CI not finished, CI failed, or commit was rolled back |
| Backup missing | `backups/backup.log`; the IAM role can only `PutObject` under `postgres/` |

## Restore from backup

Download the dumps from S3 (console), copy them to the server, then:

```bash
cd /opt/screener && bash deploy/restore.sh <n8n.dump> <screener.dump>
```

`N8N_ENCRYPTION_KEY` in `.env` must be the original value, or restored n8n credentials can't be decrypted.

## Saving money

EC2 → instance → **Instance state → Stop** when not demoing. Start it later; Docker brings everything
back up. A budget alert in AWS Budgets warns about any spend.
