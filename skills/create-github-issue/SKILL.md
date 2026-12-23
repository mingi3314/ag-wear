---
name: create-github-issue
description: Draft or file GitHub issues when the user wants to record a bug, engineering task, investigation, or open decision for later, leaving implementation design to the eventual implementer.
---

# Create GitHub Issue

Read and apply [better-docs](../better-docs/SKILL.md) when drafting the issue body. Follow repository templates without padding optional sections.

## Make the work recognizable

Write a short task title that makes the affected behavior and requested action clear in an issue list. Distinguish a request to fix a bug from one to investigate a symptom or decide a policy. Avoid assuming a solution or outcome. For example, “Decide how to handle duplicate booking change alerts” keeps the decision open.

Open briefly with what happens, when, and who or what it affects. State the agreed outcome or ask the open question without assuming an answer. State limits that affect the outcome. Describe exclusions as limits of this change without making future guarantees. For a simple bug, the symptom and impact may suffice without headings or a recap.

When several rules define the outcome, group them under Markdown headings that name distinct concerns, such as eligibility and delivery. Keep each condition and its expected result in the same bullet.

## Give the next person enough to act and verify

Preserve information readers need to understand, evaluate, and resolve the issue. Remove repetition and details that do not contribute to those goals.

Use existing evidence. Inspect only what accuracy requires. Include the facts needed to start in the issue itself. Link to deeper context with a short indication of what to check there, especially when a previous PR illustrates an edge case but its design is optional.

For an investigated problem, explain where and why it occurs to the extent known. Describe the existing behavior, data contracts, or constraints that explain the failure or establish the intended behavior, even when leaving implementation choices open. Distinguish confirmed facts from hypotheses and implementation proposals.

Preserve explicit requirements, agreed designs, and their reasons. Leave implementation choices open unless guidance is requested. Permission to file does not approve a proposed solution. Label useful proposals as such and never turn them into requirements or acceptance criteria, even in broader terms. Preserve the scope of an approved draft.

When a constraint affects the design, pair the required guarantee with any explicitly accepted tolerance or fallback. For example, “If the daily import fails, keep showing the last complete report with its original timestamp. The next scheduled run can refresh it.” Never infer a tolerance from silence.

Make ambiguous outcomes testable with a representative input and an observable result. For example, “After a $20 partial refund on a $50 sale, the original sale date shows $30 and one sale.” Specify a test method only when it matters to the evidence required.

Keep open points only when they affect the next action. Say what needs a decision before work can proceed and what can proceed independently.

## Draft or file within scope

Keep each issue focused on a coherent problem. Recording it does not authorize fixing it or changing the current PR. Draft when asked for a draft; create on GitHub when creation is requested or already authorized. Discovery alone does not authorize filing.

Resolve the target repository from the request and context; ask if still ambiguous. Use available GitHub tools or `gh`. Make a focused check for an existing issue covering the same work; return a clear match instead of creating a duplicate. Do not update existing issues unless authorized.

With `gh`, preserve the exact body using a temporary file and `--body-file`. If creation has an uncertain outcome, check whether it succeeded before retrying; if that cannot be established, report the uncertainty and stop. Return the issue link, or the title and body for a draft.

## Review before filing

Reread the draft as someone picking up the issue later without the conversation. Where applicable, check that the body explains the user’s goal and symptoms, how actual behavior differs from expectations, what is known about how the problem occurs, what remains uncertain, and how to verify a fix.

Use these questions to review the draft without imposing an issue template or required sections. Revise if the answer to either is yes.

- Would the next person have to rediscover evidence we already have?
- Could the stated expectations be met while the original problem persists?
