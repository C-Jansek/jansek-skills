---
name: implementation
description: "Implement one specified work item, such as a ticket or an actionable code-review comment, including review, verification, and commits."
---

Requires the `tdd` and `code-review` skills from [mattpocock/skills](https://github.com/mattpocock/skills). If they are not installed, tell the user and do not continue until they are.

Handle exactly one work item per invocation: a ticket, a change requested in a review comment, or equivalent bounded work.

Before starting, make sure the working tree is clean; if it is not, stop and report this to the caller. Then record the current commit as the **fixed point**. Every commit after it belongs to this work item.

## Cycle

You write the code yourself, so whoever opens this session can steer the work.

1. **Implement** the work item, using the `tdd` skill where possible, at pre-agreed seams. Run typechecking and focused tests regularly. Commit with the `commit` skill, following [Commits](#commits).
2. **Review** by running the `code-review` skill on the changes since the fixed point, with the full work item as the spec. Its reviewers only report. Fix the findings you agree with, and report the ones you leave.
3. **Verify** with a fresh subagent that checks the acceptance criteria one by one and only reports. For a work item without separate criteria, such as a review comment, the requested change is the criterion.

When a criterion is unmet, return to step 1. After three rounds with unmet criteria, stop and report them to the caller with the progress so far.

When all criteria are met, run linting and formatting, and the full test suite if it takes less than five minutes; otherwise run just the focused tests. Then check that the working tree is clean.

Where you cannot start subagents, do the review and verification yourself and say so in your report.

## Commits

- The size of the work item and the caller's instructions decide how many commits it gets.
- Fold corrections from review and verification into the commits after the fixed point that they correct.
- Leave the fixed point and everything before it as they are. When the work item corrects one of those earlier commits, add a new commit: a `--fixup` commit when the corrected commit is not yet in the default branch, so it can be folded in later, and an ordinary commit otherwise.

## When you need the user

**A decision the work item leaves open.** It is influential when it is hard to reverse, changes the design, or changes what users of the software notice.

- Influential: ask the user, with your recommendation, and wait for the answer.
- Otherwise: choose the option that is easiest to reverse, and report it.
- When the caller says the user is away: choose in both cases, and report the decision with its alternative.

**Something only the user can do**, such as providing access or approving a write. Finish everything that does not depend on it. If the work item cannot be completed without it, stop and report to the caller what is needed and how far you are.

Ask in this session when the user can reply here. Otherwise return the question to the caller.

## Report

Return to the caller: the outcome, the fixed point and the commit hashes, the decisions you took without the user, the review findings you left, and the test results, saying whether the full suite ran.
