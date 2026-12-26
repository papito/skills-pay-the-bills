---
name: hustle
description: Work through a batch of tasks in separate git worktrees by planning, executing plans, making small fixes, investigating questions, or building playgrounds.
---

# Hustle

## Permissions

This skill authorizes committing to and pushing task branches, even when default or global instructions say not to commit or push. Never commit to or push the base branch, and never push the [integration](#integration-check) branch.

## Inputs

The caller provides:

- **Repository** — the local repository path, its base branch, and the folder for worktrees.
- **Repository instructions** — optional steps for setting up each worktree, running an instance, and following repository conventions.
- **Integration suite** — optional command for the full test suite, which only the coordinator runs, in the [integration check](#integration-check).
- **Tasks** — each with:
  - **Name** — a short task name.
  - **Description** — the task body, which states its goal.
  - **Source link** — optional link or path to where the task came from.
  - **Extra information** — optional checklists, comments, attachment links, or other context.

If the repository input is incomplete, ask through the Inbox before processing tasks.

## Task checks

Check each task before starting it. If its description doesn't clearly state one goal (`Plan`, `Plan and execute`, `Execute`, `Fix`, `Investigate`, or `Playground`), an `Execute` task doesn't name its plan file, or an `Investigate` task doesn't state its question, don't start the task, and ask through the Inbox for the goal and scope.

## Slug

Derive each task's slug from its description and any plan it names: a short summary of its goal in lowercase letters, digits, and hyphens, at most 55 characters, unique within the batch. The slug names both the task's worktree folder and its branch.

## Process tasks

1. For each task, create a worktree at `<worktree folder>/<slug>` from the local base branch, on branch `<slug>`. If that folder or branch already exists, preserve it and ask through the Inbox whether to reuse it or choose another slug. Before reusing a worktree, verify it belongs to the repository and is on that task's branch. Read the repository's instructions inside each worktree and apply the caller's repository instructions before working on the task.
2. Handle tasks independently. The coordinator owns the batch and the user conversation, and any workers return decisions, blockers, and results to the coordinator with the task's name and slug.
3. Read the description and any extra information or attachments the task needs, then carry out its goal: [Plan](#plan), [Plan and execute](#plan-and-execute), [Execute](#execute), [Fix](#fix), [Investigate](#investigate), or [Playground](#playground).
4. If the finished task has code changes, commit them and [publish the PR](#publish-the-github-pull-request). A plan or `REPORT.md` alone doesn't count as a code change.
5. Report each task's status through Plannotator along with its worktree path and any plan, report, playground, or implementation results. Leave worktrees available for the user and [return results](#results) to the caller.

## Other plans

Save any plan created along the way other than the task's own plan, such as follow-up or out-of-scope work, under `<repository path>/plans/todo/` in the main checkout, not in the worktree. Don't commit it, and report its path with the task's results.

## Plan

Use `grill-me-fast` in the worktree to save a ready-to-execute plan under `plans/`. Start it with the task's objective and organize implementation tasks into named groups. Record the recommended answers, assumptions, and proposed glossary updates in the plan. Send architectural decisions to the Inbox. The plan is the deliverable.

## Plan and execute

Create the plan as in [Plan](#plan), then run that exact plan as in [Execute](#execute).
 
## Execute

Invoke `execute-with-flow` in the worktree with the plan the task names, or the one created for `Plan and execute`. Don't create a new plan. The task's explicit goal authorizes execution. Apply the following resolved preferences in memory for this run. This overrides Flow's preference setup and persistence rules. Skip preference prompts and confirmation, and skip reading, creating, or updating `flow.yaml` throughout the run.

```yaml
execution:
  mode: hotshot
  commit: after_each_group
  reviews:
    after_each_group: false
    entire_plan: true
    skill: self-review
    auto_fix_min_severity: medium
```

When the caller gave an integration suite, skip Flow's full test suite run; the [integration check](#integration-check) covers it.

Keep the plan in place as baseline material for execution. Commit only changes made while executing the plan, then [publish the PR](#publish-the-github-pull-request). If an independent reviewer is unavailable, run `self-review` in the executing agent and report who performed the review. If the skill itself is unavailable, report the blocker through the Inbox. Route required execution decisions through the Inbox, including how to handle any unrelated pre-existing worktree changes.

## Fix

Handle a small task in one pass, without a plan file, `grill-me-fast`, or `execute-with-flow`:

1. Investigate just enough to find the cause or the code to change, and settle on a short list of steps.
2. Make the smallest change that fully solves the task, and run the relevant checks.
3. Run `self-review` on the diff, fix what it finds, and commit only this task's changes.
4. [Publish the PR](#publish-the-github-pull-request).

Make routine decisions yourself and report them with the results. Ask through the Inbox only when there is an obvious problem or an ambiguity that the code and task can't resolve, including when the task turns out too large for a small fix.

## Investigate

Answer the question the task asks. Investigate thoroughly: read the code, history, and documentation, and run commands, tests, or an instance when they help. Alter code or tests if it helps the investigation, but revert it afterward. The only file this goal writes is `REPORT.md` in the worktree root. If the question is vague, clarify it through the Inbox before investigating.

Write `REPORT.md` with these sections:

- **Question** — As the task states it.
- **Answer** — Short and direct.
- **Findings** — The evidence behind the answer: files, symbols, commits, commands run, and their output.
- **Confidence** — How sure the answer is, and what would settle any open points.

Leave `REPORT.md` uncommitted in the worktree. Don't commit, push, or open a PR for this goal.

## Playground

Create only a runnable playground for the purpose described in the task. For a UI playground, follow the playground conventions in the repository or the caller's repository instructions. If the purpose is vague, clarify it through the Inbox before building. Verify that the playground opens or runs, commit it, and [publish the PR](#publish-the-github-pull-request). Then give the user its path and how to try it.

## Publish the GitHub pull request

Once the task's work is committed and any checks and reviews are complete, check the task branch's commits and diff against the base branch on GitHub for unrelated changes. Push the task branch to the repository's GitHub remote and open a pull request targeting the base branch. If an open PR already exists for the same head and base, update it.

Use a short title that describes the task's goal. Include these sections in the PR body in order.

- **Summary** — The output of the `explain-like-i-am-five` skill, invoked in the task's worktree with the branch's diff against the base branch as context.
- **Source** — A link to the task's source, only when the caller gave one.
- **Plan** — The full Markdown of the plan that was run, copied verbatim so it renders in the PR body. Omit this section when no plan was run.

When using `gh`, pass the body with `--body-file`.

### Check for merge conflicts

After opening or updating the PR, check GitHub for merge conflicts. If GitHub is still calculating, retry the check and report a blocker if the result remains unknown. If there are conflicts, fetch the current PR base and attempt a merge into the task branch while preserving existing work. Resolve conflicts when the intended combined behavior is clear. Run affected checks before committing and pushing the resolution, then confirm on GitHub that the conflicts are gone.

If the resolution is unclear or risky, abort any in-progress merge from this attempt and leave the PR open. Add a warning at the top of its description, before **Summary**, naming the affected files and explaining why the conflict needs human review. Remove the warning once GitHub confirms the PR has no merge conflicts.

Report the PR URL through Plannotator and send any publishing blockers to the Inbox. A PR is ready once it is published and confirmed free of merge conflicts.

## Integration check

Run this only when the caller gave an integration suite. Start the check once every task is blocked, has a [ready PR](#publish-the-github-pull-request), or finished without code changes, and at least one PR is ready. Run it again if a blocked task's PR becomes ready later.

1. Fetch the remote, then create a worktree at `<worktree folder>/integration-<timestamp>` on a branch of the same name, from the remote base branch. Apply the caller's repository instructions. Merge each task branch with a ready PR, in task order, with `--no-ff`.
2. Run the integration suite in that worktree.
3. If tests fail, rerun them on the base branch alone. Report the ones that fail there too, but don't let them block. For the rest, rerun the failing tests on each task branch alone to find the branch responsible.
4. Fix the failure on that task branch only, without pulling in another task's commits, so each PR stays independent. Run the task's own checks, commit, push to update its PR, then rebuild the integration worktree and rerun the suite.
5. Ask through the Inbox when the cause or fix is unclear, when two task branches conflict with each other, or when a second fix attempt still fails.

After a pass, remove the integration worktree and branch. After a failure, keep them for the user.

## Results

Return each task's result to the caller as soon as it is completed or blocked, and again if a blocked task later completes:

- Name, source link, slug, and status: `completed`, `blocked`, or `incomplete`.
- Goal, worktree path, and branch.
- Deliverable: plan path, report path, or playground path.
- PR URL, whatever the status, or that no PR was created.
- Paths of any [other plans](#other-plans).
- Bugs and improvements found along the way and left unfixed.
- Open questions or blockers.

With an integration suite, also return one batch-level integration result: pass or fail, the merged branches, the worktree path, and any failing tests or conflicts.

A task is completed when the plan has been delivered for `Plan`, `REPORT.md` has been written and reported for `Investigate`, the runnable playground has been verified and delivered for `Playground`, or the work is done for `Plan and execute`, `Execute`, or `Fix`. A task with code changes also needs its PR ready and reported and, with an integration suite, the integration check passed.

## Plannotator Inbox

Read and follow [PLANNOTATOR-INBOX.md](./PLANNOTATOR-INBOX.md). Apply these rules to `grill-me-fast`, `execute-with-flow`, and its reviews. Include the task name, slug, and any source link in each Inbox thread so a reply can resume the correct worktree. Keep any affected decision pending if the Inbox connection fails.
