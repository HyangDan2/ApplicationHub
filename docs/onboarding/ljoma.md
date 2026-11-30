# LJÓMA — onboarding evidence

## What was added

- `data/apps.json` → one `ljoma` entry:
  ID `ljoma`, category `Photo`, version `v1.0.0-rc2`, release state `preview`,
  launch `https://hyangdan2.github.io/PKPilot0021/`,
  repository `HyangDan2/PKPilot0021`, home page `https://hyangdan2.github.io/`,
  contact `hyperdimensionaldesignlab@gmail.com`, sort order 38.
- `assets/apps/ljoma.jpg` — 960×540 card image (16:9, no distortion) resized from a
  1920×937 capture of the **live** launch URL, cropped from the centre to 16:9.
- `assets/apps/ljoma-symbol.svg` — the studio's own `favicon.svg` from the deployed
  build (transparent gradient light mark), copied unchanged.

## What the launch URL actually serves

- `PKPilot0021` had **no `main` branch** when this work started (default was
  `feat/phase-a-foundation`). `main` was created at
  `512bd54e53c14ba903c92167873d0f80c1fc42a0` (= `feat/visualizer-engine-v2`, the
  v1.0.0-rc2 tip) and pushed without force.
- `dist/` is git-ignored, so the static build cannot be served from `main`. A
  `gh-pages` branch was published with the output of `npm run build` at `512bd54`
  (commit `5fa0db8`, including `.nojekyll`); GitHub then enabled Pages automatically
  with source `gh-pages` / `(root)`, build type `legacy`, status `built`,
  HTTPS enforced.
- Verified 2026-11-30: `https://hyangdan2.github.io/PKPilot0021/` → 200 and
  `/assets/index-ClkVpTbu.js` → 200; the studio boots, applies a template, loads the
  final-closure test project and renders a live spectrum in the preview.
- The default branch is still `feat/phase-a-foundation`: changing it needs repository
  admin rights the GitHub App does not have (403), so the owner changes it in
  Settings. It does not affect Pages, the release or this card.

## Release state — v1.0.0-rc2 (2026-11-30)

- Release: https://github.com/HyangDan2/PKPilot0021/releases/tag/v1.0.0-rc2
  (tag on `512bd54`, marked as a pre-release because it is a release candidate).
- Assets: `ljoma-1.0.0-rc2.zip` (15,706,019 B,
  SHA-256 `ba961c27ccca83bb76571a90c92bf488805953c905388d5bb660f4d30fe73f0d`) and
  `ljoma-1.0.0-rc2.zip.sha256`.
- The card therefore reads `Preview build` with the note above and offers
  `Release notes` and `Portable download` in the action row. No `v1.0.0` tag exists:
  the code and the packaged archive are both `1.0.0-rc2`, and a final `v1.0.0`
  needs its own version bump, rebuild and re-packaging.

## What is deliberately absent

- No licence key, account or paywall in the hosted studio.
- No claim that the hosted page renders video on its own: MP4 export, thumbnails and
  the YouTube package require the local companion (`127.0.0.1`) plus FFmpeg. The
  card description says so.

## What was NOT verified

- **MP4 export from the hosted build was not exercised** (no companion is running
  locally in the capture session). Export is covered by the project's own Linux QA
  (`RELEASE_NOTES.md`), not by this catalogue check.
- macOS and Windows launchers and hardware encoders remain untested, as the
  project's `KNOWN_LIMITATIONS.md` states.
- `PKPilot0021` has no CI (the GitHub App has no `workflows` permission), so `dist/`
  for `gh-pages` was built locally from `512bd54` with `npm run build`.

## Checks

    npm run validate   # schema + assets + evidence paths
    npm test           # catalog behaviour
    npm run build      # dist/ with the new card
    npm run test:e2e   # Chromium checks against the built output
