# Blocklist stats

_Generated 2026-12-01 00:41:59 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 198,869 | 95,833 | 48.2% |
| HaGeZi Normal | 179,729 | 89,713 | 49.9% |
| AdAway | 6,540 | 3,451 | 52.8% |
| OISD Big | 220,718 | 136,684 | 61.9% |
| Dan Pollock | 13,116 | 9,994 | 76.2% |
| Peter Lowe | 7,172 | 3,891 | 54.3% |
| Dandelion Sprout | 490 | 306 | 62.4% |
| EasyList | 54,246 | 9,053 | 16.7% |
| EasyPrivacy | 56,864 | 26,339 | 46.3% |
| uBO Ads | 1,751 | 1,707 | 97.5% |
| uBO Privacy | 1,470 | 1,377 | 93.7% |
| uBO Badware | 4,739 | 4,684 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **747,796** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 747,796 |
| **DNSZeroList.txt** (all sources, deduped) | **510,366** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **373,682** |

Deduplication removed 237,430 duplicate rule instances (31.8% of the raw total).
Dropping OISD Big removes a further 136,684 rules (26.8% of the full list).
