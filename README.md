# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-18 14:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,864** (7,401,803 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-18 14:02 UTC |
| Hours captured since the first snapshot | 1,846 of 1,853 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-18 14:02 | ok | 2,000 | 1,806 | 30,000 |  |
| 2026-12-18 13:01 | ok | 2,000 | 1,615 | 30,000 |  |
| 2026-12-18 12:01 | ok | 2,000 | 1,435 | 30,000 |  |
| 2026-12-18 11:01 | ok | 2,000 | 1,373 | 30,000 |  |
| 2026-12-18 10:01 | ok | 2,000 | 1,314 | 30,000 |  |
| 2026-12-18 09:01 | ok | 2,000 | 1,276 | 30,000 |  |
| 2026-12-18 08:02 | ok | 2,000 | 1,342 | 30,000 |  |
| 2026-12-18 07:01 | ok | 2,000 | 1,420 | 30,000 |  |
| 2026-12-18 06:01 | ok | 2,000 | 1,585 | 30,000 |  |
| 2026-12-18 05:01 | ok | 2,000 | 1,708 | 30,000 |  |
| 2026-12-18 04:01 | ok | 2,000 | 1,841 | 30,000 |  |
| 2026-12-18 03:01 | ok | 2,000 | 1,905 | 30,000 |  |
| 2026-12-18 02:01 | ok | 2,000 | 1,943 | 30,000 |  |
| 2026-12-18 01:01 | ok | 2,000 | 1,961 | 30,000 |  |
| 2026-12-18 00:01 | ok | 2,000 | 2,025 | 30,000 |  |
| 2026-12-17 23:01 | ok | 2,000 | 2,203 | 30,000 |  |
| 2026-12-17 22:01 | ok | 2,000 | 2,328 | 30,000 |  |
| 2026-12-17 21:01 | ok | 2,000 | 2,472 | 30,000 |  |
| 2026-12-17 20:01 | ok | 2,000 | 2,489 | 30,000 |  |
| 2026-12-17 19:01 | ok | 2,000 | 2,458 | 30,000 |  |
| 2026-12-17 18:01 | ok | 2,000 | 2,443 | 30,000 |  |
| 2026-12-17 17:01 | ok | 2,000 | 2,316 | 30,000 |  |
| 2026-12-17 16:01 | ok | 2,000 | 2,086 | 30,000 |  |
| 2026-12-17 15:01 | ok | 2,000 | 1,973 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
