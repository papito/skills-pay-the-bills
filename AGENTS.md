# This repository contains various agent skills

## Repository layout
- Skills live under `skills/<domain>/<skill>/SKILL.md`.
- Markdown shared by several skills lives in `shared/` and is linked into each skill folder with a relative symlink; edit the file in `shared/`, never the link.
- Current top-level domains are `code/`, `integrations/`, `maintain/`, `plan/`, `review/`, `workflow/`, and `write/`.

## Working rules for agents
- When a skill is updated, added, or removed, update the `README.md` Skills Table of Contents in the same change.
- Do not update skill description in the TOC unless the skill's fundamental purpose changes.
- Keep skill instructions concise and action-oriented; preserve existing frontmatter keys (`name`, `description`, and `tools` when present).
- Treat `Makefile` as the deployment source of truth (it syncs markdown files from `SKILLS_SRC`, default `skills/`).
- If deployment behavior or defaults change in `Makefile`, update the matching Deployment section in `README.md`.
