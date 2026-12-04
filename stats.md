# Blocklist stats

_Generated 2026-12-04 12:11:25 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 199,554 | 95,371 | 47.8% |
| HaGeZi Normal | 179,690 | 87,014 | 48.4% |
| AdAway | 6,540 | 3,539 | 54.1% |
| OISD Big | 213,316 | 126,988 | 59.5% |
| Dan Pollock | 13,117 | 10,025 | 76.4% |
| Peter Lowe | 7,180 | 3,913 | 54.5% |
| Dandelion Sprout | 490 | 307 | 62.7% |
| EasyList | 55,485 | 9,087 | 16.4% |
| EasyPrivacy | 56,896 | 26,363 | 46.3% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,472 | 1,380 | 93.8% |
| uBO Badware | 4,740 | 4,685 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **742,284** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 742,284 |
| **DNSZeroList.txt** (all sources, deduped) | **500,495** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **373,507** |

Deduplication removed 241,789 duplicate rule instances (32.6% of the raw total).
Dropping OISD Big removes a further 126,988 rules (25.4% of the full list).
