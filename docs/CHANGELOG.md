# Changelog

Work in this fork since it diverged from `DuarteSantos8/openGym`, newest first. Upstream
history is not repeated here. Native phase numbers refer to the phased plan in
`docs/sprints/2026-10-30-native-workout-prd.md`.

## 2026-11-28 — README explains the agent-assisted workflow
- README describes how the native app was built with coding agents, with tests as the guardrail.

## 2026-11-19 — Credit upstream, drop a stale brief
- README gained a section crediting upstream for the base project.
- Removed the 6 November science-lane brief from `docs/`.

## 2026-11-16 — Dependency and Node 25+ fixes
- API: raised `undici` to 7.30.2 for eight high-severity advisories.
- Patched vulnerable transitive packages in `frontend/` and `mcp/`.
- Frontend tests stay green on Node 25+ (its built-in `localStorage` is disabled for test workers).

## 2026-11-11 — Native Plan authoring (phase 7E)
- Routines can be renamed, copied, deleted, added to and removed from in the native app.
- Schedule edits are carried as one pending change and round-trip through the API; dead routine pins are cleaned up.
- Custom exercises and pyramid sets added; simulator and device acceptance rows recorded.

## 2026-11-10 — Native WHOOP card and TestFlight prep (phases 8 and 9)
- Read-only WHOOP card (recovery, strain, recent cardio) backed by `api/whoop-*.js` with per-user AES-256-GCM encrypted tokens; disconnect waits for the server-side revoke.
- WHOOP audit events are `auth.whoop.*` with dashboard labels; troubleshooting docs added.
- Phase 9 device acceptance log, TestFlight steps and export-compliance answer written.

## 2026-11-09 — Native feedback layer
- Rest alerts ask for notification permission in context and never block the reconcile queue.
- Haptics and motion for logged sets, finished rests and the next exercise.

## 2026-11-08 — Native storage and set defaults
- Added `expo-sqlite` and a session database handle; kill-and-reopen tests run on real SQLite.
- Exercises open at the last session's top working weight, skipping excluded sessions as the web does.
- Rest timers survive an app kill.

## 2026-11-07 — Native engine hardening
- Failed timer checkpoints surface to the user; SQLite checkpoint failure regression retained as a test.
- Phase 2 engine hardening PRs merged (fold, discard and queued-check paths).

## 2026-11-06 — Native phases 0, 2 and 4 land
- Phase 0: Expo app scaffold with a guarded shared-logic boundary (`native/` imports `frontend/src/lib` only via one module), HealthKit adapter and device gates.
- Phase 2: durable workout journal with drafts, edit, undo, finish and recovery after termination.
- Phase 4: science register in `docs/science/` (every training rule has an entry; a test fails if code and docs disagree), warm-up prompt, double progression, effort (reps left) and the "Why this?" sheet. Weekly volume targets stay unset until a source is read.
- Phase 1 shell decisions (five tabs, visual system) recorded in `docs/sprints/`.

## 2026-11-05 — Native workout sprint plan
- Added the native workout PRD: product spec, ten phases (foundation through web retirement) and science evidence list.

## 2026-10-28 — Tide palette and repository hygiene
- Tide palette refined with blue workout states, quieter glass motion and contrast fixes.
- App icons and launch artwork matched to Tide.
- Public engineering docs maintained; local development artifacts excluded from git and Docker context.

## 2026-10-27 — Athletic clay and glass styling
- Added clay and glass styling with responsive motion.

## 2026-10-24 — UI polish batch
- Merged a series of UI pull requests: theme, Home "today" view, PR celebration, strength stats, training nudges, exercise filters, rounded numerals, rest ring, body-weight trend, weekly recap, plain-language coverage and empty states.
- Security-fix PR merged.

## 2026-10-22 — Training correctness and workout loop
- Enforced load identity and unitless setting boundaries; retained mixed load labels and per-side confirmation.
- Workout sheets are keyboard accessible and allow text zoom; Focus and List layouts, rest and reviewed exercise replacements added.
- Accepted schedules persist across mode changes and sync.
- Patched build/test dependencies and removed unused asset tooling.

## 2026-10-21 — Equipment stations and replacements
- Exact equipment stations and training metadata snapshots; partial-side work preserved; dumbbell load meaning unified.
- Exercise replacements are explained, future-plan swaps previewed, and fuzzy suggestions respect equipment exclusions.
- README rewritten as plain project docs; `WEB_PORT` defaults to localhost.

## 2026-10-20 — Fork set up
- Forked from upstream; ignored `coach-auth/`.
- Removed upstream distribution and packaging files and the native Capacitor shells (`@capacitor/*` deps and `lib/mobile.js` gating remain).
