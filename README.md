<div align="center">

# Shard

**A modern client for GemStone IV.**

[![Latest release](https://img.shields.io/github/v/release/GS-Auchand/shard-releases?label=latest&color=608cf0)](https://github.com/GS-Auchand/shard-releases/releases/latest)

### [⬇&nbsp; Download the latest version](https://github.com/GS-Auchand/shard-releases/releases/latest)

</div>

---

Shard is a fast, modern frontend for [GemStone IV](https://www.play.net/gs4/) — a
ground-up replacement for the old Wrayth / Stormfront client, built with Electron,
React, and TypeScript. It speaks the game's protocol natively and renders the
stream into clean, dockable panels.

## Download & install

1. Open the [latest release](https://github.com/GS-Auchand/shard-releases/releases/latest).
2. Download **`Shard-Setup-<version>.exe`** (Windows).
3. Run it — Shard installs for your user and launches itself.

Shard **updates itself automatically**: once installed, it checks for new versions
on launch and installs them silently in the background, so you only ever download
an installer once.

> The first launch may trigger a Windows SmartScreen warning, because the builds
> aren't code-signed yet. Choose **More info → Run anyway**.

## What you get

- **Native GemStone IV protocol** — room, vitals, hands, spell prep, active spells,
  injuries, encumbrance, experience, and more, each parsed into its own panel.
- **A layout that's yours** — a drag-resizable panel grid you arrange however you
  like, saved per character.
- **Power tools** — macros, custom highlights, scripts, in-app maps, ambient
  themes, and multi-character login (Facets).
- **Lich, optional** — connect through Lich for scripting, or go straight to the
  game. Your call, per character.

## Requirements

- **Windows 10 / 11** (x64; also runs on ARM64 via emulation).
- A GemStone IV account.

> macOS `.dmg` builds are attached to each release as well, but they're unsigned
> and don't auto-update yet — treat them as experimental.

## About this repository

This repo hosts the **downloads and the auto-update feed** for Shard. The source
code is maintained privately; only the published builds live here.

Shard is an independent project and is not affiliated with or endorsed by
Simutronics. GemStone IV is a trademark of Simutronics Corp.
