# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-25 02:01 UTC._

| | |
|---|---|
| Snapshots collected | **2,024** (8,004,292 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-25 02:01 UTC |
| Hours captured since the first snapshot | 2,002 of 2,009 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-25 02:01 | ok | 2,000 | 1,123 | 30,000 |  |
| 2026-12-25 01:01 | ok | 2,000 | 1,147 | 30,000 |  |
| 2026-12-25 00:01 | ok | 2,000 | 1,222 | 30,000 |  |
| 2026-12-24 23:02 | ok | 2,000 | 1,284 | 30,000 |  |
| 2026-12-24 22:01 | ok | 2,000 | 1,365 | 30,000 |  |
| 2026-12-24 21:01 | ok | 2,000 | 1,440 | 30,000 |  |
| 2026-12-24 20:01 | ok | 2,000 | 1,432 | 30,000 |  |
| 2026-12-24 19:01 | ok | 2,000 | 1,500 | 30,000 |  |
| 2026-12-24 18:01 | ok | 2,000 | 1,602 | 30,000 |  |
| 2026-12-24 17:01 | ok | 2,000 | 1,581 | 30,000 |  |
| 2026-12-24 16:02 | ok | 2,000 | 1,556 | 30,000 |  |
| 2026-12-24 15:01 | ok | 2,000 | 1,520 | 30,000 |  |
| 2026-12-24 14:01 | ok | 2,000 | 1,537 | 30,000 |  |
| 2026-12-24 13:01 | ok | 2,000 | 1,398 | 30,000 |  |
| 2026-12-24 12:01 | ok | 2,000 | 1,342 | 30,000 |  |
| 2026-12-24 11:02 | ok | 2,000 | 1,269 | 30,000 |  |
| 2026-12-24 10:01 | ok | 2,000 | 1,200 | 30,000 |  |
| 2026-12-24 09:01 | ok | 2,000 | 1,157 | 30,000 |  |
| 2026-12-24 08:01 | ok | 2,000 | 1,232 | 30,000 |  |
| 2026-12-24 07:01 | ok | 2,000 | 1,325 | 30,000 |  |
| 2026-12-24 06:01 | ok | 2,000 | 1,467 | 30,000 |  |
| 2026-12-24 05:01 | ok | 2,000 | 1,658 | 30,000 |  |
| 2026-12-24 04:01 | ok | 2,000 | 1,775 | 30,000 |  |
| 2026-12-24 03:02 | ok | 2,000 | 1,817 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
