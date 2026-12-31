# Blocklist stats

_Generated 2026-12-31 04:28:12 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 212,980 | 100,398 | 47.1% |
| HaGeZi Normal | 197,426 | 82,138 | 41.6% |
| AdAway | 6,538 | 3,734 | 57.1% |
| OISD Big | 220,774 | 114,959 | 52.1% |
| Dan Pollock | 13,116 | 9,999 | 76.2% |
| Peter Lowe | 7,176 | 3,940 | 54.9% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 62,391 | 9,118 | 14.6% |
| EasyPrivacy | 57,259 | 26,898 | 47.0% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,664 | 4,610 | 98.8% |
| uBO Quick Fixes | 165 | 154 | 93.3% |
| uBO Unbreak | 1,953 | 1,948 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **788,158** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 788,158 |
| **DNSZeroList.txt** (all sources, deduped) | **511,430** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **396,471** |

Deduplication removed 276,728 duplicate rule instances (35.1% of the raw total).
Dropping OISD Big removes a further 114,959 rules (22.5% of the full list).
