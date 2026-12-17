---
name: process-review-comments
description: "Implement actionable code changes from merge request or pull request comments in separate commits, and report outstanding discussions."
disable-model-invocation: true
---

The user provides a link to a merge request; on GitHub that is a pull request. If not, stop and ask which merge request to process.

Use the CLI or API of the host in the link: `glab` for GitLab, the `github` skill for GitHub.
Do not push any changes or perform any write action to the host.
Inspect the merge request and identify its source branch and unresolved review discussions.
If the host refuses access to the review discussions, report that and ask the user to paste them.
If there are no unresolved comments, inform the user and stop.

If the working tree is not clean, stop and report this before switching branches.
Otherwise, check out the merge request's source branch and inspect the changed code and files related to its comments.

For each unresolved comment that clearly requests a code change, use a separate invocation of the `implementation` skill.
Pass only that comment as the work item, along with its permalink, surrounding diff, and any directly related code context.
Process comments sequentially so each one's commits remain separate from the others.

Do not reply to, resolve, or reopen discussion threads unless requested by the user.
Leave questions, clarifications, and discussion-only comments for the user.
At the end, report each such outstanding comment in this format:

> Outstanding discussion comment by [reviewer] about [content] ([link to comment]).

Report the commits created for code-change comments separately, including their hashes. 
Also list any outstanding discussion comments using the format above.
