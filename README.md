# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-11 09:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,688** (6,714,850 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-11 09:01 UTC |
| Hours captured since the first snapshot | 1,673 of 1,680 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-11 09:01 | ok | 2,000 | 1,265 | 30,000 |  |
| 2026-12-11 08:01 | ok | 2,000 | 1,298 | 30,000 |  |
| 2026-12-11 07:01 | ok | 2,000 | 1,392 | 30,000 |  |
| 2026-12-11 06:01 | ok | 2,000 | 1,560 | 30,000 |  |
| 2026-12-11 05:01 | ok | 2,000 | 1,808 | 30,000 |  |
| 2026-12-11 04:01 | ok | 2,000 | 2,768 | 30,000 |  |
| 2026-12-11 03:01 | ok | 2,000 | 2,896 | 30,000 |  |
| 2026-12-11 02:01 | ok | 2,000 | 2,904 | 30,000 |  |
| 2026-12-11 01:01 | ok | 2,000 | 2,893 | 30,000 |  |
| 2026-12-11 00:01 | ok | 2,000 | 2,575 | 30,000 |  |
| 2026-12-10 23:01 | ok | 2,000 | 2,447 | 30,000 |  |
| 2026-12-10 22:01 | ok | 2,000 | 2,549 | 30,000 |  |
| 2026-12-10 21:01 | ok | 2,000 | 2,775 | 30,000 |  |
| 2026-12-10 20:01 | ok | 2,000 | 2,691 | 30,000 |  |
| 2026-12-10 19:01 | ok | 2,000 | 2,666 | 30,000 |  |
| 2026-12-10 18:01 | ok | 2,000 | 2,550 | 30,000 |  |
| 2026-12-10 17:01 | ok | 2,000 | 2,374 | 30,000 |  |
| 2026-12-10 16:01 | ok | 2,000 | 2,199 | 30,000 |  |
| 2026-12-10 15:01 | ok | 2,000 | 2,092 | 30,000 |  |
| 2026-12-10 14:01 | ok | 2,000 | 1,874 | 30,000 |  |
| 2026-12-10 13:01 | ok | 2,000 | 1,715 | 30,000 |  |
| 2026-12-10 12:02 | ok | 2,000 | 1,541 | 30,000 |  |
| 2026-12-10 11:01 | ok | 2,000 | 1,437 | 30,000 |  |
| 2026-12-10 10:01 | ok | 2,000 | 1,361 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
