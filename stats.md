# Blocklist stats

_Generated 2026-12-29 05:22:46 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 212,161 | 100,404 | 47.3% |
| HaGeZi Normal | 196,192 | 81,289 | 41.4% |
| AdAway | 6,538 | 3,735 | 57.1% |
| OISD Big | 219,672 | 114,268 | 52.0% |
| Dan Pollock | 13,116 | 10,014 | 76.3% |
| Peter Lowe | 7,174 | 3,939 | 54.9% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 61,617 | 9,099 | 14.8% |
| EasyPrivacy | 57,222 | 26,886 | 47.0% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,611 | 4,557 | 98.8% |
| uBO Quick Fixes | 129 | 118 | 91.5% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **784,101** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 784,101 |
| **DNSZeroList.txt** (all sources, deduped) | **509,076** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **394,808** |

Deduplication removed 275,025 duplicate rule instances (35.1% of the raw total).
Dropping OISD Big removes a further 114,268 rules (22.4% of the full list).
