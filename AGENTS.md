# Agent Guide

Bhasha is a browser-based live translation service for events: one translator publishes, thousands of people listen. Read `README.md` before product work; it is the source of truth for the product, architecture and stack. `docs/runbook.md` is for production debugging and recovery.

## Product rules

- Voice only, and participants are receive-only: they never get permission to publish audio or video.
- Realtime access uses short-lived LiveKit tokens made by the server.
- A stream is "Live" only when the translator is connected, an audio track is published and audio was heard recently.
- A listener counts as active only once connected, never on a token or a request.
- A listener's IP address and user agent are stored only as telemetry for signed-in admins. Heartbeats never write IP data.
- Phones come first: audio starts only after a tap, reconnect controls stay visible, and iPhone Safari and Android Chrome are tested before a real event.

## Documentation lookup

Look up current docs, not memory, for LiveKit (server and client SDKs), better-sqlite3, Hono, auth libraries, Docker Compose and Caddy:

```bash
npx ctx7@latest library "<official library name>" "<question>"   # find the /org/project id
npx ctx7@latest docs <libraryId> "<question>"
```

## Before committing

While iterating, a scoped check is enough (`npm test` or `npm run typecheck` with `--workspace apps/web` or `apps/api`). Before every commit run `npm run lint`, `npm run format:check` and `npm run test:regression` (tests, typecheck and the Playwright e2e). ESLint warnings are allowed, errors are not. Vitest strips types, so passing tests do not mean the types are right.

Get an independent review for security, realtime, persistence or cross-client changes. Commit only when the user asks.

LiveKit and session secrets live outside the repository: check that they exist when needed, but never print, copy or commit them.

## Delegating to other agents (optional)

`scripts/claude_run.py` runs long Claude Code tasks ([how](docs/claude-run-harness.md)) and `scripts/codex_par.py` runs parallel `codex exec` jobs (its header explains the commands and the sandbox).

- Codex jobs run with **no OS sandbox** by default, because stricter modes block vitest. Pass `--sandbox read-only` for reviews and research.
- Parallel writers each need their own worktree. Give every job an absolute path, the files it may change (`allowed_files`, checked by `codex_par.py audit`) and the exact test commands, and have it run `tsc`.
- The top-level agent owns git and checks the results itself: delegated agents never commit or rewrite history.

Issues: `docs/agents/issue-tracker.md`.
