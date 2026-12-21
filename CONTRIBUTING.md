# Contributing to ARA 2892 — Archivist · Old Photography

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** `index.html` must work offline, with no account, server, tracking or required network calls. Catalogue notes stay on the device.
- **Original order and provenance:** archival guidance must document order, custody and inscriptions before rehousing, sorting or digitising.
- **Stable identifiers and metadata:** filenames never carry the only metadata; rights, privacy and restriction decisions are recorded with dates.
- **i18n parity:** every user-facing string, guide section and scenario summary must exist in English, Portuguese (pt-BR) and Spanish. Update the three READMEs together.

## Before you commit
1. Open `index.html` locally and check the Archivist workflows in EN, PT and ES.
2. Run:

   ```sh
   node tests/run.mjs
   ```

3. Confirm required files exist: `index.html`, the three READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, `CHANGELOG.md` and `LICENSE`.
4. Keep commits small and specific, e.g. `Add glass negative digitisation checklist`.

## Content guidelines
- Prefer specific archival practice: identifiers, series, acid-free housing, glass plates, nitrate film, lantern slides, checksums, masters versus access files.
- Never recommend tape, lamination or destructive cleaning.
- Do not add copyrighted photograph collections or private donor data; describe sources in general terms.

## Pull requests
Describe what changed, which languages were updated, and the output of `node tests/run.mjs`. Never include private photographs or restricted catalogue data without permission.
