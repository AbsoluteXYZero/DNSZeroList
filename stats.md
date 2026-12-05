# Blocklist stats

_Generated 2026-12-05 05:21:58 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 199,813 | 95,401 | 47.7% |
| HaGeZi Normal | 179,672 | 86,927 | 48.4% |
| AdAway | 6,540 | 3,539 | 54.1% |
| OISD Big | 213,829 | 127,339 | 59.6% |
| Dan Pollock | 13,117 | 10,024 | 76.4% |
| Peter Lowe | 7,182 | 3,914 | 54.5% |
| Dandelion Sprout | 490 | 307 | 62.7% |
| EasyList | 55,719 | 9,079 | 16.3% |
| EasyPrivacy | 56,899 | 26,361 | 46.3% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,473 | 1,381 | 93.8% |
| uBO Badware | 4,740 | 4,685 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **743,278** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 743,278 |
| **DNSZeroList.txt** (all sources, deduped) | **501,000** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **373,661** |

Deduplication removed 242,278 duplicate rule instances (32.6% of the raw total).
Dropping OISD Big removes a further 127,339 rules (25.4% of the full list).
