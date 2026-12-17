---
name: frontier-review
description: Review a branch commit by commit with the user, while an interactive subsession turns feedback into fixup commits. Use to review a stack of agent commits, or to resume such a review after a compaction.
---

**Resuming?** Run `scripts/frontier status` first. It shows the frontier, the pending fixups, the current step and the notes. Continue from `Doing`.

The **frontier** is the commit under review. Everything before it is approved; everything after it is still to come.

```text
approved commits | FRONTIER | pending fixups | unreviewed commits
```

- A fix to the frontier or an approved commit stays a **pending** fixup until the user approves it.
- A fix to an unreviewed commit is folded into that commit at once. The user sees it when they get there.

So the user only ever has to judge the frontier and the pending fixups.

Scripts are relative to this skill's directory; run them from the repository under review.

## Roles

- **You** hold the review: prepare passes, collect feedback, show fixups. Read code from commits, as the fixer changes the checkout under you.
- **The fixer** is an **interactive subsession**: a separate session the user can open, read and steer. In Claude desktop, start it with `start_session` in this same checkout (no worktree). Where the harness has no such sessions, use its background agent and tell the user they cannot steer it.

Use one fixer per frontier commit. Send later feedback sets to the same session, so it keeps its context and only one writer touches the branch.

## Begin

1. Agree on the base and the first commit to review. Make sure the working tree is clean.
2. Run `scripts/frontier start <base>`, with `--commit <commit>` when earlier commits are already approved.
3. Record the project's check command and any rule for the whole review with `scripts/frontier note --keep "<text>"`.

## Review the frontier commit

Record each step with `scripts/frontier doing "<step>"` as you enter it.

1. **Pass 1.** Run pass 1 of the `joint-code-review` skill on the frontier commit, and wait for the user's feedback.
2. **Fix while you read on.** Hand the feedback set to the fixer with [`references/fixer-brief.md`](references/fixer-brief.md). In the same turn, give the user pass 2 on the same commit. Mark which findings the fixer may already be changing.
3. **Pass 2 feedback.** Combine the user's reply with their remarks on the fixups so far into the next feedback set. Send it to the fixer.
4. **Show the fixups.** When the fixer reports, check its work yourself: run `scripts/frontier status` and read the diffs. Then show the user each pending fixup: what it changes, which feedback it answers, and every decision the fixer took alone. List fixes folded into unreviewed commits in one line each.
5. **Repeat** steps 3 and 4 until no feedback is open. Save anything parked for a later commit with `scripts/frontier note --keep "<commit>: <text>"`.

## Move the frontier

Move when the user has approved the frontier commit and its pending fixups, and asks for it. Partial approval means another round.

1. Wait until the fixer is idle, and ask the user to unlock commit signing if the repository signs.
2. Run `scripts/frontier advance`. It folds the pending fixups into their commits and moves one commit forward.
3. On a conflict or a warning, follow what the script prints. The code at the tip should come out the same as before.
4. Run the project's checks, and confirm with `scripts/frontier status`.
5. Ask the user to run `/compact` and then say "continue". You cannot run it yourself. Stop there: pass 1 of the next commit starts in the fresh context.

After the last commit, run `scripts/check-each <base> -- <check command>`, summarise the review and its parked notes, and close it with `scripts/frontier finish`. Pushing stays the user's decision.

## When history changes

- The user wants a commit split, merged or reordered: the fixer does it, then runs `scripts/frontier set <commit>` for the part to review first.
- The branch was rebased or re-signed elsewhere: the script finds the frontier again by its subject.
- Undo the last rewrite: `refs/frontier-review/before-last-rewrite` holds the old tip. Ask the user before resetting to it.

## Surviving a compaction

The state file does the remembering. To load it without being asked, the user can add [`references/compact-hook.md`](references/compact-hook.md) to their settings once.
