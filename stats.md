# Blocklist stats

_Generated 2026-11-29 19:43:44 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 196,379 | 92,998 | 47.4% |
| HaGeZi Normal | 180,102 | 90,707 | 50.4% |
| AdAway | 6,540 | 3,442 | 52.6% |
| OISD Big | 219,561 | 135,958 | 61.9% |
| Dan Pollock | 13,116 | 9,992 | 76.2% |
| Peter Lowe | 7,172 | 3,890 | 54.2% |
| Dandelion Sprout | 490 | 306 | 62.4% |
| EasyList | 54,845 | 9,073 | 16.5% |
| EasyPrivacy | 56,863 | 26,247 | 46.2% |
| uBO Ads | 1,765 | 1,721 | 97.5% |
| uBO Privacy | 1,470 | 1,377 | 93.7% |
| uBO Badware | 4,739 | 4,684 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **745,134** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 745,134 |
| **DNSZeroList.txt** (all sources, deduped) | **507,364** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **371,406** |

Deduplication removed 237,770 duplicate rule instances (31.9% of the raw total).
Dropping OISD Big removes a further 135,958 rules (26.8% of the full list).
