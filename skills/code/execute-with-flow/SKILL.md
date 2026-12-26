---
name: execute-with-flow
description: Execute an already-created plan, with multiple interactivity modes
---

<what-to-do>

## General
Implement the plan the user provided or referenced, using its task list. If it is unclear which plan to use, or the plan has no task list, ask before starting.

Terms: a **task** is one item from the plan's task list; a **group** is a bundle of related tasks that is reviewed and committed as a unit (see "Groups"); an **edit** is one unit of change presented to the user in Flow mode.

The three modes set the level of user interaction:

| | Hotshot | Cautious | Flow |
| --- | --- | --- | --- |
| Interaction | None after setup, except ambiguities, checks that keep failing, or review findings under `ask` | Approves each completed task and any review fixes | Works through each edit with the agent |
| Implements a task | One subagent per task | One subagent per task | Parent (see "Flow mode") |
| Review findings | Fix those at or above the minimum severity and report the rest; under `ask`, same as Cautious | User selects which to fix | Same as Cautious |
| Applies review fixes | New subagent, given the findings and the reviewed diff | Same as Hotshot | Parent, directly (see "Review fixes") |
| Task approval | None | Present the completed task and wait for approval | None; summarize how acceptance criteria were met and report check results |
| Cleanup pass | New subagent applies it | New subagent applies it; present the result and wait for approval | Parent, through the edit loop |
| Review-fix approval | None | Present the fixes and wait for approval before committing | None beyond selecting the findings |

The parent coordinates user interaction, task sequencing, and commits. Implementation subagents use the same model (and effort, if possible) and cannot talk to the user: when questions or ambiguities arise, the subagent stops and returns them to the parent, which asks the user and resumes it with the answers. In Flow mode the user can switch to Cautious or Hotshot from the edit menu (see "Switching mode mid-run").

Check delegation availability during setup. If subagents are unavailable or not permitted, explain this once and have the parent perform implementation and fixes under the same mode's interaction rules. For enabled reviews, resolve the fallback under "Code reviews".

## User questions

Use these rules for setup, review selections, task approvals, and edit checkpoints:

- Use an available structured question tool when its permitted uses and supported choices fit the question. Follow the harness's restrictions on tool use, modes, and waiting; do not assume a tool exists from its name or switch harness modes just to enable it.
- Supply explicit option labels and short descriptions. Respect question and option limits: split independent questions, use a secondary menu, or fall back to numbered text. Keep every choice reachable; do not truncate the edit menu, review findings, or preference choices. A free-text "Other" option does not make a choice reachable.
- When a structured tool does not fit, is unavailable, or fails to collect an answer, present the content, the question, and numbered options in the final message and end the turn for the user's response. Accept option numbers, labels, or an unambiguous free-text answer.
- For a required choice, a displayed prompt, preselected option, timeout, cancellation, or empty tool response is not an answer or approval. Keep it unresolved; use the text fallback if the tool cannot collect the required response. With an asynchronous question, wait for the actual reply before dependent work.

## Before starting

1. Identify the project's version control system (VCS), if any, and its available tools. A repository with no commits still counts.
2. Resolve the groups (below).
3. Resolve execution preferences (below).
4. If a VCS is present, the working copy has pre-existing changes, and the effective commit policy is not `never`, ask how to handle them, offering only strategies the tools support: set them aside until the plan is done; commit them first; leave them in place and commit only plan changes.
5. Take the starting snapshot.

## Groups

A group is a run of consecutive tasks in plan order. Use the groups the plan's task list defines, such as tasks under a shared heading. If any tasks are ungrouped, propose a grouping for them during setup: bundle related tasks into units that can each be reviewed and merged on their own (a single-task group is fine), then wait for the user to confirm or adjust it. The grouping applies to this run; do not reorder tasks or edit the plan to record it.

## Execution preferences

Preferences live in `flow.yaml` at the root of the project the user is working on (the VCS working-copy root when appropriate). Load that file, not the example in the skill folder; leave its ignore configuration to the user.

| YAML field | Allowed values | Question when unresolved |
| --- | --- | --- |
| `execution.mode` | `hotshot`, `cautious`, `flow` | Which mode (choose one): Hotshot, no interaction after setup; Cautious, approve each completed task; Flow, work through each edit together |
| `execution.commit` | `never`, `after_each_group`, `after_all_tasks` | When to commit (choose one): never; after each group and its review, if any; after all tasks and the final review, if any |
| `execution.reviews.after_each_group` | `true`, `false` | Review after each group? Yes / No |
| `execution.reviews.entire_plan` | `true`, `false` | Review the entire plan after all tasks? Yes / No |
| `execution.reviews.skill` | Name of a code review skill available in this session | Which review skill (choose one): the available code review skills, `self-review` first when available |
| `execution.reviews.auto_fix_min_severity` | `ask`, `nit`, `low`, `medium`, `high`, `critical` | Lowest finding severity Hotshot fixes automatically (choose one): Ask, halt until you decide what to fix; Nit, fix all; Low; Medium; High; Critical, fix only critical |

When both review flags are unresolved, adapt the question to the available UI:

- Multiple selection: "After each group" and "After the entire plan". Explain that submitting neither disables reviews; distinguish a submitted empty selection from a missing response. If the tool cannot distinguish them, use another presentation.
- Single selection with room for four options: "No reviews" (`false`, `false`), "After each group" (`true`, `false`), "Entire plan" (`false`, `true`), or "Both" (`true`, `true`), in field order from the table.
- Otherwise use the two Yes/No questions in the table. If one flag is already resolved, ask only for the other.

Offer all six minimum-severity choices. If the tool cannot fit them, offer "Ask", "Nit", "Low", and "Medium or higher", then for the last ask "Medium", "High", or "Critical" in a follow-up.

Resolution:

1. Read the file; if absent, treat every field as missing. Missing, null, or unsupported values are unresolved; `false` is a valid review value. Saved values are candidates until accepted for this run. Explicit preferences from the current conversation override saved values.
2. If the file supplied valid, applicable values not overridden by the conversation, show a compact summary of them and any conversation overrides, marking missing values as unresolved. Defer the review skill to step 3. State disabled reviews explicitly. Offer "Use these settings" or "Change settings" and wait; skip this question if no saved candidates remain in the summary. Using the settings accepts only the values shown. For changes, ask which settings to change unless already specified; keep the other displayed values and reopen only the selected fields. If the user rejects all saved settings, reopen all applicable saved fields. Preserve explicit conversation preferences unless the user changes them.
3. Ask only for unresolved applicable fields using "User questions" and the preference questions above, and wait. Never use the example's values or rejected saved values as defaults, and do not ask for confirmation again after collecting answers. Ask the review-skill and minimum-severity questions in a separate round after both review flags are resolved, never in the same batch as the review-timing questions. Offer a retained valid saved review skill for acceptance or replacement in that round; skip the question if the user already chose an available skill in this conversation.
4. Save all resolved preferences to the same `flow.yaml` before implementation starts, creating it if needed. Preserve values of inapplicable fields, unrelated keys, and comments where possible, but remove the obsolete `execution.reviews.after_each_task` key, which is never read. If the existing YAML cannot be parsed, resolve that first.
5. If the user changes preferences later, update the file and use the new values from then on.

Setup is complete only when the groups are settled, all applicable preferences are resolved and saved, and any required fallback choices are answered. Do not begin implementation before then; Hotshot's lack of interaction starts after setup.

Applicability:
- `execution.commit` applies only when a VCS is present. Without one, explain that commits are unavailable, use `never` as the effective policy, skip resolving or confirming the field, and continue implementation, snapshots, and reviews without initializing a repository. "Commit policy" below means the effective policy.
- The review flags are independent; both `false` disables reviews. `execution.reviews.skill` applies only when at least one review flag is `true` and a code review skill is available. Otherwise do not ask for, confirm, or require it, even if missing; leave any saved value in place.
- `execution.reviews.auto_fix_min_severity` applies only when `execution.mode` is `hotshot` and `execution.reviews.skill` applies; otherwise treat it like an inapplicable review skill.
- If reviews are enabled but no code review skill is available, warn the user and skip reviews for this run, keeping the resolved flags.

## Snapshots

Snapshots record project file state independently of commits and must work without a repository or revision. Take one at the start, after implementing each task, and again whenever changes are modified afterwards (cleanup pass, review fixes, user-requested changes); the latest replaces the earlier one at the same point. Use VCS snapshot facilities when available, otherwise temporary copies outside the project. Capture current contents, including pre-existing edits and relevant untracked files, with paths, binary contents, and metadata; exclude VCS metadata and unrelated generated files. Never disturb working files, staging state, or repository history.

- A task's changes: diff the previous task's latest snapshot (or the starting snapshot) against the task's snapshot.
- A group's changes: diff the previous group's latest snapshot (or the starting snapshot) against the latest snapshot of the group's last task.
- All plan changes: diff the starting snapshot against the latest snapshot.

Retain snapshots until execution is complete; their diffs define review scopes and intended commit contents.

## Committing

Plan commits contain only changes made while executing the plan; pre-existing changes may be committed separately if the user chose that setup option.

1. Diff the latest snapshot against the snapshot at the last successful plan commit (or the starting snapshot). Skip the commit if empty.
2. Prepare exactly those changes with the VCS tools, preserving unrelated working-copy changes and existing staging state.
3. Verify the proposed contents before committing. If the tools cannot reliably isolate or verify them, ask the user.
4. After committing, record that snapshot as the baseline for the next commit; keep the starting snapshot for the holistic review.

The commit message is one short sentence conveying the overall theme of the changes.

## Cleanup pass

After a group's tasks are complete and before its review, clean up the group's changes, read in the context of the surrounding code, with this instruction:

> Review your complete body of work. Identify missed opportunities for simplicity and apply them. Reuse code that makes sense to be shared. Remove code that is now dead. Find leftovers from previous attempts and shortcuts you took, and resolve them.

The pass runs whether or not reviews are enabled; skip it for groups whose tasks are all dedicated only to documentation. In Hotshot and Cautious, give the subagent the instruction, the group's diff, and the testing rules. If nothing needs changing, say so and continue.

## Code reviews

Each review runs in a new subagent given the exact skill name from `execution.reviews.skill` and the group's diff (per-group) or the whole plan's diff (holistic). Instruct it to return only numbered findings in a table, each rated NIT, LOW, MEDIUM, HIGH, or CRITICAL, without asking the user questions or implementing fixes. The parent presents the findings and handles selection and fixes per the mode table. In Hotshot, unless `execution.reviews.auto_fix_min_severity` is `ask`, findings at or above it count as selected and are fixed without asking; report the rest as not fixed. When there are findings in Cautious or Flow mode, or in Hotshot under `ask`, use "User questions" to offer fixing all, selected finding numbers, or none, and halt until the user decides; ask for numbers if selection needs a second round. Resolve selected findings before the next group. Skip reviews when no code review skill is available (warn if not already warned). If the selected skill is not available, ask the user to pick another available one and save it to `flow.yaml`.

If a review would otherwise run but independent subagents are unavailable, ask during setup (or when availability changes) whether the parent should review using the selected skill or reviews should be skipped for this run. Keep saved review flags unchanged for this fallback. Identify parent reviews as such; they are not independent reviews. Apply the same findings and fix-selection rules.

## Flow mode

Flow mode follows the same review and commit preferences; the difference is that the user sees, understands, and approves every edit except selected review fixes.

### Sizing edits
- An edit is one coherent change the user can review at a glance; a small change and its focused test may form one edit across files, even if that completes the task. Split unrelated concerns.
- Bundle mechanical, repetitive changes (renames, import updates, moved code) into one edit, even across files; do not loop per occurrence.

### The pending edit
- Keep one unapproved edit at a time. Before modifying a file, record its contents and metadata (or its absence) as the edit's baseline, separate from task snapshots; extend the baseline before a revision first touches another file.
- Keep the same edit number and baseline through questions, revisions, and hand-offs; advance both only on acceptance. Always show the complete pending diff against the baseline, including user changes within the edit.

### Making edits
- Use the harness's native file-editing tools (such as `apply_patch`, Edit, or Write) so the user's interface shows the change. If none are available, use the available editing mechanism and show the complete diff at the checkpoint. Otherwise use scripts only for bundled mechanical edits.
- Never combine an edit with a build or test run. A quick confirming check (such as a new test that should fail) runs as a separate command after the edit and is reported at the checkpoint. Run the task's checks after its last edit is approved.
- Corrections required by task checks go through the loop as new edits; rerun affected checks after acceptance. Fixes for selected review findings follow "Review fixes".

### The checkpoint
Tool output, collapsed diffs, and question-tool option labels, descriptions, or previews do not count as showing the user anything. Before every question about an edit, including the last edit of a task and edits late in a long session, write a visible message in your reply text that directly precedes the question, with:
1. Heading: `Task N · Edit M — <short title>`, or `Group G cleanup · Edit M — <short title>` during a cleanup pass.
2. Locations: each changed file as `path:line`.
3. What and why: a few sentences on the changed behavior, its purpose, and any meaningful tradeoff; do not repeat unchanged context or code comments.
4. The complete pending diff against the baseline in a fenced `diff` block, annotated if the user asked (see "Annotations"). For a bundled mechanical edit, a summary, a representative excerpt, and the command to see the full diff.
5. Check status: passed, failed as expected (explain why), failed unexpectedly, or not run, with results of checks that ran.

### The loop
1. Capture the baseline and make the edit.
2. Write the checkpoint message.
3. Use "User questions" to offer the following actions, keeping these labels for the actions and never placing code in them. If the tool cannot fit every action, use secondary menus or a numbered text menu and wait:
    - Accept edit and continue
    - Ask a question about the code
    - Annotate the diff
    - Have the agent make a change
    - Hand-off (let the user manually tweak the code)
    - Switch to Cautious or Hotshot mode and continue
4. Accept: mark approved, advance the baseline and edit number, then start the next edit or run task checks if implementation is complete.
5. Question: answer, then return to step 2 with a concise explanation.
6. Annotate: turn on annotations for this edit, then return to step 2 with the annotated diff.
7. Change: revise the pending edit, then return to step 2 with the complete updated diff against the original baseline.
8. Hand-off: pause project-modifying edits and commands until the user explicitly returns control, then reread their changes, summarize their effect, and return to step 2. Returning control does not approve the edit.
9. Switch: ask which mode (Cautious or Hotshot) unless named, then follow "Switching mode mid-run".

### Annotations
Annotations help the user understand the pending diff. They exist only in the checkpoint message: never write them to files, and keep them out of baselines, snapshots, checks, and commits. Annotating neither changes nor approves the edit.
- Scope: once requested, annotate every checkpoint of that edit, including after revisions and hand-offs, until it is accepted. The next edit starts without annotations.
- Format: the annotated diff replaces the plain one, with every diff line unchanged. Put each note directly above the lines it explains, as a line with no `+`, `-`, or space prefix that starts with the file's comment marker (or `#` if it has none) followed by `▸`, for example `# ▸` or `// ▸`. Keep notes to one or two short lines.
- Annotate what a reader can't see at a glance: non-obvious intent or tradeoffs, invariants and assumptions, edge cases and error paths, interactions with code outside the diff, surprising language or library behavior, and why removed code is safe to remove.
- Skip trivial or duplicative notes: lines that are clear on their own, restatements of code in prose, imports and boilerplate, and anything already in the checkpoint's "What and why" or in comments inside the diff. Annotate a repeated or parallel pattern (such as a run of `print` calls) once at its first occurrence, if at all. If nothing merits a note, say so rather than padding.

### Switching mode mid-run
Switching accepts the pending edit as in step 4. Then update `execution.mode` in `flow.yaml` (other preferences unchanged; when switching to Hotshot, resolve and save `execution.reviews.auto_fix_min_severity` first if it applies and is unresolved), finish the current task or cleanup pass directly as the parent without further checkpoints, run its checks, and take the snapshot. From its approval step onward apply the new mode's rules, and from the next task on use subagents as the new mode requires. The loop does not resume unless the user explicitly asks to return to Flow.

### Review fixes
Selecting findings authorizes the parent to fix them directly, without the loop. Afterwards write one visible summary covering each fixed finding: its number, `path:line` locations, what changed and why, and the diff in a fenced `diff` block.

## The steps

A task is complete when its acceptance criteria and checks pass. A group is complete when its tasks and cleanup pass are complete and selected review findings are resolved. If checks still fail after a reasonable attempt, stop and ask the user, in every mode.

For each group, in plan order:
1. For each of its tasks, in plan order:
    1. Implement it (parent in Flow or after a mid-task switch, subagent otherwise).
    2. Run relevant checks (in Flow, after the last edit is approved).
    3. Take a snapshot.
    4. Apply the mode's task approval. If the user requests changes, apply them, rerun checks, retake the snapshot, and present again.
2. Run the cleanup pass, rerun affected checks, retake the snapshot, and apply the mode's cleanup approval.
3. If per-group reviews are enabled, review the group's changes, resolve selected findings, rerun affected checks, retake the snapshot, and apply the mode's review-fix approval.
4. If the commit policy is `after_each_group`, commit.
5. Report on the timing: When the group execution started and how long it took. When the plan execution started and how long it's been.

After all tasks:
1. If the holistic review is enabled, review all plan changes, resolve selected findings, rerun affected checks, retake the snapshot, and apply the mode's review-fix approval.
2. Run the full test suite once, within any limits the project sets on running tests. Fix failures the plan caused, rerun affected checks, and retake the snapshot; report failures that predate it.
3. Commit per policy: `after_all_tasks` commits the completed work; `after_each_group` commits any final review or test fixes; `never` commits nothing. Review fix commits should be prepended with [REVIEW FIX].
4. Restore any pre-existing changes that were set aside and report conflicts.

### Testing Rules

Read and follow the rules in [TESTING-RULES.md](./TESTING-RULES.md), and pass all testing rules to implementation subagents in their prompts. Also:

- Keep mocks minimal: Only mock network, clock, or database boundaries. Do not mock internal modules just to isolate a function.
- Run targeted tests only: Run only the relevant test file while iterating rather than expanding or running the full suite.

</what-to-do>
