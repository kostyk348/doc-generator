# Contributing

Thanks for helping build doc-generator. This guide covers how to build, test and submit a change.

## Build and test

Commands below are copied from CI (.github/workflows/ci.yml):

```bash
npm ci --ignore-scripts --no-audit --no-fund
npm run lint    # tsc --noEmit
npm test        # vitest run
```

Node 22 is used in CI. The app is a Vite + React frontend with an Express server (`server.ts`).

## Reporting a bug

Open an issue and include:

- what you did and what you expected vs. what happened,
- the app version (see `package.json`), your OS and browser or Node version,
- logs or a screenshot if available.

## Security

Please do not open public issues for security problems. Report them privately to the maintainer through GitHub's private vulnerability reporting (Security tab) or by opening a private security advisory.

## Commit style

Use conventional-commit style prefixes where possible, e.g. `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, optionally with a scope, e.g. `fix(auth): ...`.

## Pull requests

- Keep changes focused; small PRs merge faster.
- Link the issue you fix (`Closes #N`) and say what you verified.
- CI runs `npm run lint` and `npm test`; both must pass.
