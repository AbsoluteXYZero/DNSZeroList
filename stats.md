# Blocklist stats

_Generated 2027-01-01 04:44:42 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 213,393 | 100,376 | 47.0% |
| HaGeZi Normal | 197,822 | 82,260 | 41.6% |
| AdAway | 6,538 | 3,733 | 57.1% |
| OISD Big | 221,701 | 115,560 | 52.1% |
| Dan Pollock | 13,116 | 9,997 | 76.2% |
| Peter Lowe | 7,176 | 3,940 | 54.9% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 62,779 | 9,122 | 14.5% |
| EasyPrivacy | 57,277 | 26,901 | 47.0% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,479 | 1,388 | 93.8% |
| uBO Badware | 4,664 | 4,610 | 98.8% |
| uBO Quick Fixes | 167 | 156 | 93.4% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **790,303** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 790,303 |
| **DNSZeroList.txt** (all sources, deduped) | **512,543** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **396,983** |

Deduplication removed 277,760 duplicate rule instances (35.1% of the raw total).
Dropping OISD Big removes a further 115,560 rules (22.5% of the full list).
