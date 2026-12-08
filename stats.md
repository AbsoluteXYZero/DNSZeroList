# Blocklist stats

_Generated 2026-12-08 00:59:37 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 201,914 | 96,762 | 47.9% |
| HaGeZi Normal | 167,672 | 78,089 | 46.6% |
| AdAway | 6,540 | 3,539 | 54.1% |
| OISD Big | 215,746 | 129,810 | 60.2% |
| Dan Pollock | 13,117 | 10,027 | 76.4% |
| Peter Lowe | 7,190 | 3,919 | 54.5% |
| Dandelion Sprout | 490 | 309 | 63.1% |
| EasyList | 56,671 | 9,075 | 16.0% |
| EasyPrivacy | 56,941 | 26,425 | 46.4% |
| uBO Ads | 1,712 | 1,669 | 97.5% |
| uBO Privacy | 1,472 | 1,380 | 93.8% |
| uBO Badware | 4,742 | 4,685 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,950 | 1,946 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **736,298** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 736,298 |
| **DNSZeroList.txt** (all sources, deduped) | **495,595** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **365,785** |

Deduplication removed 240,703 duplicate rule instances (32.7% of the raw total).
Dropping OISD Big removes a further 129,810 rules (26.2% of the full list).
