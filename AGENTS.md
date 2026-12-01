# Agent rules

These apply to every agent, local or cloud. Keep this file under 40 lines; it is rules, not notes.

## Where things go
- Plans, specs, handoffs, ideation, reviews and other working notes go in `.work/` (git-ignored). This overrides any skill's default, including `docs/superpowers/`. Never put them in `docs/` or the repo root.
- `docs/` holds only `ARCHITECTURE.md`, `CHANGELOG.md` (dated, append-only history of progress and decisions) and `adr/` where it exists. Update them when work lands; add nothing else to `docs/` unless asked.
- Never commit agent state or rule files other than this one: `CLAUDE.md`, `.claude/`, `.codex/`, `.serena/`, `.impeccable/`, `.superpowers/`, `.agents/`.

## Privacy
- Never commit personal information: real names, emails, phone numbers, account or league IDs, friends' names, transcripts, health data, or absolute home-folder paths. Use placeholders and synthetic fixtures.
- Never commit secrets. Read them from the environment; keep `.env*` out of git.
- Commit as a GitHub noreply address, never a personal email.
- Commits are privacy-checked (secrets, personal denylist, docs paths). If a check fails, fix the content; never bypass it.

## This project
- Build/test (Node 22, `npm ci` per package, no CI on the fork so run before merging): `cd frontend && npm test && npm run build`; `cd api && npm test`; `cd mcp && npm test`; `cd native && npm run verify`.
- Dependency-light: the frontend is React, Router and Zustand only and `api/` has three deps. Ask before adding any; `native/` is exempt.
- `frontend/src/lib` is shared with `mcp/` and `native/`: no Vite-only imports there; run `npm run check:node-loadable` (mcp) and `npm run check:shared` (native).
- New API route: add a key to `routes` in `api/server.js` and an entry in `api/openapi.yaml`. UI string: add it to every pack in `frontend/src/locales/`.
- Generated coach assets: never hand-edit; regenerate with `node scripts/build-coach-assets.mjs` (then `--check`).
