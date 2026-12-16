# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-16 18:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,819** (7,227,710 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-16 18:02 UTC |
| Hours captured since the first snapshot | 1,802 of 1,809 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-16 18:02 | ok | 2,000 | 2,333 | 30,000 |  |
| 2026-12-16 17:01 | ok | 2,000 | 2,248 | 30,000 |  |
| 2026-12-16 16:01 | ok | 2,000 | 2,090 | 30,000 |  |
| 2026-12-16 15:01 | ok | 2,000 | 1,956 | 30,000 |  |
| 2026-12-16 14:01 | ok | 2,000 | 1,833 | 30,000 |  |
| 2026-12-16 13:01 | ok | 2,000 | 1,702 | 30,000 |  |
| 2026-12-16 12:01 | ok | 2,000 | 1,513 | 30,000 |  |
| 2026-12-16 11:01 | ok | 2,000 | 1,357 | 30,000 |  |
| 2026-12-16 10:01 | ok | 2,000 | 1,318 | 30,000 |  |
| 2026-12-16 09:01 | ok | 2,000 | 1,262 | 30,000 |  |
| 2026-12-16 08:01 | ok | 2,000 | 1,267 | 30,000 |  |
| 2026-12-16 07:01 | ok | 2,000 | 1,357 | 30,000 |  |
| 2026-12-16 06:01 | ok | 2,000 | 1,531 | 30,000 |  |
| 2026-12-16 05:01 | ok | 2,000 | 1,732 | 30,000 |  |
| 2026-12-16 04:01 | ok | 2,000 | 1,913 | 30,000 |  |
| 2026-12-16 03:01 | ok | 2,000 | 1,952 | 30,000 |  |
| 2026-12-16 02:01 | ok | 2,000 | 2,022 | 30,000 |  |
| 2026-12-16 01:01 | ok | 2,000 | 2,008 | 30,000 |  |
| 2026-12-16 00:01 | ok | 2,000 | 2,054 | 30,000 |  |
| 2026-12-15 23:01 | ok | 2,000 | 2,207 | 30,000 |  |
| 2026-12-15 22:01 | ok | 2,000 | 2,399 | 30,000 |  |
| 2026-12-15 21:01 | ok | 2,000 | 2,590 | 30,000 |  |
| 2026-12-15 20:01 | ok | 2,000 | 2,583 | 30,000 |  |
| 2026-12-15 19:01 | ok | 2,000 | 2,505 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
