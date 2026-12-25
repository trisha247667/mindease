# MindEase — Development Progress Log

Rules: an entry is marked DONE only when verified. Nothing is claimed that has not been checked.

| Date (UTC) | Task / Phase | Status | Notes |
|---|---|---|---|
| 2026-12-25 | product understanding | DRAFT | docs/01-product-strategy.md |
| 2026-12-25 | risks & decisions | DRAFT | D1, D2, D4, D10 approved by user; D6 clinical reviewer: none available |
| 2026-12-25 | differentiation | DRAFT | Ablation plan B0–B3 |
| 2026-12-25 | competitor research | DRAFT, THIN EVIDENCE | docs/02-competitor-analysis.md. Network blocked direct fetches; Kindred/Allie unverified |
| 2026-12-25 | PRD and MVP | DRAFT | docs/03-prd.md. 18 MVP features with acceptance criteria |
| 2026-12-25 | information architecture and journeys | DRAFT | docs/04-information-architecture.md |
| 2026-12-25 | visual identity and design system | DRAFT | docs/05-design-system.md; contrast ratios computed by script; light sage fails text contrast so dark sage used |
| 2026-12-25 | clickable prototype | DRAFT | prototype/index.html; browser-tested flows pass in headless Chromium (desktop+mobile); two layout bugs found by screenshot and fixed; accessibility not yet tested with assistive tech |
| 2026-12-25 | Prototype revision: prototype v4 (richer UI, final mascot, icon set) | DRAFT | 3 test scripts pass in headless Chromium; no console errors; accessibility not tested with assistive tech |
| 2026-12-25 | architecture and database design | DRAFT | docs/06-system-architecture.md, docs/07-database-schema.md; nothing built; Postgres-in-cloud-session not yet verified |
| 2026-12-25 | implementation roadmap | DRAFT | docs/08-roadmap.md; 22 milestones with checks; no time estimates (removed at developer's request); includes part-by-part prototype method |
| — | Phase 2 (code) | WAITING FOR APPROVAL | Needs approval of the architecture and database decisions (G2) |

## Decisions made
- User #1: the developer (hypothesis-persona, to be validated with others)
- No voice in MVP; English first, Hinglish in eval set; email+password auth; shadcn/ui
- Without a clinical reviewer: private prototype only; safety content marked unreviewed
- Metrics: preference adherence, unwanted-advice rate, safety recall, latency/cost; no engagement metrics

## User answers (2026-12-25)
- Motivation: personal need for ongoing guidance with emotional decision-making; therapy is expensive and not a complete answer.
- Experience: two styles, Companion (friend) or Guide (emotional guide), chosen by the user, changeable anytime.
- Safety sensitivity: balanced, tiered (see PRD section 10). Thresholds to be set by measurement and reviewer.
- Availability: 8-9 hours/week. No calendar estimates are kept in the project docs (developer request).

## Constraints
- Dev machine: 2017 MacBook Air, 8 GB RAM (confirmed by user), no GPU, macOS 12.7.6. No local LLM; hosted LLM behind a provider abstraction; build and test in the cloud session, repo on GitHub (trisha247667/mindease).

## Architecture decisions (answered by developer)
Approved: app-level encryption of text fields (D8); conversation lives only in the browser tab when history is off (D11); first-run storage-consent question, default No (D15). Sessions: cookie sessions kept (D4a, not objected). Reset email: free email-sending service chosen, provider and its privacy review still to do (D4b).

## Still awaiting approval
D4a cookie sessions · D4b reset-email method · D8 app-level encryption · D11 history-off storage · D12 no emotion-score storage · D13 safety-event retention · D14 deletion grace period

## Open decisions
D3 LLM provider · D5 hosting · D7 ethics route · D8 message encryption · D9 retention default

## Code written so far
None.
