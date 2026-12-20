---
name: altitude-trello-hustle
description: Process Claude-labeled cards from Doing on the Altitude Trello board.
---

# Altitude Trello Hustle

## Card selection

Use the installed Trello integration to read the [Altitude board](https://trello.com/b/mWAZN7qo/altitude). Find the open `Doing` and `Done` lists and retain their IDs. If either list has no unique match, ask through the Inbox before processing cards. From `Doing` only, select the first three open cards in list order with the exact `Claude` label, or all matches if there are fewer. Read each selected card's full description and retain its title, URL, and full Trello card ID.

## Process cards

1. For each selected card, create a worktree at `~/projects/worktrees/altitude/<card-id>` from the local `trunk` of `~/projects/altitude`, on branch `trello/<card-id>`. Reuse an existing worktree only after verifying it belongs to the Altitude repository and is on that card's branch. Preserve existing work, and report conflicting paths or branches through the Inbox. Read Altitude's repository instructions inside each worktree and [configure its dev instance](#worktree-dev-setup) before working on the card.
2. Use the card description to determine its explicit goal and scope. Accept `Plan`, `Plan and execute`, or `Playground`. If the goal is missing, contradictory, or unclear, ask through the Inbox before acting on it. Handle cards independently. The coordinator owns the batch and the user conversation, and any workers return decisions, blockers, and results to the coordinator with the card URL.
3. Report each card's status through Plannotator along with its worktree path and any plan, playground, or implementation results. Leave worktrees available for the user and [move completed cards to `Done`](#trello-completion).

## Worktree dev setup

In each worktree root, copy `application-dev.conf.example` to the gitignored `application-dev.conf` if it is missing. In an existing config, preserve unrelated settings. Set these keys, replacing each existing value and substituting the chosen port number.

```properties
dev.user=claude
dev.password=password
server.port=<port>
```

The coordinator assigns each worktree a distinct, randomly chosen unused localhost TCP port. Reuse a worktree's assigned port if it is still free or serving that worktree. If the port is taken when starting the instance, choose another.

When a card needs a running instance, start it from the worktree with `ALTITUDE_HOST=localhost make run` and use a separate data directory and database. The example selects PostgreSQL, so configure a separate database URL or use SQLite for worktree-local data. Set or clear inherited `ALTITUDE_PORT`, `ALTITUDE_DATA_DIR`, and `ALTITUDE_DB_*` overrides so the process uses that worktree's settings. On first run, complete Setup with the configured dev credentials. Altitude then signs in automatically in dev mode.

## Plan

Use `grill-me-fast` in the worktree to save a ready-to-execute plan under `plans/`. Start it with the card's objective and organize implementation tasks into named groups. Record the recommended answers, assumptions, and proposed glossary updates in the plan. Send architectural decisions to the Inbox. The plan is the deliverable.

## Plan and execute

Create the plan as above, then invoke `execute-with-flow` in the same worktree with that exact plan. The card's explicit goal authorizes the transition to execution. Apply the following resolved preferences in memory for this run. This overrides Flow's preference setup and persistence rules. Skip preference prompts and confirmation, and skip reading, creating, or updating `flow.yaml` throughout the run.

```yaml
execution:
  mode: hotshot
  commit: after_each_group
  reviews:
    after_each_group: false
    entire_plan: true
    skill: self-review
```

Keep the plan created in this run in place as baseline material for execution. Commit only changes made while executing the plan. If an independent reviewer is unavailable, run `self-review` in the executing agent and report who performed the review. If the skill itself is unavailable, report the blocker through the Inbox. Route required execution decisions through the Inbox, including how to handle any unrelated pre-existing worktree changes.

### Publish the GitHub pull request

After execution, checks, reviews, and commits are complete, check the card branch's commits and diff against GitHub's `trunk` for unrelated changes. Push the card branch to the Altitude GitHub remote and open a pull request targeting `trunk`. If an open PR already exists for the same head and base, update it.

Use a short title that describes the card's goal. Include these sections in the PR body in order.

- **Goal** — A short description of what the change accomplishes.
- **Trello card** — A link to the source card.
- **Plan** — The full Markdown from the saved `plans/` file, copied verbatim so it renders in the PR body.

When using `gh`, pass the body with `--body-file`.

#### Check for merge conflicts

After opening or updating the PR, check GitHub for merge conflicts. If GitHub is still calculating, retry the check and report a blocker if the result remains unknown. If there are conflicts, fetch the current PR base and attempt a merge into the card branch while preserving existing work. Resolve conflicts when the intended combined behavior is clear. Run affected checks before committing and pushing the resolution, then confirm on GitHub that the conflicts are gone.

If the resolution is unclear or risky, abort any in-progress merge from this attempt and leave the PR open. Add a warning at the top of its description, before **Goal**, naming the affected files and explaining why the conflict needs human review. Remove the warning once GitHub confirms the PR has no merge conflicts.

Report the PR URL through Plannotator and send any publishing blockers to the Inbox.

## Playground

Create only a runnable playground for the purpose described on the card. For a UI playground, follow Altitude's standalone `*-playground.html` examples under `plans/`. If the purpose is vague, clarify it through the Inbox before building. Verify that the playground opens or runs, then give the user its path and how to try it.

## Trello completion

Use the saved `Done` list ID to move each completed card. Completion means the plan has been delivered for `Plan`, the PR has been opened or updated, confirmed free of merge conflicts, and reported for `Plan and execute`, or the runnable playground has been verified and delivered for `Playground`. Leave blocked or incomplete cards in their current list. Report failed moves through the Inbox.

## Plannotator Inbox

Always use the plannotator_inbox tool for communication
that requires my input.

- Send all clarification questions to my Plannotator Inbox.
- Send architectural decisions and blockers to my Inbox.
- Never use AskUserQuestion.
- Never ask questions directly in the terminal.
- Include relevant context, available options, and your
  recommended approach.
- Group related questions into a single message.
- Continue working on independent tasks while awaiting
  my response.
- Do not proceed with decisions that require my answer.
- When I reply, incorporate my feedback and resume work
  automatically.
- If Plannotator is unavailable, explicitly report the
  connection failure.

Apply these communication rules to `grill-me-fast`, `execute-with-flow`, and its reviews. Include the card title and URL in each Inbox thread so a reply can resume the correct worktree. Keep any affected decision pending if the Inbox connection fails.
