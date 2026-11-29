# Spoon

## What it is
A Windows Git client (Electron + React + TypeScript) with AI commit messages. It drives the
system `git` (Git for Windows + Git Credential Manager). Users install it from GitHub Releases.

## Layout
- `src/main` – Electron main process: git calls (`git.ts`), credentials, AI providers, store.
- `src/preload` – the IPC bridge between main and renderer.
- `src/renderer` – the React UI.
- `src/shared` – types and pure helpers used by both sides.
- `tests/unit`, `tests/e2e` – the test suites. `tests/TEST_PLAN.md` maps features to tests.
- `scripts/` – dev launcher, icon build, older visual checks, screenshots.

## Run and test
- Install: `npm install` (Node 20+, Git for Windows).
- Dev: `npm run dev`. Built app without Vite: `npm start`.
- Before you call a change done:
  - Change only under `src/main` or `src/shared`: `npm run test:unit` (~3 min).
  - UI change, release, or "test everything": `npm test` (unit + E2E, ~17 min).
  - Styling or button change: also `npm run test:visual`.
- Run one E2E file at a time. They drive real Electron windows.
- The `test-spoon` skill (`.claude/skills/test-spoon`) explains how to read failures and known
  bugs (`BUG-xx` todo tests). Never weaken a test to make it pass.
- New or changed feature: add the tests in the same change and update `tests/TEST_PLAN.md`.

## Release
1. Bump `version` in `package.json` and `package-lock.json`. Commit `chore: bump version to X.Y.Z`.
2. `npm test` passes.
3. `npm run pack` builds `dist/Spoon-Setup-X.Y.Z.exe` and `dist/latest.yml`.
4. Create GitHub release `vX.Y.Z` on `elgodox/spoon` and upload both files.
   The auto-updater reads `latest.yml`, so never skip it.

Steps 1–4 only with the maintainer's OK.

## Rules
- Branches: `main` is what ships. Work on `feat/…`, `fix/…`, `docs/…` and merge when tested.
- Commits: conventional prefixes (`feat:`, `fix:`, `test:`, `chore:`, `docs:`).
- Push, tags, releases and deleting branches: only with the maintainer's OK.
- Keep AI actions local: AI message and AI commit never push; push stays a separate action.
- Secrets: API keys, tokens and Git passwords live in the user's `%APPDATA%\spoon\spoon.json`
  (passwords encrypted by Windows). Never commit keys, never log them, never send them anywhere
  except the provider the user picked.
- Tests stay sandboxed: never point them at real repos, the real home folder, real AI accounts or
  the real Windows Credential Manager (`SPOON_NO_SYSTEM_CREDS=1`).

## When a session ends
- Say what you changed and which tests you ran, with the result.
- Maintainer's agents: update the "Spoon" page in the Proyectos collection (tasks and history).
