# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-09 09:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,640** (6,517,739 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-09 09:01 UTC |
| Hours captured since the first snapshot | 1,625 of 1,632 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-09 09:01 | ok | 2,000 | 1,259 | 30,000 |  |
| 2026-12-09 08:01 | ok | 2,000 | 1,291 | 30,000 |  |
| 2026-12-09 07:01 | ok | 2,000 | 1,407 | 30,000 |  |
| 2026-12-09 06:01 | ok | 2,000 | 1,596 | 30,000 |  |
| 2026-12-09 05:01 | ok | 2,000 | 1,783 | 30,000 |  |
| 2026-12-09 04:01 | ok | 2,000 | 1,979 | 30,000 |  |
| 2026-12-09 03:01 | ok | 2,000 | 2,098 | 30,000 |  |
| 2026-12-09 02:01 | ok | 2,000 | 2,091 | 30,000 |  |
| 2026-12-09 01:01 | ok | 2,000 | 2,105 | 30,000 |  |
| 2026-12-09 00:01 | ok | 2,000 | 2,171 | 30,000 |  |
| 2026-12-08 23:01 | ok | 2,000 | 2,290 | 30,000 |  |
| 2026-12-08 22:02 | ok | 2,000 | 2,409 | 30,000 |  |
| 2026-12-08 21:01 | ok | 2,000 | 2,557 | 30,000 |  |
| 2026-12-08 20:02 | ok | 2,000 | 2,654 | 30,000 |  |
| 2026-12-08 19:01 | ok | 2,000 | 2,582 | 30,000 |  |
| 2026-12-08 18:01 | ok | 2,000 | 2,437 | 30,000 |  |
| 2026-12-08 17:02 | ok | 2,000 | 2,272 | 30,000 |  |
| 2026-12-08 16:02 | ok | 2,000 | 2,054 | 30,000 |  |
| 2026-12-08 15:01 | ok | 2,000 | 1,910 | 30,000 |  |
| 2026-12-08 14:01 | ok | 2,000 | 1,682 | 30,000 |  |
| 2026-12-08 13:01 | ok | 2,000 | 1,511 | 30,000 |  |
| 2026-12-08 12:01 | ok | 2,000 | 1,361 | 30,000 |  |
| 2026-12-08 11:01 | ok | 2,000 | 1,264 | 30,000 |  |
| 2026-12-08 10:01 | ok | 2,000 | 1,248 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
