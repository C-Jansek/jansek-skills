---
name: while-i-am-gone
description: Implement every unblocked issue unattended while the user is away, and queue everything that needs their input or approval in a local file.
disable-model-invocation: true
---

The user is away: they cannot answer questions or approve anything. Work through the issues with the `coordinate-implementations` skill until nothing is left that can proceed without them.

## Scope

The user names the issues, or an overarching issue whose child issues are the work. Without either, take the open issues an agent can pick up: fully specified, and not assigned or labelled for a person.

## What to tell `coordinate-implementations`

- **Where commits land:** one new branch from the default branch, named after the overarching issue, or the first issue when there is none.
- **How to reach the user:** through the queue file. Wherever a skill says to tell or ask the user, write it there and carry on.
- **Decisions:** the user is away, so choose and record, also when the decision is influential. Only a goal too unclear to tell what to build is a reason to set the issue aside instead.
- **How to delegate:** use subagents. An interactive subsession can wait unseen for a permission, which would stall the run.
- **At the end:** draft the merge request with the `merge-request` skill, and put the draft in the queue file.

Pass each subagent these rules, the commit rule below and the queue file path.

## Commits

Sign commits as usual. When signing fails because the 1Password agent is locked, commit with `--no-gpg-sign` and record the commit in the queue file. The user re-signs these later with an interactive rebase.

## Queue file

Anything that needs the user goes into `WHILE-I-WAS-GONE.md` in the repository root, not into a question. The user's global gitignore excludes it; never commit it. Queue, do not perform:

- Writes to GitHub or GitLab: pushes, issues, comments, labels, merge requests.
- Anything that needs the 1Password agent or another credential the user unlocks.
- Anything else a skill or rule says needs the user's approval.

Write each item so the user can approve it in one go: what, why, and the exact command or text. Keep the file in this shape:

```markdown
# While I was gone

Branch: <branch>

## Approve

- [ ] <operation, target, and exact command or text>

## Decisions

- <issue>: <decision taken, and the alternative>

## Set aside

- <issue>: <what it needs from the user, its branch, and the issues it blocks>

## Unsigned commits

- <sha> <subject>

## Done

- <issue>: <commit range, test result>
```

## Finish

Run the final checks of the `implementation` skill once more, and write the result under `Done`. End with a short summary that points to the queue file.
