# AGENTS.md

Instructions for AI coding agents and contributors. Details: `README.md`, `CONTRIBUTING.md`.

## Purpose

Local memory plugins for OpenClaw (checkpoint injection, Qdrant semantic memory, auto-capture,
preference learning and experimental cognitive plugins). Everything stays on the local machine.

## Setup

```bash
npm ci          # Node.js >= 20
```

## Test and lint

```bash
npm test               # node --test, no external services
npm run lint
npm run format:check   # fix with: npm run format
```

CI (`.github/workflows/test.yml`) runs lint, format check and tests on Node 20 and 22.

## Rules

- Zero runtime dependencies by design — do not add new dependencies.
- No cloud dependencies, external API calls, telemetry or tracking.
- No breaking changes to plugin interfaces without prior discussion.
- Style: 2-space indent, `"use strict"`.
- If behavior changes, update the relevant `SKILL.md` and `README.md`.

## Pull requests

- Work on a feature branch, open a pull request against `master`, CI must be green.

## Never

- Commit secrets, API keys, memory data or personal information.
