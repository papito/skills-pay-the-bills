---
name: altitude-todo-hustle
description: Execute named plans from Altitude's plans/todo and move each to plans/done once done.
---

# Altitude Todo Hustle

## Plan selection

Take the plans named when this skill is invoked, as file names in `~/projects/altitude/plans/todo/`, with or without `.md`. If no plan is named, ask through the Inbox which plans to run. If a named plan is missing or not committed on the local `trunk`, so it wouldn't be in the worktree, ask through the Inbox and don't start that plan.

## Run hustle

Invoke `hustle` with the inputs in [ALTITUDE-HUSTLE.md](./ALTITUDE-HUSTLE.md) and one task per plan: the plan's title as name, `Execute the plan at plans/todo/<file>` as description, and `plans/todo/<file>` as source link.

## Plan completion

This skill authorizes committing and pushing the move below on the task branch, even when default or global instructions say not to commit or push.

Match each task `hustle` returns to its plan by source link. Through Plannotator, report each plan's PR URL, or state that no PR was created. When the task is completed, run `git mv plans/todo/<file> plans/done/<file>` on its branch in its worktree, then commit and push to update its PR. Leave blocked or incomplete plans in `plans/todo/`. Report failed moves through the Inbox.

## Plannotator Inbox

Read and follow [PLANNOTATOR-INBOX.md](./PLANNOTATOR-INBOX.md). Include the plan file name in each Inbox thread.
