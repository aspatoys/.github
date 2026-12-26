<div align="center">

<img width="112" height="112" alt="Astral Party Toys" src="https://github.com/user-attachments/assets/5033cec1-86a9-41ef-8bda-af56f36a3a0e" />

# Astral Party Toys

**简体中文** · [English](https://github.com/aspatoys/.github/blob/main/profile/README.en.md)

**《吉星派对 / Astral Party》跨平台开源工具箱、模组加载器与社区生态**

回放复盘 · 模组与内容包生态 · 跨平台支持 · 在线服务

[![Forge Market](https://img.shields.io/badge/Forge%20市场-forge.hiynet.com-E9546B?style=flat-square)](https://forge.hiynet.com)
[![Replay Web](https://img.shields.io/badge/在线复盘-replay.astralparty.org-3B82F6?style=flat-square)](https://replay.astralparty.org)
[![Discord](https://img.shields.io/badge/Discord-加入社区-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/SZaYSwGX94)
[![Telegram](https://img.shields.io/badge/Telegram-加入群聊-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/+w2DlSFq8qdg1NjRl)
[![QQ 频道](https://img.shields.io/badge/QQ%20频道-点击加入-12B7F5?style=flat-square)](https://pd.qq.com/s/0jt9c30c1p)
[![License](https://img.shields.io/badge/license-AGPL--3.0%20%2F%20MIT-555?style=flat-square)](#许可协议与声明)

[Windows 桌面版](https://github.com/higashitaniyume/AstralParty.Toys/releases/latest) · [CesiumLoader](https://github.com/higashitaniyume/CesiumLoader) · [Android 版](https://github.com/aspatoys/AstralParty.Toys.Android/releases/latest) · [Forge 资源市场](https://forge.hiynet.com) · [在线回放复盘](https://replay.astralparty.org)

</div>

---

## 简介

**Astral Party Toys (`aspatoys`)** 是围绕《吉星派对 / Astral Party》构建的开源工具与模组生态，覆盖 **Windows、Android、iOS、Linux 与 Web**，提供从对局回放复盘、角色与卡面内容包创作、模组加载与分发，到 PVE 观战查询的完整工具链。

## 核心项目

| 项目 | 平台 / 技术栈 | 说明 |
| --- | --- | --- |
| [**AstralParty.Toys**](https://github.com/higashitaniyume/AstralParty.Toys) | Windows x64 · .NET 8 / React 19 | Windows 全功能桌面工具箱：回放库与帧级复盘、Content Patcher 工作台、模组方案与资源市场、移动设备管理、游戏多开、变速与存储清理 |
| [**CesiumLoader**](https://github.com/higashitaniyume/CesiumLoader) | Windows / Mobile · C++ / .NET Standard 2.0 | 面向 Unity IL2CPP + HybridCLR 的模组加载器与开发 SDK，内置数十款实用模组，配套 Roslyn 分析器与 `apcsm` CLI |

## 组织仓库与多端生态

| 仓库 | 平台 / 技术栈 | 说明 |
| --- | --- | --- |
| [**AstralParty.Toys.Android**](https://github.com/aspatoys/AstralParty.Toys.Android) | Android 9+ · Kotlin / Compose | 安卓版吉星派对工具箱：经由 Shizuku / Root 安装并管理移动端 CesiumLoader、模组配置与内容包，内置资源市场与断点续传下载 |
| [**AstralParty.Toys.ContentPatcherWorkbench**](https://github.com/aspatoys/AstralParty.Toys.ContentPatcherWorkbench) | Windows · .NET 10 / WPF / C++ | 面向 `ContentPatcherMod` 的高性能桌面创作 IDE：可视化编辑与打包卡面（静态 / `.usm` 动态）、角色立绘与动作图集、技能演出与 Wwise 音频 |
| [**AstralPartySpectator**](https://github.com/aspatoys/AstralPartySpectator) | Docker · .NET 10 / Next.js 16 | 官方 PVE 观战查手牌服务：提供公共查手牌网页、兼容 `HandViewerMod` 的 `/query` 接口以及管理端看板 |
| [**replayweb**](https://github.com/aspatoys/replayweb) | Web · Next.js / Cloudflare Workers | 在线回放复盘网站源码，部署于 [replay.astralparty.org](https://replay.astralparty.org)，支持浏览器内直接解析并查看对局数据 |
| [**AstralParty.Toys.iOS**](https://github.com/aspatoys/AstralParty.Toys.iOS) | iOS · Python (`house_arrest`) | 免越狱、免砸壳、免重签名的 iOS 模组加载原理实现；日常安装请直接使用 Windows 版工具箱的「移动设备」功能 |
| [**AstralParty.Toys.Linux**](https://github.com/ParticleG/AstralParty.Toys.Linux) | Linux（实验性） | 社区维护的原生 Linux 版工具箱，提供 Steam / Proton 检测、游戏启动与 CesiumLoader 管理 |

## 在线服务

- **Forge Hiynet 资源市场** — <https://forge.hiynet.com>
  托管社区模组与内容包目录，支持桌面端与安卓端直接浏览、SHA-256 校验安装，以及通过 `aspatoys://` 协议从网页唤起桌面端安装。
- **在线回放复盘** — <https://replay.astralparty.org>
  无需安装本地客户端，上传回放文件即可在浏览器中查看对局摘要、玩家表现、回合事件与筹码统计。

## 快速开始

### Windows 桌面端

```powershell
winget install Hiynet.AstralParty.Toys
```

或前往 [AstralParty.Toys Releases](https://github.com/higashitaniyume/AstralParty.Toys/releases/latest) 手动下载安装包 / 便携版。

### Android 移动端

前往 [AstralParty.Toys.Android Releases](https://github.com/aspatoys/AstralParty.Toys.Android/releases/latest) 下载 APK（需 Android 9+，配合 Shizuku 或 Root 使用）。

### iOS 移动端

将 iPhone / iPad 通过 USB 连接至 Windows 电脑并信任此电脑，打开 Windows 版 **AstralParty.Toys → 移动设备** 即可一键部署（免越狱、免砸壳、免重签名）。

### 模组开发

安装 CesiumLoader CLI 工具并参考 [SDK 文档](https://github.com/higashitaniyume/CesiumLoader/blob/master/docs/SDK-Overview.md)：

```powershell
dotnet tool install -g apcsm
```

## 交流与反馈

- **QQ 群**：**1071939984**（三群，主群） / **1132381330**（二群） / **1078464597**（一群）
- **QQ 频道**：[点击加入](https://pd.qq.com/s/0jt9c30c1p)
- **Discord**：[discord.gg/SZaYSwGX94](https://discord.gg/SZaYSwGX94)
- **Telegram**：[加入群聊](https://t.me/+w2DlSFq8qdg1NjRl)

## 许可协议与声明

- 各仓库的具体许可协议以其根目录 `LICENSE` 文件为准（核心工具箱与加载器采用 **AGPL-3.0**，`CesiumLoader.SDK` 采用 **MIT**）。
- 本组织为非官方开源社区项目，与《吉星派对 / Astral Party》官方及其开发/发行商无任何隶属关系。
