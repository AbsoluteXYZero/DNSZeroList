# Blocklist stats

_Generated 2026-12-16 05:24:58 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 206,366 | 98,707 | 47.8% |
| HaGeZi Normal | 177,626 | 79,015 | 44.5% |
| AdAway | 6,538 | 3,719 | 56.9% |
| OISD Big | 217,252 | 125,295 | 57.7% |
| Dan Pollock | 13,119 | 10,060 | 76.7% |
| Peter Lowe | 7,196 | 3,955 | 55.0% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 56,970 | 9,077 | 15.9% |
| EasyPrivacy | 57,017 | 26,661 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,600 | 4,546 | 98.8% |
| uBO Quick Fixes | 127 | 116 | 91.3% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **752,472** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 752,472 |
| **DNSZeroList.txt** (all sources, deduped) | **500,264** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **374,969** |

Deduplication removed 252,208 duplicate rule instances (33.5% of the raw total).
Dropping OISD Big removes a further 125,295 rules (25.0% of the full list).
