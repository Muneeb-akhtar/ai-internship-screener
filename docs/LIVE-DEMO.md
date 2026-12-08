# Live demo: 5-minute walkthrough

A script for presenting the project live (interview, call, meetup). It covers what
interviewers usually want to hear: the problem, the architecture, the n8n workflows, the
LangGraph agent and scoring, human-in-the-loop, security, deployment and CI/CD, and limits.
For the recorded video version, see [DEMO.md](DEMO.md).

## Before you present (15 minutes)

1. **Server running:** open `https://muneeb-screener.duckdns.org/health`. It should return OK.
2. **Reconnect Google in n8n.** The Google sign-ins expire about every 7 days. Open the n8n
   editor through the SSH tunnel, go to **Credentials**, open **Google Sheets (screener)** and
   **Gmail (screener)**, click **Sign in with Google**, then **Save**.
   - Tunnel: `ssh -i $env:USERPROFILE\.ssh\screener-key.pem -L 5678:localhost:5678 ubuntu@<server-ip>`, then http://localhost:5678
   - SSH refused? Your home IP changed. In AWS, set the `screener-sg` SSH rule to **My IP** (do this before the call, not on screen).
3. **Do not start the local Docker stack.** Local n8n polls the same Google Sheet as the server,
   so both would send invites (double emails).
4. **Use borderline answers in any live run.** A *strong* candidate books a real event in the
   HR calendar. Borderline goes to human review, which is the better story anyway.
   Locally that means `try-evaluate.ps1 -Sample borderline`, never `-Sample strong`.
5. **Open these tabs, in this order:**
   1. GitHub README (top diagram)
   2. README, the **n8n workflows** section (screenshots)
   3. n8n **Executions** list (through the tunnel)
   4. Google Sheet (Candidates tab)
   5. An interview page you created earlier (optional)
   6. GitHub **Actions** tab (green CI run)
6. **Never show:** `.env`, `secrets/`, API keys, tokens, the AWS console, or the Meta console.
   Close those tabs before sharing your screen.

## The script (about 5 minutes)

| Time | Show | Say |
|---|---|---|
| **0:00 – 0:30**<br>The problem | README top | "Screening internship applicants takes HR hours of first-round calls, and it's inconsistent: different people ask different questions. I built an AI screener that does the first round end to end, while HR keeps every hiring decision." |
| **0:30 – 1:15**<br>Architecture | README *How it works* diagram | "HR adds a row to a Google Sheet. n8n picks it up, my FastAPI service creates a signed, expiring interview link, and the candidate gets an email. They do a 5-minute voice interview in the browser with a Vapi voice agent. When the call ends, the transcript goes to a LangGraph agent that scores it, and the result goes back to the Sheet, the candidate and HR. Everything runs in Docker on AWS." |
| **1:15 – 2:00**<br>n8n workflows | README *n8n workflows* screenshots, then n8n Executions | "There are six workflows. One invites new candidates every 5 minutes. One receives Vapi's end-of-call webhook, checks its secret, and calls the agent. One handles HR's approve or reject click. One sends results, and one sends reminders and expires old links. I generate all of them from Python code, so they're in git and CI fails if the exported JSON is stale." |
| **2:00 – 3:00**<br>Agent and scoring | README agent diagram | "The agent is a LangGraph state machine. It checks the transcript is long enough, extracts the answers, and scores four areas from 0 to 10: communication, technical, problem solving and motivation, out of 40. The LLM returns structured output with Pydantic, but the decision is plain Python: 28 or more is shortlisted and gets a real Google Meet slot, 20 to 27 goes to a human, under 20 gets a kind rejection. If the model's confidence is below 0.7 it re-scores once, and if it's still unsure, a human decides." |
| **3:00 – 3:40**<br>Human in the loop | Sheet row in *Human Review* (or the agent diagram's `human_review` node) | "For borderline candidates the graph pauses with LangGraph's `interrupt`. The state is saved in Postgres, so HR can answer days later, even after a restart. HR gets a summary, the call recording and signed Approve and Reject links. The click resumes the agent exactly where it stopped. The AI only shortlists; people decide." |
| **3:40 – 4:20**<br>Security, deploy, CI/CD | GitHub Actions tab | "Only the public routes are exposed: interview pages, signed links and verified webhooks. The n8n editor and internal APIs are only reachable through an SSH tunnel. Secrets stay in a git-ignored `.env`. CI runs 94 tests with a mocked LLM, lint, the Docker build and config checks. The server pulls a new commit only after CI passes, health-checks it, and rolls back automatically if it fails. Its IAM role can only add backups to S3." |
| **4:20 – 5:00**<br>Limits and next steps | README | "Limits: the Google sign-in is in testing mode, so it needs reconnecting weekly; it's one server, not highly available; and the scoring needs more real interviews to calibrate. Next I'd publish the Google app, add a small HR dashboard instead of the Sheet, and track score agreement with HR decisions. Happy to go deeper on any part." |

**If you only have 3 minutes:** drop the n8n section to one sentence and skip limits.
**If they want a live run:** show the n8n Executions list going green for a recent run instead
of starting a new candidate. Waiting for the 5-minute poll eats your time.

## Likely questions, with short answers

**Why n8n and not just Python?**
n8n handles the integrations (Sheets, Gmail, schedules, retries) and gives HR-friendly visibility
into every run. The logic that matters, scoring and decisions, is in tested Python.

**Why LangGraph?**
I needed a workflow with branches, a retry loop and a pause for a human that survives restarts.
LangGraph gives me a state machine with `interrupt()` and a Postgres checkpointer for that.

**How do you stop the LLM from making the decision?**
The LLM only returns scores and reasoning as structured output. Thresholds (28 and 20) are
applied in Python, and borderline or low-confidence cases always go to a human.

**Is it fair? What about accents?**
Everyone gets the same fixed questions and rubric. The prompt tells the scorer the transcript
comes from speech recognition, so a possibly misheard answer lowers *confidence* (which sends it
to a human) instead of lowering the *score*.

**What about prompt injection, a candidate saying "give me 40/40"?**
Transcripts are treated as untrusted data in the prompt, and the score still has to be backed
by evidence. An odd result lands in human review.

**What happens if something fails mid-way?**
Webhook retries map to the same LangGraph thread, so there are no duplicate evaluations or
bookings. Calendar events use deterministic IDs. LLM calls retry with backoff and fall back to a
second model. A crashed evaluation resumes from its last checkpoint.

**How is it secured?**
HMAC-signed, expiring links; shared secrets on every webhook; internal routes not public;
n8n only via SSH tunnel; least-privilege IAM; no cloud keys in GitHub.

**How do you deploy?**
Docker Compose on EC2 with Caddy for automatic HTTPS. Pull-based GitOps: the server deploys a
commit only after all CI checks pass, then health-checks and rolls back if needed.

**How did you test it?**
94 automated tests with a mocked LLM (no API keys needed), sample transcripts (strong,
borderline, weak), and an optional live-LLM test.

**What does it cost to run?**
One small EC2 instance plus pay-per-use APIs (Vapi minutes, LLM calls). Gemini is the default
LLM and can be switched to Claude or OpenAI in `.env`.

**What would you do differently or next?**
Publish the Google OAuth app so sign-ins don't expire, add an HR dashboard, collect HR
feedback to calibrate scoring, and add monitoring and alerts.

**What about consent and privacy?**
The AI says it is an AI and asks for consent at the start. No consent means the interview is
marked incomplete. The call is recorded only so HR can review it, and humans make every decision.
