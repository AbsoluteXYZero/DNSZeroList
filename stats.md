# Blocklist stats

_Generated 2026-12-13 03:35:56 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 203,800 | 98,176 | 48.2% |
| HaGeZi Normal | 174,716 | 79,508 | 45.5% |
| AdAway | 6,540 | 3,722 | 56.9% |
| OISD Big | 213,639 | 125,676 | 58.8% |
| Dan Pollock | 13,118 | 10,059 | 76.7% |
| Peter Lowe | 7,182 | 3,941 | 54.9% |
| Dandelion Sprout | 490 | 298 | 60.8% |
| EasyList | 58,488 | 9,099 | 15.6% |
| EasyPrivacy | 56,999 | 26,586 | 46.6% |
| uBO Ads | 1,712 | 1,670 | 97.5% |
| uBO Privacy | 1,473 | 1,382 | 93.8% |
| uBO Badware | 4,599 | 4,545 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,950 | 1,945 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **744,847** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 744,847 |
| **DNSZeroList.txt** (all sources, deduped) | **498,698** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **373,022** |

Deduplication removed 246,149 duplicate rule instances (33.0% of the raw total).
Dropping OISD Big removes a further 125,676 rules (25.2% of the full list).
