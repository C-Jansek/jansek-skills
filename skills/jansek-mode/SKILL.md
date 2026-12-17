---
name: jansek-mode
description: "Router skill to handle all kinds of user requests according to playbooks."
disable-model-invocation: true
metadata:
  credits:
    idea: pstack
    author: poteto
    url: "https://github.com/cursor/plugins/tree/main/pstack"
---

Requires the `grilling`, `tdd`, and `code-review` skills from [mattpocock/skills](https://github.com/mattpocock/skills). If they are not installed, tell the user and do not continue until they are.

Router skill to execute a playbook, chosen based on the specific request from the user.

### Playbooks

Playbook paths are relative to this skill's base directory.

| Task                    | Playbook                                  | Use when                                                                                                       |
|-------------------------|-------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Create or edit skill    | references/playbooks/write-skill.md       | User wants to create a new skill, or edit an existing skill.                                                   |
| Create or edit playbook | references/playbooks/write-playbook.md    | User wants to create a new playbook, or edit an existing playbook.                                             |
| Implement a feature     | references/playbooks/implement-feature.md | User wants to collaboratively specify and implement one existing work item through a reviewed merge request draft. |

When no playbook matches, stop here and tell the user.

When using subagents or providing context to other agents, mention it is part of a request handled by the 
`jansek-mode` skill and mention the current playbook.
This provides the other agent with the required context.

## External service approval gates (e.g. GitHub, GitLab)

Before every write operation to an external service (such as GitHub or GitLab), explain the exact operation, target, and change and wait for explicit approval.
Get separate approval before pushing a branch and before creating a merge request, pull request, issue, or comment.
Approval for one operation does not authorize another.
If an operation is not approved, leave it undone and report what remains.
