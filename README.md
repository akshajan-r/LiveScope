# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-13 10:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,738** (6,918,061 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-13 10:01 UTC |
| Hours captured since the first snapshot | 1,722 of 1,729 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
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
| 2026-12-12 20:01 | ok | 2,000 | 2,469 | 30,000 |  |
| 2026-12-12 19:01 | ok | 2,000 | 2,353 | 30,000 |  |
| 2026-12-12 18:01 | ok | 2,000 | 2,263 | 30,000 |  |
| 2026-12-12 17:01 | ok | 2,000 | 2,096 | 30,000 |  |
| 2026-12-12 16:01 | ok | 2,000 | 1,960 | 30,000 |  |
| 2026-12-12 15:01 | ok | 2,000 | 1,929 | 30,000 |  |
| 2026-12-12 14:01 | ok | 2,000 | 1,798 | 30,000 |  |
| 2026-12-12 13:01 | ok | 2,000 | 1,698 | 30,000 |  |
| 2026-12-12 12:01 | ok | 2,000 | 1,584 | 30,000 |  |
| 2026-12-12 11:01 | ok | 2,000 | 1,517 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
