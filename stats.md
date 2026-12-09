# Blocklist stats

_Generated 2026-12-09 08:43:05 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 202,422 | 96,703 | 47.8% |
| HaGeZi Normal | 171,679 | 79,456 | 46.3% |
| AdAway | 6,540 | 3,538 | 54.1% |
| OISD Big | 217,662 | 129,070 | 59.3% |
| Dan Pollock | 13,117 | 10,026 | 76.4% |
| Peter Lowe | 7,190 | 3,919 | 54.5% |
| Dandelion Sprout | 490 | 309 | 63.1% |
| EasyList | 57,154 | 9,078 | 15.9% |
| EasyPrivacy | 56,958 | 26,426 | 46.4% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,473 | 1,381 | 93.8% |
| uBO Badware | 4,740 | 4,683 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,949 | 1,945 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **743,227** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 743,227 |
| **DNSZeroList.txt** (all sources, deduped) | **498,843** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **369,773** |

Deduplication removed 244,384 duplicate rule instances (32.9% of the raw total).
Dropping OISD Big removes a further 129,070 rules (25.9% of the full list).
