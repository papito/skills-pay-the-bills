# skills-pay-the-bills

Repository of agent skills, organized by domain:

- `code/`
- `integrations/`
- `maintain/`
- `plan/`
- `review/`
- `workflow/`
- `write/`

## Skills Table of Contents

### code

- [`execute-with-flow`](skills/code/execute-with-flow/SKILL.md) - Implement an existing plan in hotshot, cautious, or flow mode. [Setup](skills/code/execute-with-flow/SKILL.md#execution-preferences), [menus and fallbacks](skills/code/execute-with-flow/SKILL.md#user-questions), [Flow workflow](skills/code/execute-with-flow/SKILL.md#flow-mode).
- [`hustle`](skills/code/hustle/SKILL.md) - Plan, implement, investigate, or prototype tasks in separate Git worktrees.
- [`plan-chain`](skills/code/plan-chain/SKILL.md) - Execute multiple plans back to back, with a commit per task group and a review after each plan.
- [`ponytail`](skills/code/ponytail/SKILL.md) - Make the smallest change that fully solves the task. From [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail).
- [`resolve-pr-conflicts`](skills/code/resolve-pr-conflicts/SKILL.md) - Resolve a pull request's merge conflicts and leave the merge uncommitted.

### integrations

- [`altitude-hustle`](skills/integrations/altitude-hustle/SKILL.md) - Run `hustle` on Altitude tasks from Trello or `plans/todo` and mark them done at the source.

### maintain

- [`codebase-design`](skills/maintain/codebase-design/SKILL.md) - Design modules with small interfaces that are easy to test. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`fix-english`](skills/maintain/fix-english/SKILL.md) - Suggest clearer, shorter wording for user-facing text.
- [`improve-codebase-architecture`](skills/maintain/improve-codebase-architecture/SKILL.md) - Find architecture improvements, present them in an HTML report, and plan the one you pick. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`improve-comments`](skills/maintain/improve-comments/SKILL.md) - Remove redundant comments and keep the context readers need.
- [`improve-docs`](skills/maintain/improve-docs/SKILL.md) - Make documentation clearer, shorter, and more accurate.

### plan

- [`domain-modeling`](skills/plan/domain-modeling/SKILL.md) - Refine domain terminology and record hard-to-reverse decisions. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`grill-me`](skills/plan/grill-me/SKILL.md) - Ask planning questions one at a time and save an implementation plan.
- [`grill-me-fast`](skills/plan/grill-me-fast/SKILL.md) - Run `grill-me` using the agent's recommended answers and save the plan.
- [`grilling`](skills/plan/grilling/SKILL.md) - Stress-test a plan, decision, or idea in rounds of questions. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`prototype`](skills/plan/prototype/SKILL.md) - Build a throwaway demo to answer a design question. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`research`](skills/plan/research/SKILL.md) - Answer a question using primary sources and save cited findings in the repo. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`setup-matt-pocock-skills`](skills/plan/setup-matt-pocock-skills/SKILL.md) - Configure the issue tracker, triage labels, and domain docs. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`wayfinder`](skills/plan/wayfinder/SKILL.md) - Plan large efforts by tracking and resolving decisions in the issue tracker. From [mattpocock/skills](https://github.com/mattpocock/skills).

### review

- [`explain-like-i-am-five`](skills/review/explain-like-i-am-five/SKILL.md) - Briefly explain how features on the current branch work.
- [`quiz-me-on-your-code`](skills/review/quiz-me-on-your-code/SKILL.md) - Quiz the user on how recently changed code works.
- [`review-feature`](skills/review/review-feature/SKILL.md) - Review existing features in depth and report verified findings by severity.
- [`self-review`](skills/review/self-review/SKILL.md) - Review code changes and report numbered findings by severity.

### workflow

- [`handoff`](skills/workflow/handoff/SKILL.md) - Summarize the conversation so another agent can continue the work. From [mattpocock/skills](https://github.com/mattpocock/skills).

### write

- [`editor`](skills/write/editor/SKILL.md) - Rate a piece of writing and suggest specific revisions.
- [`grammar`](skills/write/grammar/SKILL.md) - Flag grammar errors, typos, and words repeated too close together.

### Prerequisites
- `make`
- `rsync`
- `python3`

### Configuration

Defaults are defined in `Makefile` and can be overridden per command:
- `SKILLS_SRC` (default: `skills`)
- `INSTRUCTIONS_SRC` (default: `DEFAULT_INSTRUCTIONS.md`)
- `PLANNOTATOR_INBOX_SRC` (default: `PLANNOTATOR-INBOX.md`)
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
- `CLAUDE_PLANNOTATOR_INBOX_MD` (default: `$HOME/.claude/rules/plannotator-inbox.md`)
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

`deploy-claude` and `deploy-codex` (and so `deploy-all`) also replace `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`, respectively, with a symlink to this repo's `DEFAULT_INSTRUCTIONS.md`, so edits apply without redeploying. `deploy-claude` also links `~/.claude/rules/plannotator-inbox.md` to `PLANNOTATOR-INBOX.md` the same way. Moving the repo breaks the link; redeploy to fix it.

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
