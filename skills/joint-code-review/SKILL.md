---
name: joint-code-review
description: Review one block of work together with the user, one pass at a time. Use when the user wants to review a commit, a range of commits, a branch, or a merge or pull request from an engineer or an agent.
---

Review the block with the user: you prepare the pass, they judge it.
Each invocation covers **one block** and **one pass**.

## The block

Settle three things before judging the code. Find them yourself; ask only what you cannot find.

- **Diff:** the exact commits. For a branch or a merge or pull request, compare from the merge base.
- **Intent:** the issue, specification or request behind it, and its acceptance criteria.
- **Author:** this decides where findings go, see [After the pass](#after-the-pass).

Read the code from the commits (`git show <sha>:<path>`, `git diff <a> <b>`). The checkout stays as it is, and others may be working in it.

## The pass

Run the pass the user or the calling skill names. Otherwise run pass 1, and offer pass 2 once pass 1 is discussed.

### Pass 1: shape

Open with:

- **Goal:** the problem this block solves, in one or two sentences.
- **Intent:** how it solves it, and the design decisions it takes, including the ones nobody asked for.
- **Feel:** a compact picture, using the `give-me-a-feel` skill.

Then judge the shape:

- Does it solve the stated problem, and only that? Name what belongs in another commit.
- Does each detail live with the object that owns it?
- Does it use what the language, framework and codebase already offer?
- Does the commit message match the change?

### Pass 2: details

Cover the full diff: behaviour, edge cases, failure handling, data integrity, performance, security, compatibility and tests.
List every new or changed text a user will see, with its key or location, as one item. Wording is the user's call.

Each area ends as a finding, or as checked with the evidence.

## Findings

Number the findings, and keep counting across the passes of one block, so the user can answer "agree with 2, leave 5".

Give each finding:

- its kind: **defect** (confirmed wrong), **risk**, **question** or **nit**
- the file and line, the impact, and why
- your recommendation

Order them by importance. Leave out what a linter, type checker or test already reports.
Close with what you checked and found in order, then wait for the user's feedback.

The pass is done when the user has answered or parked every finding.

## After the pass

Repeat the user's decisions as a **feedback set**: one numbered, bounded change per item, in their words where the wording matters. List parked items separately.

- A calling skill takes the feedback set from here.
- For your own work or another agent's, offer to hand the set to an interactive subsession that runs the `implementation` skill.
- For another engineer's merge or pull request, draft the review comments with their locations. Post them after the user approves the text.
