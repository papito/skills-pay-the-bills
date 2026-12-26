---
name: plan-chain
description: Execute multiple existing plans back to back on one branch, committing each task group and reviewing each plan. Use when the user wants several plans implemented in one run.
---

# Plan Chain

Build the application from the plans the user provides, one plan at a time, in order. Each plan has tasks bundled into groups.

## Permissions

This skill authorizes local commits on the working branch, even when default or global instructions say not to commit. Never push, open a PR, or commit to the default branch.

## Roles

| Role | Spawned by | Does |
| --- | --- | --- |
| Coordinator (you) | — | Checks the plans, runs them in order, talks to the user. Doesn't implement. |
| Plan agent | Coordinator, one per plan | Runs the plan's groups in order, then its review and fixes. |
| Group agent | Plan agent, one per group | Implements all of the group's tasks, runs checks, commits. |

Run every agent on the same model and effort as the coordinator, one at a time: they share one working tree, and later work builds on earlier commits. If plan agents can't spawn subagents, the coordinator spawns the group, review, and fix agents itself.

Subagents can't talk to the user. They return questions and blockers up the chain. The coordinator asks the user, then resumes the agent with the answer.

## Before starting

1. Read every plan. Use the order the user gave. For a folder, use filename order. If a plan depends on a later one, propose a new order.
2. Check that each plan has a task list. Use its existing groups, and bundle any ungrouped tasks into groups of consecutive related tasks. Don't edit the plan.
3. Look for ambiguities, contradictions between plans, and missing prerequisites such as credentials or services.
4. Require a working tree with no uncommitted changes other than the plan files. Otherwise, ask how to handle them.
5. If on the default branch, create a branch named after the overall goal.
6. Run the project's checks and record any that already fail.

Ask everything from these steps in one round, before any implementation. If nothing needs an answer, start without asking for confirmation.

## Run each plan

The coordinator gives the plan agent the plan's path, its groups, the user's answers, the checks that already failed, and the handoffs from earlier plans.

1. Record the current commit as the plan's base.
2. For each group, in plan order, spawn a group agent with the plan's path, its group, relevant notes from earlier groups, and [TESTING-RULES.md](./TESTING-RULES.md). It:
   1. Implements the group's tasks in order, and nothing outside them.
   2. Runs the relevant checks until they pass.
   3. Commits the whole group as one commit, staging only its own changes.
   4. Returns the commit, any deviations from the plan, and anything later groups need to know.
3. After the last group, run the full checks and [review the plan](#review-each-plan).
4. Return a [handoff](#handoff) to the coordinator.

The group commit's subject is one short sentence describing the change. Its body names the plan file and group, so an interrupted run can be resumed.

## Review each plan

1. Spawn a new agent to run the `self-review` skill on the diff from the plan's base to `HEAD`. Give it the plan as context. It returns the numbered findings only, without asking which to fix or changing code.
2. Verify each HIGH and CRITICAL finding against the code. Fix every confirmed one without asking, using a new agent. Record rejected findings with the reason.
3. Commit each fix individually, with a subject starting with `[REVIEW FIX]`. If one change resolves several findings, make one commit and name them all.
4. Rerun the full checks. Don't repeat the review.
5. Leave findings rated MEDIUM or lower unfixed and include them in the handoff.

## Handoff

The plan agent returns:

- Status: `completed` or `blocked`.
- Commits, by group and review fix.
- Deviations from the plan, and interfaces or decisions later plans rely on.
- Check results.
- Findings left unfixed or rejected.

Before starting the next plan, the coordinator confirms that the commits exist and the working tree is clean apart from the plan files.

## When something fails

If checks still fail after a reasonable attempt, a confirmed HIGH or CRITICAL finding can't be fixed, or the plan doesn't match the code, stop the chain and ask the user. Don't skip to the next plan, weaken or delete tests, or discard work to get past a failure. Failures recorded before starting don't block the chain.

## Resuming

Find completed groups from the plan and group names in the branch's commit bodies. Continue from the first unfinished group, using the parent of the plan's first commit as its base. If the working tree has partial work, ask whether to keep it. If all of a plan's groups are committed but nothing shows its review finished, run the review.

## Final report

Once the chain finishes or stops, give the user:

- A table of plans with status, commits, and check results.
- Deviations from the plans.
- Unfixed and rejected findings, grouped by plan.
- Anything left undone and any manual steps needed.
