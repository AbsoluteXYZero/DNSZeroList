# Blocklist stats

_Generated 2026-11-29 04:45:20 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 196,194 | 93,012 | 47.4% |
| HaGeZi Normal | 179,778 | 90,683 | 50.4% |
| AdAway | 6,540 | 3,442 | 52.6% |
| OISD Big | 219,249 | 135,903 | 62.0% |
| Dan Pollock | 13,116 | 9,992 | 76.2% |
| Peter Lowe | 7,170 | 3,890 | 54.3% |
| Dandelion Sprout | 490 | 306 | 62.4% |
| EasyList | 54,615 | 9,049 | 16.6% |
| EasyPrivacy | 56,861 | 26,246 | 46.2% |
| uBO Ads | 1,765 | 1,721 | 97.5% |
| uBO Privacy | 1,468 | 1,376 | 93.7% |
| uBO Badware | 4,739 | 4,684 | 98.8% |
| uBO Quick Fixes | 106 | 95 | 89.6% |
| uBO Unbreak | 1,949 | 1,945 | 99.8% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **744,076** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 744,076 |
| **DNSZeroList.txt** (all sources, deduped) | **507,003** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **371,100** |

Deduplication removed 237,073 duplicate rule instances (31.9% of the raw total).
Dropping OISD Big removes a further 135,903 rules (26.8% of the full list).
