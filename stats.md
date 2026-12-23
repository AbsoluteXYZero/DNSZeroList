# Blocklist stats

_Generated 2026-12-23 18:27:22 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 208,812 | 98,908 | 47.4% |
| HaGeZi Normal | 197,166 | 79,976 | 40.6% |
| AdAway | 6,538 | 3,719 | 56.9% |
| OISD Big | 218,158 | 110,585 | 50.7% |
| Dan Pollock | 13,119 | 10,038 | 76.5% |
| Peter Lowe | 7,192 | 3,953 | 55.0% |
| Dandelion Sprout | 490 | 296 | 60.4% |
| EasyList | 59,620 | 9,085 | 15.2% |
| EasyPrivacy | 57,104 | 26,691 | 46.7% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,477 | 1,386 | 93.8% |
| uBO Badware | 4,603 | 4,549 | 98.8% |
| uBO Quick Fixes | 132 | 121 | 91.7% |
| uBO Unbreak | 1,952 | 1,947 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **778,111** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 778,111 |
| **DNSZeroList.txt** (all sources, deduped) | **504,055** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **393,470** |

Deduplication removed 274,056 duplicate rule instances (35.2% of the raw total).
Dropping OISD Big removes a further 110,585 rules (21.9% of the full list).
