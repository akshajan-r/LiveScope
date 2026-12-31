# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-31 01:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,168** (8,514,359 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-31 01:01 UTC |
| Hours captured since the first snapshot | 2,144 of 2,152 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-31 01:01 | ok | 2,000 | 1,876 | 30,000 |  |
| 2026-12-31 00:01 | ok | 2,000 | 1,939 | 30,000 |  |
| 2026-12-30 23:02 | ok | 2,000 | 2,062 | 30,000 |  |
| 2026-12-30 22:01 | ok | 2,000 | 2,198 | 30,000 |  |
| 2026-12-30 21:02 | ok | 2,000 | 2,330 | 30,000 |  |
| 2026-12-30 20:01 | ok | 2,000 | 2,297 | 30,000 |  |
| 2026-12-30 19:02 | ok | 2,000 | 2,186 | 30,000 |  |
| 2026-12-30 18:02 | ok | 2,000 | 2,096 | 30,000 |  |
| 2026-12-30 17:02 | ok | 2,000 | 1,993 | 30,000 |  |
| 2026-12-30 16:01 | ok | 2,000 | 1,899 | 30,000 |  |
| 2026-12-30 15:01 | ok | 2,000 | 1,771 | 30,000 |  |
| 2026-12-30 14:02 | ok | 2,000 | 1,631 | 30,000 |  |
| 2026-12-30 13:01 | ok | 2,000 | 1,476 | 30,000 |  |
| 2026-12-30 12:01 | ok | 2,000 | 1,355 | 30,000 |  |
| 2026-12-30 11:02 | ok | 2,000 | 1,278 | 30,000 |  |
| 2026-12-30 10:02 | ok | 2,000 | 1,191 | 30,000 |  |
| 2026-12-30 09:01 | ok | 2,000 | 1,125 | 30,000 |  |
| 2026-12-30 08:05 | ok | 2,000 | 1,198 | 30,000 |  |
| 2026-12-30 08:00 | ok | 2,000 | 1,190 | 30,000 |  |
| 2026-12-30 07:01 | ok | 2,000 | 1,322 | 30,000 |  |
| 2026-12-30 06:01 | ok | 2,000 | 1,455 | 30,000 |  |
| 2026-12-30 05:01 | ok | 2,000 | 1,636 | 30,000 |  |
| 2026-12-30 04:01 | ok | 2,000 | 1,767 | 30,000 |  |
| 2026-12-30 03:01 | ok | 2,000 | 1,851 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
