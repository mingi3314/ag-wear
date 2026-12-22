---
name: create-github-issue
description: Draft or file concise GitHub issues when the user wants to record a bug, engineering task, investigation, or open decision for later, leaving implementation design to the eventual implementer.
---

# Create GitHub Issue

Read and apply [better-docs](../better-docs/SKILL.md) when drafting the issue body. Follow repository templates without padding optional sections.

## Make the work recognizable

Name the affected behavior and the distinguishing symptom, desired change, or open question in the title. “Should guests keep access to shared files after a project is archived?” leaves the decision open. “When should guest access end?” assumes it must end.

In the first paragraph, explain what happens, when, and how it affects people or systems. Describe the agreed experience or ask the open question without assuming an answer. Include limits that change how readers understand the outcome. Describe exclusions as limits of this change without making future guarantees. A simple bug may need only the symptom and impact.

## Give the next person enough to act and verify

Use existing evidence. Inspect only what accuracy requires. Add examples or links only when they help someone reproduce the problem, verify the agreed outcome, or check what must stay unchanged. Separate observations from hypotheses. Keep open points only if they affect the next decision or action.

Preserve explicit requirements, agreed designs, and their reasons. Leave implementation choices open unless guidance is requested. Permission to file does not approve a proposed solution. Label useful proposals as such and never turn them into requirements or acceptance criteria, even in broader terms. Preserve the scope of an approved draft.

## Draft or file within scope

Keep each issue focused on a coherent problem. Recording it does not authorize fixing it or changing the current PR. Draft when asked for a draft; create on GitHub when creation is requested or already authorized. Discovery alone does not authorize filing.

Resolve the target repository from the request and context; ask if still ambiguous. Use available GitHub tools or `gh`. Make a focused check for an existing issue covering the same work; return a clear match instead of creating a duplicate. Do not update existing issues unless authorized.

With `gh`, preserve the exact body using a temporary file and `--body-file`. If creation has an uncertain outcome, check whether it succeeded before retrying; if that cannot be established, report the uncertainty and stop. Return the issue link, or the title and body for a draft.
