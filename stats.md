# Blocklist stats

_Generated 2026-12-27 17:38:44 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 209,525 | 98,438 | 47.0% |
| HaGeZi Normal | 195,850 | 81,235 | 41.5% |
| AdAway | 6,538 | 3,723 | 56.9% |
| OISD Big | 218,708 | 113,897 | 52.1% |
| Dan Pollock | 13,116 | 9,996 | 76.2% |
| Peter Lowe | 7,174 | 3,943 | 55.0% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 61,048 | 9,116 | 14.9% |
| EasyPrivacy | 57,199 | 26,841 | 46.9% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,609 | 4,555 | 98.8% |
| uBO Quick Fixes | 122 | 111 | 91.0% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **779,558** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 779,558 |
| **DNSZeroList.txt** (all sources, deduped) | **506,027** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **392,130** |

Deduplication removed 273,531 duplicate rule instances (35.1% of the raw total).
Dropping OISD Big removes a further 113,897 rules (22.5% of the full list).
