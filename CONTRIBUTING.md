# Contributing to ARA 3047 — Imaginary Cartographer · Imaginary Islands

Thanks for helping chart islands that do not exist. This is a small, local-first, trilingual (EN/PT/ES) project: one `index.html`, no build step, no server, no tracking.

## Ground rules
- **Local-first, always.** No network calls, analytics, accounts, or remote models.
- **i18n parity.** Every user-facing string, place name, and legend entry must exist in English, Portuguese (pt-BR), and Spanish (es) in the same pull request. A missing translation is a bug, not a follow-up.
- **Single file.** The agent ships as one `index.html` so it works offline and on GitHub Pages without a build.
- **Cartographic craft.** Coast first, named dangers, one protected blank, and scale kept as a promise.

## Before you open a pull request
1. Open `index.html` locally and try your change in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It must pass with no failures. CI runs the same command on every push and pull request.
3. If you touched strings, grep for the key in EN, PT, and ES to confirm parity.
4. Keep commits small and descriptive (for example, `Add Portuguese harbor names`).

## Reporting issues
Include the language, the seed shape or name, the chart you got, and what geography felt wrong. Exported name lists help more than screenshots.

## Code style
Plain HTML/CSS/JS, no dependencies. Match existing formatting, keep functions small, and comment the *why* of mapping choices.
