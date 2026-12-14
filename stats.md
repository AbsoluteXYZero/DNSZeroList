# Blocklist stats

_Generated 2026-12-14 02:58:11 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 204,125 | 98,166 | 48.1% |
| HaGeZi Normal | 175,160 | 79,646 | 45.5% |
| AdAway | 6,540 | 3,722 | 56.9% |
| OISD Big | 214,019 | 125,867 | 58.8% |
| Dan Pollock | 13,118 | 10,059 | 76.7% |
| Peter Lowe | 7,196 | 3,951 | 54.9% |
| Dandelion Sprout | 490 | 298 | 60.8% |
| EasyList | 58,771 | 9,069 | 15.4% |
| EasyPrivacy | 57,009 | 26,587 | 46.6% |
| uBO Ads | 1,712 | 1,670 | 97.5% |
| uBO Privacy | 1,473 | 1,382 | 93.8% |
| uBO Badware | 4,600 | 4,546 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,950 | 1,945 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **746,304** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 746,304 |
| **DNSZeroList.txt** (all sources, deduped) | **499,337** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **373,470** |

Deduplication removed 246,967 duplicate rule instances (33.1% of the raw total).
Dropping OISD Big removes a further 125,867 rules (25.2% of the full list).
