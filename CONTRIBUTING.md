# Contributing to ARA 2974 — Home Guardian · Savings

Thank you for helping improve this local-first, trilingual (EN/PT/ES) home agent. Contributions of every size are welcome: typo fixes, new preventive-maintenance workflows that save money, accessibility improvements, and translations.

## Ground rules
- **Local-first, always.** The app must work by opening `index.html` with no server, account, or network. Do not add trackers, analytics, or remote calls; system details and emergency contacts stay in browser storage on the device.
- **i18n parity.** Every user-visible string must exist in English, Português, and Español with the same keys. If you add a label in one language, add it in all three, and update `README.md`, `README.pt-BR.md`, and `README.es.md` together when documentation changes.
- **No build step.** Plain HTML, CSS, and JavaScript only, so GitHub Pages can serve the repository as-is.
- **Small, focused commits.** One logical change per commit with a clear message, matching the existing history style.

## Before you submit
1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass, including file presence and language-parity checks.
2. Open `index.html` locally and try the flow you changed in all three languages.
3. Check keyboard navigation and contrast for anything you touched.
4. Update `CHANGELOG.md` under "Unreleased" and, for user-facing changes, `docs/guide.md` and `examples/scenarios.md`.

## Ideas that fit the Home Guardian · Savings theme
- Leak patrols, alarm discipline, and filter/seal schedules.
- Before-you-leave checklists and emergency-card layouts.
- Emergency-reserve tracking and quarterly guardian reviews in EN/PT/ES.

## Reporting problems
Open an issue describing what you expected, what happened, your browser, and the language selected. Never paste personal data (home system details, addresses, policy numbers) into an issue — reproduce with invented examples instead.
