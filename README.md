<div align="center">

# Saga

**A modern client for GemStone IV and DragonRealms**

[![Latest release](https://img.shields.io/github/v/release/GS-Auchand/saga-releases?label=latest&color=608cf0)](https://github.com/GS-Auchand/saga-releases/releases/latest)

### [⬇&nbsp; Download the latest version](https://github.com/GS-Auchand/saga-releases/releases/latest)

</div>

---

Saga is a fast, modern frontend for [GemStone IV](https://www.play.net/gs4/) and DragonRealms: a
ground-up replacement for the old Wrayth / Stormfront client, built with Electron,
React, and TypeScript. It speaks the game's protocol natively and renders the
stream into clean, dockable panels.

## Download & install

1. Open the [latest release](https://github.com/GS-Auchand/saga-releases/releases/latest).
2. Download **`Saga-Setup-<version>.exe`** (Windows).
3. Run it. Saga installs for your user and launches itself.

Saga **updates itself automatically**: once installed, it checks for new versions
on launch and installs them silently in the background, so you only ever download
an installer once.

> The first launch may trigger a Windows SmartScreen warning, because the builds
> aren't code-signed yet. Choose **More info → Run anyway**.

## What you get

- **Native GemStone IV and DragonRealms protocol:** room, vitals, hands, spell prep, active spells,
  injuries, encumbrance, experience, and more, each parsed into its own panel.
- **A layout that's yours:** a drag-resizable panel grid you arrange however you
  like, saved per character.
- **Power tools:** macros, custom highlights, scripts, in-app maps, ambient themes,
  and multi-character login (Facets).
- **Lich, optional:** connect through Lich for scripting, or go straight to the
  game. Your call, per character.

## Requirements

- **Windows 10 / 11** (x64; also runs on ARM64 via emulation).
- A GemStone IV or DragonRealms account.

> macOS `.dmg` builds are attached to each release as well, but they're unsigned
> and don't auto-update yet, so treat them as experimental.

## About this repository

This repo hosts the **downloads and the auto-update feed** for Saga. The source
code is maintained privately; only the published builds live here.

Saga is an independent project and is not affiliated with or endorsed by
Simutronics. GemStone IV is a trademark of Simutronics Corp.
