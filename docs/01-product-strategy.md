# MindEase — Product Understanding, Risks & Differentiation (Tasks 1–3)

Status: DRAFT v0.1 for your review. Nothing here is verified by users, clinicians, or competitor research yet. Items are tagged **[Fact]**, **[Hypothesis]**, or **[Decision needed]**.

---

## Task 1 — Product understanding (my words)

**What MindEase is.** A privacy-first AI *listening and self-reflection* tool for adults 18–24 in India. Its job is to help someone feel heard first, understand their experience second, and find human help when appropriate.

**The central insight.** Most emotional-support chatbots optimise for *helpfulness as advice*. Your insight is that many people already know the advice; what they lack is a patient listener. So the product's core capability is **recognising what kind of response the person wants, and honouring it**, rather than generating better advice.

**The product is a control system, not a personality.** Five things make it distinct:
1. **Support contract:** the user can state "just listen" / "no advice" / "help me understand" at any time, and the engine measurably obeys it.
2. **Adaptive modes:** Listen, Reflect, Explore solutions, Grounding, Casual. Switchable in one tap and remembered.
3. **Memory ledger:** nothing is remembered without a visible, editable, deletable consent step.
4. **Data transparency:** the user can see what is stored and what leaves the backend (to the LLM provider).
5. **Independent safety routing:** safety does not depend on the LLM and leads to reviewed content and verified human resources.

**What it is not:** a therapist, a diagnostic tool, a crisis service, a mood-tracker with chat, or a companion built to maximise engagement.

**Dual goal.** (A) A genuinely useful product; (B) an internship-grade AI/ML portfolio. These align well if the *measurable* parts (classifiers, strategy selector, evaluation harness, safety test suite) are the centrepiece, not the LLM call.

**Scope note on this account.** This account is for education, research and upskilling. I'll support MindEase as a learning, portfolio and PBL/capstone project. I can't help with monetisation, marketing, or running it as a commercial business. See the university's Claude acceptable-use policy. A non-commercial pilot with proper ethics/clinical review is a legitimate path, and a public launch should be reassessed with your institution first.

---

## Task 2 — Risks, assumptions, unresolved decisions

### A. Top risks (ranked)

| # | Risk | Why it matters | Mitigation direction |
|---|------|----------------|----------------------|
| 1 | **Safety false negatives** (missed self-harm disclosure, especially indirect, Hindi/Hinglish, or slang) | Highest possible harm | Independent layered screen (rules + classifier, tuned for recall), reviewed static responses, documented residual risk, no public launch before review |
| 2 | **No clinical reviewer** | You said you have no clinical qualification; protocols must not be self-invented | Seek a university counselling centre / psychology faculty reviewer *now*; until then, safety content is clearly "pending review" and the app stays a private prototype |
| 3 | **Testing on real distressed people without ethics approval** | Research-ethics and harm risk | Evaluate with synthetic/scripted scenarios and consenting non-vulnerable testers; go through institutional ethics review before any user study |
| 4 | **LLM provider privacy** | Messages leave your backend | Provider selection is a researched decision (retention, training use, region, DPA). Design a provider abstraction and a "what leaves the server" panel. No claim of "completely private" |
| 5 | **Language gap: Hinglish / code-mixed text** | Most public emotion/intent data is English-only; your users will mix languages | Decide language scope early; build a small, honest Hinglish eval set; report weaker performance rather than hide it |
| 6 | **Dataset quality and leakage** | Weak labels give impressive-looking, meaningless F1 | Define labelling guidelines, measure inter-annotator agreement (you plus one or two peers), split by conversation/source, check duplicates and near-duplicates |
| 7 | **Evaluating "good listening" is hard** | LLM-as-judge is biased; automated metrics miss nuance | Layer it: deterministic checks (advice-phrase detector, repetition, length), LLM judge calibrated against your own hand labels, small human review. Label each result with its evidence level |
| 8 | **Dependency/anthropomorphism** | Companion-style use can displace human contact | Persona rules, no "only I understand you", periodic gentle human-connection pathways, no engagement metrics/streaks |
| 9 | **Scope explosion** | 15 screens, voice, directory, memory, ML — too much for one student | Strict MVP cut (below); each phase gated by a verified milestone |
| 10 | **Regulatory/legal** (India: DPDP Act 2023 and rules; Mental Healthcare Act 2017; medical-device classification questions) | Affects any public launch | **[Fact to verify]** I will cite primary sources in the privacy/safety docs; I'm not giving legal advice. Treat as pre-launch checklist |
| 11 | **Cost** | LLM + hosting for free users | Cap tokens, rate-limit, small model for most turns, measure cost per conversation |
| 12 | **Browser speech APIs leak audio** | The free Web Speech API typically sends audio to a browser vendor, which contradicts the privacy story | Voice is post-MVP; choose between on-device (e.g. open-source Whisper variants) and a vetted provider, and say honestly which |

### B. Assumptions to validate (currently unvalidated)
- **[Hypothesis]** 18–24-year-olds in India want a "listening-first" AI more than a solutions-first one.
- **[Hypothesis]** Users will trust a product that exposes its data flows more than one that merely promises privacy.
- **[Hypothesis]** Users will actually use explicit mode switching rather than ignore it (so inference from text still has to work).
- **[Hypothesis]** A small custom intent/emotion classifier adds value over just prompting an LLM. This must be *shown* by the strategy-selector ablation (see Task 3). If it does not, report that honestly; it is still a valid result.
- **[Assumption]** 18+ self-declaration is acceptable for the prototype. Age assurance for launch is a separate decision.

### C. Unresolved decisions (I won't decide these silently)

| ID | Decision | My recommendation | Needs |
|----|----------|-------------------|-------|
| D1 | Language scope for MVP | English first; Hinglish in the eval set from day one; Hindi later | Your call |
| D2 | MVP includes voice? | No. Text MVP; voice in Phase 9 | Your call |
| D3 | LLM provider | Research 3 candidates against your privacy checklist (Task 4+) and decide together | Research, then approval |
| D4 | Auth approach | Email + password (argon2) first; no social login at MVP to minimise third-party data sharing | Approval |
| D5 | Hosting | Defer to Phase 11; design for Docker + managed Postgres | Later |
| D6 | Clinical reviewer | Ask your university counselling cell / psychology department | **You, soon** |
| D7 | Ethics review route | Ask your department what is required for a user study | **You** |
| D8 | Message encryption at rest | Application-level encryption for message bodies on top of disk encryption (trade-off: search/summaries need decrypt-in-app) | Approval at architecture task |
| D9 | Default conversation retention | Opt-in history, short default (e.g. 30 days) | Approval at PRD task |
| D10 | Frontend component library | shadcn/ui (Radix primitives, Tailwind, good accessibility) | Approval at design task |

---

## Task 3 — Differentiation strategy

I haven't researched competitors yet (that is Task 4), so the claims below are about *the gap I'm betting on*, not about what any named product does.

### Positioning (draft)
> **MindEase listens the way you ask it to.**
> A private space to say difficult things, with an AI that follows your lead, shows you what it knows, and points you to people when you need them.

Draft taglines for later testing: "Say it your way." / "Heard first." / "You set the pace."

### Five differentiators and how each is made *real* and *measurable*

| Differentiator | Real implementation | How you prove it |
|---|---|---|
| **1. Preference-obeying listening engine** | Strategy selector (Component C) where explicit user preference outranks classifier guesses; response validator rejects advice in Listen mode | Test set of "just listen" scenarios; measure unwanted-advice rate vs. a plain-prompt LLM baseline |
| **2. Support contract UI** | Mode selector + natural-language commands ("don't give advice") parsed into preference state | Command-recognition accuracy; adherence over multi-turn dialogues |
| **3. Memory ledger** | Memory proposed → shown verbatim → approve/edit/reject → audit event | Tests that no memory row exists without a consent record |
| **4. Data-flow transparency** | Per-conversation "what left our servers" disclosure generated from actual logged calls (counts and categories, not content) | Test that the disclosure matches the provider-call log |
| **5. Independent safety path** | Rules + ML screen runs *before and regardless of* the LLM; reviewed static content | False-negative/false-positive rates on a curated test set, with documented limits |

### Why this isn't "an LLM wrapper"
The LLM is one replaceable stage. Your contribution is the pipeline around it: classifiers, strategy decision, validators, memory consent, safety routing, and an evaluation harness. The strongest portfolio claim is an **ablation**:

| System | Description |
|---|---|
| B0 | Plain LLM with a good system prompt |
| B1 | B0 + mode prompts chosen by user only |
| B2 | B1 + validator (rejects unwanted advice/generic reassurance) |
| B3 | Full pipeline with classifiers + strategy selector |

Report unwanted-advice rate, preference adherence, repetition and generic-reassurance rate for each. **If B3 doesn't beat B0, report that.** That is still rigorous, valuable work.

### Challenge questions I want you to answer (they shape the PRD)
1. **Who exactly is user #1?** Pick one concrete persona to design for first (e.g. a hostel student in a tier-2 city, up late after an argument with family, who doesn't want to tell friends).
2. **What do they do today?** Notes app, a friend on WhatsApp, Instagram close friends, nothing, a general chatbot. Why is MindEase better than "nothing" or ChatGPT in a private window? Our current answer is controllable listening plus visible privacy plus human-support routing. Is that enough?
3. **How will you know it worked?** Proposed early metrics, none yet measured:
   - Preference-adherence rate (automated, on the eval set)
   - Unwanted-advice rate in Listen mode
   - "I felt understood" share among *voluntary* feedback, interpreted cautiously
   - Safety-screen recall on the curated set (reported with its limits)
   - Median latency and cost per conversation
   No engagement metrics (streaks, time-in-app).
4. **What would make you stop or pause?** Suggest explicit stop-conditions, e.g. safety recall below an agreed threshold, or no clinical reviewer.

### Proposed MVP boundary (for approval in Task 5)
**In:** landing, auth, short onboarding, home, text chat with streaming, 5 modes, preference commands, intent classifier (TF-IDF + LR baseline), emotion signals (multi-label, with abstention), strategy selector, memory consent and management, privacy dashboard with export/delete, static safety screen + safety support screen (content marked pending review), feedback, basic grounding tools (breathing, 5-4-3-2-1), evaluation harness.
**Out (later phases):** voice, human-support directory with real listings (needs verification process), transformer experiments (Phase 5 stretch), push notifications, social login.

---

## Completed / Unresolved / Next

**Completed:** Task 1 (understanding), Task 2 (risks, assumptions, decisions), Task 3 (differentiation, MVP boundary draft).

**Unresolved:** D1–D10 above; chiefly D1, D2, D6, D7 and the persona question.

**Next:** Task 4 — competitor research using current sources, kept separate as Verified Fact vs Hypothesis. I'll compare onboarding, privacy explanations, conversation behaviour, and safety handling from official sites, policies and store listings, and won't claim anything I couldn't open.
