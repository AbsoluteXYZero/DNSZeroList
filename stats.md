# Blocklist stats

_Generated 2026-12-29 19:26:00 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 212,411 | 100,401 | 47.3% |
| HaGeZi Normal | 196,798 | 81,727 | 41.5% |
| AdAway | 6,538 | 3,734 | 57.1% |
| OISD Big | 220,137 | 114,535 | 52.0% |
| Dan Pollock | 13,116 | 10,014 | 76.3% |
| Peter Lowe | 7,176 | 3,940 | 54.9% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 61,863 | 9,124 | 14.7% |
| EasyPrivacy | 57,242 | 26,901 | 47.0% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,662 | 4,608 | 98.8% |
| uBO Quick Fixes | 131 | 120 | 91.6% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **785,743** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 785,743 |
| **DNSZeroList.txt** (all sources, deduped) | **510,136** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **395,601** |

Deduplication removed 275,607 duplicate rule instances (35.1% of the raw total).
Dropping OISD Big removes a further 114,535 rules (22.5% of the full list).
