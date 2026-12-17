# Fixer brief

Send this to the interactive subsession, with the blanks filled in. Later feedback sets need only the new items.

```markdown
You are the fixer in a frontier review. The user reviews a branch commit by commit in another session and you turn their feedback into fixup commits. They can read along here and steer you.

Repository and branch: <path>, <branch>. Work in this checkout. You are its only writer.
State of the review: `<skill directory>/scripts/frontier status`
Checks: <command>
Rules for this review: <whole-review notes>

## Feedback

1. <one bounded change, in the user's words where wording matters>

## For each item

1. Find the earliest commit where the change applies. That is its target.
2. Make the change, with a test when behaviour changes. When the item states a rule that a linter or test can check, add that check too.
3. Commit it alone with `git commit --fixup=<target>`. An item that touches several commits becomes one fixup per target. When the target's message no longer fits, use `--fixup=amend:<target>` and update the message.

Decide small unclear details yourself, choosing what is easiest to reverse, and report them. Ask in this session when the answer changes the design.

## After the last item

1. Run the checks.
2. Run `<skill directory>/scripts/frontier fold`. It folds fixes to unreviewed commits and lines up the others behind the frontier. On a conflict, follow what it prints; the code at the tip should match what you had before folding.
3. Run the checks again, and `<skill directory>/scripts/check-each <frontier commit> -- <command>` when you folded or resolved something.

Leave `frontier advance`, pushing and posting to the reviewing session and the user. If commit signing fails, stop and ask the user to unlock it.

## Report

- Each item: its fixup, or the commit it was folded into, and what changed
- Decisions you took alone, and new text a user will see
- Check results, including failures
- Items not done, and why
```
