# Contributing to ARA 2806 — Archaeologist · Empires

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** works from `index.html` with no account, build step, tracking or required network calls. Notes and sensitive site coordinates stay on the device unless explicitly exported.
- **i18n parity:** every user-facing string, prompt and guide section exists in English, Portuguese (pt-BR) and Spanish with the same meaning, dates and site names.
- **Context first:** archaeological claims must state site, layer/context, associated material and dating evidence; mark uncertainty instead of inventing a single year.
- **Heritage protection:** never encourage looting, metal-detecting without permission, or trade in unprovenanced antiquities.
- **Accessibility:** keyboard navigation, visible focus, contrast and readable zoom.

## Before you commit
1. Open `index.html` locally and check EN, PT and ES.
2. Run:

   ```bash
   node tests/run.mjs
   ```

3. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behavior changes.
4. Keep commits small and specific, e.g. `Add frontier fort scenario`.
