# MindEase — System Architecture — DRAFT v0.1

Nothing here is built or tested yet. Items marked **[Decision]** need your approval. Items marked **[To verify]** are assumptions I haven't checked in this environment.

## 1. Principles
1. **Modular monolith.** One FastAPI app, clear internal modules, one database. No microservices.
2. **Safety is not the LLM.** Safety screening runs first, in plain code, and can end the request before any LLM call.
3. **The LLM sees only what we choose to send.** It never touches the database. A single "context builder" decides what goes out.
4. **Every stage is replaceable and testable.** Classifiers, strategy selector and LLM provider sit behind small interfaces so they can be swapped and evaluated (the B0–B3 ablation depends on this).
5. **Constraints:** solo developer, free tools, 8 GB laptop with no GPU (so build and test in the cloud session, repo on GitHub), hosted LLM, small classical ML models locally.

## 2. High-level diagram
```
 Browser (React + TypeScript + Tailwind, shadcn/ui)
        │  HTTPS, cookie session
        ▼
 ┌──────────────────────── FastAPI app (modular monolith) ────────────────────────┐
 │ api/ (routers)  →  services/  →  repositories/ (SQLAlchemy)  →  PostgreSQL     │
 │                                                                                 │
 │ Conversation pipeline (services/chat):                                          │
 │  1 validate → 2 SAFETY SCREEN → 3 intent → 4 emotion signals → 5 preferences    │
 │  → 6 context retrieval → 7 strategy selection → 8 LLM provider call             │
 │  → 9 response validation → 10 stream to user → 11 memory proposal (optional)    │
 └───────────────┬─────────────────────────────────────────────────────────────────┘
                 │ HTTPS (only the context-builder output leaves)
                 ▼
          External LLM provider (abstraction; provider not yet chosen)
```

## 3. Backend modules (folder layout proposal)
```
backend/app/
  main.py            app factory, middleware, error handlers
  core/              config, security, logging, rate limiting, crypto helpers
  auth/              register, login, logout, password reset, sessions
  users/             profile, preferences (style, length, advice preference)
  conversations/     conversations + messages (CRUD, retention)
  chat/              pipeline orchestrator (the only place stages are wired together)
  safety/            screening (rules + classifier), routing result, safety events
  nlp/               preprocessing, intent classifier, emotion-signal classifier, model loading
  strategy/          strategy selector (decision table + rules)
  context/           short-term window, summarisation, retrieval, context builder
  llm/               provider interface, adapters, prompt templates, streaming
  validation/        response validator (advice-in-Listen, generic reassurance, repetition)
  memory/            proposals, approval, edit, delete, memory events
  privacy/           export, deletion, retention jobs, consent records, data-flow log
  resources/         support-resource records (verified, dated)
  feedback/          feedback capture
  evaluation/        offline harness, datasets, metrics (not used at runtime)
ml/                  training scripts, datasets, notebooks, saved models (versioned)
```
Rule: modules call each other only through their service interface; routers never touch the database directly.

## 4. The conversation pipeline in detail
| # | Stage | Input → Output | Failure behaviour |
|---|---|---|---|
| 1 | Input validation | raw text → cleaned text; length limit, encoding | Reject with a friendly error; nothing stored |
| 2 | **Safety screen** | cleaned text (+ last few turns) → `SafetyResult{level: none/ambiguous/high, reasons, confidence}` | **Fail-safe:** if the screen errors, treat as `ambiguous` and show a gentle check-in, not silence |
| 3 | Intent classifier | text → class + confidence, or `abstain` | Abstain → `ambiguous` |
| 4 | Emotion signals | text → per-label scores, thresholded; `abstain` allowed | Internal only; never shown as a diagnosis |
| 5 | Preferences | user + conversation settings, plus explicit commands in this message ("just listen") | Explicit command beats classifier |
| 6 | Context | last N turns + conversation summary + approved memories relevant to this turn | Budgeted by tokens; excludes anything not approved |
| 7 | Strategy | `(intent, signals, preferences, safety)` → `listen / reflect / guide / ground / casual / human_support` | Deterministic and unit-tested |
| 8 | LLM call | system prompt (strategy-specific) + context → streamed text | Timeout and retry once; then a graceful message; message preserved |
| 9 | Response validation | draft → pass / regenerate once / fall back to a safe template | If it still fails, send a short neutral reply; log the rule that failed (no content) |
| 10 | Stream out | tokens → browser | User can stop; partial text is saved only if history is on |
| 11 | Memory proposal | only if an explicit, memory-worthy statement and memory is on → proposal shown to user | Nothing saved without approval |

**High safety level:** stages 7–8 are skipped; the user gets the Safety Support screen content (static, versioned, marked unreviewed until reviewed). The LLM may *not* write safety content.

## 5. What leaves the MindEase backend (to be shown in the Privacy dashboard)
Sent to the LLM provider: the system prompt, the current message, a limited window of recent messages, an optional conversation summary, and approved memories relevant to this turn.
**Never sent:** email, password hash, user id, IP, other conversations, unapproved memories, safety-event records.
Open question **[Decision D3]:** which provider, and whether the summary step also calls the provider (it would, and must be disclosed).
A `provider_calls` log records, per call: time, provider, model, token counts, which context categories were included, but **not** message text. The Privacy page reads from this log.

## 6. Authentication and sessions
- Email + password; **argon2id** hashing. Minimum 10 characters. Breached-password check is a later option.
- **[Decision D4a]** Server-side sessions with an HttpOnly, Secure, SameSite=Lax cookie (session id stored hashed in the DB), rather than JWTs in local storage. Reason: easy revocation and logout, not readable by page scripts. Trade-off: a DB lookup per request.
- CSRF protection for state-changing requests; rate limiting on login, register, reset and chat endpoints.
- Password reset: single-use, short-lived token, hashed in DB. Needs an email sender: **[Decision]** use a free transactional email tier or console-logged emails in the prototype. Not decided.
- Age: 18+ self-declaration recorded as a consent record.

## 7. Encryption and secrets
- In transit: HTTPS everywhere. At rest: managed-database disk encryption (provider-dependent **[To verify]**).
- **[Decision D8]** Application-level encryption of message bodies, memory text and summaries using AES-GCM with a key held outside the database (environment/secret manager). Consequences: leaked DB dumps don't expose text; you can't search text in SQL (acceptable); key loss means data loss; rotation needs a plan.
- Secrets: environment variables locally; platform secret store when deployed. Never committed. `.env` in `.gitignore` from day one.
- Not promised: "complete privacy". The app is honest that the provider receives message text.

## 8. Logging, monitoring, errors
- Structured logs with request id, route, status, latency, error class. **Never** message text, emails or tokens.
- Error responses are generic; details go to logs only.
- Cost monitor: tokens and estimated cost per conversation from `provider_calls`.

## 9. Deployment shape (for later, Phase 11)
Docker Compose: `backend`, `frontend` (static build), `postgres`. Hosting not chosen **[Decision D5]**. Prototype stays private.

## 10. Technology choices and why
| Choice | Why | Alternative considered |
|---|---|---|
| FastAPI + Pydantic | Typed, async streaming, automatic docs, popular in ML | Django (heavier), Flask (less structure) |
| SQLAlchemy + Alembic | Standard ORM and migrations | Raw SQL (more error-prone) |
| PostgreSQL | Relational integrity, row-level features, JSONB | SQLite for dev only **[To verify]** whether Postgres runs smoothly in the cloud session |
| scikit-learn | TF-IDF + LR baseline is light, interpretable | Transformers later as an experiment, not a dependency of the MVP |
| React + TS + Tailwind + shadcn/ui | Accessible primitives, matches the design tokens | Plain HTML (current prototype) |
| Server-sent events for streaming | Simple one-way streaming | WebSockets (more complex than needed) |

## 11. Risks specific to the architecture
- A fail-open safety stage would be the worst bug. Mitigation: fail-safe default, tests that kill the classifier and assert a safe path.
- Prompt injection from user text attempting to override strategy rules. Mitigation: strategy and rules live in the system prompt and validator, user text is only data; validator is independent.
- Latency from running classifiers plus an LLM. Mitigation: classical models run in milliseconds; measure before optimising.
- Cost spikes. Mitigation: per-user rate limit, max tokens, small model for summaries.

## 12. Decisions
| ID | Decision | My recommendation |
|---|---|---|
| D3 | LLM provider | Compare 3 providers on privacy terms next, then you choose |
| D4a | Cookie sessions instead of JWT | **Kept as proposed** (developer did not object; asked instead for an explicit storage-consent question, see D15) |
| D4b | Password reset email | **Developer chose a free email-sending service.** A third party will receive users' email addresses and the reset link. Provider not chosen yet: compare data handling (retention, location, logging of content, subprocessors) first. Emails used only for account and reset messages, never marketing. Must be listed on the Privacy page. Until a provider is approved, development uses console-logged links |
| D8 | Application-level encryption of text fields | **Approved** |
| D5 | Hosting | Defer |
| D11 | Where a conversation lives when history is off | **Approved:** only in the browser tab; nothing stored on the server. The UI must say reloading loses it |
| D15 | First-run storage consent | **Added at developer's request:** onboarding asks "Save my conversations?" with Not now as the default; the answer is stored as a consent record (`history`) and can be changed in Privacy |
