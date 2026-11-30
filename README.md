# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-11-30 00:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,415** (5,642,647 rows) |
| First / latest | 2026-10-02 10:42 / 2026-11-30 00:01 UTC |
| Hours captured since the first snapshot | 1,400 of 1,407 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-11-30 00:01 | ok | 2,000 | 1,809 | 30,000 |  |
| 2026-11-29 23:01 | ok | 2,000 | 1,931 | 30,000 |  |
| 2026-11-29 22:01 | ok | 2,000 | 2,076 | 30,000 |  |
| 2026-11-29 21:01 | ok | 2,000 | 2,224 | 30,000 |  |
| 2026-11-29 20:01 | ok | 2,000 | 2,230 | 30,000 |  |
| 2026-11-29 19:01 | ok | 2,000 | 2,104 | 30,000 |  |
| 2026-11-29 18:01 | ok | 2,000 | 2,068 | 30,000 |  |
| 2026-11-29 17:01 | ok | 2,000 | 2,020 | 30,000 |  |
| 2026-11-29 16:01 | ok | 2,000 | 1,928 | 30,000 |  |
| 2026-11-29 15:01 | ok | 2,000 | 1,833 | 30,000 |  |
| 2026-11-29 14:01 | ok | 2,000 | 1,707 | 30,000 |  |
| 2026-11-29 13:01 | ok | 2,000 | 1,624 | 30,000 |  |
| 2026-11-29 12:01 | ok | 2,000 | 1,513 | 30,000 |  |
| 2026-11-29 11:01 | ok | 2,000 | 1,405 | 30,000 |  |
| 2026-11-29 10:01 | ok | 2,000 | 1,305 | 30,000 |  |
| 2026-11-29 09:01 | ok | 2,000 | 1,271 | 30,000 |  |
| 2026-11-29 08:01 | ok | 2,000 | 1,276 | 30,000 |  |
| 2026-11-29 07:01 | ok | 2,000 | 1,407 | 30,000 |  |
| 2026-11-29 06:01 | ok | 2,000 | 1,546 | 30,000 |  |
| 2026-11-29 05:01 | ok | 2,000 | 1,662 | 30,000 |  |
| 2026-11-29 04:01 | ok | 2,000 | 1,784 | 30,000 |  |
| 2026-11-29 03:01 | ok | 2,000 | 1,884 | 30,000 |  |
| 2026-11-29 02:01 | ok | 2,000 | 1,882 | 30,000 |  |
| 2026-11-29 01:01 | ok | 2,000 | 1,854 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
