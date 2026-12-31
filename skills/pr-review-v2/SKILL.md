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

Form an independent baseline from the original request, agreed decisions, and the base revision. Compare the proposed design against it.

Infer decisions from the code, PR context, and local patterns. Separate observed facts, inferred intent, and unknown constraints. Evaluate whether each material choice fits established requirements and constraints and whether its benefits justify its costs.

Across the whole change, look for code or state to remove, responsibilities to consolidate, and existing behavior to reuse while preserving agreed behavior and required guarantees. For each worthwhile proposal, cite evidence showing what it eliminates, why it works, and what costs remain.

Explore meaningfully better alternatives without treating their advantages alone as proof that the current implementation needs correction. If a simpler alternative depends on clarifying or revising a requirement, present it as a conditional proposal in `Discussion`. Respect settled choices unless new evidence changes the trade-off.

## Findings

Before reporting each candidate, check the facts against the change, trace who encounters the problem and assess its impact. Keep a finding when it helps the author act or decide, even for a small impact or a real comprehension barrier. Drop speculation and personal preferences. A costly proposed fix can be discarded while retaining the underlying risk.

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

Write in the user's language. Answer focused questions directly. Keep simple reviews brief and say when you found no issues.

For an internal handoff to the implementer, summarize each finding with its priority, type and location. Cite evidence from the base and the change to show the trigger and impact. Separate open questions from confirmed findings.

For a full review outside that handoff, use the GitHub format below.

- Open with the PR link or identify the revisions compared. Summarize `WHY` (problem and goal), `HOW` (main execution path) and `WHAT` (observable change). Label inferred intent.
- Order findings by `Blocker`, `Important`, then `Minor`. Give each a type in its title and write it once as a standalone GitHub comment draft. Cite file and lines, trigger, expected and actual behavior, impact and evidence tying it to the change. Use a table or timeline when it clarifies the issue.
- Reserve `Needs verification` for grounded uncertainties and `Discussion` for consequential alternatives or open decisions. Give each discussion a descriptive title, location, benefits, costs and conditions. Order discussions by value. Omit empty sections.

Close with the scope reviewed, checks actually run and the outcome of the simplification assessment.
