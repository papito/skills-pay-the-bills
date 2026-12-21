---
name: fix-english
description: Find confusing or awkward user-facing text on the branch and suggest better wording.
---

<what-to-do>

DO:
- Make sure the changes are reflected in the reference use messages file - if the project has one

DO NOT:
- Run review skills after you are done

1. If the current branch is the main branch, refuse and stop.
2. Find the changes to analyze: the context the user gives (uncommitted changes, a commit, a range, or types of files). If none is given, use the entire feature branch, diffed against the main branch.
3. Find the user-facing text added in those changes: UI labels, messages, errors, prompts, CLI help and output, notifications, emails. Skip code comments, identifiers, and internal logs.
4. Flag each string that reads confusing, clunky, or awkward. Leave clear strings out.
5. Show the findings as a numbered table:

| # | Original | Better alternative | Shorter alternative |
|---|----------|--------------------|---------------------|

6. If nothing is flagged, say so and stop.
7. Ask the user which rows to fix, or all of them, and which alternative to use for each.
8. Apply the chosen fixes everywhere the string appears, including tests that assert it.

</what-to-do>
