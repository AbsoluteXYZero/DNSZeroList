# Blocklist stats

_Generated 2026-12-20 02:56:46 UTC_

- **Total rules** = rules a source carries (after parsing to adblock form, including ones also present in other lists).
- **Unique** = rules that ONLY that source provides (exclusive contribution).
- **% unique** = Unique / Total for that source.

## Per source

| Source | Total rules | Unique | % unique |
| --- | ---: | ---: | ---: |
| AdGuard DNS Filter | 207,794 | 98,786 | 47.5% |
| HaGeZi Normal | 178,229 | 78,726 | 44.2% |
| AdAway | 6,538 | 3,717 | 56.9% |
| OISD Big | 218,583 | 126,084 | 57.7% |
| Dan Pollock | 13,119 | 10,060 | 76.7% |
| Peter Lowe | 7,192 | 3,952 | 54.9% |
| Dandelion Sprout | 490 | 297 | 60.6% |
| EasyList | 58,308 | 9,078 | 15.6% |
| EasyPrivacy | 57,063 | 26,683 | 46.8% |
| uBO Ads | 1,712 | 1,671 | 97.6% |
| uBO Privacy | 1,473 | 1,381 | 93.8% |
| uBO Badware | 4,604 | 4,550 | 98.8% |
| uBO Quick Fixes | 129 | 118 | 91.5% |
| uBO Unbreak | 1,951 | 1,946 | 99.7% |
| uBO Resource Abuse | 36 | 35 | 97.2% |
| **Sum (before dedup)** | **757,221** | | |

## Deduplicated totals

| Output | Rules |
| --- | ---: |
| Sum of all sources before dedup | 757,221 |
| **DNSZeroList.txt** (all sources, deduped) | **502,069** |
| **DNSZeroList_no_oisd.txt** (no OISD, deduped) | **375,985** |

Deduplication removed 255,152 duplicate rule instances (33.7% of the raw total).
Dropping OISD Big removes a further 126,084 rules (25.1% of the full list).
