# Blocklist stats

_Generated 2027-01-01 19:15:23 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 213,610 | 100,435 | 47.0% |
| HaGeZi Normal | 197,898 | 82,282 | 41.6% |
| AdAway | 6,538 | 3,734 | 57.1% |
| OISD Big | 212,531 | 107,493 | 50.6% |
| Dan Pollock | 13,116 | 10,005 | 76.3% |
| Peter Lowe | 7,176 | 3,940 | 54.9% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 62,984 | 9,125 | 14.5% |
| EasyPrivacy | 57,285 | 26,902 | 47.0% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,481 | 1,390 | 93.9% |
| uBO Badware | 4,664 | 4,611 | 98.9% |
| uBO Quick Fixes | 172 | 161 | 93.6% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **781,646** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 781,646 |
| **DNSZeroList.txt** (all sources, deduped) | **504,645** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **397,152** |

Deduplication removed 277,001 duplicate rule instances (35.4% of the raw total).
Dropping OISD Big removes a further 107,493 rules (21.3% of the full list).
