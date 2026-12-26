# Blocklist stats

_Generated 2026-12-26 17:09:51 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 209,119 | 98,426 | 47.1% |
| HaGeZi Normal | 199,056 | 81,184 | 40.8% |
| AdAway | 6,538 | 3,721 | 56.9% |
| OISD Big | 218,314 | 110,175 | 50.5% |
| Dan Pollock | 13,116 | 9,996 | 76.2% |
| Peter Lowe | 7,174 | 3,943 | 55.0% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 60,661 | 9,110 | 15.0% |
| EasyPrivacy | 57,175 | 26,833 | 46.9% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,609 | 4,555 | 98.8% |
| uBO Quick Fixes | 117 | 106 | 90.6% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **781,548** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 781,548 |
| **DNSZeroList.txt** (all sources, deduped) | **505,424** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **395,249** |

Deduplication removed 276,124 duplicate rule instances (35.3% of the raw total).
Dropping OISD Big removes a further 110,175 rules (21.8% of the full list).
