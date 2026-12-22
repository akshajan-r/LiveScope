# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-22 02:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,951** (7,737,705 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-22 02:01 UTC |
| Hours captured since the first snapshot | 1,930 of 1,937 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-22 02:01 | ok | 2,000 | 1,882 | 30,000 |  |
| 2026-12-22 01:01 | ok | 2,000 | 1,908 | 30,000 |  |
| 2026-12-22 00:01 | ok | 2,000 | 1,990 | 30,000 |  |
| 2026-12-21 23:01 | ok | 2,000 | 2,168 | 30,000 |  |
| 2026-12-21 22:01 | ok | 2,000 | 2,307 | 30,000 |  |
| 2026-12-21 21:02 | ok | 2,000 | 2,416 | 30,000 |  |
| 2026-12-21 20:01 | ok | 2,000 | 2,395 | 30,000 |  |
| 2026-12-21 19:01 | ok | 2,000 | 2,326 | 30,000 |  |
| 2026-12-21 18:01 | ok | 2,000 | 2,142 | 30,000 |  |
| 2026-12-21 17:01 | ok | 2,000 | 2,010 | 30,000 |  |
| 2026-12-21 16:01 | ok | 2,000 | 1,869 | 30,000 |  |
| 2026-12-21 15:01 | ok | 2,000 | 1,747 | 30,000 |  |
| 2026-12-21 14:01 | ok | 2,000 | 1,570 | 30,000 |  |
| 2026-12-21 13:01 | ok | 2,000 | 1,435 | 30,000 |  |
| 2026-12-21 12:01 | ok | 2,000 | 1,294 | 30,000 |  |
| 2026-12-21 11:01 | ok | 2,000 | 1,219 | 30,000 |  |
| 2026-12-21 10:01 | ok | 2,000 | 1,156 | 30,000 |  |
| 2026-12-21 09:01 | ok | 2,000 | 1,119 | 30,000 |  |
| 2026-12-21 08:01 | ok | 2,000 | 1,190 | 30,000 |  |
| 2026-12-21 07:01 | ok | 2,000 | 1,236 | 30,000 |  |
| 2026-12-21 06:01 | ok | 2,000 | 1,364 | 30,000 |  |
| 2026-12-21 05:01 | ok | 2,000 | 1,483 | 30,000 |  |
| 2026-12-21 04:01 | ok | 2,000 | 1,566 | 30,000 |  |
| 2026-12-21 03:01 | ok | 2,000 | 1,640 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
