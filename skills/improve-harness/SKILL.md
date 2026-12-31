---
name: improve-harness
description: Diagnose agent failures and reassess whether existing instructions, skills, context delivery, or delegation still help. Use for improving the agent setup itself. Routine development follows its usual workflow.
---

# Improve Harness

## Identify the decision

Start with an observed failure or a rule whose value is uncertain. Trace what the agent loaded, when it received relevant information, and what survived handoffs. Consider whether better task context or a change in structure would address the cause.

## Decide what to keep

- Prefer principles over procedures. State the desired outcome and decision criteria. Leave the method to the agent unless a specific procedure provides a necessary guarantee or demonstrably improves results.
- Add a standing rule when a recurring or consequential failure warrants it and evidence shows the rule helps.
- Revisit temporary workarounds as models and workflows change. Would a more capable model still need this instruction? When the benefit is unclear and removal is low-risk and reversible, try simplifying or removing the rule. Watch for the original failure in subsequent work and restore guidance if needed.
- Preserve user preferences, project constraints, and approval requirements unless explicitly changed.

## Verify the effect

Define the expected improvement, observable success criteria, and behavior to preserve before testing. Check wording edits for clarity and unchanged intent. For behavioral changes, compare relevant alternatives on the same tasks. For structural changes, repeat trials as needed and include tasks held out from design and tuning.

Use independent sessions for generation comparisons. Match inputs, available evidence, and model settings. Withhold expected answers and previous outputs. Where feasible, hide version labels until scoring is complete. Compare outcomes, regressions, time, and cost.

Check installation, discovery, and actual use separately. Confirm the agent received the instructions and faced the relevant decision. Inspect the outputs yourself against the original examples and criteria. Record the decision, supporting evidence, and what remains untested. Stop when further trials are unlikely to change the decision.
