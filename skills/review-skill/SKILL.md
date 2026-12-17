---
name: review-skill
description: "Review a handwritten skill or playbook provided by the user."
---

Requires the `grilling` skill from [mattpocock/skills](https://github.com/mattpocock/skills). If it is not installed, tell the user and do not continue until it is.

Read the provided skill or playbook file along with referenced files influencing its behavior.
Critique it using the `agent-language` skill. Verify that the skill or playbook adheres to the rules in the `agent-language` skill.
Display prioritized findings with references to line numbers to the user.

Return the findings or report when no findings remain.

If the user's intent with the skill or playbook is unclear, ask questions using the `grilling` skill to discover the intent.
