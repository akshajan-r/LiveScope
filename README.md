# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-03 09:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,496** (5,955,542 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-03 09:01 UTC |
| Hours captured since the first snapshot | 1,481 of 1,488 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-03 09:01 | ok | 2,000 | 1,311 | 30,000 |  |
| 2026-12-03 08:01 | ok | 2,000 | 1,376 | 30,000 |  |
| 2026-12-03 07:01 | ok | 2,000 | 1,463 | 30,000 |  |
| 2026-12-03 06:01 | ok | 2,000 | 1,634 | 30,000 |  |
| 2026-12-03 05:01 | ok | 2,000 | 1,807 | 30,000 |  |
| 2026-12-03 04:01 | ok | 2,000 | 1,953 | 30,000 |  |
| 2026-12-03 03:01 | ok | 2,000 | 1,981 | 30,000 |  |
| 2026-12-03 02:01 | ok | 2,000 | 2,041 | 30,000 |  |
| 2026-12-03 01:01 | ok | 2,000 | 2,040 | 30,000 |  |
| 2026-12-03 00:01 | ok | 2,000 | 2,084 | 30,000 |  |
| 2026-12-02 23:01 | ok | 2,000 | 2,200 | 30,000 |  |
| 2026-12-02 22:02 | ok | 2,000 | 2,379 | 30,000 |  |
| 2026-12-02 21:01 | ok | 2,000 | 2,559 | 30,000 |  |
| 2026-12-02 20:01 | ok | 2,000 | 2,604 | 30,000 |  |
| 2026-12-02 19:01 | ok | 2,000 | 2,550 | 30,000 |  |
| 2026-12-02 18:01 | ok | 2,000 | 2,468 | 30,000 |  |
| 2026-12-02 17:01 | ok | 2,000 | 2,347 | 30,000 |  |
| 2026-12-02 16:01 | ok | 2,000 | 2,207 | 30,000 |  |
| 2026-12-02 15:01 | ok | 2,000 | 2,089 | 30,000 |  |
| 2026-12-02 14:01 | ok | 2,000 | 1,946 | 30,000 |  |
| 2026-12-02 13:01 | ok | 2,000 | 1,788 | 30,000 |  |
| 2026-12-02 12:01 | ok | 2,000 | 1,642 | 30,000 |  |
| 2026-12-02 11:01 | ok | 2,000 | 1,489 | 30,000 |  |
| 2026-12-02 10:01 | ok | 2,000 | 1,390 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
