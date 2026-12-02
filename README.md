# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-02 13:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,476** (5,874,503 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-02 13:01 UTC |
| Hours captured since the first snapshot | 1,461 of 1,468 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-02 13:01 | ok | 2,000 | 1,788 | 30,000 |  |
| 2026-12-02 12:01 | ok | 2,000 | 1,642 | 30,000 |  |
| 2026-12-02 11:01 | ok | 2,000 | 1,489 | 30,000 |  |
| 2026-12-02 10:01 | ok | 2,000 | 1,390 | 30,000 |  |
| 2026-12-02 09:01 | ok | 2,000 | 1,339 | 30,000 |  |
| 2026-12-02 08:01 | ok | 2,000 | 1,339 | 30,000 |  |
| 2026-12-02 07:01 | ok | 2,000 | 1,468 | 30,000 |  |
| 2026-12-02 06:01 | ok | 2,000 | 1,639 | 30,000 |  |
| 2026-12-02 05:01 | ok | 2,000 | 1,850 | 30,000 |  |
| 2026-12-02 04:01 | ok | 2,000 | 2,010 | 30,000 |  |
| 2026-12-02 03:01 | ok | 2,000 | 2,043 | 30,000 |  |
| 2026-12-02 02:01 | ok | 2,000 | 2,070 | 30,000 |  |
| 2026-12-02 01:01 | ok | 2,000 | 2,115 | 30,000 |  |
| 2026-12-02 00:01 | ok | 2,000 | 2,158 | 30,000 |  |
| 2026-12-01 23:01 | ok | 2,000 | 2,235 | 30,000 |  |
| 2026-12-01 22:01 | ok | 2,000 | 2,422 | 30,000 |  |
| 2026-12-01 21:01 | ok | 2,000 | 2,594 | 30,000 |  |
| 2026-12-01 20:01 | ok | 2,000 | 2,604 | 30,000 |  |
| 2026-12-01 19:01 | ok | 2,000 | 2,606 | 30,000 |  |
| 2026-12-01 18:01 | ok | 2,000 | 2,505 | 30,000 |  |
| 2026-12-01 17:01 | ok | 2,000 | 2,281 | 30,000 |  |
| 2026-12-01 16:01 | ok | 2,000 | 2,114 | 30,000 |  |
| 2026-12-01 15:01 | ok | 2,000 | 1,928 | 30,000 |  |
| 2026-12-01 14:01 | ok | 2,000 | 1,768 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
