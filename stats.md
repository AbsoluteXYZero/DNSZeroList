# Blocklist stats

_Generated 2026-12-17 17:27:48 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 206,945 | 98,771 | 47.7% |
| HaGeZi Normal | 177,553 | 78,676 | 44.3% |
| AdAway | 6,538 | 3,717 | 56.9% |
| OISD Big | 219,327 | 126,869 | 57.8% |
| Dan Pollock | 13,119 | 10,059 | 76.7% |
| Peter Lowe | 7,198 | 3,958 | 55.0% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 57,521 | 9,096 | 15.8% |
| EasyPrivacy | 57,042 | 26,676 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,472 | 1,381 | 93.8% |
| uBO Badware | 4,600 | 4,546 | 98.8% |
| uBO Quick Fixes | 128 | 117 | 91.4% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **755,632** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 755,632 |
| **DNSZeroList.txt** (all sources, deduped) | **502,088** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,219** |

Deduplication removed 253,544 duplicate rule instances (33.6% of the raw total).
Dropping OISD Big removes a further 126,869 rules (25.3% of the full list).
