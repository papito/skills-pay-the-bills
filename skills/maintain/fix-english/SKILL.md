---
name: fix-english
description: Find confusing or awkward user-facing text and suggest better wording.
---

<what-to-do>

DO:
- Make sure the changes are reflected in the reference use messages file - if the project has one

DO NOT:
- Run any review skills after making changes (including self-review)
- Process files that are intermediate artifacts - plans, playgrounds, etc

1. Find the changes to analyze: the context the user gives (a branch, uncommitted changes, a commit, a range, or types of files). If none is given, use the entire feature branch, diffed against the main branch.
2. Find the user-facing text added in those changes: UI labels, messages, errors, prompts, CLI help and output, notifications, emails. 
3. Flag each string that reads confusing, clunky, or awkward. Leave clear strings out.
4. Show the findings as a numbered table:

| # | Original | Better alternative | Shorter alternative |
|---|----------|--------------------|---------------------|

5. If nothing is flagged, say so and stop.
6. Ask the user which rows to fix, or all of them, and which alternative to use for each. Include choices "All better" (take first fix), and "All shorter" (take the shorter fix).
7. Apply the chosen fixes everywhere the string appears, including tests that assert it.

</what-to-do>
