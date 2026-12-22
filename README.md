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
- [`hustle`](skills/code/hustle/SKILL.md) - Work through a batch of tasks in separate git worktrees by planning, executing plans, or building playgrounds, without knowing where the tasks came from. 
- [`ponytail`](skills/code/ponytail/SKILL.md) - Make the smallest change that fully solves the task, in `lite`, `full`, or `ultra` mode. From [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail).
- [`resolve-pr-conflicts`](skills/code/resolve-pr-conflicts/SKILL.md) - Resolve a pull request's merge conflicts with its base branch, leave the merge uncommitted, and report what was resolved, how and why.

### integrations

- [`altitude-hustle`](skills/integrations/altitude-hustle/SKILL.md) - Run `hustle` on Altitude tasks from Trello (`trello`) or from named plans in `plans/todo`, then mark each done at its source.

### maintain

- [`fix-english`](skills/maintain/fix-english/SKILL.md) - Find confusing or awkward user-facing text on the branch; list numbered rewrites (better and shorter) and ask which to apply.
- [`improve-comments`](skills/maintain/improve-comments/SKILL.md) - Clean up code comments.
- [`update-agent-instructions`](skills/maintain/update-agent-instructions/SKILL.md) - Update root agent-instruction files (such as `AGENTS.md`/`CLAUDE.md`) with minimal, codebase-aligned changes.

### plan

- [`domain-modeling`](skills/plan/domain-modeling/SKILL.md) - Challenge terms against `GLOSSARY.md`, update it as terms are settled, and record hard-to-reverse decisions as ADRs. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`grill-me`](skills/plan/grill-me/SKILL.md) - Challenge a plan against project domain language, update glossary documentation, and save a refined implementation plan in `plans/`.
- [`grill-me-fast`](skills/plan/grill-me-fast/SKILL.md) - Use `grill-me` with self-selected answers and save an execution plan in `plans/` with the questions, choices, alternatives, and rationale.
- [`grilling`](skills/plan/grilling/SKILL.md) - Interview the user in rounds of numbered questions until you share an understanding of the plan. Unlike `grill-me`, it asks several questions at once and saves no plan. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`prototype`](skills/plan/prototype/SKILL.md) - Build throwaway code that answers a design question: a clickable HTML demo for logic, or switchable variants for UI. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`research`](skills/plan/research/SKILL.md) - Have a background agent answer a question from primary sources and save cited findings as Markdown in the repo. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`setup-matt-pocock-skills`](skills/plan/setup-matt-pocock-skills/SKILL.md) - Set up a repo's issue tracker, triage labels, and domain docs for `wayfinder`. From [mattpocock/skills](https://github.com/mattpocock/skills).
- [`wayfinder`](skills/plan/wayfinder/SKILL.md) - Plan work too big for one session as a map of decision tickets in the issue tracker, then resolve one ticket per session. Uses `grilling`, `domain-modeling`, `research`, and `prototype`. From [mattpocock/skills](https://github.com/mattpocock/skills).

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
