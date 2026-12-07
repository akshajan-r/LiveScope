# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-07 18:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,601** (6,365,244 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-07 18:01 UTC |
| Hours captured since the first snapshot | 1,586 of 1,593 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-07 18:01 | ok | 2,000 | 2,230 | 30,000 |  |
| 2026-12-07 17:02 | ok | 2,000 | 2,030 | 30,000 |  |
| 2026-12-07 16:01 | ok | 2,000 | 1,900 | 30,000 |  |
| 2026-12-07 15:01 | ok | 2,000 | 1,767 | 30,000 |  |
| 2026-12-07 14:01 | ok | 2,000 | 1,642 | 30,000 |  |
| 2026-12-07 13:01 | ok | 2,000 | 1,452 | 30,000 |  |
| 2026-12-07 12:01 | ok | 2,000 | 1,344 | 30,000 |  |
| 2026-12-07 11:01 | ok | 2,000 | 1,247 | 30,000 |  |
| 2026-12-07 10:01 | ok | 2,000 | 1,198 | 30,000 |  |
| 2026-12-07 09:01 | ok | 2,000 | 1,176 | 30,000 |  |
| 2026-12-07 08:01 | ok | 2,000 | 1,195 | 30,000 |  |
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

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
