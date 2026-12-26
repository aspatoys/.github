<div align="center">

<img width="112" height="112" alt="Astral Party Toys" src="https://github.com/user-attachments/assets/5033cec1-86a9-41ef-8bda-af56f36a3a0e" />

# Astral Party Toys

[简体中文](https://github.com/aspatoys/.github/blob/main/profile/README.md) · **English**

**Cross-platform open-source toolkit, mod loader, and community ecosystem for _Astral Party_**

Replay Analysis · Mod & Content Pack Ecosystem · Cross-Platform · Online Services

[![Forge Market](https://img.shields.io/badge/Forge%20Market-forge.hiynet.com-E9546B?style=flat-square)](https://forge.hiynet.com)
[![Replay Web](https://img.shields.io/badge/Replay%20Web-replay.astralparty.org-3B82F6?style=flat-square)](https://replay.astralparty.org)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/SZaYSwGX94)
[![Telegram](https://img.shields.io/badge/Telegram-Join%20Group-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/+w2DlSFq8qdg1NjRl)
[![QQ Channel](https://img.shields.io/badge/QQ%20Channel-Join-12B7F5?style=flat-square)](https://pd.qq.com/s/0jt9c30c1p)
[![License](https://img.shields.io/badge/license-AGPL--3.0%20%2F%20MIT-555?style=flat-square)](#license--disclaimer)

[Windows App](https://github.com/higashitaniyume/AstralParty.Toys/releases/latest) · [CesiumLoader](https://github.com/higashitaniyume/CesiumLoader) · [Android App](https://github.com/aspatoys/AstralParty.Toys.Android/releases/latest) · [Forge Marketplace](https://forge.hiynet.com) · [Online Replay Inspector](https://replay.astralparty.org)

</div>

---

## Overview

**Astral Party Toys (`aspatoys`)** is an open-source ecosystem of companion tools, mod loaders, and community services for _Astral Party_ across **Windows, Android, iOS, Linux, and the Web**—covering replay inspection, character & card content pack authoring, mod distribution, and PVE spectator lookup.

## Core Projects

| Project | Platform / Stack | Description |
| --- | --- | --- |
| [**AstralParty.Toys**](https://github.com/higashitaniyume/AstralParty.Toys) | Windows x64 · .NET 8 / React 19 | Full-featured Windows desktop toolkit: replay library & frame-level analysis, Content Patcher studio, mod profiles & marketplace, mobile device deployment, multi-profile launching, speed control, and storage cleanup |
| [**CesiumLoader**](https://github.com/higashitaniyume/CesiumLoader) | Windows / Mobile · C++ / .NET Standard 2.0 | Mod loader and SDK for Unity IL2CPP + HybridCLR, bundled with dozens of built-in mods, Roslyn analyzers, and the `apcsm` CLI |

## Organization & Ecosystem Repositories

| Repository | Platform / Stack | Description |
| --- | --- | --- |
| [**AstralParty.Toys.Android**](https://github.com/aspatoys/AstralParty.Toys.Android) | Android 9+ · Kotlin / Compose | Android companion app: install and manage the mobile CesiumLoader, mod configs, and content packs via Shizuku or Root, with an integrated marketplace and resumable downloads |
| [**AstralParty.Toys.ContentPatcherWorkbench**](https://github.com/aspatoys/AstralParty.Toys.ContentPatcherWorkbench) | Windows · .NET 10 / WPF / C++ | High-performance native desktop IDE for `ContentPatcherMod` packs: visual editing & packaging for static / `.usm` animated cards, character sprites & atlases, skill cut-ins, and Wwise audio |
| [**AstralPartySpectator**](https://github.com/aspatoys/AstralPartySpectator) | Docker · .NET 10 / Next.js 16 | Standalone PVE spectator hand-lookup service with a public web UI, `HandViewerMod`-compatible `/query` API, and admin dashboard |
| [**replayweb**](https://github.com/aspatoys/replayweb) | Web · Next.js / Cloudflare Workers | Source code for the online replay inspector hosted at [replay.astralparty.org](https://replay.astralparty.org) |
| [**AstralParty.Toys.iOS**](https://github.com/aspatoys/AstralParty.Toys.iOS) | iOS · Python (`house_arrest`) | Reference implementation for jailbreak-free, no-re-signing iOS mod loading; for everyday setup, use the **Mobile Devices** tab in Windows `AstralParty.Toys` |
| [**AstralParty.Toys.Linux**](https://github.com/ParticleG/AstralParty.Toys.Linux) | Linux (Experimental) | Community-maintained native Linux client with Steam / Proton detection, launching, and CesiumLoader management |

## Online Services

- **Forge Hiynet Marketplace** — <https://forge.hiynet.com>
  Community directory for mods and content packs, supporting direct browsing, SHA-256 verified installs in desktop & Android apps, and one-click `aspatoys://` deep links.
- **Online Replay Inspector** — <https://replay.astralparty.org>
  Inspect match summaries, player performance, per-turn events, and chip drafts directly in your browser with no local installation.

## Quick Start

### Windows

```powershell
winget install Hiynet.AstralParty.Toys
```

Or download an installer / portable package manually from [AstralParty.Toys Releases](https://github.com/higashitaniyume/AstralParty.Toys/releases/latest).

### Android

Download the APK from [AstralParty.Toys.Android Releases](https://github.com/aspatoys/AstralParty.Toys.Android/releases/latest) (requires Android 9+ with Shizuku or Root).

### iOS

Connect your iPhone or iPad to a Windows PC via USB and tap **Trust This Computer**, then open **AstralParty.Toys → Mobile Devices** on Windows to deploy the loader (no jailbreak, no IPA decryption, no re-signing).

### Mod Development

Install the CesiumLoader CLI and check the [SDK Overview](https://github.com/higashitaniyume/CesiumLoader/blob/master/docs/SDK-Overview.md):

```powershell
dotnet tool install -g apcsm
```

## Community & Feedback

- **Discord**: [discord.gg/SZaYSwGX94](https://discord.gg/SZaYSwGX94)
- **Telegram**: [Join group](https://t.me/+w2DlSFq8qdg1NjRl)
- **QQ Channel**: [Join here](https://pd.qq.com/s/0jt9c30c1p)
- **QQ Groups**: `1071939984` (Primary) / `1132381330` / `1078464597`

## License & Disclaimer

- Refer to the `LICENSE` file in each repository for exact licensing terms (core desktop/mobile apps and loader are licensed under **AGPL-3.0**; `CesiumLoader.SDK` is licensed under **MIT**).
- This organization is an unofficial open-source community project and is not affiliated with or endorsed by the developers or publishers of _Astral Party_.
