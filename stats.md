# Blocklist stats

_Generated 2026-12-18 17:08:52 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 207,344 | 98,780 | 47.6% |
| HaGeZi Normal | 177,836 | 78,667 | 44.2% |
| AdAway | 6,538 | 3,717 | 56.9% |
| OISD Big | 218,747 | 126,440 | 57.8% |
| Dan Pollock | 13,119 | 10,060 | 76.7% |
| Peter Lowe | 7,190 | 3,953 | 55.0% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 57,888 | 9,086 | 15.7% |
| EasyPrivacy | 57,047 | 26,679 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,604 | 4,550 | 98.8% |
| uBO Quick Fixes | 129 | 118 | 91.5% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **756,103** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 756,103 |
| **DNSZeroList.txt** (all sources, deduped) | **501,989** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,549** |

Deduplication removed 254,114 duplicate rule instances (33.6% of the raw total).
Dropping OISD Big removes a further 126,440 rules (25.2% of the full list).
