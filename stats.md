# Blocklist stats

_Generated 2026-12-28 21:50:22 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 212,015 | 100,396 | 47.4% |
| HaGeZi Normal | 196,096 | 81,286 | 41.5% |
| AdAway | 6,538 | 3,730 | 57.1% |
| OISD Big | 219,491 | 114,231 | 52.0% |
| Dan Pollock | 13,116 | 10,014 | 76.3% |
| Peter Lowe | 7,174 | 3,939 | 54.9% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 61,505 | 9,109 | 14.8% |
| EasyPrivacy | 57,218 | 26,886 | 47.0% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,611 | 4,557 | 98.8% |
| uBO Quick Fixes | 127 | 116 | 91.3% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **783,560** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 783,560 |
| **DNSZeroList.txt** (all sources, deduped) | **508,891** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **394,660** |

Deduplication removed 274,669 duplicate rule instances (35.1% of the raw total).
Dropping OISD Big removes a further 114,231 rules (22.4% of the full list).
