# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-13 20:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,748** (6,957,559 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-13 20:01 UTC |
| Hours captured since the first snapshot | 1,732 of 1,739 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-13 20:01 | ok | 2,000 | 2,402 | 30,000 |  |
| 2026-12-13 19:01 | ok | 2,000 | 2,329 | 30,000 |  |
| 2026-12-13 18:01 | ok | 2,000 | 2,283 | 30,000 |  |
| 2026-12-13 17:01 | ok | 2,000 | 2,128 | 30,000 |  |
| 2026-12-13 16:01 | ok | 2,000 | 1,931 | 30,000 |  |
| 2026-12-13 15:01 | ok | 2,000 | 1,883 | 30,000 |  |
| 2026-12-13 14:01 | ok | 2,000 | 1,761 | 30,000 |  |
| 2026-12-13 13:02 | ok | 2,000 | 1,689 | 30,000 |  |
| 2026-12-13 12:01 | ok | 2,000 | 1,569 | 30,000 |  |
| 2026-12-13 11:01 | ok | 2,000 | 1,523 | 30,000 |  |
| 2026-12-13 10:01 | ok | 2,000 | 1,425 | 30,000 |  |
| 2026-12-13 09:01 | ok | 2,000 | 1,390 | 30,000 |  |
| 2026-12-13 08:01 | ok | 2,000 | 1,426 | 30,000 |  |
| 2026-12-13 07:01 | ok | 2,000 | 1,533 | 30,000 |  |
| 2026-12-13 06:01 | ok | 2,000 | 1,648 | 30,000 |  |
| 2026-12-13 05:02 | ok | 2,000 | 1,803 | 30,000 |  |
| 2026-12-13 04:01 | ok | 2,000 | 1,859 | 30,000 |  |
| 2026-12-13 03:01 | ok | 2,000 | 1,955 | 30,000 |  |
| 2026-12-13 02:01 | ok | 2,000 | 1,977 | 30,000 |  |
| 2026-12-13 01:01 | ok | 2,000 | 2,067 | 30,000 |  |
| 2026-12-13 00:01 | ok | 2,000 | 2,125 | 30,000 |  |
| 2026-12-12 23:01 | ok | 2,000 | 2,215 | 30,000 |  |
| 2026-12-12 22:01 | ok | 2,000 | 2,363 | 30,000 |  |
| 2026-12-12 21:01 | ok | 2,000 | 2,454 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
