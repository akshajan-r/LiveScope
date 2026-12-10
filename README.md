# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-10 16:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,671** (6,641,439 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-10 16:01 UTC |
| Hours captured since the first snapshot | 1,656 of 1,663 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-10 16:01 | ok | 2,000 | 2,199 | 30,000 |  |
| 2026-12-10 15:01 | ok | 2,000 | 2,092 | 30,000 |  |
| 2026-12-10 14:01 | ok | 2,000 | 1,874 | 30,000 |  |
| 2026-12-10 13:01 | ok | 2,000 | 1,715 | 30,000 |  |
| 2026-12-10 12:02 | ok | 2,000 | 1,541 | 30,000 |  |
| 2026-12-10 11:01 | ok | 2,000 | 1,437 | 30,000 |  |
| 2026-12-10 10:01 | ok | 2,000 | 1,361 | 30,000 |  |
| 2026-12-10 09:01 | ok | 2,000 | 1,368 | 30,000 |  |
| 2026-12-10 08:01 | ok | 2,000 | 1,343 | 30,000 |  |
| 2026-12-10 07:01 | ok | 2,000 | 1,479 | 30,000 |  |
| 2026-12-10 06:01 | ok | 2,000 | 1,701 | 30,000 |  |
| 2026-12-10 05:01 | ok | 2,000 | 1,877 | 30,000 |  |
| 2026-12-10 04:01 | ok | 2,000 | 2,102 | 30,000 |  |
| 2026-12-10 03:01 | ok | 2,000 | 2,257 | 30,000 |  |
| 2026-12-10 02:01 | ok | 2,000 | 2,350 | 30,000 |  |
| 2026-12-10 01:01 | ok | 2,000 | 2,370 | 30,000 |  |
| 2026-12-10 00:01 | ok | 2,000 | 2,364 | 30,000 |  |
| 2026-12-09 23:01 | ok | 2,000 | 2,461 | 30,000 |  |
| 2026-12-09 22:01 | ok | 2,000 | 2,550 | 30,000 |  |
| 2026-12-09 21:01 | ok | 2,000 | 2,717 | 30,000 |  |
| 2026-12-09 20:01 | ok | 2,000 | 2,748 | 30,000 |  |
| 2026-12-09 19:01 | ok | 2,000 | 2,687 | 30,000 |  |
| 2026-12-09 18:01 | ok | 2,000 | 2,585 | 30,000 |  |
| 2026-12-09 17:01 | ok | 2,000 | 2,418 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
