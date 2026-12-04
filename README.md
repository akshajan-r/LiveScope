# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-04 01:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,512** (6,021,278 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-04 01:02 UTC |
| Hours captured since the first snapshot | 1,497 of 1,504 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-04 01:02 | ok | 2,000 | 2,117 | 30,000 |  |
| 2026-12-04 00:01 | ok | 2,000 | 2,164 | 30,000 |  |
| 2026-12-03 23:01 | ok | 2,000 | 2,309 | 30,000 |  |
| 2026-12-03 22:01 | ok | 2,000 | 2,489 | 30,000 |  |
| 2026-12-03 21:01 | ok | 2,000 | 2,643 | 30,000 |  |
| 2026-12-03 20:01 | ok | 2,000 | 2,650 | 30,000 |  |
| 2026-12-03 19:01 | ok | 2,000 | 2,531 | 30,000 |  |
| 2026-12-03 18:01 | ok | 2,000 | 2,437 | 30,000 |  |
| 2026-12-03 17:01 | ok | 2,000 | 2,338 | 30,000 |  |
| 2026-12-03 16:01 | ok | 2,000 | 2,186 | 30,000 |  |
| 2026-12-03 15:01 | ok | 2,000 | 2,001 | 30,000 |  |
| 2026-12-03 14:01 | ok | 2,000 | 1,808 | 30,000 |  |
| 2026-12-03 13:01 | ok | 2,000 | 1,689 | 30,000 |  |
| 2026-12-03 12:01 | ok | 2,000 | 1,542 | 30,000 |  |
| 2026-12-03 11:01 | ok | 2,000 | 1,448 | 30,000 |  |
| 2026-12-03 10:01 | ok | 2,000 | 1,384 | 30,000 |  |
| 2026-12-03 09:01 | ok | 2,000 | 1,311 | 30,000 |  |
| 2026-12-03 08:01 | ok | 2,000 | 1,376 | 30,000 |  |
| 2026-12-03 07:01 | ok | 2,000 | 1,463 | 30,000 |  |
| 2026-12-03 06:01 | ok | 2,000 | 1,634 | 30,000 |  |
| 2026-12-03 05:01 | ok | 2,000 | 1,807 | 30,000 |  |
| 2026-12-03 04:01 | ok | 2,000 | 1,953 | 30,000 |  |
| 2026-12-03 03:01 | ok | 2,000 | 1,981 | 30,000 |  |
| 2026-12-03 02:01 | ok | 2,000 | 2,041 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
