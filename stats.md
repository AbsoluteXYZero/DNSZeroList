# Blocklist stats

_Generated 2026-12-10 01:59:35 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 202,690 | 96,672 | 47.7% |
| HaGeZi Normal | 172,700 | 79,838 | 46.2% |
| AdAway | 6,540 | 3,538 | 54.1% |
| OISD Big | 219,504 | 130,467 | 59.4% |
| Dan Pollock | 13,117 | 10,025 | 76.4% |
| Peter Lowe | 7,192 | 3,918 | 54.5% |
| Dandelion Sprout | 490 | 307 | 62.7% |
| EasyList | 57,438 | 9,105 | 15.9% |
| EasyPrivacy | 56,970 | 26,429 | 46.4% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,474 | 1,382 | 93.8% |
| uBO Badware | 4,741 | 4,684 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,949 | 1,945 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **746,658** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 746,658 |
| **DNSZeroList.txt** (all sources, deduped) | **501,144** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **370,677** |

Deduplication removed 245,514 duplicate rule instances (32.9% of the raw total).
Dropping OISD Big removes a further 130,467 rules (26.0% of the full list).
