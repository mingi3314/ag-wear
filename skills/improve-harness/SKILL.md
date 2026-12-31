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
- When future reviewers may need the rationale for an instruction, record in the PR why it was added and what evidence would justify simplifying or removing it. Distinguish observed behavior from assumptions and user or project requirements.
- Revisit temporary workarounds as models and workflows change. Would a more capable model still need this instruction? When the benefit is unclear and removal is low-risk and reversible, try simplifying or removing the rule. Watch for the original failure in subsequent work and restore guidance if needed.
- Preserve user preferences, project constraints, and approval requirements unless explicitly changed.

## Design the evaluation

Define what should improve, how to observe it, and what must stay intact. For wording edits, check clarity and intent. For behavioral changes, compare alternatives on the same tasks. For structural changes, repeat trials as needed and include tasks held out from design and tuning.

Choose tasks that require the capability under test. Preserve the conditions that make the work difficult. Preserve access to the original evidence without giving away what agents must discover. Include cases that could overturn your preferred conclusion.

## Verify the effect

Use independent sessions for generation comparisons. Match inputs, available evidence, and model settings. Keep expected answers and other trials’ outputs out of generation sessions. Where feasible, hide version labels until scoring is complete.

Check installation, discovery, and actual use separately. Confirm the agent received the instructions and faced the relevant decision. Inspect the outputs yourself against the original examples and criteria. Compare outcomes, regressions, time, and cost.

If results look similar, check whether the evaluation could detect a meaningful difference before claiming equivalence. Limit conclusions to the conditions tested. Record the decision, evidence, and remaining uncertainty. Stop when further trials are unlikely to change the decision.
