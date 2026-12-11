# Blocklist stats

_Generated 2026-12-11 05:00:25 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 203,131 | 98,179 | 48.3% |
| HaGeZi Normal | 173,743 | 79,189 | 45.6% |
| AdAway | 6,540 | 3,723 | 56.9% |
| OISD Big | 213,257 | 125,844 | 59.0% |
| Dan Pollock | 13,118 | 10,060 | 76.7% |
| Peter Lowe | 7,194 | 3,947 | 54.9% |
| Dandelion Sprout | 490 | 298 | 60.8% |
| EasyList | 57,838 | 9,085 | 15.7% |
| EasyPrivacy | 56,981 | 26,581 | 46.6% |
| uBO Ads | 1,712 | 1,670 | 97.5% |
| uBO Privacy | 1,474 | 1,382 | 93.8% |
| uBO Badware | 4,599 | 4,545 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,949 | 1,944 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **742,167** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 742,167 |
| **DNSZeroList.txt** (all sources, deduped) | **497,747** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **371,903** |

Deduplication removed 244,420 duplicate rule instances (32.9% of the raw total).
Dropping OISD Big removes a further 125,844 rules (25.3% of the full list).
