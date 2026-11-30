# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-11-30 10:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,425** (5,677,297 rows) |
| First / latest | 2026-10-02 10:42 / 2026-11-30 10:01 UTC |
| Hours captured since the first snapshot | 1,410 of 1,417 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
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
| 2026-11-29 20:01 | ok | 2,000 | 2,230 | 30,000 |  |
| 2026-11-29 19:01 | ok | 2,000 | 2,104 | 30,000 |  |
| 2026-11-29 18:01 | ok | 2,000 | 2,068 | 30,000 |  |
| 2026-11-29 17:01 | ok | 2,000 | 2,020 | 30,000 |  |
| 2026-11-29 16:01 | ok | 2,000 | 1,928 | 30,000 |  |
| 2026-11-29 15:01 | ok | 2,000 | 1,833 | 30,000 |  |
| 2026-11-29 14:01 | ok | 2,000 | 1,707 | 30,000 |  |
| 2026-11-29 13:01 | ok | 2,000 | 1,624 | 30,000 |  |
| 2026-11-29 12:01 | ok | 2,000 | 1,513 | 30,000 |  |
| 2026-11-29 11:01 | ok | 2,000 | 1,405 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
