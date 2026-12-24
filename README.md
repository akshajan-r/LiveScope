# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-24 13:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,011** (7,959,983 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-24 13:01 UTC |
| Hours captured since the first snapshot | 1,989 of 1,996 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-24 13:01 | ok | 2,000 | 1,398 | 30,000 |  |
| 2026-12-24 12:01 | ok | 2,000 | 1,342 | 30,000 |  |
| 2026-12-24 11:02 | ok | 2,000 | 1,269 | 30,000 |  |
| 2026-12-24 10:01 | ok | 2,000 | 1,200 | 30,000 |  |
| 2026-12-24 09:01 | ok | 2,000 | 1,157 | 30,000 |  |
| 2026-12-24 08:01 | ok | 2,000 | 1,232 | 30,000 |  |
| 2026-12-24 07:01 | ok | 2,000 | 1,325 | 30,000 |  |
| 2026-12-24 06:01 | ok | 2,000 | 1,467 | 30,000 |  |
| 2026-12-24 05:01 | ok | 2,000 | 1,658 | 30,000 |  |
| 2026-12-24 04:01 | ok | 2,000 | 1,775 | 30,000 |  |
| 2026-12-24 03:02 | ok | 2,000 | 1,817 | 30,000 |  |
| 2026-12-24 02:06 | ok | 2,000 | 1,834 | 30,000 |  |
| 2026-12-24 02:00 | ok | 2,000 | 1,814 | 30,000 |  |
| 2026-12-24 01:01 | ok | 2,000 | 1,839 | 30,000 |  |
| 2026-12-24 00:01 | ok | 2,000 | 1,936 | 30,000 |  |
| 2026-12-23 23:01 | ok | 2,000 | 2,058 | 30,000 |  |
| 2026-12-23 22:01 | ok | 2,000 | 2,164 | 30,000 |  |
| 2026-12-23 21:01 | ok | 2,000 | 2,300 | 30,000 |  |
| 2026-12-23 20:01 | ok | 2,000 | 2,307 | 30,000 |  |
| 2026-12-23 19:01 | ok | 2,000 | 2,185 | 30,000 |  |
| 2026-12-23 18:01 | ok | 2,000 | 2,118 | 30,000 |  |
| 2026-12-23 17:01 | ok | 2,000 | 1,992 | 30,000 |  |
| 2026-12-23 16:01 | ok | 2,000 | 1,926 | 30,000 |  |
| 2026-12-23 15:01 | ok | 2,000 | 1,791 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
