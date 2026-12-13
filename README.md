<div align="center">

# ANIME APP CONFIG

### Dynamic Remote Provider Routing for M MUSIC.

A centralized, real-time JSON configuration endpoint powering multi-tier anime stream resolution, Hindi dub prioritization, and instant domain failover without requiring APK updates.

![Format](https://img.shields.io/badge/FORMAT-JSON-22C55E?style=for-the-badge)
![Delivery](https://img.shields.io/badge/DELIVERY-GITHUB_RAW_CDN-E11D48?style=for-the-badge)
![Providers](https://img.shields.io/badge/PROVIDERS-4_TIERS-7C3AED?style=for-the-badge)
![Status](https://img.shields.io/badge/SYNC-ACTIVE-10B981?style=for-the-badge)

[**View Raw JSON**](https://raw.githubusercontent.com/mikaileditz07/anime-app-config/main/config.json) • [**M MUSIC App**](https://github.com/mikaileditz07/mmusic-app)

*Crafted with dark glass aesthetics, emerald accents, and zero-downtime routing.*

</div>

---

## ⚡ Overview

**ANIME APP CONFIG** serves as the live remote control layer for **M MUSIC**'s anime engine. Whenever a streaming domain rotates or goes offline, updating `config.json` immediately redirects the app's fallback pipeline across all active installations—eliminating dead links and forced app updates.

---

## 🎯 Provider Architecture

| Tier | Config Key | Role & Audio Priority | Active Endpoint |
| :--- | :--- | :--- | :--- |
| **Tier 1** | `animeSaltBaseUrl` | Primary multi-audio & Hindi dub catalog (`Ravok`) | `[https://animesalt.cx](https://animesalt.cx)` |
| **Tier 2** | `watchAnimeWorldBaseUrl` | Secondary regional & Hindi mirror (`Zephyrix`) | `[https://watchanimeworld.one](https://watchanimeworld.one)` |
| **Tier 3** | `rareAnimesBaseUrl` | Legacy Hindi & rare dub archive (`WatchNow`) | `[https://rareanimes.foo](https://rareanimes.foo)` |
| **Tier 4** | `hiAnimeBaseUrl` | Global fallback engine (English DUB & Japanese SUB) | `[https://hianime.ba](https://hianime.ba)` |

---

## 🔗 Live Raw Endpoint

    [https://raw.githubusercontent.com/mikaileditz07/anime-app-config/main/config.json](https://raw.githubusercontent.com/mikaileditz07/anime-app-config/main/config.json)

---

## 🛠️ Configuration Payload

    {
      "rareAnimesBaseUrl": "[https://rareanimes.foo](https://rareanimes.foo)",
      "animeSaltBaseUrl": "[https://animesalt.cx](https://animesalt.cx)",
      "watchAnimeWorldBaseUrl": "[https://watchanimeworld.one](https://watchanimeworld.one)",
      "hiAnimeBaseUrl": "[https://hianime.ba](https://hianime.ba)"
    }

---

## 🔄 Domain Rotation Workflow

| Step | Action | Details |
| :--- | :--- | :--- |
| **01** | **Edit `config.json`** | Open `config.json` on the `main` branch and replace the outdated base URL. |
| **02** | **Validate Syntax** | Ensure standard HTTPS format with no trailing slash or trailing comma. |
| **03** | **Commit & Sync** | Commit to `main`; GitHub Raw CDN propagates the updated route automatically. |

---

<div align="center">

Maintained by **MIKAIL EDITZ** (`@mikail_editz07`)

</div>
