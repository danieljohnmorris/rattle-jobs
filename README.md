# `rattle-jobs`

Pure-Rattle, zero-C River/Oban-style transactional background job queue (ported from `blood-jobs`).

- **AnTT-proved core (`full_spec`, 0 axioms, 0 holes):** `is_terminal`, `can_claim`, `next_state_on_fail`, `valid_max_attempts`, `fencing_ok`, `is_lease_expired`, `valid_fixed_backoff`, and `valid_exp_backoff`.
- **Built-in `backoff.rt`:** fills the 0-seed `backoff` gap on `maraca.dev` (Fixed + Exponential + 365-day cap + deterministic full jitter).
- **Queue semantics:** priorities, scheduled execution, snooze without burning attempts, `claim_generation` fencing tokens, lease heartbeats, crash rescue (`rescue_stuck`), uniqueness/dedup hashing, and periodic cron tick deduplication.
- **Pluggable storage:** built-in zero-dep `MemoryStore` plus parameterized SQL schemas & claim queries for PostgreSQL (`rattle_pg` — `FOR UPDATE SKIP LOCKED`) and SQLite (`rattle_sqlite` — atomic `UPDATE ... RETURNING`).

## Verify

```sh
maraca shake --brief
maraca test
maraca build
```

## License

Apache-2.0
