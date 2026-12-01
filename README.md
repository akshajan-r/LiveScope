# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-01 18:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,457** (5,799,702 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-01 18:01 UTC |
| Hours captured since the first snapshot | 1,442 of 1,449 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-01 18:01 | ok | 2,000 | 2,505 | 30,000 |  |
| 2026-12-01 17:01 | ok | 2,000 | 2,281 | 30,000 |  |
| 2026-12-01 16:01 | ok | 2,000 | 2,114 | 30,000 |  |
| 2026-12-01 15:01 | ok | 2,000 | 1,928 | 30,000 |  |
| 2026-12-01 14:01 | ok | 2,000 | 1,768 | 30,000 |  |
| 2026-12-01 13:01 | ok | 2,000 | 1,598 | 30,000 |  |
| 2026-12-01 12:01 | ok | 2,000 | 1,421 | 30,000 |  |
| 2026-12-01 11:01 | ok | 2,000 | 1,348 | 30,000 |  |
| 2026-12-01 10:01 | ok | 2,000 | 1,231 | 30,000 |  |
| 2026-12-01 09:01 | ok | 2,000 | 1,204 | 30,000 |  |
| 2026-12-01 08:01 | ok | 2,000 | 1,264 | 30,000 |  |
| 2026-12-01 07:01 | ok | 2,000 | 1,379 | 30,000 |  |
| 2026-12-01 06:01 | ok | 2,000 | 1,528 | 30,000 |  |
| 2026-12-01 05:01 | ok | 2,000 | 1,686 | 30,000 |  |
| 2026-12-01 04:01 | ok | 2,000 | 1,778 | 30,000 |  |
| 2026-12-01 03:01 | ok | 2,000 | 1,944 | 30,000 |  |
| 2026-12-01 02:01 | ok | 2,000 | 1,989 | 30,000 |  |
| 2026-12-01 01:01 | ok | 2,000 | 1,948 | 30,000 |  |
| 2026-12-01 00:01 | ok | 2,000 | 2,070 | 30,000 |  |
| 2026-11-30 23:01 | ok | 2,000 | 2,181 | 30,000 |  |
| 2026-11-30 22:01 | ok | 2,000 | 2,315 | 30,000 |  |
| 2026-11-30 21:01 | ok | 2,000 | 2,480 | 30,000 |  |
| 2026-11-30 20:01 | ok | 2,000 | 2,459 | 30,000 |  |
| 2026-11-30 19:01 | ok | 2,000 | 2,415 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
