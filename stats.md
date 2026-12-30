# Blocklist stats

_Generated 2026-12-30 04:17:24 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 212,577 | 100,400 | 47.2% |
| HaGeZi Normal | 196,837 | 81,759 | 41.5% |
| AdAway | 6,538 | 3,734 | 57.1% |
| OISD Big | 220,147 | 114,566 | 52.0% |
| Dan Pollock | 13,116 | 10,014 | 76.3% |
| Peter Lowe | 7,176 | 3,940 | 54.9% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 62,005 | 9,111 | 14.7% |
| EasyPrivacy | 57,248 | 26,899 | 47.0% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,663 | 4,609 | 98.8% |
| uBO Quick Fixes | 130 | 119 | 91.5% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **786,106** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 786,106 |
| **DNSZeroList.txt** (all sources, deduped) | **510,247** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **395,681** |

Deduplication removed 275,859 duplicate rule instances (35.1% of the raw total).
Dropping OISD Big removes a further 114,566 rules (22.5% of the full list).
