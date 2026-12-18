# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-18 01:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,851** (7,355,240 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-18 01:01 UTC |
| Hours captured since the first snapshot | 1,833 of 1,840 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-18 01:01 | ok | 2,000 | 1,961 | 30,000 |  |
| 2026-12-18 00:01 | ok | 2,000 | 2,025 | 30,000 |  |
| 2026-12-17 23:01 | ok | 2,000 | 2,203 | 30,000 |  |
| 2026-12-17 22:01 | ok | 2,000 | 2,328 | 30,000 |  |
| 2026-12-17 21:01 | ok | 2,000 | 2,472 | 30,000 |  |
| 2026-12-17 20:01 | ok | 2,000 | 2,489 | 30,000 |  |
| 2026-12-17 19:01 | ok | 2,000 | 2,458 | 30,000 |  |
| 2026-12-17 18:01 | ok | 2,000 | 2,443 | 30,000 |  |
| 2026-12-17 17:01 | ok | 2,000 | 2,316 | 30,000 |  |
| 2026-12-17 16:01 | ok | 2,000 | 2,086 | 30,000 |  |
| 2026-12-17 15:01 | ok | 2,000 | 1,973 | 30,000 |  |
| 2026-12-17 14:01 | ok | 2,000 | 1,761 | 30,000 |  |
| 2026-12-17 13:01 | ok | 2,000 | 1,652 | 30,000 |  |
| 2026-12-17 12:01 | ok | 2,000 | 1,493 | 30,000 |  |
| 2026-12-17 11:01 | ok | 2,000 | 1,394 | 30,000 |  |
| 2026-12-17 10:05 | ok | 2,000 | 1,331 | 30,000 |  |
| 2026-12-17 10:00 | ok | 2,000 | 1,300 | 30,000 |  |
| 2026-12-17 09:01 | ok | 2,000 | 1,294 | 30,000 |  |
| 2026-12-17 08:01 | ok | 2,000 | 1,317 | 30,000 |  |
| 2026-12-17 07:02 | ok | 2,000 | 1,415 | 30,000 |  |
| 2026-12-17 06:01 | ok | 2,000 | 1,610 | 30,000 |  |
| 2026-12-17 05:01 | ok | 2,000 | 1,801 | 30,000 |  |
| 2026-12-17 04:01 | ok | 2,000 | 1,961 | 30,000 |  |
| 2026-12-17 03:01 | ok | 2,000 | 2,014 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
