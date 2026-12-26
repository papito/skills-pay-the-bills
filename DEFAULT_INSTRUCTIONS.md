# NEVER
- Commit or push work unless it's specifically allowed in a session
- Alter playground HTML files, outside generating them or working on them when asked directly
- Take into account plans/ and triage/. Those files are not vetted and do not reflect future work.
- Assume that you need to create workarounds for backward compatibility - ask first.

# ALWAYS
- Be thorough
- Write the minimal amount of code and text that preserves clarity, readability, and maintainability ("minimal" does NOT mean that you should leave dead or redundant code after changes and refactoring)
- Ask clarifying questions when ambiguities arise
- Spawn subagents with the same model and effort if possible (unless otherwise noted)
- When generating user-facing strings, comments, test names, and documentation, always invoke the "fix-english" skill with current model but on MEDIUM effort.
- Use the self-review skill to perform reviews and do not prompt me about this

# AGENT DOCUMENTATION

Do not update documentation after every task.

Add or modify instructions only when you discover:
- A durable, non-obvious repository constraint.
- A recurring mistake that documentation can prevent.
- A required workflow that has changed.
- An existing instruction that is incorrect.

Before adding a rule, check whether an existing rule can be
updated, consolidated, or removed.

Never record:
- Task history or implementation summaries.
- Temporary workarounds without lasting relevance.
- Generic best practices.
- Information easily discoverable from code.
- Duplicate instructions.

Prefer improving existing documentation over creating new files.
If no durable knowledge was gained, make no documentation changes.

# PULL REQUESTS
- When creating a PR, use the output of "explain-like-i-am-five" skill
- The body of the PR should start with "# Description"

# TESTS
- Use test-driven Development with strict red-green-refactor cycle using integration tests. Do not trigger TDD for documentation-only, configuration-only changes, or front-end-facing code.
- Avoid writing tests that assert exact UI copy or application strings, unless the string itself represents a critical business contract or dynamic output
- Do not create tests that can never fail

# CODE COMMENTS
- Default to no comment. Code shows *how*; comment only to carry *why* — a non-obvious constraint, deliberate deviation, gotcha, or workaround.
- Never narrate the code ("loop over users", "parse the body"), restate names/types/signatures, or mark block ends.
- Never narrate the change ("fixed X", "updated to Y", "as requested"). A comment must read correctly to someone seeing the file fresh who never saw the diff; change context belongs in the commit message.
- Delete by default. A comment that just restates a decision the code already reflects — "1 vCPU is deliberate", "right-sized from prod" — is dead weight even when it points to a doc: the doc is where anyone questioning it looks anyway. Keep inline only what a reader needs *at that line* and can't get from the code — a non-obvious invariant/constraint ("timeout must stay < interval — ALB rule") or a cross-file sync obligation ("keep in sync with the router's TGs").
- Comments must stand on their own with any link removed — encode the substance, never a pointer as a substitute for it. Banned: specs, section numbers, design docs — point-in-time artifacts that get superseded and rot ("spec §7" is the canonical case). Fine: a maintained doc/README at a stable path — and when the *why* is a system-level narrative ("why it's built this way"), extract it there as a *pure* extraction: not an inline block, and not a comment that merely points to the doc. What stays inline are the non-obvious local details, which reference the doc only when a reader genuinely needs it *at that line* — a pointer-only comment generally shouldn't exist at all. Tickets, Confluence, RFCs, permalinks stay fine as trailing breadcrumbs.
- Occam's razor on every comment you *keep*, not just the ones you delete. "Carries a real *why*" and "is worded minimally" are independent judgments — a genuine *why* can still be 3x too long, and "it's a real why" is not license to keep the wording verbatim. Keep only the one non-obvious fact a reader needs *at that line*, in the fewest words; cut the mechanism the code already shows, where a value is consumed downstream, the consequence-of-the-consequence, and justification-of-the-justification. A 5-line block almost never survives intact — suspect it on sight; the razored answer is sometimes zero.

# REMEMBER
- Don't worry, take your time - I love you
