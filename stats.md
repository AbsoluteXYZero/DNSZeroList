# Blocklist stats

_Generated 2026-12-26 03:55:35 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 208,889 | 98,423 | 47.1% |
| HaGeZi Normal | 198,650 | 80,970 | 40.8% |
| AdAway | 6,538 | 3,722 | 56.9% |
| OISD Big | 218,260 | 110,338 | 50.6% |
| Dan Pollock | 13,116 | 9,996 | 76.2% |
| Peter Lowe | 7,174 | 3,943 | 55.0% |
| Dandelion Sprout | 490 | 294 | 60.0% |
| EasyList | 60,455 | 9,119 | 15.1% |
| EasyPrivacy | 57,165 | 26,828 | 46.9% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,478 | 1,387 | 93.8% |
| uBO Badware | 4,608 | 4,554 | 98.8% |
| uBO Quick Fixes | 138 | 127 | 92.0% |
| uBO Unbreak | 1,952 | 1,947 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **780,661** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 780,661 |
| **DNSZeroList.txt** (all sources, deduped) | **505,080** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **394,742** |

Deduplication removed 275,581 duplicate rule instances (35.3% of the raw total).
Dropping OISD Big removes a further 110,338 rules (21.8% of the full list).
