---
name: improve-docs
description: Make documentation clear, concise, accurate, maintainable.
---

## Objective

Make documentation clear, concise, accurate, maintainable, and useful to both
human developers and AI agents. Prioritize knowledge that cannot be easily
derived from reading the source code or its comments.

## What to document

- Application purpose, scope, and core concepts.
- Architectural decisions and the reasoning behind them.
- Business rules, domain terminology, and non-obvious constraints.
- System boundaries, external dependencies, and integration expectations.
- Non-obvious workflows, invariants, and assumptions.
- Setup, configuration, and operational requirements that are not self-evident.
- Known limitations, trade-offs, and pitfalls.
- Project-specific conventions that are not enforced by tooling.

## What to remove

- Information easily inferred from source code, types, or comments.
- File-by-file or function-by-function descriptions.
- Explanations of standard language, framework, or library behavior.
- Redundant documentation and repeated instructions.
- Outdated, misleading, or speculative information.
- Unnecessary examples, boilerplate, filler, and excessive explanations.
- Implementation details likely to become stale.

## Writing guidelines

- Optimize for clarity and information density.
- Use plain, direct language and consistent terminology.
- Prefer short paragraphs, descriptive headings, and focused lists.
- Make each section understandable in isolation.
- Use explicit references instead of ambiguous descriptions.
- Maintain a single source of truth for each topic.
- Link to related documentation instead of duplicating it.
- Include examples only when they clarify non-obvious behavior.
- Avoid unnecessary formatting and decorative elements.

## Execution

1. Inspect the repository and existing documentation before making changes.
2. Verify documentation against the current implementation.
3. Identify inaccuracies, duplication, missing context, and unnecessary detail.
4. Rewrite, consolidate, reorganize, or remove documentation as appropriate.
5. Preserve valuable context, especially the reasoning behind decisions.
6. Validate internal links, references, and documented commands.
7. Do not modify application behavior or source code.
8. Do not invent information. Flag anything that requires clarification.

## Acceptance criteria

Every section should answer at least one of these questions:

- Why does this exist?
- Why was this approach chosen?
- What must someone know before making changes?
- What could go wrong if this information were missing?
- What would be difficult to discover from the code alone?

If a section answers none of these questions, remove it.

Prefer less documentation with higher informational value.

## Deliverable

Apply the changes directly to the documentation and provide a brief summary
of what was changed, removed, consolidated, and left unresolved.