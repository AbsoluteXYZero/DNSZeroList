# Blocklist stats

_Generated 2026-12-22 04:56:35 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 208,586 | 99,028 | 47.5% |
| HaGeZi Normal | 196,824 | 79,849 | 40.6% |
| AdAway | 6,538 | 3,720 | 56.9% |
| OISD Big | 217,236 | 110,053 | 50.7% |
| Dan Pollock | 13,119 | 10,036 | 76.5% |
| Peter Lowe | 7,192 | 3,953 | 55.0% |
| Dandelion Sprout | 490 | 295 | 60.2% |
| EasyList | 59,062 | 9,082 | 15.4% |
| EasyPrivacy | 57,083 | 26,685 | 46.7% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,475 | 1,383 | 93.8% |
| uBO Badware | 4,603 | 4,549 | 98.8% |
| uBO Quick Fixes | 131 | 120 | 91.6% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **776,038** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 776,038 |
| **DNSZeroList.txt** (all sources, deduped) | **502,975** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **392,922** |

Deduplication removed 273,063 duplicate rule instances (35.2% of the raw total).
Dropping OISD Big removes a further 110,053 rules (21.9% of the full list).
