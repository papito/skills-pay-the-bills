# Discovered work

Once every task has returned, gather the bugs and improvements `hustle` reported finding along the way. Bugs go into `triage/bugs.md` and improvements into `triage/improvement.md`, both in the main checkout at `~/projects/altitude`, not in a worktree.

Check each item against the entries already in both files and the other items being added:

- Skip an item that clearly duplicates one.
- If it is unclear whether one already covers the item, ask through the Inbox and add the item only if the answer says to.

Append each remaining item to the end of its file in the format below. Start a missing file with a `# Bugs` or `# Improvements` heading. Never change or reorder existing entries.

```markdown
## [short title]

`[MINOR|MEDIUM|HIGH|CRITICAL]` · fix `[TRIVIAL|LOW|MEDIUM|HIGH|UNCLEAR]` · [area of concern: security, documentation drift, error handling, etc.] · [created timestamp]

[description of the issue]

Source: [short note on how the item was found, such as "When working on X" or "When fixing Y"]
```

The first backticked value is the severity and the second the fix complexity. End each description with any follow-up plan path. Don't commit the files. Report the appended titles through Plannotator.
