# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-17 12:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,838** (7,301,073 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-17 12:01 UTC |
| Hours captured since the first snapshot | 1,820 of 1,827 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-17 12:01 | ok | 2,000 | 1,493 | 30,000 |  |
| 2026-12-17 11:01 | ok | 2,000 | 1,394 | 30,000 |  |
| 2026-12-17 10:05 | ok | 2,000 | 1,331 | 30,000 |  |
| 2026-12-17 10:00 | ok | 2,000 | 1,300 | 30,000 |  |
| 2026-12-17 09:01 | ok | 2,000 | 1,294 | 30,000 |  |
| 2026-12-17 08:01 | ok | 2,000 | 1,317 | 30,000 |  |
| 2026-12-17 07:02 | ok | 2,000 | 1,415 | 30,000 |  |
| 2026-12-17 06:01 | ok | 2,000 | 1,610 | 30,000 |  |
| 2026-12-17 05:01 | ok | 2,000 | 1,801 | 30,000 |  |
| 2026-12-17 04:01 | ok | 2,000 | 1,961 | 30,000 |  |
| 2026-12-17 03:01 | ok | 2,000 | 2,014 | 30,000 |  |
| 2026-12-17 02:01 | ok | 2,000 | 2,057 | 30,000 |  |
| 2026-12-17 01:01 | ok | 2,000 | 2,013 | 30,000 |  |
| 2026-12-17 00:01 | ok | 2,000 | 2,093 | 30,000 |  |
| 2026-12-16 23:01 | ok | 2,000 | 2,231 | 30,000 |  |
| 2026-12-16 22:01 | ok | 2,000 | 2,445 | 30,000 |  |
| 2026-12-16 21:01 | ok | 2,000 | 2,572 | 30,000 |  |
| 2026-12-16 20:01 | ok | 2,000 | 2,560 | 30,000 |  |
| 2026-12-16 19:01 | ok | 2,000 | 2,462 | 30,000 |  |
| 2026-12-16 18:02 | ok | 2,000 | 2,333 | 30,000 |  |
| 2026-12-16 17:01 | ok | 2,000 | 2,248 | 30,000 |  |
| 2026-12-16 16:01 | ok | 2,000 | 2,090 | 30,000 |  |
| 2026-12-16 15:01 | ok | 2,000 | 1,956 | 30,000 |  |
| 2026-12-16 14:01 | ok | 2,000 | 1,833 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
