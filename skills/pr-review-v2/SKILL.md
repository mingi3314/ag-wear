---
name: pr-review-v2
description: Review a pull request, branch, or diff against a base for failure modes, maintainability, and design decisions. Use for PR review, branch review, code review, or diff audit when useful findings should include defects, comprehension barriers, design tradeoffs, and verification gaps instead of only high-severity bugs. Keep the review read-only unless the user explicitly asks for fixes.
---

# PR Review V2

Cover the perspectives yourself in a single review. For a focused request, concentrate on the question raised and its consequences.

## Review contract

- Keep the review read-only. Do not edit files, push commits, or post comments unless the user explicitly asks.
- Assess problems and their impact; leave final solution selection and implementation design to the author. Useful alternatives may be offered as optional proposals rather than prescribed fixes.
- Infer the base and head from PR metadata or repository defaults when safe. Ask only when ambiguity would materially change the review.
- Review only issues introduced or materially worsened by the change.
- Read repository guidance and enough surrounding code, callers, configuration, and tests to understand the change in context.
- Use repository-relative locations such as `src/file.ts:L10-L18`. Do not use GitHub blob URLs or absolute filesystem paths unless the user asks for links.
- Report only checks that were actually run. Do not expose secrets or run destructive commands.

## Review perspectives

### Failure perspective

Look for incorrect behavior, regressions, unsafe boundaries, broken contracts, and operational or verification gaps. Require a plausible path or concrete missing guarantee.

### Maintainer perspective

Read as a teammate who does not share the author's context. Notice where understanding requires rereading, guesswork, or distant context. Explain what creates that friction and what intent, responsibility, state, or invariant the code fails to communicate.

Compare what callers can infer from names, signatures, documentation, and usage with the actual contract. Report mismatches, hidden obligations, and avoidable call-site friction.

Treat meaningful comprehension cost as a finding even when no current defect is proven. Distinguish it from personal style preference.

### Decision perspective

Apply [simplify-design](../simplify-design/SKILL.md) to form an independent baseline from the original request, agreed decisions, and the base revision. Compare the proposed design against it.

Infer decisions from the code, PR context, and local patterns. Separate observed facts, inferred intent, and unknown constraints. Evaluate whether each material choice fits established requirements and constraints and whether its benefits justify its costs.

Across the whole change, look for code or state to remove, responsibilities to consolidate, and existing behavior to reuse while preserving agreed behavior and required guarantees. For each worthwhile proposal, cite evidence showing what it eliminates, why it works, and what costs remain.

Explore meaningfully better alternatives without treating their advantages alone as proof that the current implementation needs correction. If a simpler alternative depends on clarifying or revising a requirement, present it as a conditional proposal in `Discussion`. Respect settled choices unless new evidence changes the trade-off.

## Findings

Before reporting, apply [evaluate-review-feedback](../evaluate-review-feedback/SKILL.md) yourself to each candidate. Check the facts against the change, trace who encounters the problem and assess its impact. Keep a finding when it helps the author act or decide, even for a small impact or a real comprehension barrier. Drop speculation and personal preferences. A costly proposed fix can be discarded while retaining the underlying risk.

Classify each finding by its nature:

- `defect`: Incorrect behavior or a concrete product, security, data, compatibility, or operational risk.
- `maintainability`: A barrier to understanding, safely changing, testing, or owning the code.
- `design`: A consequential mismatch with established requirements or constraints, or a tradeoff whose concrete costs are not justified by its benefits.
- `verification`: Missing evidence needed to trust changed behavior, rollout, or recovery.

Prioritize each finding by the cost of leaving it unresolved:

- `Blocker`: Do not merge without resolving it.
- `Important`: Address it or consciously accept the material risk or cost.
- `Minor`: A useful improvement with localized impact that can safely wait.

Do not automatically rank maintainability or design findings as `Minor`. Treat importance and certainty as separate dimensions. Put a grounded concern that still needs evidence under `Needs verification` rather than silently dropping it. Merge repeated manifestations of the same cause into one finding with representative locations.

## Synthesis and output

Write in the user's language. For a focused question, answer it directly and include only relevant context. Keep simple reviews and reviews without findings brief.

For a full review, open with the PR link, then summarize `WHY` (the original problem and intended outcome), `HOW` (what changes in the main execution path), and `WHAT` (the difference someone can observe afterward). Label inferred intent. For a branch or diff without a PR, identify the comparison in place of the link.

Order findings by `Blocker`, `Important`, then `Minor`. Show the type in each title and omit empty priority sections. Write each finding once as a standalone GitHub comment draft an author can understand without the rest of the review. Cite the file and lines, describe when the issue arises, and explain what happens, what was expected, and why the difference matters. Include the evidence that ties the impact to this change.

Use a table or timeline when it clarifies tricky time boundaries, concurrent events, or differences between implementations.

After findings, include `Needs verification` only for grounded unresolved concerns. Include `Discussion` only when a design alternative or unresolved choice would materially help the author or user. Give each discussion a descriptive title and relevant location; explain enough context, concrete benefits and costs, and conditions or uncertainties for the proposal to be assessed. Order discussions by likely value, keep depth proportional to the decision, and omit empty sections.

End with a brief summary of the reviewed scope, checks actually run, and the outcome of the simplification assessment. If there are no findings, say so directly without inventing any.
