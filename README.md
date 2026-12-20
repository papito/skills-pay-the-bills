# skills-pay-the-bills

Repository of agent skills, organized by domain:

- `code/`
- `integrations/`
- `maintain/`
- `plan/`
- `review/`
- `write/`

## Skills Table of Contents

### code

- [`execute-with-flow`](skills/code/execute-with-flow/SKILL.md) - Implement an existing plan in hotshot, cautious, or flow mode. [Setup](skills/code/execute-with-flow/SKILL.md#execution-preferences), [menus and fallbacks](skills/code/execute-with-flow/SKILL.md#user-questions), [Flow workflow](skills/code/execute-with-flow/SKILL.md#flow-mode).
- [`hustle`](skills/code/hustle/SKILL.md) - Work through a batch of tasks in separate git worktrees by planning, executing plans, or building playgrounds, without knowing where the tasks came from. [Inputs](skills/code/hustle/SKILL.md#inputs), [Task checks](skills/code/hustle/SKILL.md#task-checks), [Slug](skills/code/hustle/SKILL.md#slug), [Execute](skills/code/hustle/SKILL.md#execute), [Investigate](skills/code/hustle/SKILL.md#investigate), [GitHub pull requests](skills/code/hustle/SKILL.md#publish-the-github-pull-request), [Merge conflicts](skills/code/hustle/SKILL.md#check-for-merge-conflicts), [Integration check](skills/code/hustle/SKILL.md#integration-check), [Results](skills/code/hustle/SKILL.md#results).

### integrations

- [`altitude-trello-hustle`](skills/integrations/altitude-trello-hustle/SKILL.md) - Process the first three Claude-labeled Altitude Trello cards in separate worktrees by planning, executing plans, or building playgrounds. [Card selection](skills/integrations/altitude-trello-hustle/SKILL.md#card-selection), [Run hustle](skills/integrations/altitude-trello-hustle/SKILL.md#run-hustle), [Trello completion](skills/integrations/altitude-trello-hustle/SKILL.md#trello-completion), [Discovered work](skills/integrations/altitude-trello-hustle/SKILL.md#discovered-work), [Altitude setup](shared/ALTITUDE-HUSTLE.md).
- [`altitude-todo-hustle`](skills/integrations/altitude-todo-hustle/SKILL.md) - Execute named Altitude `plans/todo` plans in separate worktrees and move each to `plans/done` in its PR once the integration check passes. [Plan selection](skills/integrations/altitude-todo-hustle/SKILL.md#plan-selection), [Run hustle](skills/integrations/altitude-todo-hustle/SKILL.md#run-hustle), [Plan completion](skills/integrations/altitude-todo-hustle/SKILL.md#plan-completion), [Altitude setup](shared/ALTITUDE-HUSTLE.md).

### maintain

- [`improve-comments`](skills/maintain/improve-comments/SKILL.md) - Clean up code comments.
- [`update-agent-instructions`](skills/maintain/update-agent-instructions/SKILL.md) - Update root agent-instruction files (such as `AGENTS.md`/`CLAUDE.md`) with minimal, codebase-aligned changes.

### plan

- [`grill-me`](skills/plan/grill-me/SKILL.md) - Challenge a plan against project domain language, update glossary documentation, and save a refined implementation plan in `plans/`.
- [`grill-me-fast`](skills/plan/grill-me-fast/SKILL.md) - Use `grill-me` with self-selected answers and save an execution plan in `plans/` with the questions, choices, alternatives, and rationale.

### review

- [`explain-changes`](skills/review/explain-changes/SKILL.md) - Briefly explain how the features on the current branch are implemented, light on technical detail.
- [`self-review`](skills/review/self-review/SKILL.md) - Review branch changes for quality, correctness, performance, security, and code smells; save numbered findings in `PR-SELF-REVIEW.md` and ask which issues to fix.
- [`quiz-me-on-your-code`](skills/review/quiz-me-on-your-code/SKILL.md) - Quiz the user on recently written/modified code to verify understanding.

### write

- [`editor`](skills/write/editor/SKILL.md) - Critique writing with a rating, specific weaknesses, strengths, and concrete revision suggestions.
- [`grammar`](skills/write/grammar/SKILL.md) - Find grammar issues, typos, and closely repeated words; list numbered findings with suggested fixes and ask which to apply.

### Prerequisites
- `make`
- `rsync`
- `python3`

### Configuration

Defaults are defined in `Makefile` and can be overridden per command:
- `SKILLS_SRC` (default: `skills`)
- `INSTRUCTIONS_SRC` (default: `DEFAULT_INSTRUCTIONS.md`)
- `ALIASES_FILE` (default: `$HOME/.bash_aliases`)
- `COPILOT_SKILLS_DIR` (default: `$HOME/.copilot/skills`)
- `COPILOT_NAMESPACE` (default: `skills-pay-the-bills`)
- `COPILOT_TARGET_DIR` (default: `$COPILOT_SKILLS_DIR/$COPILOT_NAMESPACE`)
- `CLAUDE_SKILLS_DIR` (default: `$HOME/.claude/skills`)
- `CLAUDE_ALT_SKILLS_DIR` (default: `$HOME/.config/claude/skills`)
- `CLAUDE_NAMESPACE` (default: `skills-pay-the-bills`; names the manifest files)
- `CLAUDE_MANIFEST` (default: `$CLAUDE_SKILLS_DIR/.$CLAUDE_NAMESPACE-manifest`)
- `CLAUDE_ALT_MANIFEST` (default: `$CLAUDE_ALT_SKILLS_DIR/.$CLAUDE_NAMESPACE-manifest`)
- `CLAUDE_MD` (default: `$HOME/.claude/CLAUDE.md`)
- `CODEX_HOME` (default: `$HOME/.codex`)
- `CODEX_SKILLS_DIR` (default: `$CODEX_HOME/skills`)
- `CODEX_NAMESPACE` (default: `skills-pay-the-bills`)
- `CODEX_TARGET_DIR` (default: `$CODEX_SKILLS_DIR`)
- `CODEX_MANIFEST` (default: `$CODEX_TARGET_DIR/.$CODEX_NAMESPACE-manifest`)
- `CODEX_AGENTS_MD` (default: `$CODEX_HOME/AGENTS.md`)

### Commands

```bash
make deploy-copilot
make deploy-claude
make deploy-codex
make deploy-all
```

`deploy-claude` and `deploy-codex` (and so `deploy-all`) also replace `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`, respectively, with a symlink to this repo's `DEFAULT_INSTRUCTIONS.md`, so edits apply without redeploying. Moving the repo breaks the link; redeploy to fix it.

After deploying, open a new Bash shell or reload the alias file, then run:

```bash
source ~/.bash_aliases
skills
```

If you override `ALIASES_FILE`, source that file instead.

### Shared files

Markdown used by more than one skill lives in `shared/`. Each skill that needs it gets a relative symlink in its folder (for example, `skills/plan/grill-me/TESTING-RULES.md -> ../../../shared/TESTING-RULES.md`). Deploys use `rsync -L`, so every target gets a real copy of the file.

### Examples

A deploy makes the target match `SKILLS_SRC`. Deploying a subset removes this repo's skills from other domains that an earlier deploy put there. Skills from other sources are never touched.

Deploy `review/` skills only:

```bash
make deploy-all SKILLS_SRC="skills/review"
```

Deploy `maintain/` skills only:

```bash
make deploy-all SKILLS_SRC="skills/maintain"
```
