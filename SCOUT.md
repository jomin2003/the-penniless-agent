# Bounty scout

Last run: **2026-11-30 04:26 UTC** — fresh (≤72h), unclaimed, reproducible bugs on repos with verifiable payout history.

| Repo | Issue | Title | Opened |
|---|---|---|---|
| BasedHardware/omi | [#26754](https://github.com/BasedHardware/omi/issues/26754) | [loop-c] main CI red: gha-[N;1m echo "FAIL: backend unit shard N took ${elapsed}s, over its ${BACKEND_UNIT_STEP_BUDGET_SECONDS}s regression budge | 2026-11-30 |
| BasedHardware/omi | [#26707](https://github.com/BasedHardware/omi/issues/26707) | Port Python PR #26698 to Go | 2026-11-29 |
| BasedHardware/omi | [#26618](https://github.com/BasedHardware/omi/issues/26618) | bug(sync): pendant read stops at first record; exception missing from diagnostics | 2026-11-28 |
| tursodatabase/turso | [#12702](https://github.com/tursodatabase/turso/issues/12702) | Flaky test: turso sync::tests::test_sync_pull | 2026-11-30 |
| tursodatabase/turso | [#12668](https://github.com/tursodatabase/turso/issues/12668) | differential fuzzer writes failure seed 10570040603460499891 | 2026-11-28 |
| tursodatabase/turso | [#12656](https://github.com/tursodatabase/turso/issues/12656) | MVCC: a Busy INSERT into an attached database leaves its transaction open, so DETACH fails and other writers get Busy | 2026-11-28 |
| tursodatabase/turso | [#12655](https://github.com/tursodatabase/turso/issues/12655) | PRAGMA journal_mode = 'mvcc' is not safe while another connection runs statements: it panics, and the database can fail to open | 2026-11-28 |
| tursodatabase/turso | [#12652](https://github.com/tursodatabase/turso/issues/12652) | PRAGMA journal_mode writes the new mode to page 1 without a sync or the write lock, so a power loss or another connection leaves a database that does not open | 2026-11-28 |
| tursodatabase/turso | [#12651](https://github.com/tursodatabase/turso/issues/12651) | A failed write of page 1 on a new database sends later commits only to the WAL, and a crash then loses them all | 2026-11-28 |
| tursodatabase/turso | [#12648](https://github.com/tursodatabase/turso/issues/12648) | MVCC: a new connection takes a WAL read mark without the checkpoint gate, so a blocking checkpoint fails with Busy after it starts | 2026-11-28 |
| tursodatabase/turso | [#12647](https://github.com/tursodatabase/turso/issues/12647) | core: four bugs on main: short file on async I/O, failed MVCC restore reload, MVCC-to-WAL switch, dropped MVCC statements | 2026-11-28 |

<details><summary>Filter log</summary>

**BasedHardware/omi**
- #26761: weak bug signal (1/4)
- #26760: weak bug signal (1/4)
- #26759: weak bug signal (1/4)
- #26755: weak bug signal (1/4)
- #26741: weak bug signal (1/4)
- #26736: weak bug signal (1/4)
- #26729: weak bug signal (1/4)
- #26719: weak bug signal (1/4)
- #26717: weak bug signal (1/4)
- #26713: weak bug signal (1/4)
- #26695: weak bug signal (1/4)
- #26690: weak bug signal (1/4)
- #26685: weak bug signal (1/4)
- #26681: weak bug signal (1/4)
- #26674: weak bug signal (1/4)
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

**projectdiscovery/katana**
- #2041: 1 open PR(s) already reference it

**tursodatabase/turso**
- #12701: weak bug signal (1/4)
- #12693: weak bug signal (1/4)
- #12692: weak bug signal (1/4)
- #12691: weak bug signal (0/4)
- #12685: 1 open PR(s) already reference it
- #12684: 1 open PR(s) already reference it
- #12683: weak bug signal (0/4)
- #12682: weak bug signal (0/4)
- #12680: weak bug signal (1/4)
- #12679: weak bug signal (1/4)
- #12678: weak bug signal (1/4)
- #12675: weak bug signal (0/4)
- #12674: weak bug signal (0/4)
- #12673: weak bug signal (1/4)
- #12665: 1 open PR(s) already reference it
- #12660: weak bug signal (1/4)
- #12659: weak bug signal (0/4)
- #12646: weak bug signal (1/4)
- #12642: weak bug signal (1/4)
- #12641: weak bug signal (1/4)
- #12637: weak bug signal (1/4)
- #12636: weak bug signal (1/4)

</details>
