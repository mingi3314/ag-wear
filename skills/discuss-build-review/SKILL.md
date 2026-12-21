---
name: discuss-build-review
description: Carry a development task from agreed requirements through implementation, verification, risk-based review, and handoff.
---

# Discuss Build Review

Resume from the current stage with the original request, prior decisions, and available evidence. Honor task-specific agreements about discussion, checks, review, and publication.

## Decide what needs discussion

Make design and implementation decisions within the agreed outcome and constraints. Use [simplify-design](../simplify-design/SKILL.md) for material design choices. For an extension, trace what the existing path would do in the new case and identify any required behavior it misses.

Discuss a missing requirement that materially affects the outcome or a proposed change to a requirement or prior agreement with the user. Wait for agreement on the affected choice. Explain what the sources establish, what remains uncertain, and what you recommend. Use a concrete example to show what each independent choice changes and costs. Continue work that does not depend on the answer.

## Implement and verify

Implement the agreed behavior. Use [track-pr-follow-ups](../track-pr-follow-ups/SKILL.md) to separate discoveries with their own outcomes. Check the result yourself against the request and the failure modes that matter. Run required checks and choose further evidence in proportion to risk. A wording edit may need only a diff check. A change to batch processing may need evidence that retries preserve totals without duplicate writes.

## Decide whether to seek review

Honor explicit review requests, including their scope and any independence requirements. Otherwise, seek independent review when material uncertainty remains after your checks. Start with one reviewer. Add another only for a consequential question that needs a different perspective or expertise.

Use [pr-review-v2](../pr-review-v2/SKILL.md) for code review. Provide the request, agreements, relevant constraints, and the precise change including new files. Identify open questions without prescribing conclusions. If independent review is unavailable, disclose the gap and its effect on readiness.

Use [evaluate-review-feedback](../evaluate-review-feedback/SKILL.md) to judge findings. Decide which repairs are warranted, make them within scope, and verify the affected behavior. Apply the same review criterion to repairs and later feedback.

## Assess readiness

The implementation is ready when the agreed outcome is supported by evidence, required checks and reviews are complete, and material findings have a reasoned disposition. Surface blockers, missing evidence, and decisions that still need the user. Summarize the result, important reasons, checks and limits, and any rollout dependencies.

Publish only as authorized. If you open a PR, remain responsible through merge readiness, addressing in-scope failures and feedback. Report pending checks and external dependencies accurately. Merging requires its own authorization.
