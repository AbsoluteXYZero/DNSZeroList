# Blocklist stats

_Generated 2026-12-07 05:22:30 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 200,519 | 95,492 | 47.6% |
| HaGeZi Normal | 175,771 | 82,503 | 46.9% |
| AdAway | 6,540 | 3,539 | 54.1% |
| OISD Big | 214,126 | 126,707 | 59.2% |
| Dan Pollock | 13,117 | 10,024 | 76.4% |
| Peter Lowe | 7,190 | 3,918 | 54.5% |
| Dandelion Sprout | 490 | 307 | 62.7% |
| EasyList | 56,392 | 9,078 | 16.1% |
| EasyPrivacy | 56,933 | 26,389 | 46.4% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,472 | 1,379 | 93.7% |
| uBO Badware | 4,742 | 4,687 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **741,095** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 741,095 |
| **DNSZeroList.txt** (all sources, deduped) | **497,100** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **370,393** |

Deduplication removed 243,995 duplicate rule instances (32.9% of the raw total).
Dropping OISD Big removes a further 126,707 rules (25.5% of the full list).
