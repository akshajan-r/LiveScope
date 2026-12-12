# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-12 14:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,718** (6,838,751 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-12 14:01 UTC |
| Hours captured since the first snapshot | 1,702 of 1,709 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-12 14:01 | ok | 2,000 | 1,798 | 30,000 |  |
| 2026-12-12 13:01 | ok | 2,000 | 1,698 | 30,000 |  |
| 2026-12-12 12:01 | ok | 2,000 | 1,584 | 30,000 |  |
| 2026-12-12 11:01 | ok | 2,000 | 1,517 | 30,000 |  |
| 2026-12-12 10:01 | ok | 2,000 | 1,493 | 30,000 |  |
| 2026-12-12 09:01 | ok | 2,000 | 1,522 | 30,000 |  |
| 2026-12-12 08:01 | ok | 2,000 | 1,605 | 30,000 |  |
| 2026-12-12 07:01 | ok | 2,000 | 1,802 | 30,000 |  |
| 2026-12-12 06:01 | ok | 2,000 | 1,980 | 30,000 |  |
| 2026-12-12 05:01 | ok | 2,000 | 2,201 | 30,000 |  |
| 2026-12-12 04:01 | ok | 2,000 | 2,331 | 30,000 |  |
| 2026-12-12 03:01 | ok | 2,000 | 2,441 | 30,000 |  |
| 2026-12-12 02:01 | ok | 2,000 | 2,487 | 30,000 |  |
| 2026-12-12 01:01 | ok | 2,000 | 2,558 | 30,000 |  |
| 2026-12-12 00:01 | ok | 2,000 | 2,617 | 30,000 |  |
| 2026-12-11 23:01 | ok | 2,000 | 2,706 | 30,000 |  |
| 2026-12-11 22:01 | ok | 2,000 | 2,891 | 30,000 |  |
| 2026-12-11 21:04 | ok | 2,000 | 2,978 | 30,000 |  |
| 2026-12-11 21:00 | ok | 2,000 | 2,956 | 30,000 |  |
| 2026-12-11 20:01 | ok | 2,000 | 3,002 | 30,000 |  |
| 2026-12-11 19:01 | ok | 2,000 | 2,852 | 30,000 |  |
| 2026-12-11 18:01 | ok | 2,000 | 2,607 | 30,000 |  |
| 2026-12-11 17:01 | ok | 2,000 | 2,371 | 30,000 |  |
| 2026-12-11 16:01 | ok | 2,000 | 2,190 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
