# M Music — Remote Anime Provider Config

Remote JSON configuration file for dynamically managing anime streaming provider base URLs without requiring an app update.

## Raw Endpoint
https://raw.githubusercontent.com/mikaileditz07/anime-app-config/main/config.json

## Configuration Keys
- `rareAnimesBaseUrl` — Base domain for RareAnimes / WatchNow Hindi dub provider (Default: `https://rareanimes.foo`)
- `animeSaltBaseUrl` — Base domain for AnimeSalt / Ravok multi-audio provider (Default: `https://animesalt.cx`)
- `watchAnimeWorldBaseUrl` — Base domain for WatchAnimeWorld / Zephyrix provider (Default: `https://watchanimeworld.one`)
- `hiAnimeBaseUrl` — Tier 4 fallback base domain for HiAnime SUB & English DUB (Default: `https://hianime.ba`)

## How to Update
1. Open `config.json` in the `main` branch and click the edit (pencil) icon.
2. Replace the outdated domain URL with the new working domain.
3. Commit changes (make sure there is no comma after the last line).

Maintained by MIKAIL EDITZ (@mikail_editz07)
