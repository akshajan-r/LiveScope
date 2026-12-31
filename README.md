# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-31 14:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,181** (8,558,794 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-31 14:01 UTC |
| Hours captured since the first snapshot | 2,157 of 2,165 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-31 14:01 | ok | 2,000 | 1,500 | 30,000 |  |
| 2026-12-31 13:01 | ok | 2,000 | 1,358 | 30,000 |  |
| 2026-12-31 12:01 | ok | 2,000 | 1,182 | 30,000 |  |
| 2026-12-31 11:01 | ok | 2,000 | 1,128 | 30,000 |  |
| 2026-12-31 10:02 | ok | 2,000 | 1,060 | 30,000 |  |
| 2026-12-31 09:02 | ok | 2,000 | 1,078 | 30,000 |  |
| 2026-12-31 08:01 | ok | 2,000 | 1,184 | 30,000 |  |
| 2026-12-31 07:01 | ok | 2,000 | 1,306 | 30,000 |  |
| 2026-12-31 06:01 | ok | 2,000 | 1,470 | 30,000 |  |
| 2026-12-31 05:01 | ok | 2,000 | 1,621 | 30,000 |  |
| 2026-12-31 04:02 | ok | 2,000 | 1,771 | 30,000 |  |
| 2026-12-31 03:01 | ok | 2,000 | 1,864 | 30,000 |  |
| 2026-12-31 02:01 | ok | 2,000 | 1,913 | 30,000 |  |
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

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
