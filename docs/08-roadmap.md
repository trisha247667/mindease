# MindEase — Implementation Roadmap — DRAFT v0.1

Assumptions: solo developer with Claude writing and explaining code, free tools, hosted LLM, private prototype only. **No time estimates are given**; progress is tracked by milestone, not by calendar. A milestone is "done" only when its check passes and the result is recorded in `docs/PROGRESS.md`.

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

## How the design prototype is prepared, part by part
This describes how `prototype/index.html` was actually built, so the same method carries into the React version. It is a single file: HTML, CSS and JavaScript, no backend.

| Part | What is done | How it is checked |
|---|---|---|
| 1. Design tokens | Colours, type, spacing, radii and shadows are defined once as CSS variables (`:root`), taken from `docs/05-design-system.md` | Text/background contrast ratios computed with a script (WCAG formula); any pair under 4.5 for body text is rejected (the light sage failed and was replaced) |
| 2. Brand assets | The supplied mascot art is cropped to the character, its background is made transparent (flood-fill from the edges), and a small head crop is made for avatars; images are embedded in the file as data so it works alone | Previewed on dark and peach backgrounds to spot halos or leftover specks; tested opening the file alone in an empty folder |
| 3. Icons | One consistent line-icon set drawn as inline SVG paths, one helper function to render any icon | Visual check at 14–22px |
| 4. App shell and navigation | A hash-based router (`#/home`, `#/chat`…); desktop side rail and mobile bottom bar from the same list; an always-visible "Need support now?" link | Click through every nav item on desktop and mobile widths |
| 5. Screens, in order | Welcome → sign-up/login → onboarding (3 steps) → home → chat → tools → support → memory → privacy → settings. Each screen is a function that returns markup from shared components (button, chip, card, icon box, switch) | Screenshot of each screen, read by eye for overlap, clipping and hierarchy |
| 6. Interactions | A small `state` object (style, mode, memory on/off, history, messages). Scripted replies by mode and by phrases like "just listen"; memory proposal with Save/Not now/Don't ask again; retry, edit and stop; a demo toggle that simulates a network failure; a demo phrase that shows the safety panel layout | Playwright script drives real clicks and asserts outcomes (mode changes, memory saved and deleted, failed message retried, edit restores text, Stop appears only while generating) |
| 7. Responsive behaviour | One breakpoint set (860/760px) switches layouts; touch targets at least 44px | Screenshots at 1280px and 390px wide |
| 8. Accessibility basics | Semantic buttons/links, visible focus ring, labels on inputs, `aria-live` for new messages, `role="switch"` toggles, reduced-motion support | Keyboard-only pass and automated checks still to do; **screen-reader testing not yet done** |
| 9. Verification and bug-finding | Three test scripts (flows, retry/edit/stop, starters/switches) plus reading screenshots myself | Real bugs found this way and fixed: always-visible Stop button, badge covering the mobile tab bar, mascot sitting in a visible box, a cut-off heart, a leftover speck, a lonely fifth card |
| 10. Documentation | Every visual change is recorded in the design-system doc with the reason; the progress log is updated | Reviewable in git history |

**What it does not prove:** that real people find it usable, that the copy feels right, or that it is accessible. It is a design reference, not a tested product.

**How it carries into the real build (M4–M7, M18):** tokens become Tailwind theme values; components become React components with tests; the scripted-reply function is replaced by calls to the backend; the Playwright flows become end-to-end tests; the screenshot review becomes a visual checklist per screen. Each real screen is only "done" when it matches the prototype, passes its tests and has been tried with the keyboard alone.

## Milestones
| # | Milestone | What exists at the end | Check (how we verify) |
|---|---|---|---|
| M0 | Environment check | Python/Node working in the cloud session; Postgres runs (or a documented fallback) | Hello-world API responds; DB connects |
| M1 | Backend skeleton | FastAPI app, config, health endpoint, error handling, test setup, CI on GitHub | `pytest` passes; CI green |
| M2 | Database and migrations | SQLAlchemy models + first Alembic migration for users, preferences, sessions, consents | Migration up/down works; repository isolation test (user A can't read user B) |
| M3 | Authentication | Register, login, logout, password reset (console email), rate limiting, cookie sessions | Tests for wrong password, expired session, reuse of reset token, brute-force limit |
| M4 | Frontend skeleton | React + TS + Tailwind + shadcn, tokens from the design system, routes for welcome/auth/onboarding/home | Component tests; keyboard-only walkthrough; matches prototype visually |
| M5 | Connect front and back | Sign-up to home flow works end to end | End-to-end test (Playwright) of register → onboarding → home |
| M6 | Conversation data layer | Conversations/messages tables, history setting, retention job, field encryption | Encrypt/decrypt round-trip; tamper test; retention job with a fake clock |
| M7 | Chat UI + streaming (with a fake LLM) | Chat screen, streaming, stop, retry, edit, offline handling against a stub provider | Component + e2e tests; no real LLM needed yet |
| M8 | Real LLM adapter | Provider interface, one adapter, prompt templates per mode, error handling, cost log | Contract tests with a mocked provider; one manual smoke test with synthetic text only |
| M9 | Dataset v0 (intent) | Labelling guide, ~800–1,000 synthetic/hand-written examples, train/val/test split by source, duplicate check | Inter-annotator agreement with at least one other labeller on a sample; leakage checks |
| M10 | Intent classifier | TF-IDF + logistic regression baseline with abstention | Precision/recall/macro-F1, confusion matrix, ambiguous-input slice, all saved with the commit hash |
| M11 | Emotion signals | Multi-label dataset v0 + baseline, calibration, abstention | Per-label metrics, micro/macro F1, calibration plot; limitations documented |
| M12 | Safety screen v0 | Rules + classifier, fail-safe behaviour, Safety Support screen with static content (flagged unreviewed) | False-negative and false-positive tests on a curated set; "kill the classifier" test passes |
| M13 | Strategy selector | Decision table + rules; explicit preferences override predictions | Unit tests over every table row; property tests |
| M14 | Context and memory | Short-term window, summaries, memory proposals/approval/edit/delete, memory events | Test: no approved memory without consent event; delete really deletes |
| M15 | Response validator | Rules for advice-in-Listen, generic reassurance, repetition, privacy leaks | Test suite of good/bad replies; regeneration fallback |
| M16 | Privacy dashboard | Data-flow view from `provider_calls`, export, account deletion with grace period | Export contents match DB; deletion test removes all rows |
| M17 | Evaluation harness | Scenario set, B0–B3 systems, metrics, one-command report | Reproducible: same seed gives same numbers; results labelled "automated, not clinical" |
| M18 | Remaining screens + polish | Settings, tools, support, feedback; accessibility pass | axe/lighthouse reports; manual screen-reader pass |
| M19 | Security pass | Dependency audit, auth review, injection/CSRF tests, secrets scan | Findings list with fixes; no secrets in git history |
| M20 | Docker + deployment dry run | Docker Compose; deploy to a private environment | Fresh clone → `docker compose up` works |
| M21 | Portfolio package | README, architecture diagram, screenshots, demo video, technical and evaluation reports, resume bullets | Another person can run it from the README |

Order matters more than duration: each milestone depends on the ones above it. Voice is not included.

## Cut lines if time runs short
Keep, in this order, so there is always a coherent project:
1. M0–M8 (working, private chat app).
2. M9–M13 and M17 (the custom AI/ML core and evaluation). This is the portfolio centrepiece.
3. M14–M16 (memory and privacy).
4. M18–M21.
Drop first if needed: the emotion-signal classifier (M11), the grounding tools, the transformer experiment.

## First four milestones in detail (what you'll see next)
**M0:** I check Python, Node, Postgres in the cloud session. You see the versions and a "hello" endpoint response. If Postgres can't run, I propose a fallback before changing anything.
**M1:** folders from the architecture document, a `/health` endpoint, a first test, a GitHub Actions workflow. You see `pytest` pass and a green check on GitHub.
**M2:** the first models and a migration. You see the SQL Alembic generates and a test proving one user can't read another's data.
**M3:** login and registration. You see cookie behaviour in the browser, then tests that try to break it.

## Learning checkpoints
After M3: explain how password hashing and sessions work. After M10: explain precision vs recall vs macro-F1 and why accuracy alone misleads. After M12: explain why safety can't depend on the LLM. After M17: explain what B0 vs B3 results do and don't prove.

## Risks to progress
Dataset building (M9, M11) is the most underestimated part. Clinical-review and ethics gates may stall anything involving other people. Environment limits (network allow-list, session expiry) may cost time. Learning time is real: some sessions will go mostly on understanding, not on new features.

## Needs from you before M0
Approve or change the architecture and database decisions (G2). Everything else can start without you.
