# MindEase

**A privacy-first AI listening and self-reflection prototype.**

MindEase is an educational and research project exploring one question: *can an AI emotional-support tool follow what a person asks for ("just listen", "no advice", "help me understand") and show them what happens to their data?*

> **Status: early design phase. No application code yet.**
> **MindEase is not a therapist, not a medical device, and not a crisis service.** It does not diagnose and makes no clinical claims. If you or someone else may be in danger, contact local emergency services or a trusted person right away.

## The idea
Many people already know the advice they'll be given. What they often lack is someone who listens. MindEase tries to work out what kind of response a person wants, and to respect it.

- **Listen-first conversation modes:** Listen, Reflect, Explore solutions, Grounding, Casual.
- **User-controlled memory:** nothing is remembered without a visible, editable, deletable approval.
- **Data transparency:** the user can see what is stored and what leaves the backend.
- **Independent safety routing:** safety checks do not depend on the LLM.
- **Always clear that it is AI.**

## Technical focus
- Custom intent classifier (TF-IDF + logistic regression baseline)
- Multi-label emotion-signal classifier with abstention
- Adaptive strategy selector (explicit user preferences override uncertain predictions)
- Reproducible evaluation harness comparing a plain-prompt LLM against the full pipeline
- Stack: FastAPI, PostgreSQL, React, TypeScript, Tailwind

## Documentation
- [Product strategy](docs/01-product-strategy.md)
- [Competitor analysis](docs/02-competitor-analysis.md) *(draft; limited evidence)*
- [Progress log](docs/PROGRESS.md)

## Limitations
- Prototype for learning and research. Not for public use.
- Safety content has **not** been reviewed by a clinical professional.
- No results, benchmarks, or effectiveness claims yet.

## License
To be decided.
