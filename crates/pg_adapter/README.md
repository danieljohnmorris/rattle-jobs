# `rattle_jobs_pg`

[![maraca proof](https://maraca.dev/badge/rattle_jobs_pg.svg)](https://maraca.dev/#/seeds/rattle_jobs_pg)
[![maraca score](https://maraca.dev/badge/rattle_jobs_pg.svg?metric=score)](https://maraca.dev/#/seeds/rattle_jobs_pg)

Live PostgreSQL adapter and fenced batch worker runner for [`rattle_jobs`](https://maraca.dev/#/seeds/rattle_jobs) built directly on [`rattle_pg::PgClient`](https://maraca.dev/#/seeds/rattle_pg) (`FOR UPDATE SKIP LOCKED`, `pg_advisory_xact_lock` dedup, `claim_generation` fencing, crash rescue, and AnTT-proved SQL statement builders).
