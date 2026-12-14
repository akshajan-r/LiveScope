# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-14 11:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,764** (7,015,154 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-14 11:01 UTC |
| Hours captured since the first snapshot | 1,747 of 1,754 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-14 11:01 | ok | 2,000 | 1,283 | 30,000 |  |
| 2026-12-14 10:01 | ok | 2,000 | 1,222 | 30,000 |  |
| 2026-12-14 09:01 | ok | 2,000 | 1,191 | 30,000 |  |
| 2026-12-14 08:05 | ok | 2,000 | 1,230 | 30,000 |  |
| 2026-12-14 08:00 | ok | 2,000 | 1,240 | 30,000 |  |
| 2026-12-14 07:01 | ok | 2,000 | 1,262 | 30,000 |  |
| 2026-12-14 06:01 | ok | 2,000 | 1,391 | 30,000 |  |
| 2026-12-14 05:01 | ok | 2,000 | 1,500 | 30,000 |  |
| 2026-12-14 04:01 | ok | 2,000 | 1,633 | 30,000 |  |
| 2026-12-14 03:01 | ok | 2,000 | 1,715 | 30,000 |  |
| 2026-12-14 02:01 | ok | 2,000 | 1,764 | 30,000 |  |
| 2026-12-14 01:01 | ok | 2,000 | 1,764 | 30,000 |  |
| 2026-12-14 00:01 | ok | 2,000 | 1,854 | 30,000 |  |
| 2026-12-13 23:01 | ok | 2,000 | 2,026 | 30,000 |  |
| 2026-12-13 22:01 | ok | 2,000 | 2,179 | 30,000 |  |
| 2026-12-13 21:01 | ok | 2,000 | 2,341 | 30,000 |  |
| 2026-12-13 20:01 | ok | 2,000 | 2,402 | 30,000 |  |
| 2026-12-13 19:01 | ok | 2,000 | 2,329 | 30,000 |  |
| 2026-12-13 18:01 | ok | 2,000 | 2,283 | 30,000 |  |
| 2026-12-13 17:01 | ok | 2,000 | 2,128 | 30,000 |  |
| 2026-12-13 16:01 | ok | 2,000 | 1,931 | 30,000 |  |
| 2026-12-13 15:01 | ok | 2,000 | 1,883 | 30,000 |  |
| 2026-12-13 14:01 | ok | 2,000 | 1,761 | 30,000 |  |
| 2026-12-13 13:02 | ok | 2,000 | 1,689 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
