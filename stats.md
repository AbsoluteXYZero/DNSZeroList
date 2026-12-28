# Blocklist stats

_Generated 2026-12-28 03:58:56 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 210,167 | 99,026 | 47.1% |
| HaGeZi Normal | 195,977 | 81,264 | 41.5% |
| AdAway | 6,538 | 3,723 | 56.9% |
| OISD Big | 219,288 | 114,145 | 52.1% |
| Dan Pollock | 13,116 | 9,996 | 76.2% |
| Peter Lowe | 7,174 | 3,943 | 55.0% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 61,208 | 9,108 | 14.9% |
| EasyPrivacy | 57,207 | 27,033 | 47.3% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,610 | 4,556 | 98.8% |
| uBO Quick Fixes | 129 | 118 | 91.5% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **781,083** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 781,083 |
| **DNSZeroList.txt** (all sources, deduped) | **507,163** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **393,018** |

Deduplication removed 273,920 duplicate rule instances (35.1% of the raw total).
Dropping OISD Big removes a further 114,145 rules (22.5% of the full list).
