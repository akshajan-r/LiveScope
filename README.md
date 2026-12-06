# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-06 03:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,562** (6,221,604 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-06 03:01 UTC |
| Hours captured since the first snapshot | 1,547 of 1,554 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-06 03:01 | ok | 2,000 | 1,887 | 30,000 |  |
| 2026-12-06 02:02 | ok | 2,000 | 1,892 | 30,000 |  |
| 2026-12-06 01:01 | ok | 2,000 | 1,971 | 30,000 |  |
| 2026-12-06 00:01 | ok | 2,000 | 2,011 | 30,000 |  |
| 2026-12-05 23:01 | ok | 2,000 | 2,184 | 30,000 |  |
| 2026-12-05 22:01 | ok | 2,000 | 2,331 | 30,000 |  |
| 2026-12-05 21:01 | ok | 2,000 | 2,473 | 30,000 |  |
| 2026-12-05 20:01 | ok | 2,000 | 2,439 | 30,000 |  |
| 2026-12-05 19:01 | ok | 2,000 | 2,536 | 30,000 |  |
| 2026-12-05 18:01 | ok | 2,000 | 2,486 | 30,000 |  |
| 2026-12-05 17:01 | ok | 2,000 | 2,380 | 30,000 |  |
| 2026-12-05 16:01 | ok | 2,000 | 2,117 | 30,000 |  |
| 2026-12-05 15:01 | ok | 2,000 | 1,909 | 30,000 |  |
| 2026-12-05 14:01 | ok | 2,000 | 1,767 | 30,000 |  |
| 2026-12-05 13:01 | ok | 2,000 | 1,633 | 30,000 |  |
| 2026-12-05 12:01 | ok | 2,000 | 1,516 | 30,000 |  |
| 2026-12-05 11:01 | ok | 2,000 | 1,491 | 30,000 |  |
| 2026-12-05 10:01 | ok | 2,000 | 1,416 | 30,000 |  |
| 2026-12-05 09:01 | ok | 2,000 | 1,446 | 30,000 |  |
| 2026-12-05 08:01 | ok | 2,000 | 1,491 | 30,000 |  |
| 2026-12-05 07:01 | ok | 2,000 | 1,647 | 30,000 |  |
| 2026-12-05 06:01 | ok | 2,000 | 1,815 | 30,000 |  |
| 2026-12-05 05:01 | ok | 2,000 | 1,999 | 30,000 |  |
| 2026-12-05 04:01 | ok | 2,000 | 2,135 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
