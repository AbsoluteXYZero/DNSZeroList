# Blocklist stats

_Generated 2026-12-20 16:33:33 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 208,010 | 98,993 | 47.6% |
| HaGeZi Normal | 179,506 | 79,823 | 44.5% |
| AdAway | 6,538 | 3,719 | 56.9% |
| OISD Big | 216,780 | 124,874 | 57.6% |
| Dan Pollock | 13,119 | 10,034 | 76.5% |
| Peter Lowe | 7,192 | 3,952 | 54.9% |
| Dandelion Sprout | 490 | 295 | 60.2% |
| EasyList | 58,518 | 9,080 | 15.5% |
| EasyPrivacy | 57,068 | 26,685 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,475 | 1,383 | 93.8% |
| uBO Badware | 4,604 | 4,550 | 98.8% |
| uBO Quick Fixes | 129 | 118 | 91.5% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **757,128** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 757,128 |
| **DNSZeroList.txt** (all sources, deduped) | **502,228** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **377,354** |

Deduplication removed 254,900 duplicate rule instances (33.7% of the raw total).
Dropping OISD Big removes a further 124,874 rules (24.9% of the full list).
