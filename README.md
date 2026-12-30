# `rattle-jobs`

[![CI](https://github.com/danieljohnmorris/rattle-jobs/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/rattle-jobs/actions/workflows/ci.yml)
[![rattle_jobs proof](https://maraca.dev/badge/rattle_jobs.svg)](https://maraca.dev/#/seeds/rattle_jobs)
[![rattle_jobs score](https://maraca.dev/badge/rattle_jobs.svg?metric=score)](https://maraca.dev/#/seeds/rattle_jobs)
[![rattle_jobs_pg proof](https://maraca.dev/badge/rattle_jobs_pg.svg)](https://maraca.dev/#/seeds/rattle_jobs_pg)
[![rattle_jobs_sqlite proof](https://maraca.dev/badge/rattle_jobs_sqlite.svg)](https://maraca.dev/#/seeds/rattle_jobs_sqlite)
[![Docs](https://img.shields.io/badge/docs-rattle--jobs-0f766e)](https://danieljohnmorris.github.io/rattle-jobs/)
[![License](https://img.shields.io/badge/license-Apache--2.0-555)](LICENSE)

Pure-Rattle, zero-C **River / Oban-style transactional background job queue** with AnTT-proved lifecycle invariants, monotonic `claim_generation` fencing tokens, built-in retry/backoff (`backoff.rt`), SHA-256 uniqueness dedup, cron tick deduplication, and PostgreSQL/SQLite adapters.

- **Documentation:** [danieljohnmorris.github.io/rattle-jobs](https://danieljohnmorris.github.io/rattle-jobs/) · [Coming from River / Oban](https://danieljohnmorris.github.io/rattle-jobs/from-river.html)
- **Registry:** `maraca add rattle_jobs` (plus `rattle_jobs_pg` for PostgreSQL `FOR UPDATE SKIP LOCKED`, `rattle_jobs_sqlite` for SQLite `UPDATE ... RETURNING`)

---

## Install

```sh
maraca add rattle_jobs
# Optional database adapters:
maraca add rattle_jobs_pg      # live PostgreSQL adapter over rattle_pg
maraca add rattle_jobs_sqlite  # pure-Rattle SQLite adapter + SQL builder
```

## Quickstart

```rust
use rattle_jobs::{BackoffPolicy, InsertOptions, MemoryStore, compute_retry_delay_ns};

let mut store = MemoryStore::new();

// Enqueue prioritized jobs (lower priority number runs first)
let mut high = InsertOptions::default();
high.priority = 1;
high.max_attempts = 5;
let inserted = store.insert("send_receipt", "{\"order_id\":42}", &high, 1_000)?;

// Claim with a lease + monotonic fencing token (`claim_generation`)
let job = store.claim_next("default", "worker-1", 30_000, 1_000).unwrap();
assert_eq!(job.id, inserted.id);

// Complete using the fencing token — stale workers are rejected with `StaleClaim`
store.complete(job.id, job.claim_generation)?;

// Built-in bounded exponential backoff with deterministic full jitter
let delay = compute_retry_delay_ns(
    BackoffPolicy::Exponential { base_ns: 1_000_000, max_ns: 60_000_000, jitter_seed: 42 },
    2,
    job.id,
)?;
```

---

## What Bugs Are Impossible by Construction

| Failure Class | Guarantee in `rattle-jobs` |
|---|---|
| **Split-Brain / Stale Worker Double-Complete** | Proved `fencing_ok`: every `complete`, `fail`, `snooze`, and `heartbeat` checks `state == Running && generation == current_generation`. |
| **Infinite Retry Loops / Overflowing Backoff** | Proved `next_state_on_fail` (strictly transitions to `Discarded` once `attempts >= max_attempts`), `valid_max_attempts`, `valid_fixed_backoff`, and `valid_exp_backoff` (capped at `MAX_BACKOFF_NS = 365 days`). |
| **Premature Claiming of Future Jobs** | Proved `can_claim`: only `Available` or due `Scheduled`/`Retryable` jobs (`scheduled_at_ns <= now_ns`) can be claimed. |
| **Snooze Burning Retry Budget** | `snooze` reschedules a job without incrementing `attempt`. |
| **Hash-Collision Dedup Bugs** | Length-prefixed SHA-256 uniqueness key (`compute_unique_key_sha256` via `rattle_tls_crypto::sha256`) over `(kind, queue, args)` prevents delimiter smuggling. |

---

## Comparison

| Capability | **`rattle-jobs`** | Go **River** | Elixir **Oban** |
|---|---|---|---|
| Transactional enqueue (`FOR UPDATE SKIP LOCKED`) | Yes (`rattle_jobs_pg` on `rattle_pg`) | Yes (`pgx`) | Yes (`Ecto`) |
| Embedded / zero-dep deterministic testing | `MemoryStore` + `SimRuntime` | Test helpers | Inline / Manual |
| Monotonic `claim_generation` fencing tokens | **Proved in AnTT (`★ full_spec`)** | Attempt checks | State checks |
| Built-in capped exponential backoff + jitter | Yes (`backoff.rt`, proved bounds) | Yes | Yes |
| Cron tick deduplication | Yes (`(name, fire_at_ns)`) | Periodic jobs | Cron plugin |
| Formal machine-checked FSM proofs | **Yes (`100 A+`, 0 axioms, 0 holes)** | No | No |

---

## Verify Locally

```sh
maraca shake --brief
maraca test
maraca build
```

## License

Apache-2.0
