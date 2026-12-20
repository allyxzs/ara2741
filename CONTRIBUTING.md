# Contributing to ARA 2741 — Field Biologist · Butterflies

Thank you for improving this local-first, trilingual field-biology agent for butterflies.

## Ground rules
- **Local-first:** no accounts, trackers, remote fonts or network calls for core features. Field records stay in the browser until exported.
- **i18n parity:** every user-facing string must exist in English, Português (pt-BR) and Español. Update all three READMEs together when behaviour changes.
- **Scientific integrity:** preserve effort, zeros, methods and identification uncertainty (`cf.`, morphotype, life stage) in every export.
- **Wildlife ethics:** do not encourage collecting or handling without permits, trampling host plants, or publishing precise rare-species locations.
- **Accessibility:** visible keyboard focus, explicit labels and sufficient contrast in all languages.

## Development
Open `index.html` directly — no build step. Keep the page self-contained and dependency-free.

## Tests
Run before every pull request:

```sh
node tests/run.mjs
```

Update `tests/run.mjs` when structure, language keys or required files change. CI runs the same command.

## Pull requests
State the field workflow changed, languages verified, test output, and any effect on exported data. Prefer small focused commits.

## Português
Mantenha local-first, paridade EN/PT/ES, integridade científica e execute `node tests/run.mjs` antes de enviar.

## Español
Mantenga local-first, paridad EN/PT/ES, integridad científica y ejecute `node tests/run.mjs` antes de enviar.
