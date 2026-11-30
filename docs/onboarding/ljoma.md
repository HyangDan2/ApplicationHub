# LJÓMA — onboarding evidence

## What was added

- `data/apps.json` → one `ljoma` entry:
  ID `ljoma`, category `Photo`, version `v1.0.0`, release state `stable`,
  launch `https://hyangdan2.github.io/PKPilot0021/`,
  repository `HyangDan2/PKPilot0021`, home page `https://hyangdan2.github.io/`,
  contact `hyperdimensionaldesignlab@gmail.com`, sort order 38.
- `assets/apps/ljoma.jpg` — 960×540 card image (16:9, no distortion) resized from a
  1920×937 capture of the **live** launch URL, cropped from the centre to 16:9.
- `assets/apps/ljoma-symbol.svg` — the studio's own `favicon.svg` from the deployed
  build (transparent gradient light mark), copied unchanged.

## What the launch URL actually serves

- `PKPilot0021` now has a `main` branch. It was created at
  `53a81bd1cd90706ba5195818a598daef429a8565` and fast-forwarded to
  `ec829d7ae817db5cdb3754a5034b96c28a7b960b` (the v1.0.0 release commit) without force.
  The repository's default branch is still `feat/phase-a-foundation`: changing it needs
  repository admin rights the GitHub App does not have (403), so the owner changes it in
  Settings. It does not affect Pages, the release or this card.
- `dist/` is git-ignored, so the static build cannot be served from `main`. A
  `gh-pages` branch serves the Pages site: commit
  `13776805fa450ac750ae6744665c77dfbaa50450` was published from `npm run build` at
  `ec829d7`, with `.nojekyll` kept. Pages source is `gh-pages` / `(root)`, build type
  `legacy`, HTTPS enforced, and the build for that commit reports `built`.
- Verified 2026-11-30: `https://hyangdan2.github.io/PKPilot0021/` → 200, the document
  declares `ljoma:version` `1.0.0`, and the studio boots, loads a template and renders a
  live spectrum in the preview.

## Release state — v1.0.0 (2026-11-30)

- Release: https://github.com/HyangDan2/PKPilot0021/releases/tag/v1.0.0
  (tag on `ec829d7`, a regular release — `prerelease: false`, `draft: false`).
- Assets: `ljoma-1.0.0.zip` (20,258,662 B,
  SHA-256 `e1b36a57fed4e5e9d698818062ecd640f30ec28934e7408e1fa9803f44fc946b`) and
  `ljoma-1.0.0.zip.sha256`. GitHub stores the same digest on the uploaded asset.
- The studio ships **twelve visualizer presets** — four V2.1 premium references
  (PURE · SILK · PRISM · NOVA) and eight classic presets (Soft Breathing, Aurora Silk,
  Idol Bounce, City Groove, Bass Impact, Digital Beat, Stardust, Cinematic Rise) — with
  eight scene templates.
- Build gates at `ec829d7`: `tsc --noEmit` · `tsc -p tsconfig.companion.json` ·
  `vite build` · `companion:build` all pass; `vitest run` = 25 files / 235 tests.
- The card therefore reads `v1.0.0` with no state badge (`stable` blocks the preview
  badge) and offers `Release notes` and `Portable download` in the action row.

## What is deliberately absent

- No licence key, account or paywall in the hosted studio.
- No claim that the hosted page renders video on its own: MP4 export, thumbnails and
  the YouTube package require the local companion (`127.0.0.1`) plus FFmpeg. The
  card release note says so.

## What was NOT verified

- **MP4 export from the hosted build was not exercised** (no companion is running
  locally in the capture session). Export is covered by the project's own Linux QA
  (`RELEASE_NOTES.md`), not by this catalogue check.
- macOS and Windows launchers and hardware encoders remain untested, as the
  project's `KNOWN_LIMITATIONS.md` states.
- `PKPilot0021` has no CI (the GitHub App has no `workflows` permission), so `dist/`
  for `gh-pages` was built locally from `ec829d7` with `npm run build`.

## Checks

    npm run validate   # schema + assets + evidence paths
    npm test           # catalog behaviour
    npm run build      # dist/ with the new card
    npm run test:e2e   # Chromium checks against the built output
