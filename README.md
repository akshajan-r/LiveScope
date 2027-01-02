# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2027-01-02 13:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,228** (8,717,115 rows) |
| First / latest | 2026-10-02 10:42 / 2027-01-02 13:01 UTC |
| Hours captured since the first snapshot | 2,204 of 2,212 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2027-01-02 13:01 | ok | 2,000 | 1,176 | 30,000 |  |
| 2027-01-02 12:01 | ok | 2,000 | 1,087 | 30,000 |  |
| 2027-01-02 11:01 | ok | 2,000 | 1,053 | 30,000 |  |
| 2027-01-02 10:01 | ok | 2,000 | 1,021 | 30,000 |  |
| 2027-01-02 09:02 | ok | 2,000 | 981 | 30,000 |  |
| 2027-01-02 08:01 | ok | 2,000 | 1,051 | 30,000 |  |
| 2027-01-02 07:01 | ok | 2,000 | 1,164 | 30,000 |  |
| 2027-01-02 06:01 | ok | 2,000 | 1,265 | 30,000 |  |
| 2027-01-02 05:01 | ok | 2,000 | 1,375 | 30,000 |  |
| 2027-01-02 04:01 | ok | 2,000 | 1,471 | 30,000 |  |
| 2027-01-02 03:01 | ok | 2,000 | 1,498 | 30,000 |  |
| 2027-01-02 02:01 | ok | 2,000 | 1,507 | 30,000 |  |
| 2027-01-02 01:01 | ok | 2,000 | 1,516 | 30,000 |  |
| 2027-01-02 00:01 | ok | 2,000 | 1,519 | 30,000 |  |
| 2027-01-01 23:01 | ok | 2,000 | 1,601 | 30,000 |  |
| 2027-01-01 22:01 | ok | 2,000 | 1,635 | 30,000 |  |
| 2027-01-01 21:01 | ok | 2,000 | 1,649 | 30,000 |  |
| 2027-01-01 20:01 | ok | 2,000 | 1,624 | 30,000 |  |
| 2027-01-01 19:01 | ok | 2,000 | 1,489 | 30,000 |  |
| 2027-01-01 18:02 | ok | 2,000 | 1,403 | 30,000 |  |
| 2027-01-01 17:01 | ok | 2,000 | 1,274 | 30,000 |  |
| 2027-01-01 16:01 | ok | 2,000 | 1,164 | 30,000 |  |
| 2027-01-01 15:01 | ok | 2,000 | 1,106 | 30,000 |  |
| 2027-01-01 14:01 | ok | 2,000 | 1,030 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
