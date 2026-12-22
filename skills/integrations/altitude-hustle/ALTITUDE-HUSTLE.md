# Altitude setup for hustle

## Hustle inputs

- **Repository** — `~/projects/altitude`, base branch `trunk`, worktree folder `~/projects/worktrees/altitude`.
- **Repository instructions** — the [Worktree dev setup](#worktree-dev-setup) and [Tests](#tests) sections, and that UI playgrounds follow Altitude's standalone `*-playground.html` examples under `plans/`.
- **Integration suite** — `make test`.

## Worktree dev setup

In each worktree root, copy `application-dev.conf.example` to the gitignored `application-dev.conf` if it is missing. In an existing config, preserve unrelated settings. Set these keys, replacing each existing value and substituting the chosen port number.

```properties
db.engine=sqlite
dev.user=claude
dev.password=password
server.port=<port>
```

The coordinator assigns each worktree a distinct, randomly chosen unused localhost TCP port other than 8081, which the controller tests use. Reuse a worktree's assigned port if it is still free or serving that worktree. If the port is taken when starting the instance, choose another.

When a task needs a running instance, start it from the worktree with `ALTITUDE_HOST=localhost make run` and use a separate data directory. Never point an instance at PostgreSQL: the database is shared, so keep data in the worktree's SQLite database. Set or clear inherited `ALTITUDE_PORT`, `ALTITUDE_DATA_DIR`, and `ALTITUDE_DB_*` overrides so the process uses that worktree's settings. On first run, complete Setup with the configured dev credentials. Altitude then signs in automatically in dev mode.

## Tests

Tasks run at the same time, so workers run only tests that share nothing with another worktree:

- `make test-sqlite`, `make test-unit`, `make test-js`, `make test-focused-sqlite`, and `make test-focused-unit`.
- `make test-focused-controllers`. Controller tests serve on port 8081, so run them only while it is free; if it is taken, wait for that run to end and retry.

Run no other target, even when Altitude's instructions, `execute-with-flow`, or a review call for one. `make test`, `test-with-slow`, `test-focused`, `test-psql`, `test-focused-psql`, and `test-db` use the shared PostgreSQL database, and `test-controllers` holds port 8081 for minutes. The only exception is `make test` in hustle's integration check, which runs after every task is done. Report which targets ran with each task's results.
