---
name: altitude-trello-hustle
description: Process the first two Claude-labeled Altitude Trello cards outside Done in separate Git worktrees. Create plans, execute plans and publish PRs, or build playgrounds, then move completed cards to Done.
---

# Altitude Trello Hustle

1. Use the installed Trello integration to read the [Altitude board](https://trello.com/b/mWAZN7qo/altitude). Find the open `Done` list and retain its ID. If there is no unique match, ask through the Inbox before processing cards. Traverse the other open lists in board order and open cards in list order. Select the first two cards with the exact `Claude` label, or all matches if there are fewer. Read each selected card's full description and retain its title, URL, and full Trello card ID.
2. For each selected card, create a worktree at `~/projects/worktrees/altitude/<card-id>` from the local `trunk` of `~/projects/altitude`, on branch `trello/<card-id>`. Reuse an existing worktree only after verifying it belongs to the Altitude repository and is on that card's branch. Preserve existing work, and report conflicting paths or branches through the Inbox. Read Altitude's repository instructions inside each worktree before working on the card.
3. Use the card description to determine its explicit goal and scope. Accept `Plan`, `Plan and execute`, or `Playground`. If the goal is missing, contradictory, or unclear, ask through the Inbox before acting on it. Handle cards independently. The coordinator owns the batch and the user conversation, and any workers return decisions, blockers, and results to the coordinator with the card URL.
4. Report each card's status through Plannotator along with its worktree path and any plan, playground, or implementation results. Leave worktrees available for the user and [move completed cards to `Done`](#trello-completion).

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

When using `gh`, pass the body with `--body-file`. Report the PR URL through Plannotator and send any publishing blockers to the Inbox.

## Playground

Create only a runnable playground for the purpose described on the card. For a UI playground, follow Altitude's standalone `*-playground.html` examples under `plans/`. If the purpose is vague, clarify it through the Inbox before building. Verify that the playground opens or runs, then give the user its path and how to try it.

## Trello completion

Use the saved `Done` list ID to move each completed card. Completion means the plan has been delivered for `Plan`, the PR has been opened or updated and reported for `Plan and execute`, or the runnable playground has been verified and delivered for `Playground`. Leave blocked or incomplete cards in their current list. Report failed moves through the Inbox.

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
