<h1>
  <img src="https://raw.githubusercontent.com/anym001/pocketlog/HEAD/frontend/icons/icon-192.png" alt="" width="42" height="42" align="top">
  PocketLog Importer
</h1>

[![Tests](https://img.shields.io/github/actions/workflow/status/anym001/pocketlog-importer/test.yml?label=Tests)](https://github.com/anym001/pocketlog-importer/actions/workflows/test.yml)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://github.com/anym001/pocketlog-importer/blob/HEAD/LICENSE)
[![Release](https://img.shields.io/github/v/release/anym001/pocketlog-importer?label=Release)](https://github.com/anym001/pocketlog-importer/releases)
[![GHCR](https://img.shields.io/badge/GHCR-pocketlog--importer-2496ED?logo=docker&logoColor=white)](https://github.com/anym001/pocketlog-importer/pkgs/container/pocketlog-importer)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-pocketlog--importer-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/anym001/pocketlog-importer)

**Get your bank transactions into PocketLog without typing them in.** Drop a CSV
export from easybank or dadat into a folder. PocketLog Importer picks out the bookings
you have rules for, adds description, category and tags, and sends them to
[PocketLog](https://github.com/anym001/pocketlog).

## Features

- **Automatic:** checks the input folder on a schedule, or whenever you start a run
- **Your rules decide:** only bookings that match a rule are imported, everything else
  is written to a separate file for review
- **No duplicates:** importing the same file twice doesn't create bookings twice
- **Dry run:** see the result before anything reaches PocketLog
- **Notifications (optional):** via PushBits or Gotify, without any booking data

## Requirements

- A running [PocketLog](https://github.com/anym001/pocketlog) and an API key with the
  `import` scope
- Docker with Compose
- CSV exports from a [supported bank](#supported-banks)

## Quick start

1. **Create an API key** in PocketLog (UI → API keys) with the **`import`** scope.
2. Prepare the host folders and start the container (see
   `docker/docker-compose.example.yml`):
   ```sh
   mkdir -p config data/input
   POCKETLOG_API_KEY=plk_xxx docker compose -f docker/docker-compose.example.yml up -d
   ```
   On first start the container seeds `config/config.yaml` and
   `config/rules.yaml` from the bundled examples if they are missing (it logs a
   WARNING). Then edit `config/config.yaml` → set `pocketlog.base_url`, edit
   `config/rules.yaml` to match your bookings, and restart.
   > To configure **before** the first start instead, copy the examples
   > yourself: `cp config/config.example.yaml config/config.yaml` and
   > `cp config/rules.example.yaml config/rules.yaml`.
3. Drop a bank CSV into `data/input/`. The scheduler picks it up; or trigger it
   immediately:
   ```sh
   docker exec pocketlog-importer pocketlog-import --once
   ```

### Dry run first

`--dry-run` writes the output CSVs but does **not** import anything:

```sh
docker exec pocketlog-importer pocketlog-import --once --dry-run
```

The image is also on Docker Hub as `anym001/pocketlog-importer`. For production, pin a
fixed `X.Y.Z` tag.

## Configuration

`config/config.yaml` — see [`config/config.example.yaml`](https://github.com/anym001/pocketlog-importer/blob/HEAD/config/config.example.yaml).
The PocketLog **API key is never stored in YAML**; provide it via the
`POCKETLOG_API_KEY` environment variable.

### Rules

`config/rules.yaml` — see [`config/rules.example.yaml`](https://github.com/anym001/pocketlog-importer/blob/HEAD/config/rules.example.yaml).

```yaml
rules:
  - match: "STREAMINGCO"            # regex, case-insensitive, tested against booking text
    description: "Streaming Service" # overrides description (default: raw booking text)
    category: "Entertainment"        # PocketLog category (auto-created if new)
    tags: [subscription]             # tags (auto-created if new)
    # type: in                       # optional, overrides the amount-sign direction
    # bank: easybank                 # optional, restrict to one parser
```

Rules are evaluated top to bottom; the **first** matching rule wins.

### Notifications

Optional push notifications about run outcomes via any **Gotify-compatible**
endpoint — this includes [PushBits](https://github.com/pushbits/server)
(relays to Matrix) and Gotify itself. Off unless `notify.url` is set:

```yaml
notify:
  type: gotify                       # PushBits + Gotify
  url: https://pushbits.example.com
  events: problems                   # problems (default) | always
```

The application token goes into the `NOTIFY_TOKEN` environment variable —
never into YAML. `events: problems` notifies only on failed files, unmatched
bookings, or a crashed run (high priority); `events: always` also reports
clean runs. Idle runs (empty input directory) and dry-runs never notify, and
notifications carry only counters and filenames — no booking data.
Notification delivery is best-effort: a failed push is logged and never
affects the import itself.

### Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `POCKETLOG_API_KEY` | — | **Required** for real imports (`import` scope key) |
| `POCKETLOG_BASE_URL` | — | Optional override of `pocketlog.base_url` |
| `NOTIFY_TOKEN` | — | Application token for `notify.url` (PushBits/Gotify) |
| `PUID` / `PGID` | `1000` | Ownership of `/config` + `/data` (Unraid: `99` / `100`) |
| `LOG_LEVEL` | `INFO` | Log verbosity |
| `LOG_FORMAT` | `text` | Log format: `text` or `json` (one JSON object per line) |
| `LOG_FILE` | — | Optional rotating log file, e.g. `/config/logs/importer.log` |
| `LOG_FILE_MAX_BYTES` | `1048576` | Rotation size |
| `LOG_FILE_BACKUPS` | `5` | Rotated copies kept |

### Volumes

| Path | Contents |
|---|---|
| `/config` | `config.yaml`, `rules.yaml`, optional `logs/` |
| `/data/input` | drop bank CSVs here |
| `/data/output` | generated PocketLog CSVs + `*.unmatched.csv` |
| `/data/processed` | successfully processed originals, one subdirectory per run |
| `/data/failed` | files that failed to parse or import, one subdirectory per run |

## Supported banks

| Bank | File | Format |
|---|---|---|
| easybank | `EASYBANK_Umsatzliste_*.csv` | no header, 6 cols, `DD.MM.YYYY`, `-13,99` |
| dadat | `umsaetzegirokonto_*.csv` | header, 27 cols, `YYYY-MM-DD`, `-200,00` |

Adding a bank = a new parser in `pocketlog_importer/parsers/` (implement `sniff` +
`parse`) registered in `parsers/__init__.py`.

## How it works

```
bank export ─▶ /data/input ─▶ parse ─▶ rules.yaml (whitelist) ─▶ /data/output ─▶ PocketLog API
                                            │
                                            └─ no match ─▶ <bank>.unmatched.csv (review)
```

1. The container runs an **internal scheduler** (cron, default hourly).
2. Each `*.csv` in `/data/input` is auto-detected (easybank / dadat), parsed and
   normalised (amount always positive, direction in `type`).
3. Every booking is matched against `rules.yaml` (regex, case-insensitive,
   first match wins). **A booking that matches no rule is dropped** — only
   curated bookings reach PocketLog. Dropped bookings are written to a
   `*.unmatched.csv` for review so you can add a rule later.
4. Matched bookings are written to `/data/output/<bank>-<ts>.csv` and imported
   via `POST /api/import/csv`. PocketLog deduplicates, so re-runs are safe.
   Transient API failures (network errors, 5xx, 429) are retried with
   exponential backoff before a file counts as failed.
5. The processed original is moved to `/data/processed/`. Files that fail to
   parse or import go to `/data/failed/`.

## Triggering

Three equivalent ways to run the pipeline:

| Method | Command |
|---|---|
| Automatic | internal scheduler (`schedule.cron` in `config.yaml`) |
| On demand | `docker exec pocketlog-importer pocketlog-import --once` |
| Test | `... pocketlog-import --once --dry-run` |

The `--once` path is ideal for an external scheduler, such as a cron job on the
host. A file lock prevents a manual run from overlapping with a scheduler tick.

### Container health

Every run (idle ones included) touches a heartbeat file. The image's
`HEALTHCHECK` runs `pocketlog-import --healthcheck`, which reports unhealthy
once the heartbeat is older than ~2 cron intervals — so a wedged scheduler
shows up directly in `docker ps` instead of going unnoticed. The threshold
adapts to `schedule.cron` automatically.

## Contributing

Bug reports and pull requests are welcome, pull requests always against `dev`. Start
with [CONTRIBUTING.md](https://github.com/anym001/pocketlog-importer/blob/HEAD/CONTRIBUTING.md).
Please report security issues privately, as described in
[SECURITY.md](https://github.com/anym001/pocketlog-importer/blob/HEAD/SECURITY.md).

## License

[AGPL-3.0-or-later](https://github.com/anym001/pocketlog-importer/blob/HEAD/LICENSE). You may use, change
and share PocketLog Importer. If you offer a modified version as a network service, you must
publish its source code.

Copyright (C) 2026 anym001

---

Built with [Claude Code](https://claude.com/claude-code)
