# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-19 21:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,896** (7,531,098 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-19 21:02 UTC |
| Hours captured since the first snapshot | 1,877 of 1,884 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-19 21:02 | ok | 2,000 | 2,341 | 30,000 |  |
| 2026-12-19 20:01 | ok | 2,000 | 2,263 | 30,000 |  |
| 2026-12-19 19:01 | ok | 2,000 | 2,193 | 30,000 |  |
| 2026-12-19 18:01 | ok | 2,000 | 2,096 | 30,000 |  |
| 2026-12-19 17:01 | ok | 2,000 | 2,067 | 30,000 |  |
| 2026-12-19 16:01 | ok | 2,000 | 1,944 | 30,000 |  |
| 2026-12-19 15:01 | ok | 2,000 | 1,887 | 30,000 |  |
| 2026-12-19 14:01 | ok | 2,000 | 1,768 | 30,000 |  |
| 2026-12-19 13:01 | ok | 2,000 | 1,693 | 30,000 |  |
| 2026-12-19 12:01 | ok | 2,000 | 1,552 | 30,000 |  |
| 2026-12-19 11:01 | ok | 2,000 | 1,466 | 30,000 |  |
| 2026-12-19 10:01 | ok | 2,000 | 1,389 | 30,000 |  |
| 2026-12-19 09:01 | ok | 2,000 | 1,434 | 30,000 |  |
| 2026-12-19 08:05 | ok | 2,000 | 1,491 | 30,000 |  |
| 2026-12-19 08:00 | ok | 2,000 | 1,478 | 30,000 |  |
| 2026-12-19 07:01 | ok | 2,000 | 1,619 | 30,000 |  |
| 2026-12-19 06:01 | ok | 2,000 | 1,770 | 30,000 |  |
| 2026-12-19 05:01 | ok | 2,000 | 1,933 | 30,000 |  |
| 2026-12-19 04:01 | ok | 2,000 | 2,065 | 30,000 |  |
| 2026-12-19 03:01 | ok | 2,000 | 2,149 | 30,000 |  |
| 2026-12-19 02:01 | ok | 2,000 | 2,192 | 30,000 |  |
| 2026-12-19 01:01 | ok | 2,000 | 2,258 | 30,000 |  |
| 2026-12-19 00:01 | ok | 2,000 | 2,302 | 30,000 |  |
| 2026-12-18 23:01 | ok | 2,000 | 2,446 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
