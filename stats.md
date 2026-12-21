# Blocklist stats

_Generated 2026-12-21 20:37:29 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 208,451 | 99,026 | 47.5% |
| HaGeZi Normal | 201,985 | 79,846 | 39.5% |
| AdAway | 6,538 | 3,720 | 56.9% |
| OISD Big | 217,030 | 105,143 | 48.4% |
| Dan Pollock | 13,119 | 10,037 | 76.5% |
| Peter Lowe | 7,192 | 3,953 | 55.0% |
| Dandelion Sprout | 490 | 295 | 60.2% |
| EasyList | 58,936 | 9,078 | 15.4% |
| EasyPrivacy | 57,078 | 26,687 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,475 | 1,383 | 93.8% |
| uBO Badware | 4,603 | 4,549 | 98.8% |
| uBO Quick Fixes | 130 | 119 | 91.5% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **780,726** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 780,726 |
| **DNSZeroList.txt** (all sources, deduped) | **502,724** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **397,581** |

Deduplication removed 278,002 duplicate rule instances (35.6% of the raw total).
Dropping OISD Big removes a further 105,143 rules (20.9% of the full list).
