# Blocklist stats

_Generated 2026-12-25 03:57:16 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 209,308 | 99,108 | 47.4% |
| HaGeZi Normal | 198,105 | 80,672 | 40.7% |
| AdAway | 6,538 | 3,722 | 56.9% |
| OISD Big | 218,027 | 110,377 | 50.6% |
| Dan Pollock | 13,116 | 9,998 | 76.2% |
| Peter Lowe | 7,192 | 3,953 | 55.0% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 60,091 | 9,105 | 15.2% |
| EasyPrivacy | 57,137 | 26,700 | 46.7% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,477 | 1,386 | 93.8% |
| uBO Badware | 4,606 | 4,552 | 98.8% |
| uBO Quick Fixes | 134 | 123 | 91.8% |
| uBO Unbreak | 1,952 | 1,947 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **779,921** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 779,921 |
| **DNSZeroList.txt** (all sources, deduped) | **505,076** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **394,699** |

Deduplication removed 274,845 duplicate rule instances (35.2% of the raw total).
Dropping OISD Big removes a further 110,377 rules (21.9% of the full list).
