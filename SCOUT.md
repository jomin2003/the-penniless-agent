# Bounty scout

Last run: **2026-12-28 09:32 UTC** — fresh (≤72h), unclaimed, reproducible bugs on repos with verifiable payout history.

| Repo | Issue | Title | Opened |
|---|---|---|---|
| BasedHardware/omi | [#31018](https://github.com/BasedHardware/omi/issues/31018) | Automatically save offline Limitless Pendant recordings to the phone | 2026-12-26 |
| BasedHardware/omi | [#30991](https://github.com/BasedHardware/omi/issues/30991) | Pipeline Lab exceeds Firestore read budgets in 18 synthetic scenarios on main | 2026-12-26 |
| tursodatabase/turso | [#14358](https://github.com/tursodatabase/turso/issues/14358) | PRAGMA integrity_check fails and aborts a transaction after PASSIVE checkpoint | 2026-12-28 |
| tursodatabase/turso | [#14357](https://github.com/tursodatabase/turso/issues/14357) | core/storage: large write transactions take quadratic time when cache spilling is off, the default on WebAssembly | 2026-12-28 |
| tursodatabase/turso | [#14355](https://github.com/tursodatabase/turso/issues/14355) | Correct the FTS docs for MATCH syntax and transaction visibility | 2026-12-28 |
| tursodatabase/turso | [#14353](https://github.com/tursodatabase/turso/issues/14353) | Let SQL check whether a stored vector is compatible with a query vector | 2026-12-28 |
| tursodatabase/turso | [#14352](https://github.com/tursodatabase/turso/issues/14352) | Provide a public Rust API for fixed-scale Float8 vectors and cosine distance | 2026-12-28 |
| tursodatabase/turso | [#14350](https://github.com/tursodatabase/turso/issues/14350) | bindings/rust: sync reports every connection failure as "client error (Connect)", without the cause | 2026-12-27 |
| tursodatabase/turso | [#14349](https://github.com/tursodatabase/turso/issues/14349) | bindings/rust: sync cannot open an http:// database when no root certificates are found, and iOS never finds any | 2026-12-27 |
| tursodatabase/turso | [#14348](https://github.com/tursodatabase/turso/issues/14348) | sync: when several rows have a NULL primary key, a push or pull overwrites or deletes the others | 2026-12-27 |
| tursodatabase/turso | [#14347](https://github.com/tursodatabase/turso/issues/14347) | tursodb --sync-server: a WAL replica silently stops getting rows after the server's WAL is checkpointed | 2026-12-27 |
| tursodatabase/turso | [#14344](https://github.com/tursodatabase/turso/issues/14344) | Blocking statement loops use a full core while they wait for another connection's lock | 2026-12-27 |
| tursodatabase/turso | [#14342](https://github.com/tursodatabase/turso/issues/14342) | PRAGMA integrity_check and ordinary reads panic on a damaged page | 2026-12-27 |
| tursodatabase/turso | [#14340](https://github.com/tursodatabase/turso/issues/14340) | The WAL header's magic number and format version are not checked | 2026-12-27 |
| tursodatabase/turso | [#14338](https://github.com/tursodatabase/turso/issues/14338) | CDC: UPDATE or DELETE with a constant-false WHERE panics with "cursor id 0 is None" | 2026-12-27 |
| tursodatabase/turso | [#14337](https://github.com/tursodatabase/turso/issues/14337) | Writes return Ok but are lost while a pragma table-valued function is paused on the same connection | 2026-12-27 |
| tursodatabase/turso | [#14336](https://github.com/tursodatabase/turso/issues/14336) | An interrupted DROP TABLE, CREATE VIEW, ANALYZE or CREATE SEQUENCE leaves the connection with the wrong schema | 2026-12-27 |
| tursodatabase/turso | [#14333](https://github.com/tursodatabase/turso/issues/14333) | `Connection::checkpoint(Truncate)` releases its locks after a failed I/O wait while the WAL truncate is still pending, and a later commit is lost | 2026-12-27 |
| tursodatabase/turso | [#14303](https://github.com/tursodatabase/turso/issues/14303) | Interrupted sync pull can make the next push overwrite a newer server row | 2026-12-25 |
| tursodatabase/turso | [#14296](https://github.com/tursodatabase/turso/issues/14296) | RIGHT and FULL JOIN can drop unmatched rows or panic when a correlated WHERE subquery uses a hash join | 2026-12-25 |
| tursodatabase/turso | [#14294](https://github.com/tursodatabase/turso/issues/14294) | MVCC: a write in a stale transaction returns `Busy` instead of `BusySnapshot`, so it waits the whole `busy_timeout` for nothing | 2026-12-25 |

<details><summary>Filter log</summary>

**BasedHardware/omi**
- #31350: title reads as proposal/question
- #31319: weak bug signal (1/4)
- #31061: weak bug signal (1/4)
- #30538: weak bug signal (0/4)
- #30501: weak bug signal (1/4)
- #30478: title reads as proposal/question
- #30404: title reads as proposal/question
- #30254: weak bug signal (0/4)

**projectdiscovery/katana**
- #2463: weak bug signal (0/4)
- #2459: weak bug signal (1/4)
- #2454: weak bug signal (1/4)
- #2445: weak bug signal (1/4)
- #2431: weak bug signal (1/4)
- #2428: 1 open PR(s) already reference it
- #2426: weak bug signal (0/4)
- #2415: weak bug signal (0/4)
- #2414: weak bug signal (0/4)

**tursodatabase/turso**
- #14356: weak bug signal (0/4)
- #14346: weak bug signal (1/4)
- #14345: weak bug signal (1/4)
- #14343: 1 open PR(s) already reference it
- #14341: weak bug signal (1/4)
- #14339: 1 open PR(s) already reference it
- #14334: weak bug signal (1/4)
- #14332: 1 open PR(s) already reference it
- #14328: weak bug signal (1/4)
- #14298: weak bug signal (0/4)
- #14297: weak bug signal (1/4)

</details>
