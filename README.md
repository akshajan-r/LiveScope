# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-06 13:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,572** (6,256,693 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-06 13:01 UTC |
| Hours captured since the first snapshot | 1,557 of 1,564 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-06 13:01 | ok | 2,000 | 1,544 | 30,000 |  |
| 2026-12-06 12:01 | ok | 2,000 | 1,460 | 30,000 |  |
| 2026-12-06 11:01 | ok | 2,000 | 1,392 | 30,000 |  |
| 2026-12-06 10:01 | ok | 2,000 | 1,378 | 30,000 |  |
| 2026-12-06 09:01 | ok | 2,000 | 1,342 | 30,000 |  |
| 2026-12-06 08:01 | ok | 2,000 | 1,391 | 30,000 |  |
| 2026-12-06 07:01 | ok | 2,000 | 1,473 | 30,000 |  |
| 2026-12-06 06:01 | ok | 2,000 | 1,603 | 30,000 |  |
| 2026-12-06 05:01 | ok | 2,000 | 1,722 | 30,000 |  |
| 2026-12-06 04:01 | ok | 2,000 | 1,784 | 30,000 |  |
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

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
