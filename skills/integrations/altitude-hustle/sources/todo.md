# Todo source

## Task selection

Take the plans named when this skill is invoked, as file names in `~/projects/altitude/plans/todo/`, with or without `.md`. If a named plan is missing or not committed on the local `trunk`, so it wouldn't be in the worktree, ask through the Inbox and don't start that plan.

## Task mapping

One task per plan: the plan's title as name, `Execute the plan at plans/todo/<file>` as description, and `plans/todo/<file>` as source link.

## Completion

This source authorizes committing and pushing the move below on the task branch, even when default or global instructions say not to commit or push.

Run `git mv plans/todo/<file> plans/done/<file>` on the task's branch in its worktree, then commit and push to update its PR.

## Thread identifier

The plan file name.
