# Blocklist stats

_Generated 2026-12-02 09:49:23 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 199,350 | 95,906 | 48.1% |
| HaGeZi Normal | 177,426 | 87,348 | 49.2% |
| AdAway | 6,540 | 3,529 | 54.0% |
| OISD Big | 212,547 | 128,686 | 60.5% |
| Dan Pollock | 13,117 | 10,016 | 76.4% |
| Peter Lowe | 7,182 | 3,913 | 54.5% |
| Dandelion Sprout | 490 | 306 | 62.4% |
| EasyList | 54,744 | 9,085 | 16.6% |
| EasyPrivacy | 56,870 | 26,349 | 46.3% |
| uBO Ads | 1,751 | 1,707 | 97.5% |
| uBO Privacy | 1,470 | 1,378 | 93.7% |
| uBO Badware | 4,739 | 4,684 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **738,318** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 738,318 |
| **DNSZeroList.txt** (all sources, deduped) | **500,368** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **371,682** |

Deduplication removed 237,950 duplicate rule instances (32.2% of the raw total).
Dropping OISD Big removes a further 128,686 rules (25.7% of the full list).
