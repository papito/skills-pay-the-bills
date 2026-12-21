---
name: resolve-pr-conflicts
description: Resolve a pull request’s merge conflicts.
---

# Resolve PR conflicts

Use the given PR number or find the current branch’s PR with `gh pr view`.

## Rules

- Never commit or push. Leave the merge in progress with the resolved files staged.
- Merge the base branch into the PR branch without rebasing.
- Never use bare `git stash`: other worktrees and sessions may share its stack.
- If the working tree is not clean, stop and ask.
- If the PR is not `CONFLICTING`, say so and stop.

## 1. See both sides

- Run `gh pr view <n> --json baseRefName,headRefName,mergeable,mergeStateStatus`, then `git fetch origin`.
- With `B=$(git merge-base HEAD origin/<base>)`, list each side's commits (`git log --oneline origin/<base>..HEAD`,
  then the reverse range) and each side's files (`git diff --stat $B..HEAD`, `git diff --stat $B..origin/<base>`).

## 2. Merge

Run `git merge --no-commit --no-ff origin/<base>`, then list the conflicted files with
`git diff --name-only --diff-filter=U`.

## 3. Resolve each file

- Read the applicable project instructions before editing (`CLAUDE.md`, `AGENTS.md` and the docs they point to).
- Read both full versions (`git show HEAD:<f>`, `git show origin/<base>:<f>`) and their diffs from the common ancestor
  (`git diff $B HEAD -- <f>`, `git diff $B origin/<base> -- <f>`). Work out what each side meant to do.
- Keep both sides' intent. Common cases:
  - Carry over additions to shared, renamed, or moved code where they apply.
  - If one side moved a block and the other edited it, update the moved block and remove the old copy.
  - Both sides appended at the same spot: order the parts by meaning. Put the natural continuation first.
- Verify that the merge preserves precedence from both branches (CSS specificity, overrides, middleware, config layering).
- Docs: rewrap a merged paragraph to the file's line width.

## 4. Check what merged cleanly

- Read the auto-merged files that both sides changed.
- Search for references to names, APIs, selectors, or terms changed by the other branch.
- If the merge leaves a small mismatch in another file, fix it. Keep the fix unstaged for separate review.

## 5. Verify

- Use the project’s commands to build and test both branches’ changes. If the user names a suite, run that one alone.
  Run the whole suite only when asked.
- Don't disturb what is already running, such as a dev server or another session's build. Where the build tool allows,
  build into a separate output folder.
- Run long suites in the background. When they end, stop every process you started.
- Review the resolution with the self-review skill, scoped to the conflicted files.

## 6. Hand over

- Stage the resolved files with `git add`. Confirm `git diff --check --cached` prints nothing.
- Report briefly:
  - Why the two sides conflicted, in one sentence.
  - For each conflicted file: what each side changed, what you kept, and why.
  - Changes that merged cleanly but matter, such as a schema or a shared constant.
  - Each edit beyond the conflicts, on a `Decided:` line, and say it is unstaged.
  - Test results with counts, and what was not checked, such as the browser.
