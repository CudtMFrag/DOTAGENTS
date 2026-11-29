---
name: qbt-api
description: >
  Operate a local or remote qBittorrent v5.2+ instance directly via its official WebUI REST API using Bearer API Key authentication (`QBT_API_KEY`), with zero third-party CLI dependencies.
  ALWAYS use this skill whenever the user asks to check qBittorrent download progress/speed/seeds (查看 qbit 进度/速度/做种), add magnet links or torrent URLs (添加磁力/推送下载), stop/start/delete stalled or completed torrents (暂停/继续/删除种子/清理死种), force reannounce trackers, or manage categories/tags/limits in qBittorrent.
---

# qBittorrent WebUI API (`qbt-api`)

Control qBittorrent v5.2+ directly through its built-in HTTP API (`/api/v2/...`) using stateless **Bearer API Key** authentication — no third-party `qbt` CLI binary, no cookie jar, and no `/auth/login` round-trip.

## Configuration & Security

- **`QBT_API_KEY`** (required): user/system environment variable holding the `qbt_...` key generated in qBittorrent **Options > WebUI > API Key**.
- **`QBT_URL`** (optional): base URL of the WebUI, defaulting to `http://127.0.0.1:8080`.
- **Never hardcode or echo the key**: always read from `$env:QBT_API_KEY` (PowerShell) or `"$QBT_API_KEY"` (bash), and never print it or write it into persistent files.
- **API Key limitations (qBittorrent v5.2+)**: Bearer keys cannot call `/api/v2/auth/login` or `/api/v2/auth/logout` and cannot fetch static WebUI assets — call `/api/v2/...` data/control endpoints directly.

## Quick Start Pattern

PowerShell (Windows):
```powershell
$base = if ($env:QBT_URL) { $env:QBT_URL.TrimEnd('/') } else { "http://127.0.0.1:8080" }
$headers = @{ Authorization = "Bearer $env:QBT_API_KEY" }

# List active torrents
Invoke-RestMethod "$base/api/v2/torrents/info" -Headers $headers
```

Bash / curl (Linux / macOS / WSL):
```bash
QBT_BASE="${QBT_URL:-http://127.0.0.1:8080}"
curl -sS -H "Authorization: Bearer $QBT_API_KEY" "$QBT_BASE/api/v2/torrents/info"
```

## Core Endpoints (qBittorrent v5.x)

| Goal | Method & Endpoint | Body / Query Parameters |
|---|---|---|
| Check app version | `GET /api/v2/app/version` | — |
| Global speed / DHT / transfer stats | `GET /api/v2/transfer/info` | — |
| List torrents (filterable) | `GET /api/v2/torrents/info` | Optional: `?filter=downloading\|seeding\|stalled\|completed\|stopped`, `&category=...`, `&tag=...` |
| Add magnet(s) or URL(s) | `POST /api/v2/torrents/add` | Form: `urls` (newline-separated), optional `savepath`, `category`, `tags`, `paused=false` |
| Stop / pause torrents (v5+) | `POST /api/v2/torrents/stop` | Form: `hashes` (`hash1\|hash2` or `all`) |
| Start / resume torrents (v5+) | `POST /api/v2/torrents/start` | Form: `hashes` (`hash1\|hash2` or `all`) |
| Delete torrents | `POST /api/v2/torrents/delete` | Form: `hashes` (`hash1\|hash2`), `deleteFiles=false\|true` |
| Force reannounce trackers | `POST /api/v2/torrents/reannounce` | Form: `hashes` (`hash1\|hash2` or `all`) |
| Inspect trackers for a torrent | `GET /api/v2/torrents/trackers` | Query: `?hash=<hash>` |
| Inspect files inside a torrent | `GET /api/v2/torrents/files` | Query: `?hash=<hash>` |
| Set download / upload speed limit | `POST /api/v2/transfer/setDownloadLimit` / `setUploadLimit` | Form: `limit` (bytes/sec, `0` = unlimited) |

## Key Constraints & Safety Guardrails

- **v5.0+ endpoint naming**: qBittorrent 5.x replaced `torrents/pause` and `torrents/resume` with `torrents/stop` and `torrents/start`. Use `stop`/`start` on v5+.
- **Confirm before destructive deletion**: never pass `deleteFiles=true` unless the user explicitly asks to remove downloaded data from disk. Even with `deleteFiles=false`, avoid deleting torrents that already have progress unless requested.
- **Duplicate magnet handling**: `/api/v2/torrents/add` returns HTTP `409 Conflict` or `Fails.` if a torrent with the same infohash already exists in qBittorrent — treat that as already present rather than a hard error.
- **PT vs public magnets**: PT torrents automatically disable DHT/PeX; public magnets rely on DHT/PeX and public trackers. If a newly added magnet stays in `metaDL`, wait a few seconds or inspect `num_seeds` / `trackers` before concluding it is dead.
