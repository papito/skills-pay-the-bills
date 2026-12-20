---
name: altitude-trello-hustle
description: Process Claude-labeled cards from Doing on the Altitude Trello board.
---

# Altitude Trello Hustle

## Card selection

Use the installed Trello integration to read the [Altitude board](https://trello.com/b/mWAZN7qo/altitude). Find the open `Doing` and `Done` lists and retain their IDs. If either list has no unique match, ask through the Inbox before processing cards. From `Doing` only, select up to three open cards in list order with the exact `Claude` label, or all matches if there are fewer. Read each selected card's full description, checklists, comments, and attachment links, and retain its title, URL, and full Trello card ID.

## Run hustle

Invoke `hustle` with:

- **Repository** — `~/projects/altitude`, base branch `trunk`, worktree folder `~/projects/worktrees/altitude`.
- **Repository instructions** — the [Worktree dev setup](#worktree-dev-setup) and [Tests](#tests) sections, and that UI playgrounds follow Altitude's standalone `*-playground.html` examples under `plans/`.
- **Integration suite** — `make test`.
- **Tasks** — one per selected card: the title as name, the description, the card URL as source link, and the checklists, comments, and attachment links as extra information.

## Worktree dev setup

In each worktree root, copy `application-dev.conf.example` to the gitignored `application-dev.conf` if it is missing. In an existing config, preserve unrelated settings. Set these keys, replacing each existing value and substituting the chosen port number.

```properties
db.engine=sqlite
dev.user=claude
dev.password=password
server.port=<port>
```

The coordinator assigns each worktree a distinct, randomly chosen unused localhost TCP port. Reuse a worktree's assigned port if it is still free or serving that worktree. If the port is taken when starting the instance, choose another.

When a task needs a running instance, start it from the worktree with `ALTITUDE_HOST=localhost make run` and use a separate data directory. Never point an instance at PostgreSQL: the database is shared, so keep data in the worktree's SQLite database. Set or clear inherited `ALTITUDE_PORT`, `ALTITUDE_DATA_DIR`, and `ALTITUDE_DB_*` overrides so the process uses that worktree's settings. On first run, complete Setup with the configured dev credentials. Altitude then signs in automatically in dev mode.

## Tests

The PostgreSQL database is shared, so tasks can't use it at the same time. Run only the SQLite suite: `make test-sqlite`, or `make test-focused-sqlite` for focused tests. Never run `make test`, `test-with-slow`, `test-focused`, `test-psql`, `test-focused-psql`, or `test-db`, even when Altitude's instructions, `execute-with-flow`, or a review call for them. The only exception is `make test` in hustle's integration check, which runs after every task is done, so nothing else uses PostgreSQL. Report which suite ran with each task's results.

## Trello completion

When `hustle` returns a task as completed, match it to its card by source link and use the saved `Done` list ID to move that card. Leave blocked or incomplete cards in their current list. Report failed moves through the Inbox.

## Plannotator Inbox

Read and follow [PLANNOTATOR-INBOX.md](./PLANNOTATOR-INBOX.md). Include the card title and URL in each Inbox thread.
