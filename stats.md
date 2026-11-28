# Blocklist stats

_Generated 2026-11-28 19:22:16 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 196,058 | 93,041 | 47.5% |
| HaGeZi Normal | 179,862 | 90,675 | 50.4% |
| AdAway | 6,540 | 3,442 | 52.6% |
| OISD Big | 219,816 | 136,357 | 62.0% |
| Dan Pollock | 13,117 | 9,991 | 76.2% |
| Peter Lowe | 7,164 | 3,886 | 54.2% |
| Dandelion Sprout | 490 | 306 | 62.4% |
| EasyList | 54,488 | 9,053 | 16.6% |
| EasyPrivacy | 56,856 | 26,243 | 46.2% |
| uBO Ads | 1,765 | 1,721 | 97.5% |
| uBO Privacy | 1,468 | 1,376 | 93.7% |
| uBO Badware | 4,739 | 4,684 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,949 | 1,945 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **744,454** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 744,454 |
| **DNSZeroList.txt** (all sources, deduped) | **507,488** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **371,131** |

Deduplication removed 236,966 duplicate rule instances (31.8% of the raw total).
Dropping OISD Big removes a further 136,357 rules (26.9% of the full list).
