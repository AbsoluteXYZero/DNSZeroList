# Blocklist stats

_Generated 2026-12-05 19:42:00 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 200,034 | 95,396 | 47.7% |
| HaGeZi Normal | 181,159 | 87,060 | 48.1% |
| AdAway | 6,540 | 3,539 | 54.1% |
| OISD Big | 213,674 | 125,787 | 58.9% |
| Dan Pollock | 13,117 | 10,023 | 76.4% |
| Peter Lowe | 7,186 | 3,916 | 54.5% |
| Dandelion Sprout | 490 | 307 | 62.7% |
| EasyList | 55,929 | 9,078 | 16.2% |
| EasyPrivacy | 56,925 | 26,384 | 46.3% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,472 | 1,379 | 93.7% |
| uBO Badware | 4,741 | 4,686 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **745,071** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 745,071 |
| **DNSZeroList.txt** (all sources, deduped) | **501,054** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,267** |

Deduplication removed 244,017 duplicate rule instances (32.8% of the raw total).
Dropping OISD Big removes a further 125,787 rules (25.1% of the full list).
