---
name: create-github-issue
description: Draft or file concise GitHub issues when the user wants to record a bug, engineering task, investigation, or open decision for later, leaving implementation design to the eventual implementer.
---

# Create GitHub Issue

Help someone who missed the discussion recognize the issue in a list and understand what needs attention when they open it. Keep registration lightweight so recording deferred work does not expand the active task.

## Describe the problem concisely

Use the conversation and evidence already available. Inspect only what is needed to make the issue accurate and understandable; registration does not require a root-cause investigation or solution design. Distinguish observations from hypotheses and material unknowns.

Name the affected behavior in the title and include the symptom, desired change, or question that distinguishes this issue from similar ones. For example, “Should guests keep access to shared files after a project is archived?” leaves the decision open. “Revoke guest access on archive” implies it is settled.

Open the body with what happens or is missing, when it matters, and how it affects people or systems. For a simple bug, the observation and impact can be enough. If an outcome is agreed, state it alongside the current gap. If the work is to investigate or decide, identify the question to answer.

Include evidence such as a reproduction, code link, or established requirement when it helps someone assess the issue.

Read and apply [better-docs](../better-docs/SKILL.md) when drafting the issue body. A short paragraph or a few bullets often suffice; omit empty sections, speculative checklists, and repetition. Follow applicable repository templates without padding optional sections.

## Leave solution design with the implementer

Do not make an implementation plan, choose an architecture, or prescribe code changes as part of registration. Describe agreed success criteria through observable behavior or concrete effects on understanding and maintaining the code.

Preserve explicit user requirements and agreed design decisions, including material reasons. Retain existing technical clues or possible approaches only when useful; distinguish confirmed facts from hypotheses and optional ideas from requirements. Do not invent approaches to fill out an issue. If the user explicitly requests implementation guidance, honor that scope and distinguish proposals from settled decisions.

Permission to file an issue alone does not settle a proposed solution. Do not derive acceptance criteria from an unapproved proposal, even in broader terms. Preserve the scope of an approved draft.

## Draft or file within scope

Keep each issue focused on a coherent problem. Recording it does not authorize fixing it or changing the current PR. Draft when asked for a draft; create on GitHub when creation is requested or already authorized. Discovery alone does not authorize filing.

Resolve the target repository from the request and context; ask if still ambiguous. Use available GitHub tools or `gh`. Make a focused check for an existing issue covering the same work; return a clear match instead of creating a duplicate. Do not update existing issues unless authorized.

With `gh`, preserve the exact body using a temporary file and `--body-file`. If creation has an uncertain outcome, check whether it succeeded before retrying; if that cannot be established, report the uncertainty and stop. Return the issue link, or the title and body for a draft.
