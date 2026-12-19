<p align="center">
  <img src="hero.png" alt="Nano Manana" width="100%">
</p>

<p align="center">
  <strong>A desktop workstation for AI images and video.</strong><br>
  Google Gemini and Replicate, one node graph, your own API keys.
</p>

<p align="center">
  <a href="https://github.com/stark1ng/nano-manana/releases/latest"><img src="https://img.shields.io/github/v/release/stark1ng/nano-manana?color=7c5cff&label=release" alt="Latest release"></a>
  <a href="https://github.com/stark1ng/nano-manana/releases"><img src="https://img.shields.io/github/downloads/stark1ng/nano-manana/total?color=111&label=downloads" alt="Downloads"></a>
  <a href="https://github.com/stark1ng/nano-manana/stargazers"><img src="https://img.shields.io/github/stars/stark1ng/nano-manana?color=111&label=stars" alt="Stars"></a>
  <a href="https://nano-manana.pages.dev/"><img src="https://img.shields.io/badge/website-nano--manana.pages.dev-7c5cff" alt="Website"></a>
</p>

> **Alpha.** This is an early build. Every release works end to end, but sections still move between versions and behaviour gets settled as they do. Keep your own copies of anything you care about.
>
> **Windows signing.** The installer and the portable exe are not code signed yet, so SmartScreen warns once: press **More info**, then **Run anyway**. Code signing is planned.

Nano Manana is a desktop creative desk. Generate, edit, restore, animate, and upscale without hopping between vendor sites. You bring the keys. The app keeps the workflow, the history, and the routing.

This repository ships **built Electron apps only**. Source is not published here. Site: **[nano-manana.pages.dev](https://nano-manana.pages.dev/)**.

## Download

<!-- release:start -->
Latest release: **[v0.3.35](https://github.com/stark1ng/nano-manana/releases/tag/v0.3.35)** · [what changed](UPDATES.md) · [all releases](https://github.com/stark1ng/nano-manana/releases)

| Platform | File | Use it when |
| --- | --- | --- |
| Windows | [Nano.Manana.Setup.0.3.35.exe](https://github.com/stark1ng/nano-manana/releases/download/v0.3.35/Nano.Manana.Setup.0.3.35.exe) | You want a normal install |
| Windows | [Nano.Manana.0.3.35.exe](https://github.com/stark1ng/nano-manana/releases/download/v0.3.35/Nano.Manana.0.3.35.exe) | You want a portable build |
| Linux | [Nano.Manana-0.3.35.AppImage](https://github.com/stark1ng/nano-manana/releases/download/v0.3.35/Nano.Manana-0.3.35.AppImage) | Any distro. `chmod +x` and run |
| Linux | [nano-manana_0.3.35_amd64.deb](https://github.com/stark1ng/nano-manana/releases/download/v0.3.35/nano-manana_0.3.35_amd64.deb) | Debian, Ubuntu, Mint |
<!-- release:end -->

Since **0.3.13** the app updates itself: **Settings → Updates** compares the build with this page, downloads the new file, and restarts into it. The Windows installer and the Linux AppImage can do that in place. The portable EXE and the DEB cannot replace themselves, so for those the panel opens this page.

Every version's notes: **[UPDATES.md](UPDATES.md)**. Full release history with the binaries: [Releases](https://github.com/stark1ng/nano-manana/releases).

<!-- whatsnew:start -->
## What's new in 0.3.35

- **Four new upscalers on Replicate** — Bria Increase Resolution (images and video), PrunaAI P-Video-Upscale and SeedVR2. The dead `google/upscaler` entry is gone.
- **49 language models from Replicate for Chat and Magic Prompt** — OpenAI GPT-5.6 / 5.4 / 5.2 / 5.1 / 4.1 / 4o, GPT-OSS, Gemini 3 Pro, Gemma 3 and 4, Llama 3, Granite, Phi, Nemotron, Qwen and more.
- **Simple mode filters and memory** — category chips, a provider filter, and models you turned off stay off after the built-in list updates.
- **Section model choice survives restarts**, and the model picker keeps its provider filter.
- **Billing errors name the right provider** — Edit, Spot Edit, Restoration, Photoset and Animate run only the model you picked, and a 402 says which provider is out of credits.
- **New app icon** — the violet monkey, cropped to an app-icon square in the AppImage, the DEB, on Windows and in the Linux panel.
- **Every build bumps the version** — the release panel and the CLI build scripts bump by default.

[Full notes for 0.3.35](https://github.com/stark1ng/nano-manana/releases/tag/v0.3.35)
<!-- whatsnew:end -->

## The desk

<p align="center">
  <img src="generate.png" alt="Generate — prompt, ratio, model, result" width="100%">
</p>

**Generate.** Prompt, aspect ratio, model. The result stays on a checkerboard canvas with download, edit, and send-on actions.

<p align="center">
  <img src="edit.png" alt="Edit — reference image and instructions" width="100%">
</p>

**Edit.** Drop a reference, write the change, pick the output ratio.

<p align="center">
  <img src="spot-edit.png" alt="Spot Edit — paint a region and describe the change" width="100%">
</p>

**Spot Edit.** Paint the region. The rest of the picture stays put.

The same shell also holds Restoration, Scenarios, Photoset, Chat, Animate, Upscale, Tools, and History.

## Themes

**Settings → Appearance** carries five skins, each with a light and a dark variant:

| Skin | Character |
| --- | --- |
| **Classic** | The original grey-blue desk |
| **Modern** | Neutral zinc, flat surfaces, no colour cast |
| **Obsidian** | Violet-black, deep contrast — the skin a fresh install starts on |
| **Lando** | Warm olive and cream, lime accents |
| **Motion** | Indigo-black with violet accents, spring transitions, staggered entrances and hover lift |

A skin is not just a palette swap: every section, panel, picker, portal menu, modal and the **Node API graph** follow it, in light and in dark.

## Connect an API

You need a network connection and at least one key.

1. On first launch, pick a folder if you want settings and history on disk. You can skip it and stay in the app.
2. Open **Node API** — the mode is **Simple**.
3. Paste a key from [Google AI Studio](https://aistudio.google.com/) into the **API Pocket** on the right. A provider card appears with its models already connected to every section; add a [Replicate](https://replicate.com/account/api-tokens) token the same way.
4. Click a card to switch models on and off. The list is cheapest-first, and the chips on each model are the sections it can serve.

Simple mode is the same node graph, assembled from your Pocket keys — not a separate engine. **Graph** opens the full canvas (several keys, failover order, Schema URL, custom models). The Simple graph is a template there: edit it with **Duplicate & edit**, and the original stays as the default.

**API Pocket** is the only place keys live; the old per-category key list is read once, on first launch, and copied into it.

Google covers image, chat, and video. Replicate covers Nano Banana, Flux-class generate, video, and the upscale list. Local ships the client-side upscaler with no key at all.

## Requirements

- Windows 10/11 x64, or a current 64-bit Linux desktop
- Internet access while you generate
- A Google AI Studio key
- A Replicate token if you want those models

macOS is not published yet: a macOS build has to be produced and signed on macOS, it cannot be cross-built from Linux.

## License

Nano Manana is freeware for personal and commercial use. The source is not part of this repository. Redistribution of modified builds is not permitted. See the app license on first launch.

---

If the app saves you time, a ⭐ on this repository helps other people find it.
