# Blocklist stats

_Generated 2026-12-22 18:32:32 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 208,809 | 99,034 | 47.4% |
| HaGeZi Normal | 196,905 | 79,902 | 40.6% |
| AdAway | 6,538 | 3,719 | 56.9% |
| OISD Big | 217,603 | 110,366 | 50.7% |
| Dan Pollock | 13,119 | 10,036 | 76.5% |
| Peter Lowe | 7,192 | 3,953 | 55.0% |
| Dandelion Sprout | 490 | 296 | 60.4% |
| EasyList | 59,267 | 9,079 | 15.3% |
| EasyPrivacy | 57,093 | 26,690 | 46.7% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,476 | 1,384 | 93.8% |
| uBO Badware | 4,603 | 4,549 | 98.8% |
| uBO Quick Fixes | 132 | 121 | 91.7% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **776,926** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 776,926 |
| **DNSZeroList.txt** (all sources, deduped) | **503,463** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **393,097** |

Deduplication removed 273,463 duplicate rule instances (35.2% of the raw total).
Dropping OISD Big removes a further 110,366 rules (21.9% of the full list).
