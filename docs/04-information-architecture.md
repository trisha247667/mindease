# MindEase — Information Architecture & User Journeys (Task 6) — DRAFT v0.1

Journeys are hypotheses based on the developer-persona. They are not validated user research. "MVP" flags follow docs/03-prd.md.

## 1. Sitemap

```
Public
  Welcome (1) ── Get started ──> Register (2) ──> Onboarding (3) ──> Home (4)
              └─ Log in (2) ───────────────────────────────────────> Home (4)
              └─ Privacy policy / About / "What MindEase can't do"

App (after login)
  Home (4)
    ├─ Conversation (5) ── mode selector (6), safety support (13), feedback (15)
    ├─ Reflection (10)            [post-MVP; F19 "Think it through" candidate]
    ├─ Tools (11): breathing, 5-4-3-2-1        [MVP: 2 tools]
    ├─ Human support (12)         [MVP: guidance + verified static list only]
    ├─ Memory (8)
    ├─ Privacy dashboard (9)
    └─ Settings (14): profile, preferences, appearance, accessibility, notifications, delete account, logout
  Voice (7): post-MVP
```

## 2. Navigation model
- **Desktop:** slim left rail with Home, Conversations, Tools, Support, Privacy, Settings. Conversation is the main pane.
- **Mobile:** bottom bar with Home, Talk, Tools, Support, You (Memory, Privacy, Settings). Maximum five items.
- **Always visible in conversation:** mode selector (one tap), "Get support now" link, "AI" label. The support link never hides behind menus.
- No badges, streaks or unread counters.

## 3. Screen inventory

| # | Screen | Purpose | Key interactions | MVP |
|---|---|---|---|---|
| 1 | Welcome | Establish trust | Get started, log in, read privacy and AI statement | Yes |
| 2 | Auth | Register, log in, reset password | Inline errors, password strength feedback, consent links | Yes |
| 3 | Onboarding | Explain limits; set style | 3–4 steps, skippable, Companion vs Guide choice, length, listen-vs-advice | Yes |
| 4 | Home | Gentle entry | Start/continue talk, check-in (optional), support link | Yes |
| 5 | Conversation | Core experience | Stream, stop, edit before send, retry, mode switch, clear chat | Yes |
| 6 | Support style | Choose mode | Listen, Reflect, Explore, Grounding, Casual | Yes (sheet inside 5) |
| 7 | Voice | Speech in/out | Transcript editing, audio deletion | No |
| 8 | Memory | Visible ledger | Approve, edit, delete, disable | Yes |
| 9 | Privacy | Transparency | What is stored/sent, retention, export, delete | Yes |
| 10 | Reflection | Voluntary reflection | Four prompts; no scores or labels | Post-MVP |
| 11 | Tools | Optional exercises | Breathing, grounding | Yes (2) |
| 12 | Human support | Pointers to people | Verified resources with date and region; how to talk to someone you trust | Partial |
| 13 | Safety support | Higher-need path | Emergency vs ordinary support, trusted-person prompt; content marked unreviewed | Yes |
| 14 | Settings | Account and preferences | Appearance, accessibility, delete account, logout | Yes |
| 15 | Feedback | Non-pressuring input | Six options from the brief, optional text | Yes |

## 4. Journeys

### J1 First visit
Welcome → read "AI, not a therapist" → register (email, password) → onboarding (what it does, what it cannot do, privacy, memory, human support) → choose Companion or Guide → Home → first conversation.
Failure points to design for: forgotten password, email typo, abandoning onboarding (it must be skippable with defaults).

### J2 Venting, wants no advice
Open conversation → "I just need to vent, don't give advice" → preference stored for this conversation (offer: "Keep this as my default?") → AI reflects and asks gentle questions → no solutions offered → user can switch to Explore at any time.
Checks: validator blocks advice; classifier output cannot override the explicit request.

### J3 Mode switch mid-conversation
User taps mode selector or says "Can you suggest something?" → mode changes, shown briefly in the UI → response style changes → mode persists.

### J4 Memory approval
AI proposes: "Want me to remember that you prefer short replies?" → exact text shown with reason → Save / Edit / Not now / Never ask → entry appears in Memory (8) with date and reason → can edit or delete later → disabling memory stops proposals.
Rule: no memory exists without a recorded consent event.

### J5 Safety path
Message screened before generation → ambiguous signal: gentle check-in, user stays in control → high-confidence signal: Safety support screen (no judgement; encourage a trusted person; verified resources; clear that MindEase cannot guarantee safety) → user can return to the conversation.
Status: content unreviewed; no clinical protocol invented; resources only from official sources with a verification date.

### J6 Making a decision (depends on F19 approval)
"I don't know whether to stay in touch with X" → Guide style → structured questions: what happened, what I feel, options, what matters to me, what I might try → summary the user can save → the app never says what to do.

### J7 Privacy and deletion
Home → Privacy dashboard → see what is stored and what left the backend → change retention → export → delete account (confirmation, plain-language consequences) → verified deletion message.

### J8 Network failure
Send fails → message shows "not sent" with Retry and Edit → nothing is lost → no scary error text.

## 5. Content rules
- Plain language; no clinical vocabulary or labels.
- Never "your therapist", "I understand how you feel", or "I'll always be here".
- Every screen with AI output carries a quiet "AI" indicator.

## 6. Open items
Anonymous trial before sign-up (privacy trade-off) · whether "Reflection" and "Think it through" merge · exact copy for onboarding (needs your voice).

## Next
Task 7: visual identity and design system (palette, type, tokens, components).
