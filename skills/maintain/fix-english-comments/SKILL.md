---
name: fix-english-comments
description: Fix confusing or awkward comment text.
---

<what-to-do>

1. Find the changes to analyze: the context the user gives (a branch, uncommitted changes, a commit, a range, or types of files). If none is given, use the entire feature branch, diffed against the main branch.
2. Find the comments in the context - both production and test.
3. Rewrite each string that reads confusing, clunky, or awkward. Leave clear strings out.
4. Show the findings as a numbered table:

| # | Original | Chosen alternative | 
|---|----------|--------------------|

5. If nothing is flagged, say so and stop.

</what-to-do>
