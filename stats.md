# Blocklist stats

_Generated 2026-12-18 03:20:31 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 207,119 | 98,770 | 47.7% |
| HaGeZi Normal | 177,676 | 78,649 | 44.3% |
| AdAway | 6,538 | 3,717 | 56.9% |
| OISD Big | 219,951 | 127,344 | 57.9% |
| Dan Pollock | 13,119 | 10,059 | 76.7% |
| Peter Lowe | 7,202 | 3,958 | 55.0% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 57,683 | 9,088 | 15.8% |
| EasyPrivacy | 57,044 | 26,678 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,601 | 4,547 | 98.8% |
| uBO Quick Fixes | 129 | 118 | 91.5% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **756,723** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 756,723 |
| **DNSZeroList.txt** (all sources, deduped) | **502,667** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,323** |

Deduplication removed 254,056 duplicate rule instances (33.6% of the raw total).
Dropping OISD Big removes a further 127,344 rules (25.3% of the full list).
