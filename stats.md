# Blocklist stats

_Generated 2026-12-17 03:58:57 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 206,725 | 98,745 | 47.8% |
| HaGeZi Normal | 177,520 | 78,731 | 44.4% |
| AdAway | 6,538 | 3,717 | 56.9% |
| OISD Big | 218,815 | 126,497 | 57.8% |
| Dan Pollock | 13,119 | 10,060 | 76.7% |
| Peter Lowe | 7,194 | 3,954 | 55.0% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 57,320 | 9,090 | 15.9% |
| EasyPrivacy | 57,030 | 26,668 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,600 | 4,546 | 98.8% |
| uBO Quick Fixes | 128 | 117 | 91.4% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **754,650** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 754,650 |
| **DNSZeroList.txt** (all sources, deduped) | **501,544** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,047** |

Deduplication removed 253,106 duplicate rule instances (33.5% of the raw total).
Dropping OISD Big removes a further 126,497 rules (25.2% of the full list).
