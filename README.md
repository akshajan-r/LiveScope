# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-07 00:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,583** (6,301,011 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-07 00:01 UTC |
| Hours captured since the first snapshot | 1,568 of 1,575 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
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
| 2026-12-06 07:01 | ok | 2,000 | 1,473 | 30,000 |  |
| 2026-12-06 06:01 | ok | 2,000 | 1,603 | 30,000 |  |
| 2026-12-06 05:01 | ok | 2,000 | 1,722 | 30,000 |  |
| 2026-12-06 04:01 | ok | 2,000 | 1,784 | 30,000 |  |
| 2026-12-06 03:01 | ok | 2,000 | 1,887 | 30,000 |  |
| 2026-12-06 02:02 | ok | 2,000 | 1,892 | 30,000 |  |
| 2026-12-06 01:01 | ok | 2,000 | 1,971 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
