# Update log

Short revision notes, newest first — what went into each build. This is the prose companion to
`VERSIONS.md` (which only lists build artifacts) and to GitHub Releases (which hold the binaries).

---

## 0.3.35 — 2026-12-19 · Replicate catalog, Simple filters, honest billing

**Goal.** Bring the Replicate catalog up to date and clear what got in the way of using it: new
upscalers and chat models, Simple mode filters, billing errors that name the right provider, and a
version number that goes up with every build.

**Added**

- Four Replicate upscalers: Bria Increase Resolution (images, 2× / 4×, keeps alpha), Bria Video
  Increase Resolution (2× / 4×, audio passthrough, container and codec choice), PrunaAI
  P-Video-Upscale (720p / 1080p / 2K / 4K, turbo) and SeedVR2 (3B / 7B, colour fix, steps).
  `google/upscaler` is gone.
- 49 language models from Replicate for Chat and Magic Prompt (OpenAI GPT-5.6 / 5.4 / 5.2 / 5.1 /
  4.1 / 4o, GPT-OSS, Gemini 3 Pro, Gemma 3 / 4, Llama 3, Granite, Phi, Nemotron, Qwen, GLM 5.3
  Flash). Picking a Replicate LLM in Chat routes the conversation to Replicate; Magic Prompt
  rewrites with it too.
- New app icon: the violet monkey cropped to an app-icon square with rounded corners and
  transparent edges — AppImage, DEB, Windows, window icon, Linux panel.

**Behaviour and fixes**

- Simple mode cards get category chips (LLM, Images, Video, Upscale) and a provider filter; the
  selection is remembered per provider.
- Updating the built-in Simple model list keeps the models you turned off off; a hard reset stays
  available.
- Generate, Edit and the rest remember the model you picked across restarts; the model picker keeps
  its provider filter.
- Edit, Spot Edit, Restoration, Photoset and Animate pass `onlyPreferred` — only the selected model
  runs, and a 402 names the provider that is out of credits with its own top-up link.
- `bump-version` runs on every build by default (panel checkbox and CLI scripts).
- Replicate catalog audited against live Replicate: every listed model exists, every required input
  is sent, pinned community versions match `latest_version`, both output shapes are handled.
- Expired `gemini-omni-1.1-flash` entry removed.

**Shipped.** `v0.3.35` — AppImage, deb, Windows nsis + portable.

---

## 0.3.28 — 2026-11-26 · Simple mode

**Goal.** One engine, two views: keep the node graph as the only router, and add "Simple" — a view
that assembles a graph from the API Pocket keys and shows provider cards with model toggles instead
of a canvas. Dropping a key had to be enough for every section to work.

**Added**

- `src/modules/node-graph/simple-profile.ts` — builds and syncs the Simple graph (one provider node
  per Pocket key → one model pool → one section node with all 9 section ids), curated seed rows,
  per-model toggles, bulk toggles, local keyless provider, Magic Prompt chain, `forkSimpleProfile()`.
- `src/modules/node-graph/simple-ids.ts` — `SIMPLE_PROFILE_ID = 'simple-auto'`, shared to avoid an
  import cycle between the graph store and settings.
- `src/modules/node-graph/ui/SimpleMode.tsx` — the cards screen, full-screen model panel (portalled),
  "not active" banner, counter, All/None, role chips.
- `src/modules/settings/profile-defaults.ts` — per-profile section defaults, so a model picked in
  Advanced no longer changes what Simple runs.
- Settings: `simpleMode`, `lastGraphProfileId`, `profileDefaults` are persisted; legacy per-category
  keys are migrated into the Pocket once (`seedPocketFromLegacyKeys`).
- 7 section modules now resolve their start model through `getDefaultModel(section)`.

**Behaviour**

- `nodeGraphMode` is always `true`; `simpleMode` only switches the view. Sections keep reading the
  router, so Simple can't fall back to stale `<option>` rows or dead model ids.
- Selecting a profile in the list changes what routes, never what you see — the canvas returns only on
  **Graph** or **Activate**. State is spelled out: `● Active · Simple` / `● Active` / `Activate`.
- The Simple graph is a template: read-only on the canvas, `deleteProfile` ignores it, editing forks it
  into «Simple (my)».
- Seed = up to 15 models per provider: cheapest per section first, then cheapest of the rest, with
  upscale and animate capped at 2 each.

**Fixed while testing**

- Unmounting the canvas flushed the Advanced node set into the Simple profile (Simple could open on the
  advanced graph) — both writers now refuse `SIMPLE_PROFILE_ID`.
- **Graph** with no user profile stayed on the Simple graph — a starter profile is created instead.
- The Active badge depended on the view flag; an active Simple read as plain "Active".
- Changing the profile from the bar left the view in Simple with a foreign profile live.
- An all-off pool was dropped on the next Pocket save; empty pools are legitimate now.

**Verified.** `tsc --noEmit` clean; router probe on the real graph: 9 nodes / 9 edges / **81 routes**
(generate 16, chat 9, edit · spot-edit · restoration · scenarios · photoset 10 each, upscale 3,
animate 3); no keyless route except the client-side upscaler; no shut-down Google id; Magic Prompt adds
no Chat route.

**Shipped.** `v0.3.28` — AppImage, deb, Windows nsis + portable. Release notes carry this text plus the
folded 0.3.25 notes. Rollback list: `backups/RESTORE-simple-mode.2026-11-26.md`.

---

## 0.3.25 — 2026-11-25 · Theme pass

Colour was measured, not eyeballed: every text node in 12 sections × 5 skins × 2 modes was sampled and
scored against its real background.

- **Classic** — light mode painted the console panels (Activity Log, Budget, Updates) with dark-only
  tokens (buttons at 1.1–1.3:1). They got a light token set; muted text, hotkey chips, placeholders and
  the red Reset button now clear 4.5:1.
- **Modern** — shared chrome and Tailwind slate painted the zinc skin blue; the grey scale is re-pointed
  to zinc inside `ui-modern`.
- **Obsidian** — semi-transparent variants and hand-written slate values (`#374151`, `#1f2937`) stayed
  blue on the violet canvas; all mapped, console panels got violet tokens.
- **Lando** — its grey-text remap was not scoped to dark mode (zoom **Default** at 1.28:1, **Updates**
  title at 1.15:1); dark maps grey text to light olive, light mode got the muted/red/accent lifts.
- **Motion** — washed-out hints, scale ticks and a lime caption at 1.92:1 in light mode.
- **Node API graph** — each skin got its own light palette (mid-tone canvas, lighter panels, near-white
  nodes); portalled menus (model picker, node gear, Pocket list, grid options, Share/Backup, align
  toolbar, Edit pool, Section modals) follow the active skin instead of staying dark slate; node inks
  darkened inside the graph; grid tool caption and options menu de-hardcoded.
