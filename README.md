# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-11-30 20:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,435** (5,715,742 rows) |
| First / latest | 2026-10-02 10:42 / 2026-11-30 20:01 UTC |
| Hours captured since the first snapshot | 1,420 of 1,427 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-11-30 20:01 | ok | 2,000 | 2,459 | 30,000 |  |
| 2026-11-30 19:01 | ok | 2,000 | 2,415 | 30,000 |  |
| 2026-11-30 18:01 | ok | 2,000 | 2,220 | 30,000 |  |
| 2026-11-30 17:01 | ok | 2,000 | 2,069 | 30,000 |  |
| 2026-11-30 16:01 | ok | 2,000 | 1,920 | 30,000 |  |
| 2026-11-30 15:01 | ok | 2,000 | 1,755 | 30,000 |  |
| 2026-11-30 14:01 | ok | 2,000 | 1,632 | 30,000 |  |
| 2026-11-30 13:01 | ok | 2,000 | 1,454 | 30,000 |  |
| 2026-11-30 12:01 | ok | 2,000 | 1,291 | 30,000 |  |
| 2026-11-30 11:01 | ok | 2,000 | 1,230 | 30,000 |  |
| 2026-11-30 10:01 | ok | 2,000 | 1,181 | 30,000 |  |
| 2026-11-30 09:01 | ok | 2,000 | 1,163 | 30,000 |  |
| 2026-11-30 08:01 | ok | 2,000 | 1,213 | 30,000 |  |
| 2026-11-30 07:01 | ok | 2,000 | 1,285 | 30,000 |  |
| 2026-11-30 06:01 | ok | 2,000 | 1,428 | 30,000 |  |
| 2026-11-30 05:01 | ok | 2,000 | 1,538 | 30,000 |  |
| 2026-11-30 04:01 | ok | 2,000 | 1,656 | 30,000 |  |
| 2026-11-30 03:01 | ok | 2,000 | 1,737 | 30,000 |  |
| 2026-11-30 02:01 | ok | 2,000 | 1,710 | 30,000 |  |
| 2026-11-30 01:01 | ok | 2,000 | 1,739 | 30,000 |  |
| 2026-11-30 00:01 | ok | 2,000 | 1,809 | 30,000 |  |
| 2026-11-29 23:01 | ok | 2,000 | 1,931 | 30,000 |  |
| 2026-11-29 22:01 | ok | 2,000 | 2,076 | 30,000 |  |
| 2026-11-29 21:01 | ok | 2,000 | 2,224 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
