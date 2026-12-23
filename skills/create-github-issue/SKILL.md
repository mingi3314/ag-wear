---
name: create-github-issue
description: Draft or file concise GitHub issues when the user wants to record a bug, engineering task, investigation, or open decision for later, leaving implementation design to the eventual implementer.
---

# Create GitHub Issue

Read and apply [better-docs](../better-docs/SKILL.md) when drafting the issue body. Follow repository templates without padding optional sections.

## Make the work recognizable

Write a short task title that makes the affected behavior and requested action clear in an issue list. Distinguish a request to fix a bug from one to investigate a symptom or decide a policy. Avoid assuming a solution or outcome. For example, “Decide how to handle duplicate booking change alerts” keeps the decision open.

Open briefly with what happens, when, and who or what it affects. State the agreed outcome or ask the open question without assuming an answer. State limits that affect the outcome. Describe exclusions as limits of this change without making future guarantees. For a simple bug, the symptom and impact may suffice without headings or a recap.

When several rules define the outcome, group them under Markdown headings that name distinct concerns, such as eligibility and delivery. Keep each condition and its expected result in the same bullet.

## Give the next person enough to act and verify

Judge brevity by the effort it takes to understand the issue and act on it. Keep explanations that save the next person from repeating the investigation. Cut repetition, incidental details, and investigation history that does not affect a decision.

Use existing evidence. Inspect only what accuracy requires. Add examples or links only when they help someone reproduce the problem, verify the agreed outcome, or check what must stay unchanged. Keep open points only if they affect the next decision or action.

For an investigated problem, explain where and why it occurs to the extent known. Describe the existing behavior, data contracts, or constraints that explain the failure or establish the intended behavior, even when leaving implementation choices open. Distinguish confirmed facts from hypotheses and implementation proposals.

Preserve explicit requirements, agreed designs, and their reasons. Leave implementation choices open unless guidance is requested. Permission to file does not approve a proposed solution. Label useful proposals as such and never turn them into requirements or acceptance criteria, even in broader terms. Preserve the scope of an approved draft.

## Draft or file within scope

Keep each issue focused on a coherent problem. Recording it does not authorize fixing it or changing the current PR. Draft when asked for a draft; create on GitHub when creation is requested or already authorized. Discovery alone does not authorize filing.

Resolve the target repository from the request and context; ask if still ambiguous. Use available GitHub tools or `gh`. Make a focused check for an existing issue covering the same work; return a clear match instead of creating a duplicate. Do not update existing issues unless authorized.

With `gh`, preserve the exact body using a temporary file and `--body-file`. If creation has an uncertain outcome, check whether it succeeded before retrying; if that cannot be established, report the uncertainty and stop. Return the issue link, or the title and body for a draft.

## Review before filing

Reread the draft as someone picking up the issue later without the conversation. Where applicable, check that the body explains the user’s goal and symptoms, how actual behavior differs from expectations, what is known about how the problem occurs, what remains uncertain, and how to verify a fix.

Use these questions to review the draft without imposing an issue template or required sections. Revise if the answer to either is yes.

- Would the next person have to rediscover evidence we already have?
- Could the stated expectations be met while the original problem persists?
