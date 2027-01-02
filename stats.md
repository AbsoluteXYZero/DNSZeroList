# Blocklist stats

_Generated 2027-01-02 04:11:39 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 213,775 | 100,443 | 47.0% |
| HaGeZi Normal | 196,904 | 81,263 | 41.3% |
| AdAway | 6,538 | 3,734 | 57.1% |
| OISD Big | 212,425 | 107,429 | 50.6% |
| Dan Pollock | 13,116 | 10,003 | 76.3% |
| Peter Lowe | 7,176 | 3,940 | 54.9% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 63,125 | 9,120 | 14.4% |
| EasyPrivacy | 57,296 | 26,903 | 47.0% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,481 | 1,390 | 93.9% |
| uBO Badware | 4,665 | 4,613 | 98.9% |
| uBO Quick Fixes | 176 | 165 | 93.8% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **780,868** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 780,868 |
| **DNSZeroList.txt** (all sources, deduped) | **503,627** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **396,198** |

Deduplication removed 277,241 duplicate rule instances (35.5% of the raw total).
Dropping OISD Big removes a further 107,429 rules (21.3% of the full list).
