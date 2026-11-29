---
name: ptd-cli
description: >
  Operate the PT-Depiler browser extension from the terminal via `ptd` (`pt-plugins/ptd-cli`) over Chrome Native Messaging.
  ALWAYS use this skill whenever the user wants to search PT sites for torrents (搜种子、找资源、找中字/蓝光/原盘/REMUX/WEB-DL),
  send torrents to a downloader (推送下载、下载种子), check PT site user info / ratio / bonus / upload stats (查分享率、魔力值、上传量、站点数据),
  inspect or manage downloaders (查看下载器速度/状态), query download history, or manage cross-seeding tasks (辅种),
  even if they don't explicitly mention `ptd` or PT-Depiler.
---

# ptd-cli

CLI for the [PT-Depiler](https://github.com/pt-plugins/PT-depiler) browser extension via Chrome Native Messaging. All commands execute through the running browser extension, reusing its cookies, site definitions, and downloader configurations without duplicating credentials.

## Installation & Setup

Prefer package managers or pre-built binaries from [GitHub Releases](https://github.com/pt-plugins/ptd-cli/releases) — do not build from source.

- **Windows (Scoop, user-level)**:
  ```powershell
  scoop bucket add ptd-cli https://github.com/pt-plugins/ptd-cli
  scoop install ptd-cli/ptd-cli
  ```
- **macOS / Linux (Homebrew)**:
  ```bash
  brew tap pt-plugins/ptd-cli https://github.com/pt-plugins/ptd-cli
  brew install ptd-cli
  ```

First-time native host setup:
1. Register the native messaging host **before** or followed by a **full browser restart** (on Windows, kill background browser processes too, e.g. `taskkill /f /im chrome.exe`):
   ```bash
   ptd install --browser chrome --extension-id <EXTENSION_ID>
   # Also supports: firefox, chromium, edge
   ```
2. In PT-Depiler **Settings > General > Native Messaging Bridge**, grant `nativeMessaging` permission, enable the bridge, and click **Test Connection**.
3. Verify with `ptd status`.

## Quick Reference

| Goal | Command |
|---|---|
| Check connected browser instances | `ptd status` |
| List configured PT sites (IDs) | `ptd site list --table` |
| List configured downloaders (IDs) | `ptd downloader list --table` |
| Search across all configured sites | `ptd search "<keyword>"` |
| Search specific site(s) | `ptd search "<keyword>" --site <id> [--site <id2>]` |
| Download by index from last search | `ptd download <index> --downloader <downloader-id>` |
| Download with full option JSON | `ptd download --option-file ./dl.json` |
| Check live site stats (ratio, bonus) | `ptd user-info current <site-id>` |
| Check historical site snapshots | `ptd user-info history <site-id>` |
| Check downloader speed / config / version | `ptd downloader status\|config\|version <id>` |
| Inspect site config | `ptd site config <site-id>` |
| List / inspect download history | `ptd download-history [get <id> \| delete <id> \| clear]` |
| Manage cross-seeding tasks | `ptd keep-upload list\|get\|create\|update\|delete\|clear` |

## Global Options & Exit Codes

- `--instance <id>` (or env `PTD_INSTANCE`): prefix-match a browser profile when multiple instances are running.
- `--timeout <secs>`: request timeout (default `30`; increase for slow multi-site searches).
- `--format json|pretty|table` (`--pretty`, `--table` shorthands). Default is compact JSON suitable for piping to `jq` or PowerShell `ConvertFrom-Json`.

Exit codes: `0` success, `1` command/extension error or timeout, `2` no healthy instance (browser/extension not running or bridge disabled), `3` multiple instances without `--instance`.

## Key Constraints & Workflow Tips

- **Never guess site IDs or downloader IDs**: always run `ptd site list` and `ptd downloader list` first. Site IDs often differ from display names (e.g. `pter` for PTerClub, `mteam` for M-Team), and downloader IDs are opaque strings (e.g. `6JsFPshE1tXYVUVmh_ZL_`).
- **Search cache is stateful**: `ptd download <index>` refers to the index from the **most recent** `ptd search` run. If you run multiple searches in sequence before downloading, re-run the specific search or inspect the exact index before calling `ptd download` (or pass `--option-file`).
- **Multi-language search for media**: PT sites vary in naming conventions (Chinese, English, Japanese, IMDb ID `tt...`). When searching for a specific show/movie, try both English/original title and Chinese title (or IMDb ID if supported) to avoid missing high-quality or Chinese-subbed releases.
- **Evaluate quality systematically**: when the user asks for best quality + Chinese subtitles + healthy seeders, parse the JSON output to compare `seeders`, subtitle tags/title markers (`中字`, `简繁`, `CHS`, `CHT`, `中英`, `国语`, `字幕` or site subtitle tags), resolution/source (`2160p/4K` > `1080p`, `REMUX`/`BluRay`/`UHD` > `WEB-DL`/`WEBRip` > `HDTV`), and full-season packs vs single episodes.
- **Extension initialization**: if site or downloader lists come back empty, open the PT-Depiler options page in the browser once so the extension hydrates its config.
