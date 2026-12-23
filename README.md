# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-23 14:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,987** (7,870,079 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-23 14:01 UTC |
| Hours captured since the first snapshot | 1,966 of 1,973 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-23 14:01 | ok | 2,000 | 1,655 | 30,000 |  |
| 2026-12-23 13:01 | ok | 2,000 | 1,535 | 30,000 |  |
| 2026-12-23 12:02 | ok | 2,000 | 1,372 | 30,000 |  |
| 2026-12-23 11:01 | ok | 2,000 | 1,345 | 30,000 |  |
| 2026-12-23 10:02 | ok | 2,000 | 1,305 | 30,000 |  |
| 2026-12-23 09:01 | ok | 2,000 | 1,219 | 30,000 |  |
| 2026-12-23 08:01 | ok | 2,000 | 1,258 | 30,000 |  |
| 2026-12-23 07:01 | ok | 2,000 | 1,352 | 30,000 |  |
| 2026-12-23 06:01 | ok | 2,000 | 1,476 | 30,000 |  |
| 2026-12-23 05:01 | ok | 2,000 | 1,639 | 30,000 |  |
| 2026-12-23 04:01 | ok | 2,000 | 1,811 | 30,000 |  |
| 2026-12-23 03:01 | ok | 2,000 | 1,889 | 30,000 |  |
| 2026-12-23 02:01 | ok | 2,000 | 1,941 | 30,000 |  |
| 2026-12-23 01:01 | ok | 2,000 | 1,904 | 30,000 |  |
| 2026-12-23 00:01 | ok | 2,000 | 1,895 | 30,000 |  |
| 2026-12-22 23:01 | ok | 2,000 | 2,091 | 30,000 |  |
| 2026-12-22 22:02 | ok | 2,000 | 2,222 | 30,000 |  |
| 2026-12-22 21:01 | ok | 2,000 | 2,295 | 30,000 |  |
| 2026-12-22 20:01 | ok | 2,000 | 2,358 | 30,000 |  |
| 2026-12-22 19:02 | ok | 2,000 | 2,309 | 30,000 |  |
| 2026-12-22 18:01 | ok | 2,000 | 2,201 | 30,000 |  |
| 2026-12-22 17:01 | ok | 2,000 | 2,053 | 30,000 |  |
| 2026-12-22 16:01 | ok | 2,000 | 1,896 | 30,000 |  |
| 2026-12-22 15:01 | ok | 2,000 | 1,818 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
