# Blocklist stats

_Generated 2026-12-15 09:11:21 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 206,057 | 98,638 | 47.9% |
| HaGeZi Normal | 178,682 | 80,057 | 44.8% |
| AdAway | 6,540 | 3,721 | 56.9% |
| OISD Big | 216,869 | 124,949 | 57.6% |
| Dan Pollock | 13,119 | 10,059 | 76.7% |
| Peter Lowe | 7,196 | 3,951 | 54.9% |
| Dandelion Sprout | 490 | 298 | 60.8% |
| EasyList | 56,646 | 9,070 | 16.0% |
| EasyPrivacy | 57,014 | 26,659 | 46.8% |
| uBO Ads | 1,712 | 1,670 | 97.5% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,600 | 4,546 | 98.8% |
| uBO Quick Fixes | 130 | 119 | 91.5% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **752,514** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 752,514 |
| **DNSZeroList.txt** (all sources, deduped) | **500,866** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,917** |

Deduplication removed 251,648 duplicate rule instances (33.4% of the raw total).
Dropping OISD Big removes a further 124,949 rules (24.9% of the full list).
