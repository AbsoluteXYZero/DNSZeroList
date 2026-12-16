# Blocklist stats

_Generated 2026-12-16 20:37:41 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 206,624 | 98,741 | 47.8% |
| HaGeZi Normal | 177,457 | 78,749 | 44.4% |
| AdAway | 6,538 | 3,717 | 56.9% |
| OISD Big | 218,045 | 125,898 | 57.7% |
| Dan Pollock | 13,119 | 10,060 | 76.7% |
| Peter Lowe | 7,194 | 3,954 | 55.0% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 57,206 | 9,071 | 15.9% |
| EasyPrivacy | 57,023 | 26,664 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,600 | 4,546 | 98.8% |
| uBO Quick Fixes | 128 | 117 | 91.4% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **753,595** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 753,595 |
| **DNSZeroList.txt** (all sources, deduped) | **500,845** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **374,947** |

Deduplication removed 252,750 duplicate rule instances (33.5% of the raw total).
Dropping OISD Big removes a further 125,898 rules (25.1% of the full list).
