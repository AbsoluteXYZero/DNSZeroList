# Blocklist stats

_Generated 2026-12-19 16:17:51 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 207,634 | 98,776 | 47.6% |
| HaGeZi Normal | 178,128 | 78,705 | 44.2% |
| AdAway | 6,538 | 3,717 | 56.9% |
| OISD Big | 218,720 | 126,281 | 57.7% |
| Dan Pollock | 13,119 | 10,060 | 76.7% |
| Peter Lowe | 7,192 | 3,952 | 54.9% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 58,153 | 9,075 | 15.6% |
| EasyPrivacy | 57,060 | 26,684 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,604 | 4,550 | 98.8% |
| uBO Quick Fixes | 129 | 118 | 91.5% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **756,938** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 756,938 |
| **DNSZeroList.txt** (all sources, deduped) | **502,116** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,835** |

Deduplication removed 254,822 duplicate rule instances (33.7% of the raw total).
Dropping OISD Big removes a further 126,281 rules (25.1% of the full list).
