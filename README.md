# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-07 07:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,590** (6,326,063 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-07 07:01 UTC |
| Hours captured since the first snapshot | 1,575 of 1,582 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-07 07:01 | ok | 2,000 | 1,257 | 30,000 |  |
| 2026-12-07 06:01 | ok | 2,000 | 1,379 | 30,000 |  |
| 2026-12-07 05:01 | ok | 2,000 | 1,532 | 30,000 |  |
| 2026-12-07 04:01 | ok | 2,000 | 1,641 | 30,000 |  |
| 2026-12-07 03:01 | ok | 2,000 | 1,685 | 30,000 |  |
| 2026-12-07 02:01 | ok | 2,000 | 1,757 | 30,000 |  |
| 2026-12-07 01:01 | ok | 2,000 | 1,801 | 30,000 |  |
| 2026-12-07 00:01 | ok | 2,000 | 1,897 | 30,000 |  |
| 2026-12-06 23:01 | ok | 2,000 | 2,025 | 30,000 |  |
| 2026-12-06 22:01 | ok | 2,000 | 2,155 | 30,000 |  |
| 2026-12-06 21:01 | ok | 2,000 | 2,302 | 30,000 |  |
| 2026-12-06 20:01 | ok | 2,000 | 2,343 | 30,000 |  |
| 2026-12-06 19:01 | ok | 2,000 | 2,238 | 30,000 |  |
| 2026-12-06 18:01 | ok | 2,000 | 2,110 | 30,000 |  |
| 2026-12-06 17:01 | ok | 2,000 | 2,011 | 30,000 |  |
| 2026-12-06 16:01 | ok | 2,000 | 1,857 | 30,000 |  |
| 2026-12-06 15:01 | ok | 2,000 | 1,748 | 30,000 |  |
| 2026-12-06 14:01 | ok | 2,000 | 1,632 | 30,000 |  |
| 2026-12-06 13:01 | ok | 2,000 | 1,544 | 30,000 |  |
| 2026-12-06 12:01 | ok | 2,000 | 1,460 | 30,000 |  |
| 2026-12-06 11:01 | ok | 2,000 | 1,392 | 30,000 |  |
| 2026-12-06 10:01 | ok | 2,000 | 1,378 | 30,000 |  |
| 2026-12-06 09:01 | ok | 2,000 | 1,342 | 30,000 |  |
| 2026-12-06 08:01 | ok | 2,000 | 1,391 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
