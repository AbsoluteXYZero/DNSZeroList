# Blocklist stats

_Generated 2026-12-25 18:07:12 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 208,719 | 98,427 | 47.2% |
| HaGeZi Normal | 198,252 | 80,662 | 40.7% |
| AdAway | 6,538 | 3,722 | 56.9% |
| OISD Big | 217,988 | 110,099 | 50.5% |
| Dan Pollock | 13,116 | 9,996 | 76.2% |
| Peter Lowe | 7,174 | 3,943 | 55.0% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 60,306 | 9,116 | 15.1% |
| EasyPrivacy | 57,154 | 26,831 | 46.9% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,607 | 4,553 | 98.8% |
| uBO Quick Fixes | 136 | 125 | 91.9% |
| uBO Unbreak | 1,952 | 1,947 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **779,658** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 779,658 |
| **DNSZeroList.txt** (all sources, deduped) | **504,413** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **394,314** |

Deduplication removed 275,245 duplicate rule instances (35.3% of the raw total).
Dropping OISD Big removes a further 110,099 rules (21.8% of the full list).
