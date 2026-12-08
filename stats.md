# Blocklist stats

_Generated 2026-12-08 22:50:55 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 202,270 | 96,699 | 47.8% |
| HaGeZi Normal | 171,635 | 79,493 | 46.3% |
| AdAway | 6,540 | 3,538 | 54.1% |
| OISD Big | 217,391 | 128,899 | 59.3% |
| Dan Pollock | 13,117 | 10,026 | 76.4% |
| Peter Lowe | 7,190 | 3,919 | 54.5% |
| Dandelion Sprout | 490 | 309 | 63.1% |
| EasyList | 57,008 | 9,075 | 15.9% |
| EasyPrivacy | 56,952 | 26,424 | 46.4% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,472 | 1,380 | 93.8% |
| uBO Badware | 4,740 | 4,683 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **742,608** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 742,608 |
| **DNSZeroList.txt** (all sources, deduped) | **498,555** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **369,656** |

Deduplication removed 244,053 duplicate rule instances (32.9% of the raw total).
Dropping OISD Big removes a further 128,899 rules (25.9% of the full list).
