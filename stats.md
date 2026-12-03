# Blocklist stats

_Generated 2026-12-03 14:11:29 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 199,225 | 95,410 | 47.9% |
| HaGeZi Normal | 177,535 | 87,057 | 49.0% |
| AdAway | 6,540 | 3,539 | 54.1% |
| OISD Big | 212,820 | 128,641 | 60.4% |
| Dan Pollock | 13,117 | 10,025 | 76.4% |
| Peter Lowe | 7,190 | 3,919 | 54.5% |
| Dandelion Sprout | 490 | 307 | 62.7% |
| EasyList | 55,157 | 9,081 | 16.5% |
| EasyPrivacy | 56,884 | 26,358 | 46.3% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,470 | 1,378 | 93.7% |
| uBO Badware | 4,740 | 4,685 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **738,972** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 738,972 |
| **DNSZeroList.txt** (all sources, deduped) | **499,970** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **371,329** |

Deduplication removed 239,002 duplicate rule instances (32.3% of the raw total).
Dropping OISD Big removes a further 128,641 rules (25.7% of the full list).
