---
name: review-feature
description: Review one or more existing features in depth and report verified findings by severity.
---

Review each feature the user names as a senior engineer taking ownership of it. No known issue prompted the review: decide yourself where your attention is most valuable. If the user names no feature, ask which.

## Several features

Give each feature its own subagent, with a fresh context. Subagents don't load this skill, so each prompt carries:

- [The review](#the-review) and [The report](#the-report), in full.
- The feature, and where its scope stops and another feature's begins. At that boundary a reviewer checks only the contract between the two.
- The commit under review, the file for its report, and the repository's limits on building, testing, and running.

Reviewers that build or test at the same time each need a checkout of their own, such as a Git worktree.

When all reviews are in, write a summary beside them: the findings ranked across features, the themes more than one review raised, and what no review verified.

## The review

1. Build a model of the whole feature before judging it: its boundaries, user journeys, data flows, shared state, and the invariants it depends on. Use the code, the tests, and the docs.
2. Go deep where risk, complexity, and impact are highest, instead of covering everything thinly.
3. For each concern, trace the real execution paths, construct a realistic failure, and look for evidence that disproves your suspicion.
4. Check by running. Change code, run the application, and run focused tests, within the limits the user and the repository's instructions set. Revert every experiment: the report is the only change you leave.
5. Known issues are not findings. First search where the repository records them (readiness notes, plans, triage files, the issue tracker). Cite a recorded issue in one line, unless the record understates it.

## The report

Write one Markdown file per feature. Save it where the user says, or else where the repository keeps such notes. Its sections, in order:

1. Executive summary: the feature's overall health.
2. Architecture overview: how the feature works and where its complexity lies.
3. Bugs and correctness concerns.
4. Improvement opportunities, and the design decisions worth preserving.
5. Testing gaps: the scenarios that deserve coverage.
6. Recommended priorities.
7. Remaining uncertainties: what you could not investigate, and the state you left behind.

Order findings by severity. Each one has:

- An id and a one-line title.
- **Severity**: Critical (data loss or a security breach), High (wrong results or a broken journey in normal use), Medium (wrong in an edge case, or degraded), Low (minor).
- **How you know**: confirmed by test, confirmed by running the application, confirmed by reading, or plausible and not verified.
- The files and line numbers.
- The problem, a concrete failure scenario, and the impact.
- The reproduction of a confirmed bug: the test or the exact steps, and the output.
- A recommended fix and its effort: S (hours), M (days), L (a week or more).

Keep to these rules:

- Separate confirmed bugs, plausible risks, and design preferences.
- Don't give generic advice, recommend a rewrite without a compelling reason, or invent findings to look thorough. A short, honest report beats a long, padded one.
- Say what you verified and what you did not.
