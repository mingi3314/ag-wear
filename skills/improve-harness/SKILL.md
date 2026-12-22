---
name: improve-harness
description: Diagnose and validate changes to agent behavior through instructions, skills, context delivery, or delegation structure. Use for improving the agent setup itself. Routine development follows its usual workflow.
---

# Improve Harness

Start with an observed failure. Trace what the agent actually loaded, when it received relevant information, and what survived handoffs. Check competing explanations before editing. State the hypothesis, observable success criteria, and behaviors to preserve before testing.

Match the evidence to the change. Check wording-only edits for clarity and unchanged intent. Compare current and proposed behavior when a decision should change. For structural changes, repeat trials as needed and include tasks held out from design and tuning.

For generation comparisons, use independent sessions with matched original inputs, available evidence, and model settings. Keep expected answers and previous outputs out of the sessions. When feasible, hide version labels from the evaluator until scoring is complete. Compare outcomes, regressions, time, and cost against the preset criteria.

Inspect the proposed instructions and actual outputs yourself against the original examples and agreed criteria. If independent trials are unavailable, distinguish what inspection establishes from what remains untested.

Check installation and discovery separately from actual invocation. Confirm that the intended instructions reached the agent and exercised the behavior under test. Keep the current setup if the evidence does not support a change. If the failure points to structure, change it and test again. Stop when further trials are unlikely to change the decision. Record why candidates were adopted or rejected and what the evidence leaves uncertain.
