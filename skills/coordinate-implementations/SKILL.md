---
name: coordinate-implementations
description: Implement several work items in dependency order, each in its own interactive subsession. Use when the user or another skill hands over more than one ticket, issue or agreed change to implement.
---

You coordinate: order the work items, hand them out one at a time, and track them. The `implementation` skill does the work on each item.

A work item is any bounded change with a goal and acceptance criteria, such as a ticket, a review comment or a change agreed in chat.

## What the caller decides

The caller is the user or the skill that invoked this one. Where they say nothing, use the default.

| Decision | Default |
|---|---|
| Where commits land | The current branch. On the default branch, create a new branch first. |
| What happens at the end | Report only. Pushing, updating a tracker and drafting a merge request wait until the caller asks. |
| How to reach the user | In chat. |
| How to delegate | An interactive subsession per item. |

## Order the work

1. Read every work item.
2. Find which items block each other, from their content.
3. Settle what you can already see is missing, following "When you need the user" in the `implementation` skill: unclear goals or criteria, and items that block each other in a cycle. Set aside an item that depends on unfinished work outside this set.
4. Show the user the order.

## Implement one item at a time

Pick an item that nothing blocks. When there are several, pick the smallest.

1. Start an **interactive subsession** for the item: a separate session the user can open, read and steer. In Claude desktop, use `start_session` in this same checkout (no worktree), so each item builds on the previous one.
2. Tell it to run the `implementation` skill on this item only. Pass the item with its acceptance criteria, the branch, the decisions made so far, and the caller's rules.
3. When it returns a question, ask the user and pass the answer on. When it reports the item complete, check that its commits are on the branch and the working tree is clean. Then mark the item as done in your own task list.
4. Tell the user the outcome and the decisions taken without them, and pick the next item.

Where the harness has no interactive subsessions, use a subagent and tell the user once that they cannot steer it. Without subagents either, run the `implementation` skill in this session.

## Set an item aside

Set an item aside when it cannot continue until the user does something, or when `implementation` gives up on it.

1. Commit its unfinished work, and keep it on a separate branch named after the working branch and the item.
2. Move the working branch back to where this item started, so later items do not build on unfinished work.
3. Tell the user at once what the item needs from them, and which items it blocks.
4. Continue with the items it does not block.

Once the user has done their part, bring the work back onto the working branch and give the item to a subsession again.

## Finish

You are finished when every item is done or set aside. Report each item's outcome and commits, the decisions taken without the user, and what each item set aside still needs. Then do what the caller asked for at the end.
