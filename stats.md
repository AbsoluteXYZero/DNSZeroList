# Blocklist stats

_Generated 2026-12-12 04:50:54 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 203,495 | 98,174 | 48.2% |
| HaGeZi Normal | 174,248 | 79,416 | 45.6% |
| AdAway | 6,540 | 3,723 | 56.9% |
| OISD Big | 213,751 | 125,963 | 58.9% |
| Dan Pollock | 13,118 | 10,059 | 76.7% |
| Peter Lowe | 7,182 | 3,943 | 54.9% |
| Dandelion Sprout | 490 | 298 | 60.8% |
| EasyList | 58,181 | 9,087 | 15.6% |
| EasyPrivacy | 56,991 | 26,583 | 46.6% |
| uBO Ads | 1,712 | 1,670 | 97.5% |
| uBO Privacy | 1,474 | 1,382 | 93.8% |
| uBO Badware | 4,599 | 4,545 | 98.8% |
| uBO Quick Fixes | 105 | 94 | 89.5% |
| uBO Unbreak | 1,950 | 1,945 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **743,872** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 743,872 |
| **DNSZeroList.txt** (all sources, deduped) | **498,580** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **372,617** |

Deduplication removed 245,292 duplicate rule instances (33.0% of the raw total).
Dropping OISD Big removes a further 125,963 rules (25.3% of the full list).
