# Bounty scout

Last run: **2026-11-29 00:46 UTC** — fresh (≤72h), unclaimed, reproducible bugs on repos with verifiable payout history.

| Repo | Issue | Title | Opened |
|---|---|---|---|
| BasedHardware/omi | [#26618](https://github.com/BasedHardware/omi/issues/26618) | bug(sync): pendant read stops at first record; exception missing from diagnostics | 2026-11-28 |
| tursodatabase/turso | [#12668](https://github.com/tursodatabase/turso/issues/12668) | differential fuzzer writes failure seed 10570040603460499891 | 2026-11-28 |
| tursodatabase/turso | [#12656](https://github.com/tursodatabase/turso/issues/12656) | MVCC: a Busy INSERT into an attached database leaves its transaction open, so DETACH fails and other writers get Busy | 2026-11-28 |
| tursodatabase/turso | [#12655](https://github.com/tursodatabase/turso/issues/12655) | PRAGMA journal_mode = 'mvcc' is not safe while another connection runs statements: it panics, and the database can fail to open | 2026-11-28 |
| tursodatabase/turso | [#12654](https://github.com/tursodatabase/turso/issues/12654) | Two interleaved ATTACH ... AS aux statements on one connection panic with "namespace name already exists" | 2026-11-28 |
| tursodatabase/turso | [#12652](https://github.com/tursodatabase/turso/issues/12652) | PRAGMA journal_mode writes the new mode to page 1 without a sync or the write lock, so a power loss or another connection leaves a database that does not open | 2026-11-28 |
| tursodatabase/turso | [#12651](https://github.com/tursodatabase/turso/issues/12651) | A failed write of page 1 on a new database sends later commits only to the WAL, and a crash then loses them all | 2026-11-28 |
| tursodatabase/turso | [#12648](https://github.com/tursodatabase/turso/issues/12648) | MVCC: a new connection takes a WAL read mark without the checkpoint gate, so a blocking checkpoint fails with Busy after it starts | 2026-11-28 |
| tursodatabase/turso | [#12647](https://github.com/tursodatabase/turso/issues/12647) | core: four bugs on main: short file on async I/O, failed MVCC restore reload, MVCC-to-WAL switch, dropped MVCC statements | 2026-11-28 |
| tursodatabase/turso | [#12628](https://github.com/tursodatabase/turso/issues/12628) | differential fuzzer ddl failure seed 7116562677037991430 | 2026-11-27 |
| tursodatabase/turso | [#12620](https://github.com/tursodatabase/turso/issues/12620) | MVCC: opening a cursor scans the whole root map (O(tables + indexes) per cursor open) | 2026-11-27 |
| tursodatabase/turso | [#12615](https://github.com/tursodatabase/turso/issues/12615) | Code smell: Multiprocess WAL: reopen after a crash returns a commit with damaged WAL frames | 2026-11-27 |

<details><summary>Filter log</summary>

**BasedHardware/omi**
- #26670: weak bug signal (1/4)
- #26662: weak bug signal (1/4)
- #26652: weak bug signal (1/4)
- #26650: weak bug signal (1/4)
- #26647: weak bug signal (1/4)
- #26644: weak bug signal (1/4)
- #26640: weak bug signal (1/4)
- #26635: weak bug signal (1/4)
- #26633: weak bug signal (1/4)
- #26622: weak bug signal (1/4)
- #26620: weak bug signal (1/4)
- #26606: weak bug signal (1/4)
- #26597: weak bug signal (1/4)
- #26590: weak bug signal (1/4)
- #26589: weak bug signal (1/4)
- #26586: weak bug signal (1/4)
- #26584: weak bug signal (1/4)
- #26578: weak bug signal (1/4)
- #26577: weak bug signal (1/4)
- #26571: weak bug signal (1/4)
- #26557: title reads as proposal/question
- #26556: weak bug signal (1/4)
- #26551: weak bug signal (1/4)
- #26536: weak bug signal (1/4)
- #26534: title reads as proposal/question
- #26533: weak bug signal (1/4)
- #26532: weak bug signal (1/4)
- #26531: weak bug signal (1/4)
- #26528: weak bug signal (1/4)

**projectdiscovery/katana**
- #2041: 1 open PR(s) already reference it

**tursodatabase/turso**
- #12665: 1 open PR(s) already reference it
- #12660: weak bug signal (1/4)
- #12659: weak bug signal (0/4)
- #12646: weak bug signal (1/4)
- #12642: weak bug signal (1/4)
- #12641: weak bug signal (1/4)
- #12637: weak bug signal (1/4)
- #12636: weak bug signal (1/4)
- #12629: weak bug signal (0/4)
- #12623: 1 open PR(s) already reference it
- #12600: weak bug signal (0/4)
- #12599: 1 open PR(s) already reference it
- #12598: weak bug signal (0/4)
- #12596: weak bug signal (1/4)
- #12595: weak bug signal (1/4)
- #12594: weak bug signal (1/4)
- #12584: weak bug signal (1/4)
- #12583: weak bug signal (1/4)
- #12579: weak bug signal (1/4)

</details>
