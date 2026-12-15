# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-15 23:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,800** (7,156,262 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-15 23:01 UTC |
| Hours captured since the first snapshot | 1,783 of 1,790 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-15 23:01 | ok | 2,000 | 2,207 | 30,000 |  |
| 2026-12-15 22:01 | ok | 2,000 | 2,399 | 30,000 |  |
| 2026-12-15 21:01 | ok | 2,000 | 2,590 | 30,000 |  |
| 2026-12-15 20:01 | ok | 2,000 | 2,583 | 30,000 |  |
| 2026-12-15 19:01 | ok | 2,000 | 2,505 | 30,000 |  |
| 2026-12-15 18:01 | ok | 2,000 | 2,416 | 30,000 |  |
| 2026-12-15 17:01 | ok | 2,000 | 2,229 | 30,000 |  |
| 2026-12-15 16:01 | ok | 2,000 | 2,059 | 30,000 |  |
| 2026-12-15 15:01 | ok | 2,000 | 1,897 | 30,000 |  |
| 2026-12-15 14:01 | ok | 2,000 | 1,738 | 30,000 |  |
| 2026-12-15 13:01 | ok | 2,000 | 1,558 | 30,000 |  |
| 2026-12-15 12:01 | ok | 2,000 | 1,391 | 30,000 |  |
| 2026-12-15 11:01 | ok | 2,000 | 1,299 | 30,000 |  |
| 2026-12-15 10:01 | ok | 2,000 | 1,232 | 30,000 |  |
| 2026-12-15 09:01 | ok | 2,000 | 1,211 | 30,000 |  |
| 2026-12-15 08:01 | ok | 2,000 | 1,252 | 30,000 |  |
| 2026-12-15 07:01 | ok | 2,000 | 1,328 | 30,000 |  |
| 2026-12-15 06:01 | ok | 2,000 | 1,480 | 30,000 |  |
| 2026-12-15 05:02 | ok | 2,000 | 1,621 | 30,000 |  |
| 2026-12-15 04:01 | ok | 2,000 | 1,810 | 30,000 |  |
| 2026-12-15 03:01 | ok | 2,000 | 1,940 | 30,000 |  |
| 2026-12-15 02:02 | ok | 2,000 | 2,005 | 30,000 |  |
| 2026-12-15 01:01 | ok | 2,000 | 2,043 | 30,000 |  |
| 2026-12-15 00:01 | ok | 2,000 | 2,062 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
