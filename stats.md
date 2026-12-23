# Blocklist stats

_Generated 2026-12-23 04:08:47 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 208,934 | 99,036 | 47.4% |
| HaGeZi Normal | 196,905 | 79,921 | 40.6% |
| AdAway | 6,538 | 3,719 | 56.9% |
| OISD Big | 217,627 | 110,361 | 50.7% |
| Dan Pollock | 13,119 | 10,036 | 76.5% |
| Peter Lowe | 7,192 | 3,953 | 55.0% |
| Dandelion Sprout | 490 | 296 | 60.4% |
| EasyList | 59,410 | 9,102 | 15.3% |
| EasyPrivacy | 57,097 | 26,690 | 46.7% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,476 | 1,384 | 93.8% |
| uBO Badware | 4,603 | 4,549 | 98.8% |
| uBO Quick Fixes | 132 | 121 | 91.7% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **777,222** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 777,222 |
| **DNSZeroList.txt** (all sources, deduped) | **503,608** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **393,247** |

Deduplication removed 273,614 duplicate rule instances (35.2% of the raw total).
Dropping OISD Big removes a further 110,361 rules (21.9% of the full list).
