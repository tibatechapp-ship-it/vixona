# Contributing

Thank you for considering a contribution to Vixona Technologies projects.

## Quick start

```bash
git clone https://github.com/tibatechapp-ship-it/<repo>.git
cd <repo>
pip install -e ".[dev]"
pytest -q
```

## Workflow

1. **Open an issue first** for anything larger than a one-line fix — label it
   `enhancement` or `good first issue` and we will scope it with you.
2. **Branch** from `main` using `feat/`, `fix/`, or `docs/` prefixes.
3. **Keep the gates green** — CI runs tests, lint, type checks, and security
   scans. A failing gate blocks merge.
4. **Sign off** — commits must be signed off (`git commit -s`) and PRs need one
   approving review before merge.

## Commit and PR conventions

- Conventional-ish prefixes: `feat:`, `fix:`, `docs:`, `test:`, `chore:`,
  `build:`.
- One logical change per PR; keep diffs reviewable.
- Every public function needs a docstring; every bug fix needs a regression
  test.
- Arabic-first: user-facing strings and docs must work in RTL, and new docs
  should exist in Arabic (English is welcome as a second language).

## Quality expectations

- Tests for new behaviour, including failure paths.
- No secrets, tokens, or credentials in code, logs, or fixtures.
- Dependencies must pass the repository's vulnerability scan (Dependabot plus
  static analysis).

## Code of Conduct

Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).
