# Blocklist stats

_Generated 2026-12-24 18:06:13 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 209,152 | 98,944 | 47.3% |
| HaGeZi Normal | 197,704 | 80,396 | 40.7% |
| AdAway | 6,538 | 3,719 | 56.9% |
| OISD Big | 217,918 | 110,224 | 50.6% |
| Dan Pollock | 13,119 | 10,032 | 76.5% |
| Peter Lowe | 7,192 | 3,953 | 55.0% |
| Dandelion Sprout | 490 | 295 | 60.2% |
| EasyList | 59,957 | 9,113 | 15.2% |
| EasyPrivacy | 57,127 | 26,701 | 46.7% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,477 | 1,386 | 93.8% |
| uBO Badware | 4,605 | 4,551 | 98.8% |
| uBO Quick Fixes | 134 | 123 | 91.8% |
| uBO Unbreak | 1,952 | 1,947 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **779,113** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 779,113 |
| **DNSZeroList.txt** (all sources, deduped) | **504,467** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **394,243** |

Deduplication removed 274,646 duplicate rule instances (35.3% of the raw total).
Dropping OISD Big removes a further 110,224 rules (21.8% of the full list).
