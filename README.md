# `rattle-jobs`

[![CI](https://github.com/danieljohnmorris/rattle-jobs/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/rattle-jobs/actions/workflows/ci.yml)
[![maraca proof](https://maraca.dev/badge/rattle_jobs.svg)](https://maraca.dev/#/seeds/rattle_jobs)
[![maraca score](https://maraca.dev/badge/rattle_jobs.svg?metric=score)](https://maraca.dev/#/seeds/rattle_jobs)
[![Docs](https://img.shields.io/badge/docs-rattle--jobs-0f766e)](https://danieljohnmorris.github.io/rattle-jobs/)
[![License](https://img.shields.io/badge/license-Apache--2.0-555)](LICENSE)

Pure-Rattle, zero-C River/Oban-style transactional background job queue (ported from `blood-jobs`).

- **AnTT-proved core (`★ full_spec`, 0 axioms, 0 holes):** `is_terminal`, `can_claim`, `next_state_on_fail`, `valid_max_attempts`, `fencing_ok`, `is_lease_expired`, `valid_fixed_backoff`, `valid_exp_backoff`, `compute_unique_key_sha256`, and `compute_unique_key`.
- **Built-in `backoff.rt`:** Fixed + Exponential + 365-day cap + deterministic full jitter.
- **Cryptographic dedup & fencing:** length-prefixed SHA-256 uniqueness keys (`rattle_tls_crypto::sha256`), priorities, scheduled execution, snooze without burning attempts, `claim_generation` fencing tokens, lease heartbeats, crash rescue (`rescue_stuck`), and periodic cron tick deduplication.
- **Pluggable storage & live adapters:** built-in zero-dep `MemoryStore`, live PostgreSQL adapter + fenced batch worker runner (`rattle_jobs_pg` on `rattle_pg` — `FOR UPDATE SKIP LOCKED`), and live SQLite adapter (`rattle_jobs_sqlite` on `rattle_sqlite` — atomic `UPDATE ... RETURNING`).

## Verify

```sh
maraca shake --brief
maraca test
maraca build
```

## License

Apache-2.0
