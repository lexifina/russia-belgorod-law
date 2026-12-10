<!-- lawwatch: written from data/checks by the check trail; edit the records, not this page -->

# Monitoring: what is read and what came of it

How global-law monitors every country: [global-law monitoring/](https://github.com/lexifina/global-law/tree/main/monitoring). This page is the same for Belgorod Oblast only: every time an official source is read, when, and what came of it (acts added, changed and removed). The machine-readable form is [data/checks/](../data/checks/) (JSON Lines, schema `lexifina-check/1`), in `git log` as `Kind: check` commits, and month by month in [checks/](checks/).

**Last check:** 2026-12-10 00:06 UTC, Belgorod Oblast: Official Internet Portal of Legal Information (region31): 9 addresses read; 0 added, 0 changed, 0 removed; no change; 0 not published, 0 of them with no reason.

## Sources

| Source | Folders | How often | Last successful check | Last result | State |
| --- | --- | --- | --- | --- | --- |
| [Belgorod Oblast: Official Internet Portal of Legal Information (region31)](http://publication.pravo.gov.ru/documents/block/region31) | `zakony-<year>/` | daily | 2026-12-10 00:06 UTC | no change | watched |

## The last 30 days

| Started (UTC) | Source | Read | Added | Changed | Removed | Not published (no reason) | Result | Commits |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| [2026-12-10 00:05](checks/2026-12.md#ru-pravo-belgorod-20261210t000559z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-09 15:14](checks/2026-12.md#ru-pravo-belgorod-20261209t151440z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-08 05:23](checks/2026-12.md#ru-pravo-belgorod-20261208t052344z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-07 05:25](checks/2026-12.md#ru-pravo-belgorod-20261207t052525z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-06 05:25](checks/2026-12.md#ru-pravo-belgorod-20261206t052552z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-05 05:27](checks/2026-12.md#ru-pravo-belgorod-20261205t052748z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-04 05:16](checks/2026-12.md#ru-pravo-belgorod-20261204t051650z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-03 05:17](checks/2026-12.md#ru-pravo-belgorod-20261203t051735z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-12-02 05:20](checks/2026-12.md#ru-pravo-belgorod-20261202t052044z) | pravo-belgorod | 9 | 5 | 0 | 0 | 0 (0) | changes found | [2](https://github.com/lexifina/russia-belgorod-law/compare/3eae3def61e9...2653d8712da0) |
| [2026-12-01 05:18](checks/2026-12.md#ru-pravo-belgorod-20261201t051841z) | pravo-belgorod | 9 | 1 | 0 | 0 | 0 (0) | changes found | [2](https://github.com/lexifina/russia-belgorod-law/compare/e3522339229e...10fd1ed31242) |
| [2026-11-30 05:15](checks/2026-11.md#ru-pravo-belgorod-20261130t051552z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-29 05:16](checks/2026-11.md#ru-pravo-belgorod-20261129t051645z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-28 05:23](checks/2026-11.md#ru-pravo-belgorod-20261128t052344z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-27 05:15](checks/2026-11.md#ru-pravo-belgorod-20261127t051526z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-26 05:19](checks/2026-11.md#ru-pravo-belgorod-20261126t051919z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-25 05:16](checks/2026-11.md#ru-pravo-belgorod-20261125t051656z) | pravo-belgorod | 9 | 0 | 0 | 0 | 0 (0) | no change | — |
| [2026-11-24 12:52](checks/2026-11.md#ru-pravo-belgorod-20261124t125218z) | pravo-belgorod | 9 | 7 | 0 | 0 | 0 (0) | changes found | [4](https://github.com/lexifina/russia-belgorod-law/compare/d54470488db6...4f3d4d6dd739) |

## Check it yourself

```
python tools/checktrail.py                      # the latest check of every source
python tools/checktrail.py --day 2026-11-23     # every check of a day
python tools/checktrail.py --act <id>           # when an act was seen and published
git log --grep='^Kind: check' --format='%ci %s'  # the checks in the history
```

Only the official publication has legal force; the texts here are copies for reading and searching.
