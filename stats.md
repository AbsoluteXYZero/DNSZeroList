# Blocklist stats

_Generated 2026-12-27 03:36:24 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 209,294 | 98,440 | 47.0% |
| HaGeZi Normal | 199,151 | 81,182 | 40.8% |
| AdAway | 6,538 | 3,723 | 56.9% |
| OISD Big | 218,629 | 110,403 | 50.5% |
| Dan Pollock | 13,116 | 9,996 | 76.2% |
| Peter Lowe | 7,174 | 3,943 | 55.0% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 60,825 | 9,098 | 15.0% |
| EasyPrivacy | 57,191 | 26,841 | 46.9% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,609 | 4,555 | 98.8% |
| uBO Quick Fixes | 121 | 110 | 90.9% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **782,317** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 782,317 |
| **DNSZeroList.txt** (all sources, deduped) | **505,772** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **395,369** |

Deduplication removed 276,545 duplicate rule instances (35.3% of the raw total).
Dropping OISD Big removes a further 110,403 rules (21.8% of the full list).
