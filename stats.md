# Blocklist stats

_Generated 2026-11-30 05:19:20 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 195,550 | 93,038 | 47.6% |
| HaGeZi Normal | 179,598 | 90,125 | 50.2% |
| AdAway | 6,540 | 3,451 | 52.8% |
| OISD Big | 219,691 | 136,364 | 62.1% |
| Dan Pollock | 13,116 | 9,993 | 76.2% |
| Peter Lowe | 7,172 | 3,890 | 54.2% |
| Dandelion Sprout | 490 | 306 | 62.4% |
| EasyList | 53,976 | 9,063 | 16.8% |
| EasyPrivacy | 56,865 | 26,249 | 46.2% |
| uBO Ads | 1,751 | 1,707 | 97.5% |
| uBO Privacy | 1,470 | 1,377 | 93.7% |
| uBO Badware | 4,739 | 4,684 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **743,050** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 743,050 |
| **DNSZeroList.txt** (all sources, deduped) | **506,913** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **370,549** |

Deduplication removed 236,137 duplicate rule instances (31.8% of the raw total).
Dropping OISD Big removes a further 136,364 rules (26.9% of the full list).
