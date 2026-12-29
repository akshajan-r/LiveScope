# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-29 01:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,118** (8,329,102 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-29 01:02 UTC |
| Hours captured since the first snapshot | 2,096 of 2,104 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-29 01:02 | ok | 2,000 | 1,913 | 30,000 |  |
| 2026-12-29 00:01 | ok | 2,000 | 1,999 | 30,000 |  |
| 2026-12-28 23:01 | ok | 2,000 | 2,071 | 30,000 |  |
| 2026-12-28 22:01 | ok | 2,000 | 2,213 | 30,000 |  |
| 2026-12-28 21:01 | ok | 2,000 | 2,249 | 30,000 |  |
| 2026-12-28 20:01 | ok | 2,000 | 2,200 | 30,000 |  |
| 2026-12-28 19:01 | ok | 2,000 | 2,076 | 30,000 |  |
| 2026-12-28 18:01 | ok | 2,000 | 2,020 | 30,000 |  |
| 2026-12-28 17:01 | ok | 2,000 | 1,865 | 30,000 |  |
| 2026-12-28 16:01 | ok | 2,000 | 1,736 | 30,000 |  |
| 2026-12-28 15:01 | ok | 2,000 | 1,682 | 30,000 |  |
| 2026-12-28 14:01 | ok | 2,000 | 1,488 | 30,000 |  |
| 2026-12-28 13:01 | ok | 2,000 | 1,321 | 30,000 |  |
| 2026-12-28 12:01 | ok | 2,000 | 1,191 | 30,000 |  |
| 2026-12-28 11:02 | ok | 2,000 | 1,102 | 30,000 |  |
| 2026-12-28 10:01 | ok | 2,000 | 1,049 | 30,000 |  |
| 2026-12-28 09:01 | ok | 2,000 | 1,072 | 30,000 |  |
| 2026-12-28 08:01 | ok | 2,000 | 1,118 | 30,000 |  |
| 2026-12-28 07:01 | ok | 2,000 | 1,199 | 30,000 |  |
| 2026-12-28 06:01 | ok | 2,000 | 1,345 | 30,000 |  |
| 2026-12-28 05:01 | ok | 2,000 | 1,449 | 30,000 |  |
| 2026-12-28 04:01 | ok | 2,000 | 1,526 | 30,000 |  |
| 2026-12-28 03:01 | ok | 2,000 | 1,635 | 30,000 |  |
| 2026-12-28 02:01 | ok | 2,000 | 1,652 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
