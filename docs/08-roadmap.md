# MindEase — Implementation Roadmap (Task 10) — DRAFT v0.1

Assumptions: 8–9 hours/week, solo developer with Claude writing and explaining code, free tools, hosted LLM, private prototype only. **Durations are planning estimates, not measurements.** Add 20–30% buffer. A milestone is "done" only when its check passes and the result is recorded in `docs/PROGRESS.md`.

## How each milestone works
1. I explain the goal and the files involved.
2. I write the code and tests; you read it and ask questions.
3. We run the check together. Pass or fail is recorded honestly.
4. We commit and push. You can explain what you built in two sentences before we move on (learning checkpoint).

## Gates (things that block later work)
| Gate | Blocks | Owner |
|---|---|---|
| G1: LLM provider chosen after privacy comparison (D3) | M8 | You decide, I research |
| G2: Architecture decisions approved (D4a, D4b, D8, D11–D14) | M1 | You |
| G3: Clinical reviewer identified | Any use of safety content with other people | You (university) |
| G4: Ethics route confirmed | Any testing with other people | You (university) |
| G5: Mascot rights confirmed | Making the repo public | You |

## Milestones
Estimated weeks at 8–9 hours/week.

| # | Milestone | What exists at the end | Check (how we verify) | Weeks |
|---|---|---|---|---|
| M0 | Environment check | Python/Node working in the cloud session; Postgres runs (or a documented fallback) | Hello-world API responds; DB connects | 0.5 |
| M1 | Backend skeleton | FastAPI app, config, health endpoint, error handling, test setup, CI on GitHub | `pytest` passes; CI green | 1 |
| M2 | Database and migrations | SQLAlchemy models + first Alembic migration for users, preferences, sessions, consents | Migration up/down works; repository isolation test (user A can't read user B) | 1.5 |
| M3 | Authentication | Register, login, logout, password reset (console email), rate limiting, cookie sessions | Tests for wrong password, expired session, reuse of reset token, brute-force limit | 2 |
| M4 | Frontend skeleton | React + TS + Tailwind + shadcn, tokens from the design system, routes for welcome/auth/onboarding/home | Component tests; keyboard-only walkthrough; matches prototype visually | 2 |
| M5 | Connect front and back | Sign-up to home flow works end to end | End-to-end test (Playwright) of register → onboarding → home | 1 |
| M6 | Conversation data layer | Conversations/messages tables, history setting, retention job, field encryption | Encrypt/decrypt round-trip; tamper test; retention job with a fake clock | 1.5 |
| M7 | Chat UI + streaming (with a fake LLM) | Chat screen, streaming, stop, retry, edit, offline handling against a stub provider | Component + e2e tests; no real LLM needed yet | 2 |
| M8 | Real LLM adapter | Provider interface, one adapter, prompt templates per mode, error handling, cost log | Contract tests with a mocked provider; one manual smoke test with synthetic text only | 1.5 |
| M9 | Dataset v0 (intent) | Labelling guide, ~800–1,000 synthetic/hand-written examples, train/val/test split by source, duplicate check | Inter-annotator agreement with at least one other labeller on a sample; leakage checks | 2 |
| M10 | Intent classifier | TF-IDF + logistic regression baseline with abstention | Precision/recall/macro-F1, confusion matrix, ambiguous-input slice, all saved with the commit hash | 1.5 |
| M11 | Emotion signals | Multi-label dataset v0 + baseline, calibration, abstention | Per-label metrics, micro/macro F1, calibration plot; limitations documented | 2 |
| M12 | Safety screen v0 | Rules + classifier, fail-safe behaviour, Safety Support screen with static content (flagged unreviewed) | False-negative and false-positive tests on a curated set; "kill the classifier" test passes | 2 |
| M13 | Strategy selector | Decision table + rules; explicit preferences override predictions | Unit tests over every table row; property tests | 1 |
| M14 | Context and memory | Short-term window, summaries, memory proposals/approval/edit/delete, memory events | Test: no approved memory without consent event; delete really deletes | 2.5 |
| M15 | Response validator | Rules for advice-in-Listen, generic reassurance, repetition, privacy leaks | Test suite of good/bad replies; regeneration fallback | 1.5 |
| M16 | Privacy dashboard | Data-flow view from `provider_calls`, export, account deletion with grace period | Export contents match DB; deletion test removes all rows | 1.5 |
| M17 | Evaluation harness | Scenario set, B0–B3 systems, metrics, one-command report | Reproducible: same seed gives same numbers; results labelled "automated, not clinical" | 2 |
| M18 | Remaining screens + polish | Settings, tools, support, feedback; accessibility pass | axe/lighthouse reports; manual screen-reader pass | 2 |
| M19 | Security pass | Dependency audit, auth review, injection/CSRF tests, secrets scan | Findings list with fixes; no secrets in git history | 1 |
| M20 | Docker + deployment dry run | Docker Compose; deploy to a private environment | Fresh clone → `docker compose up` works | 1 |
| M21 | Portfolio package | README, architecture diagram, screenshots, demo video, technical and evaluation reports, resume bullets | Another person can run it from the README | 2 |

**Total: the milestone estimates sum to 35 weeks** (checked by script) at 8-9 hours/week, which is about 8 months. With the 20-30% buffer for debugging and learning, plan for **roughly 42-45 weeks (about 10 months)**. If you can double your weekly hours, about 5 months. Voice (not included) would add about 3 weeks. My earlier estimate of 5-7 months was too optimistic; use this one.

## Cut lines if time runs short
Keep, in this order, so there is always a coherent project:
1. M0–M8 (working, private chat app).
2. M9–M13 and M17 (the custom AI/ML core and evaluation). This is the portfolio centrepiece.
3. M14–M16 (memory and privacy).
4. M18–M21.
Drop first if needed: the emotion-signal classifier (M11), the grounding tools, the transformer experiment.

## First four milestones in detail (what you'll see next)
**M0 (first session):** I check Python, Node, Postgres in the cloud session. You see the versions and a "hello" endpoint response. If Postgres can't run, I propose a fallback before changing anything.
**M1:** folders from the architecture document, a `/health` endpoint, a first test, a GitHub Actions workflow. You see `pytest` pass and a green check on GitHub.
**M2:** the first models and a migration. You see the SQL Alembic generates and a test proving one user can't read another's data.
**M3:** login and registration. You see cookie behaviour in the browser, then tests that try to break it.

## Learning checkpoints
After M3: explain how password hashing and sessions work. After M10: explain precision vs recall vs macro-F1 and why accuracy alone misleads. After M12: explain why safety can't depend on the LLM. After M17: explain what B0 vs B3 results do and don't prove.

## Risks to the schedule
Dataset building (M9, M11) is the most underestimated part. Clinical-review and ethics gates may stall anything involving other people. Environment limits (network allow-list, session expiry) may cost time. Learning time is real: some weeks will go mostly on understanding, not on new features.

## Needs from you before M0
Approve or change the Task 9 decisions (G2). Everything else can start without you.
