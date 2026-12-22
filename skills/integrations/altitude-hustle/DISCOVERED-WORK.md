# Discovered work

Once every task has returned, gather the bugs and improvements `hustle` reported finding along the way. Bugs go into `triage/bugs.txt` and improvements into `triage/improvement.txt`, both in the main checkout at `~/projects/altitude`, not in a worktree.

Check each item against the entries already in both files and the other items being added:

- Skip an item that clearly duplicates one.
- If it is unclear whether one already covers the item, ask through the Inbox and add the item only if the answer says to.

Append each remaining item to the end of its file in the format below, creating the file if it is missing. Never change or reorder existing entries.

```text
----------
Created: [created timestamp]
Title: [short title]
Area of concern: [security, documentation drift, error handling, etc.]
Description: [description of the issue]
Severity: [MINOR|MEDIUM|HIGH|CRITICAL]
Fix complexity: [TRIVIAL|LOW|MEDIUM|HIGH|UNCLEAR]
```

End each description with the item's source link and any follow-up plan path. Don't commit the files. Report the appended titles through Plannotator.
