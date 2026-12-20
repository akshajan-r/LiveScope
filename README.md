# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-20 16:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,915** (7,600,604 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-20 16:01 UTC |
| Hours captured since the first snapshot | 1,896 of 1,903 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-20 16:01 | ok | 2,000 | 1,853 | 30,000 |  |
| 2026-12-20 15:01 | ok | 2,000 | 1,761 | 30,000 |  |
| 2026-12-20 14:01 | ok | 2,000 | 1,642 | 30,000 |  |
| 2026-12-20 13:01 | ok | 2,000 | 1,522 | 30,000 |  |
| 2026-12-20 12:01 | ok | 2,000 | 1,400 | 30,000 |  |
| 2026-12-20 11:01 | ok | 2,000 | 1,373 | 30,000 |  |
| 2026-12-20 10:01 | ok | 2,000 | 1,301 | 30,000 |  |
| 2026-12-20 09:01 | ok | 2,000 | 1,300 | 30,000 |  |
| 2026-12-20 08:01 | ok | 2,000 | 1,334 | 30,000 |  |
| 2026-12-20 07:02 | ok | 2,000 | 1,390 | 30,000 |  |
| 2026-12-20 06:01 | ok | 2,000 | 1,509 | 30,000 |  |
| 2026-12-20 05:01 | ok | 2,000 | 1,601 | 30,000 |  |
| 2026-12-20 04:01 | ok | 2,000 | 1,696 | 30,000 |  |
| 2026-12-20 03:01 | ok | 2,000 | 1,771 | 30,000 |  |
| 2026-12-20 02:01 | ok | 2,000 | 1,849 | 30,000 |  |
| 2026-12-20 01:01 | ok | 2,000 | 1,902 | 30,000 |  |
| 2026-12-20 00:01 | ok | 2,000 | 1,962 | 30,000 |  |
| 2026-12-19 23:01 | ok | 2,000 | 2,037 | 30,000 |  |
| 2026-12-19 22:01 | ok | 2,000 | 2,303 | 30,000 |  |
| 2026-12-19 21:02 | ok | 2,000 | 2,341 | 30,000 |  |
| 2026-12-19 20:01 | ok | 2,000 | 2,263 | 30,000 |  |
| 2026-12-19 19:01 | ok | 2,000 | 2,193 | 30,000 |  |
| 2026-12-19 18:01 | ok | 2,000 | 2,096 | 30,000 |  |
| 2026-12-19 17:01 | ok | 2,000 | 2,067 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
