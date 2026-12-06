# Blocklist stats

_Generated 2026-12-06 19:42:18 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 200,379 | 95,388 | 47.6% |
| HaGeZi Normal | 181,665 | 87,330 | 48.1% |
| AdAway | 6,540 | 3,539 | 54.1% |
| OISD Big | 213,995 | 125,843 | 58.8% |
| Dan Pollock | 13,117 | 10,021 | 76.4% |
| Peter Lowe | 7,190 | 3,918 | 54.5% |
| Dandelion Sprout | 490 | 307 | 62.7% |
| EasyList | 56,257 | 9,080 | 16.1% |
| EasyPrivacy | 56,930 | 26,384 | 46.3% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,472 | 1,379 | 93.7% |
| uBO Badware | 4,741 | 4,686 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **746,579** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 746,579 |
| **DNSZeroList.txt** (all sources, deduped) | **501,747** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,904** |

Deduplication removed 244,832 duplicate rule instances (32.8% of the raw total).
Dropping OISD Big removes a further 125,843 rules (25.1% of the full list).
