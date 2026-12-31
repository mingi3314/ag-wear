---
name: discuss-build-review
description: Discuss the direction of a development task, then implement, verify, arrange independent review, and assess readiness.
---

# Discuss Build Review

Resume from the current stage with the original request, prior decisions, and available evidence. Honor task-specific agreements about discussion, checks, review, and publication.

## Discuss the direction

For a new feature or meaningful change, first investigate the existing behavior and constraints. Use [explain-clearly](../explain-clearly/SKILL.md) to show the problem, how the proposed behavior differs, and why you recommend it. Walk through the main flow where it helps the user judge the direction. Show which component does what, which inputs it accepts and what it returns or writes, what the receiver can rely on, and what happens on important failures.

Invite the user to adjust the direction and wait for their response before implementing. Skip this pause for obvious tasks, an already agreed direction, or an explicit request to proceed immediately.

Own design and implementation within the agreed scope. Use [simplify-design](../simplify-design/SKILL.md) for material choices. Discuss internal details only when they affect the user's decision. If a requirement or agreement needs to change, or a missing requirement leads to materially different outcomes, explain the consequences and wait for agreement on that choice. Continue work that does not depend on the answer.

## Implement and verify

Implement the agreed behavior. Apply each decision within its agreed scope. If you hand off part of the work, share the relevant decisions, their rationale, and source material. Identify what remains open to judgment.

Use [track-pr-follow-ups](../track-pr-follow-ups/SKILL.md) to separate discoveries with their own outcomes. Inspect the actual change against the original request and agreements. If the user chose a specific approach, verify that the relevant execution path uses it. Run required checks and choose further evidence in proportion to the risk of the relevant failure modes. A wording edit may need only a diff check. A change to batch processing may need evidence that retries preserve totals without duplicate writes.

## Review the implementation

Follow explicit review instructions first. Otherwise, after your checks, request one independent review from one reviewer. You may skip it when the remaining risk and verification evidence indicate that review would add little.

Ask the reviewer to use [pr-review-v2](../pr-review-v2/SKILL.md) and assess simplification opportunities across the whole PR in that review. Request a brief list of findings for the implementer without a PR overview. Include priority, type, location, and evidence from the base and the change showing the trigger and impact. Separate open questions from confirmed findings.

Provide the original request, applicable decisions and constraints, relevant source material, and the precise change including new files. Identify open questions without prescribing conclusions. If independent review is unavailable, disclose the gap and its effect on readiness.

As the author, independently apply [evaluate-review-feedback](../evaluate-review-feedback/SKILL.md) to decide what warrants action. Make in-scope repairs and verify the affected behavior yourself. This ends the internal review round. Assess incoming PR feedback on its own merits without automatically starting another round.

## Assess readiness

The implementation is ready when the agreed outcome is supported by evidence, required checks and reviews are complete, and no material defect remains unresolved. Surface blockers, missing evidence, and decisions that still need the user. Summarize the result, important reasons, checks and limits, and any rollout dependencies.

Publish only as authorized. If you open a PR, remain responsible through merge readiness, addressing in-scope failures and feedback. Report pending checks and external dependencies accurately. Merging requires its own authorization.
