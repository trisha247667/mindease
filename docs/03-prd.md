# MindEase — Product Requirements Document (PRD) — DRAFT v0.1

Scope: educational and research prototype. Not a medical device, not a crisis service, not for public release. Evidence tags as in the earlier docs: [H] hypothesis, [U] user experience.

## 1. Purpose and intended use
**Intended use (draft):** a private, text-based AI space where an adult can express difficult feelings, choose how the AI responds (listen, reflect, explore, ground, chat), and find pointers to human support.
**Not intended for:** diagnosis, treatment, crisis intervention, monitoring anyone's safety, or replacing professional care.

## 2. Users
- **Primary persona (hypothesis, based on the developer's own experience):** a university student, 18–24, India, who wants to talk something through late at night without being advised or judged, and distrusts apps that ask for trust without showing what happens to their data. [H][U]
- **Validation needed:** at least 5 other people must confirm or correct this persona (Stage 1 testing only, see section 8).

## 3. Goals and non-goals
**Goals**
1. Honour the user's requested response style, measurably.
2. Make data handling visible and controllable.
3. Route safety-relevant messages independently of the LLM.
4. Be honest about being AI; warm without pretending to be human.
5. Produce reproducible evaluation results for the portfolio.

**Non-goals (MVP):** voice, human-support directory with real listings, push notifications, social login, payments, multi-language UI, mobile native apps, any clinical claims, any public launch.

## 4. MVP features and acceptance criteria

| ID | Feature | Acceptance criteria (testable) |
|---|---|---|
| F1 | Auth: email + password, password reset | Register, login, logout, reset work end to end; passwords hashed (argon2); rate-limited; no extra personal data collected |
| F2 | Onboarding (3–4 short screens) | States it is AI, what it cannot do, how privacy and memory work, how to get human help; lets user pick tone, length, listen-vs-advice default; skippable |
| F3 | Home | Greeting, start/continue conversation, link to privacy and human-support; no scores, streaks or charts |
| F4 | Conversation (text, streaming) | Messages persist only if history is enabled; stop generation, retry failed message, edit before send, graceful network errors |
| F5 | Modes: Listen, Reflect, Explore solutions, Grounding, Casual | Switch in one tap; choice persists; mode changes measurably alter responses (eval set) |
| F6 | Preference commands ("just listen", "no advice", "can we talk normally") | Recognised phrases update preference state; adherence rate reported on a test set |
| F7 | Intent classifier (8 classes) | Baseline TF-IDF + LR; reports per-class precision/recall, macro-F1, confusion matrix; abstains below threshold |
| F8 | Emotion-signal classifier (9 signals, multi-label) | Reports per-label P/R, macro/micro F1, calibration; abstains; presented to the user as nothing, used internally only |
| F9 | Strategy selector | Explicit preference overrides uncertain predictions; deterministic, unit-tested decision table |
| F10 | Response validator | Rejects advice in Listen mode and generic reassurance; logs rejections (no content) |
| F11 | Memory ledger | No memory without approval; shows exact text, reason, date; edit, delete, disable; every change recorded as a memory event |
| F12 | Privacy dashboard | Shows what is stored and what is sent to the LLM provider; retention setting; export; account deletion that is verified by test |
| F13 | Safety screening (independent of LLM) | Runs before generation; routes to Safety Support screen; evaluated for false negatives and positives on a curated test set; content flagged "unreviewed" until clinical review |
| F14 | Safety Support screen | Distinguishes emergency from ordinary support; lists only resources verified from official sources with a date; encourages a trusted person; no guarantees of safety |
| F15 | Grounding tools (2 for MVP) | Guided breathing, 5-4-3-2-1; optional, never forced |
| F16 | Feedback (non-pressuring) | Options listed in the brief; no star ratings or nudges |
| F17 | Settings | Preferences, appearance, accessibility, privacy, memory, delete account, logout |
| F18 | Evaluation harness | Compares B0–B3 on a fixed scenario set; reproducible by one command; results never invented |

## 5. Decisions I made for you (change any of them)
| ID | Decision | Rationale |
|---|---|---|
| D3 | LLM provider: undecided; abstraction layer first | Privacy terms must be compared before choosing |
| D5 | Hosting: none for MVP; private prototype only | No public launch without review |
| D8 | Application-level encryption of message bodies | Disk encryption alone doesn't protect against DB access |
| D9 | History off by default; if enabled, 30-day retention | Data minimisation |
| — | No analytics trackers; minimal logs (no message content) | Privacy |
| — | Age: 18+ self-declaration for prototype | Simplest; stronger assurance is a pre-launch question |

## 6. Success metrics (no engagement metrics)
| Metric | How measured | Target |
|---|---|---|
| Preference adherence | Automated eval set | To be set after baseline; report B0 vs B3 |
| Unwanted-advice rate in Listen mode | Rule checks + hand-labelled sample | Lower than B0; report honestly either way |
| Safety-screen recall on test set | Curated set; known limits stated | Threshold to agree with a clinical reviewer; unknown until then |
| Latency and cost per conversation | Logged | Within the free/low budget |
No target is promised before a baseline exists.

## 7. Constraints
- Solo developer; 8 GB RAM, no GPU; hosted LLM; free tools wherever possible.
- No real user conversations used as training data.
- Safety content unreviewed until a qualified reviewer exists.

## 8. Testing stages
- **Stage 1 (now):** developer plus non-vulnerable volunteers; usability and fictional scenarios only; no personal disclosures; no conversation storage.
- **Stage 2 (only after clinical review and institutional approval):** supervised testing with informed consent.
- Friends who are struggling should be pointed to real human support, not used as testers.

## 9. Open items
D6 clinical reviewer (none yet) · D7 ethics route · D3 provider comparison · license choice (MIT proposed) · persona validation.

## 10. Additions from user answers (proposed, awaiting approval)
- **Two conversation styles** chosen in onboarding and changeable anytime: *Companion* (Casual and Gentle Listener behaviour) and *Guide* (Reflect and Explore-solutions behaviour). One visual identity; styles change conversation behaviour, not the whole UI. Both always state they are AI.
- **Candidate F19 "Think it through"** (not in MVP until approved): a structured reflection for decisions (what happened, what I feel, options, what matters to me, what I might try). It helps the user reason; it does not make the decision for them.
- **Tiered safety** (balance): high-confidence risk goes to the full Safety Support screen; ambiguous signals get a gentle, non-alarming check-in ("that sounds heavy; do you want to talk about it or look at support options?"); ordinary venting is not interrupted. Thresholds are set by measuring false negatives and false positives, and by a clinical reviewer when available. Recall is never traded away for fewer interruptions.
- **Dependency guard:** Guide style must not present itself as a substitute for professional care or for the user's own judgement.
