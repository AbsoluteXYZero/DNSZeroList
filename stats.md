# Blocklist stats

_Generated 2026-12-06 04:58:21 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 200,171 | 95,388 | 47.7% |
| HaGeZi Normal | 181,173 | 86,973 | 48.0% |
| AdAway | 6,540 | 3,539 | 54.1% |
| OISD Big | 213,805 | 125,864 | 58.9% |
| Dan Pollock | 13,117 | 10,022 | 76.4% |
| Peter Lowe | 7,188 | 3,917 | 54.5% |
| Dandelion Sprout | 490 | 307 | 62.7% |
| EasyList | 56,050 | 9,070 | 16.2% |
| EasyPrivacy | 56,927 | 26,383 | 46.3% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,472 | 1,379 | 93.7% |
| uBO Badware | 4,741 | 4,686 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **745,477** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 745,477 |
| **DNSZeroList.txt** (all sources, deduped) | **501,175** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,311** |

Deduplication removed 244,302 duplicate rule instances (32.8% of the raw total).
Dropping OISD Big removes a further 125,864 rules (25.1% of the full list).
