# Blocklist stats

_Generated 2026-12-19 03:14:17 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 207,494 | 98,777 | 47.6% |
| HaGeZi Normal | 178,001 | 78,651 | 44.2% |
| AdAway | 6,538 | 3,717 | 56.9% |
| OISD Big | 218,949 | 126,563 | 57.8% |
| Dan Pollock | 13,119 | 10,060 | 76.7% |
| Peter Lowe | 7,192 | 3,952 | 54.9% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 58,031 | 9,086 | 15.7% |
| EasyPrivacy | 57,052 | 26,681 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,604 | 4,550 | 98.8% |
| uBO Quick Fixes | 129 | 118 | 91.5% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **756,770** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 756,770 |
| **DNSZeroList.txt** (all sources, deduped) | **502,224** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,661** |

Deduplication removed 254,546 duplicate rule instances (33.6% of the raw total).
Dropping OISD Big removes a further 126,563 rules (25.2% of the full list).
