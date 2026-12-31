---
name: derive-tasks-from-decisions
description: Identify and track work that remains after a product requirement, policy, or design decision is settled. Use when asked what needs to change after a planning issue, decision record, or spec PR is finalized.
---

# Derive Tasks From Decisions

Identify the gap between an accepted decision and current behavior.

- **Confirm the decision.** Check the authoritative spec or merged change. For closed issues or PRs, verify what actually landed or was explicitly agreed. Flag open choices.
- **Trace current behavior.** Check affected entry points, data, tests or operations. Explain what already works. If a requirement change would simplify the work, explain the tradeoff and get agreement before relying on it.
- **Scope the remaining work.** Respect the requested owners. Group related changes by outcome and split independently deliverable work. Surface dependencies outside that scope and distinguish what must happen before implementation, integration or release.
- **Define completion.** Give each task its gap, rationale, accepted tolerances and observable acceptance criteria. For shared behavior, specify what each side provides and how to test the handoff. Assign end-to-end verification to the work that can exercise it.

Reuse existing tasks. When filing is requested or part of an agreed workflow, use [create-github-issue](../create-github-issue/SKILL.md), link the decision and established parent or project, then verify the issue and its links. For assessment requests, stop after reporting existing coverage, gaps and proposed tasks. Start implementation only when requested.
