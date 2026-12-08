# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-08 15:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,622** (6,444,704 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-08 15:01 UTC |
| Hours captured since the first snapshot | 1,607 of 1,614 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-08 15:01 | ok | 2,000 | 1,910 | 30,000 |  |
| 2026-12-08 14:01 | ok | 2,000 | 1,682 | 30,000 |  |
| 2026-12-08 13:01 | ok | 2,000 | 1,511 | 30,000 |  |
| 2026-12-08 12:01 | ok | 2,000 | 1,361 | 30,000 |  |
| 2026-12-08 11:01 | ok | 2,000 | 1,264 | 30,000 |  |
| 2026-12-08 10:01 | ok | 2,000 | 1,248 | 30,000 |  |
| 2026-12-08 09:01 | ok | 2,000 | 1,244 | 30,000 |  |
| 2026-12-08 08:01 | ok | 2,000 | 1,301 | 30,000 |  |
| 2026-12-08 07:01 | ok | 2,000 | 1,369 | 30,000 |  |
| 2026-12-08 06:01 | ok | 2,000 | 1,535 | 30,000 |  |
| 2026-12-08 05:01 | ok | 2,000 | 1,712 | 30,000 |  |
| 2026-12-08 04:01 | ok | 2,000 | 1,802 | 30,000 |  |
| 2026-12-08 03:01 | ok | 2,000 | 1,907 | 30,000 |  |
| 2026-12-08 02:01 | ok | 2,000 | 1,957 | 30,000 |  |
| 2026-12-08 01:01 | ok | 2,000 | 1,948 | 30,000 |  |
| 2026-12-08 00:01 | ok | 2,000 | 1,993 | 30,000 |  |
| 2026-12-07 23:01 | ok | 2,000 | 2,121 | 30,000 |  |
| 2026-12-07 22:01 | ok | 2,000 | 2,272 | 30,000 |  |
| 2026-12-07 21:01 | ok | 2,000 | 2,463 | 30,000 |  |
| 2026-12-07 20:01 | ok | 2,000 | 2,494 | 30,000 |  |
| 2026-12-07 19:01 | ok | 2,000 | 2,366 | 30,000 |  |
| 2026-12-07 18:01 | ok | 2,000 | 2,230 | 30,000 |  |
| 2026-12-07 17:02 | ok | 2,000 | 2,030 | 30,000 |  |
| 2026-12-07 16:01 | ok | 2,000 | 1,900 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
