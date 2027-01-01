# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2027-01-01 07:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,198** (8,620,103 rows) |
| First / latest | 2026-10-02 10:42 / 2027-01-01 07:02 UTC |
| Hours captured since the first snapshot | 2,174 of 2,182 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2027-01-01 07:02 | ok | 2,000 | 1,237 | 30,000 |  |
| 2027-01-01 06:01 | ok | 2,000 | 1,367 | 30,000 |  |
| 2027-01-01 05:01 | ok | 2,000 | 1,555 | 30,000 |  |
| 2027-01-01 04:01 | ok | 2,000 | 1,535 | 30,000 |  |
| 2027-01-01 03:01 | ok | 2,000 | 1,513 | 30,000 |  |
| 2027-01-01 02:01 | ok | 2,000 | 1,542 | 30,000 |  |
| 2027-01-01 01:01 | ok | 2,000 | 1,554 | 30,000 |  |
| 2027-01-01 00:02 | ok | 2,000 | 1,627 | 30,000 |  |
| 2026-12-31 23:01 | ok | 2,000 | 1,713 | 30,000 |  |
| 2026-12-31 22:02 | ok | 2,000 | 1,771 | 30,000 |  |
| 2026-12-31 21:01 | ok | 2,000 | 1,730 | 30,000 |  |
| 2026-12-31 20:01 | ok | 2,000 | 1,694 | 30,000 |  |
| 2026-12-31 19:02 | ok | 2,000 | 1,660 | 30,000 |  |
| 2026-12-31 18:01 | ok | 2,000 | 1,646 | 30,000 |  |
| 2026-12-31 17:01 | ok | 2,000 | 1,679 | 30,000 |  |
| 2026-12-31 16:01 | ok | 2,000 | 1,761 | 30,000 |  |
| 2026-12-31 15:01 | ok | 2,000 | 1,725 | 30,000 |  |
| 2026-12-31 14:01 | ok | 2,000 | 1,500 | 30,000 |  |
| 2026-12-31 13:01 | ok | 2,000 | 1,358 | 30,000 |  |
| 2026-12-31 12:01 | ok | 2,000 | 1,182 | 30,000 |  |
| 2026-12-31 11:01 | ok | 2,000 | 1,128 | 30,000 |  |
| 2026-12-31 10:02 | ok | 2,000 | 1,060 | 30,000 |  |
| 2026-12-31 09:02 | ok | 2,000 | 1,078 | 30,000 |  |
| 2026-12-31 08:01 | ok | 2,000 | 1,184 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
