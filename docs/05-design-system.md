# MindEase — Visual Identity & Design System — DRAFT v0.1

Contrast ratios below were computed with a script (WCAG 2.x relative-luminance formula). Not yet tested with real users or assistive technology. Fonts and component choices are proposals, pending your approval.

## 1. Directions explored
| Direction | Feels like | Risk | Verdict |
|---|---|---|---|
| Warm minimalism | Quiet, paper-like, human | Can look plain | **Chosen as base** |
| Modern editorial | Confident type, whitespace | Can feel cold or "magazine" | Borrow: serif headings |
| Soft contemporary wellness | Pastels, rounded | Easily childish or generic | Borrow only a touch of lavender |
| Premium human-centred tech | Crisp, restrained | Can feel clinical | Borrow: precise spacing and alignment |

**Chosen identity: warm minimalism with editorial headings.** Calm, adult, unhurried; no cartoon illustrations, no stock "mental health" imagery.

## 2. Colour (tokens)
Only these are used. Not every palette colour appears everywhere.

| Token | Hex | Use |
|---|---|---|
| `bg` | #FAF7F2 | App background (warm off-white) |
| `surface` | #FFFFFF | Cards, AI message bubble |
| `ink` | #2B2B33 | Primary text (deep charcoal) |
| `ink-2` | #5A5A66 | Secondary text |
| `primary` | #3F5F50 | Primary buttons, links (dark sage) |
| `sage` | #5E7F6E | Decoration only (icons, dividers); **not for body text** |
| `lav` | #E9E4F5 | Soft highlight areas |
| `lav-ink` | #4B3F72 | Text on lavender |
| `user-bubble` | #EDE8F7 | User messages |
| `blue` | #4A6A8A | Informational accents |
| `warn` / `warn-bg` | #8A5A1F / #FBF0DC | Gentle notices |
| `error` / `error-bg` | #9B3B3B / #F9E6E6 | Errors |
| `focus` | #3B5BDB | Keyboard focus ring (2px, 2px offset) |

Contrast (computed):
| Pair | Ratio | WCAG AA text (4.5) |
|---|---|---|
| ink on bg | 13.14 | Pass |
| ink-2 on bg | 6.36 | Pass |
| ink on surface | 14.04 | Pass |
| ink on user-bubble | 11.69 | Pass |
| primary on bg | 6.63 | Pass |
| white on primary | 7.08 | Pass |
| lav-ink on lav | 7.49 | Pass |
| blue on bg | 5.28 | Pass |
| warn on warn-bg | 5.22 | Pass |
| error on error-bg | 5.67 | Pass |
| focus on bg | 5.30 | Pass (needs 3:1 for UI) |
| **sage on bg** | **4.15** | **Fail for text** → decorative only |
| **white on sage** | **4.43** | **Fail** → don't use for button text |

Dark mode: not in MVP; add later with a separate, re-checked token set. Never rely on colour alone to convey state.

## 3. Typography (free, open-source)
- **Headings:** Fraunces (serif) — warm, editorial. **Body/UI:** Inter (sans). Both free via Google Fonts; **self-host** them to avoid third-party requests (privacy).
- Scale (rem): 0.875 / 1 (body, min 16px) / 1.125 / 1.25 / 1.5 / 2 / 2.75. Line height 1.6 body, 1.25 headings. Max line length ~65 characters in chat.
- No all-caps blocks; no text under 14px.

## 4. Spacing, layout, shape
- 4px base unit; spacing scale 4, 8, 12, 16, 24, 32, 48, 64.
- Radius: 12px cards and bubbles, 999px pills. Soft shadows only; prefer 1px borders (`#E7E1D8`).
- Grid: single column in chat (max 720px), 12-column grid elsewhere on desktop; breakpoints 640 / 1024.
- Touch targets at least 44×44px.

## 5. Components (spec summary)
| Component | Key rules |
|---|---|
| Button | Primary (dark sage, white text), secondary (outline), quiet (text). Visible focus; disabled state not low-contrast-only |
| Input | Label always visible; helper text; inline error with icon and text |
| Message bubble | User: lavender, right. AI: white with border, left, small "AI" label. Timestamp on tap |
| Composer | Auto-growing textarea, Send, Stop (while streaming), mic hidden until voice exists |
| Mode selector | Five chips in a sheet; current mode shown above composer; one tap to change |
| Memory card | Text, reason, date; Edit / Delete; "Not now / Never ask" on proposals |
| Privacy row | Plain-language statement + value + control |
| Safety card | Calm tone, large type, no alarm red; emergency and ordinary support visually separate |
| Feedback | Chips, no stars |
| Toast/banner | Polite live region; never blocks the composer |

## 6. States
- **Loading:** thin skeletons or a soft "thinking" dots indicator; respects `prefers-reduced-motion`.
- **Empty:** short, kind sentence plus one action; no illustrations of faces.
- **Error:** says what happened and what to do; message never lost.
- **Offline:** banner and queued retry.

## 7. Iconography and imagery
Single-weight line icons (Lucide, open source). No illustrations of people. Optional abstract soft shapes in `lav`/`sage` at low emphasis. Logo: wordmark "MindEase" in Fraunces with a simple mark (to be designed; placeholder text for now).

## 8. Companion vs Guide
Same visual system. Differences live in conversation behaviour and microcopy, not colour schemes. A small label shows the active style.

## 9. Accessibility baseline (to be tested)
Semantic HTML, keyboard-only use, focus order, labelled controls, `aria-live` for streamed replies (throttled), zoom to 200%, reduced motion, screen-reader pass with a real tool. Target WCAG 2.2 AA; compliance is not claimed until tested.

## 10. Open items
Logo and wordmark · font-licence check (Fraunces and Inter are open-licensed; confirm at install) · whether to add dark mode after MVP.

## Next
Next: wireframe each screen with its states and interactions. I'll build it as a clickable HTML prototype so you can see it.

---
## Addendum v2 (2026-12-25): "cuter, wholesome" direction — requested by the developer after reviewing v1
v1 (warm minimalism with serif headings) was judged "too basic". This changes the earlier brief, which said to avoid cartoonish or childish visuals. Decision: **cute but not childish.**

Changes in the prototype:
- **Mascot:** a small lavender cloud with a sprout, used on welcome, onboarding, home, empty chat and as a tiny AI marker. It is a symbol, not a person: no name that implies a human, no claims of feelings, and the "AI" label stays on every AI message.
- **Type:** rounded sans (Nunito; system rounded fallback) for headings and body, replacing Fraunces/Inter. Open-licensed; self-host in the real build.
- **Shape and colour:** cream background (#FFF8F0), plum-charcoal text (#3A3140), dark sage primary (#4B7560), peach, lavender, butter and soft-sage tiles; 22px radii; soft shadows; pill buttons with a tactile press effect; gentle bobbing mascot (disabled under reduced motion).
- **Emoji** on navigation, modes and check-in chips. Open question: emoji render differently per device; the real build may replace them with a consistent icon set.

Computed contrast (script, WCAG formula): ink on bg 11.77; ink-2 on bg 5.51; white on primary 5.23; primary on bg 4.97; peach-ink on peach 5.47; lav-ink on lav 7.24; sage-ink on soft-sage 6.61; butter-ink on butter 6.56; error on error-bg 5.70; focus on bg 5.38. All at or above 4.5.

Risks of the cute direction (to monitor, not assume away):
- A character can encourage attachment. Guard: no first-person claims of feelings or personal history, no "I missed you", no guilt messaging, no streaks.
- Cute styling can feel dismissive during serious disclosures. Guard: the Safety Support screen uses calm, plain styling without the mascot or playful motion (to be implemented and reviewed).

## Addendum v3 (2026-12-25): supplied mascot and purple brand
- The developer supplied a mascot illustration (a cloud-headed sprout character with headphones holding a glowing heart, with a worry-cloud and a speech bubble). Assets in `prototype/assets/`: `mascot.webp` (character), `mascot-head.webp` (small avatar crop).
- **Provenance and licence:** the file's origin has not been confirmed in the project record. The developer must confirm they created it or hold the rights (and, if made with an image-generation tool, that its terms allow this use) before any public use. Until then, treat it as a placeholder.
- **Palette shift:** primary is now brand purple `#6A4DB8` (white on it 6.24; on cream 5.92). Wordmark: "Mind" `#392162`, "Ease" `#7A55C9` (about 5.0 on cream). The earlier sage becomes a secondary accent (the sprout leaf).
- **Content decisions from the artwork:**
  - The speech bubble lists Talk / Reflect / **Heal** / Grow. "Heal" implies a treatment claim and is excluded; the prototype does not use the bubble. Suggested replacements: "Calm" or "Understand".
  - The artwork's tagline "You're not alone" is **not used**. For an AI it can imply constant presence or companionship we cannot promise. Working tagline remains "Say it your way."
- Mascot rules still apply: it is a symbol, no claims of feelings, no guilt or attachment messaging, never present on the Safety Support screen.

### Update: full illustration on the welcome screen (developer's decision)
The developer asked for the complete mascot illustration, so the welcome screen now shows it including the speech bubble (Talk / Reflect / Heal / Grow). The word "Heal" remains a flagged item: it may be read as a treatment claim. Decision recorded as the developer's; revisit before any public release, and replace with "Calm" or "Understand" if the claim question is raised by a reviewer. Other screens keep the character-only crop for readability at small sizes.

### Update: FINAL mascot (developer-supplied, replaces earlier artwork)
The developer confirmed a final mascot: cloud-headed sprout character with purple headphones and hoodie, holding a glowing heart. This version has no worry cloud and no speech bubble, so the earlier "Heal" wording concern no longer applies. Assets: `prototype/assets/mascot.webp` (character) and `mascot-head.webp` (small avatar).
- Provenance/licence still to be confirmed by the developer before public use.
- The supplied lockup includes the tagline "You're not alone". The prototype uses only the character and a live-text wordmark; the tagline is not used because, from an AI, it can imply constant presence. The developer may override this.

## Addendum v4 (2026-12-25): richer visual layer (requested: "design looks basic")
- Emoji replaced by one consistent stroke icon set (Lucide-style, ISC licence), inline SVG.
- Welcome: two-column hero with the mascot on a soft stage and three trust points; home: greeting hero, five mode cards (tap to start a conversation in that mode), optional check-in.
- Chat: mascot header, conversation starters ("Just listen", "Help me understand", ...), round send button, message entrance animation, calm (non-mascot) styling for the safety panel.
- Settings/Privacy/Memory: toggle switches (`role="switch"`), icon-led rows.
- Mascot cut out to a transparent background (flood fill from the edges; checked on dark and peach backgrounds).
- Not yet done: dark mode, real icons set via a package in the React build, screen-reader testing, real-device testing.

- Onboarding now asks "Save my conversations?" (Not now / Yes, keep them for 30 days). Default is Not now.
