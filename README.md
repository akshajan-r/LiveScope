# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-29 21:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,139** (8,405,465 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-29 21:02 UTC |
| Hours captured since the first snapshot | 2,116 of 2,124 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-29 21:02 | ok | 2,000 | 2,231 | 30,000 |  |
| 2026-12-29 20:01 | ok | 2,000 | 2,262 | 30,000 |  |
| 2026-12-29 19:01 | ok | 2,000 | 2,163 | 30,000 |  |
| 2026-12-29 18:01 | ok | 2,000 | 2,095 | 30,000 |  |
| 2026-12-29 17:01 | ok | 2,000 | 2,048 | 30,000 |  |
| 2026-12-29 16:02 | ok | 2,000 | 1,864 | 30,000 |  |
| 2026-12-29 15:01 | ok | 2,000 | 1,691 | 30,000 |  |
| 2026-12-29 14:01 | ok | 2,000 | 1,545 | 30,000 |  |
| 2026-12-29 13:01 | ok | 2,000 | 1,377 | 30,000 |  |
| 2026-12-29 12:01 | ok | 2,000 | 1,259 | 30,000 |  |
| 2026-12-29 11:01 | ok | 2,000 | 1,201 | 30,000 |  |
| 2026-12-29 10:01 | ok | 2,000 | 1,120 | 30,000 |  |
| 2026-12-29 09:01 | ok | 2,000 | 1,109 | 30,000 |  |
| 2026-12-29 08:01 | ok | 2,000 | 1,129 | 30,000 |  |
| 2026-12-29 07:01 | ok | 2,000 | 1,249 | 30,000 |  |
| 2026-12-29 06:01 | ok | 2,000 | 1,420 | 30,000 |  |
| 2026-12-29 05:07 | ok | 2,000 | 1,556 | 30,000 |  |
| 2026-12-29 05:01 | ok | 2,000 | 1,572 | 30,000 |  |
| 2026-12-29 04:01 | ok | 2,000 | 1,729 | 30,000 |  |
| 2026-12-29 03:01 | ok | 2,000 | 1,862 | 30,000 |  |
| 2026-12-29 02:01 | ok | 2,000 | 1,881 | 30,000 |  |
| 2026-12-29 01:02 | ok | 2,000 | 1,913 | 30,000 |  |
| 2026-12-29 00:01 | ok | 2,000 | 1,999 | 30,000 |  |
| 2026-12-28 23:01 | ok | 2,000 | 2,071 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
