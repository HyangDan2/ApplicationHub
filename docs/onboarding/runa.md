# Rúna — onboarding evidence

## What was added

- `data/apps.json` → one `runa` entry:
  ID `runa`, category `Productivity`, version `v0.3.0`, engine `LangGraph.js 1.7.7`,
  release state `preview`, launch `https://hyangdan2.github.io/PKPilot0025/`,
  repository `HyangDan2/PKPilot0025`, sort order 20 (first card on the shelf).
- `assets/apps/runa.jpg` — 960×540 card image (16:9, no distortion) cropped from a
  2880×1800 capture of the **live** app at
  `https://hyangdan2.github.io/PKPilot0025/app/?mode=mock`, mid-run on demo scenario
  `M04 · Chart from CSV data`: tool calls and the chart result in the conversation,
  the workspace files on the left, the completed LangGraph and run metrics on the right.
- `assets/apps/runa-symbol.svg` — the product's own light-theme mark
  (`PKPilot0025/public/brand/runa-mark-light.svg`, transparent, `#8B6CE8`), copied
  unchanged.
- `index.html` + `scripts/build.mjs` — the hero mock's tally is now the published
  catalogue size (`<!--APPS-COUNT-->`), so it can no longer drift from `data/apps.json`.

## What the launch URL actually serves

- `https://hyangdan2.github.io/PKPilot0025/` → HTTP 200 on 2026-12-10 (KST 22:0x),
  document title `Rúna — Browser-Native AI Agent | HD2Lab`, canonical
  `https://hyangdan2.github.io/PKPilot0025/`. The repository is public and its default
  branch is `main`.
- The landing renders the product lockup, the `RUNTIME @langchain/langgraph 1.7.7 /
  RELEASE v0.3.0 · 2026-12-10 / LICENSE MIT` line, and the desktop workspace capture.
- `/PKPilot0025/app/` → HTTP 200. Opened in Chromium: the getting-started dialog offers
  `Try Demo Without API Key` and `Connect AI Provider`; `Skip onboarding` lands on the
  demo workspace.
- Demo run exercised from the hosted page in mock mode (`?mode=mock`): scenario
  `M04 · Chart from CSV data` ran to completion on the real runtime — `workspace_read_file`,
  `csv_analyze` and `create_chart` all returned `ok`, the conversation shows the bar
  chart result, and the inspector drew the completed graph (`START → agent → tools → END`,
  agent 1.59 s, tools 8 ms, 4 LLM calls / 3 tool calls). The screenshot above is that run.

## Release state — v0.3.0 preview

- The hosted build is live and usable, but `HyangDan2/PKPilot0025` publishes **no GitHub
  release** (`gh release list -R HyangDan2/PKPilot0025` returns nothing), and the product
  is a `0.x` line (`package.json` `0.3.0`, `RELEASE_MANIFEST.json` `0.3.0`).
- The card therefore reads `v0.3.0`, engine `LangGraph.js 1.7.7`, `Preview build` and
  `v0.3.0 preview — the browser build is live; no downloadable release is published yet.`
  No `releaseUrl` / `downloadUrl` is carried, so no action row appears beside the card.
- When a release is published, add `releaseUrl`/`downloadUrl` and flip `releaseState`
  to `stable` — the card then offers the artefacts, as Statelia and LJÓMA do.

## Verified, and deliberately not claimed

- Verified: HTTP 200 on both routes, the landing and the app boot from the hosted build,
  a full mock-mode agent run with real tool execution and the live graph inspector, and
  the card image being a capture of that hosted page.
- Not verified here: a run against a real OpenAI-compatible provider (needs the owner's
  key, which the app keeps in memory only); Firefox and WebKit (the product's own QA
  records both as blocked on host libraries); physical iOS/Android devices; and the
  offline/IndexedDB persistence path beyond the demo workspace.
- The app's own repository and deployment were not modified by this registration.

## Checks

    npm run validate   # schema + assets + evidence paths
    npm test           # catalogue behaviour
    npm run build      # dist/ with the new card
    npm run test:e2e   # Chromium checks against dist/
