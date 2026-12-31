---
name: github-design-tracking
description: "Organize ongoing engineering design in GitHub issues with a navigable design map, the issue body as the current design SSOT, and comments as investigation and decision history. Use to establish or maintain this workflow and connect accepted design to implementation tasks. Ordinary bug or task filing does not need this workflow."
---

# GitHub Design Tracking

## Maintain the design in the issue

The issue body is the reference for the current design and open questions. Make it understandable on its own. Follow the user's structure and project conventions.

- Organize the design around the main questions. Keep references stable as you expand a topic. Show each decision, its constraints and a brief reason. Link to the relevant discussion and authoritative policies.
- Keep proposals and unresolved choices distinct from accepted decisions. In conversation, focus on the question at hand, the assumptions it depends on and the tradeoffs that matter. Revisit earlier decisions when new evidence changes them.
- If an approved document becomes the source of truth, link to it and use the issue as a summary and task index.

## Preserve decision history

Use comments for significant evidence, alternatives, conclusions and remaining questions. Tie each comment to its topic. When a decision changes, explain why in a new comment and update the body to show the current decision.

Create or update issues, comments and tasks only when requested or already authorized. Check for an existing issue before creating one.

1. Read the latest body and relevant comments.
2. Record substantive decisions in comments. Preserve useful history in a comment before removing it from the body.
3. Refresh the body, incorporate intervening edits and link to the saved comments.

If a write has an uncertain outcome, read back before retrying. Stop and report uncertainty if you cannot confirm the result.

## Connect decisions to tasks

In the parent issue, state what each component guarantees on success and failure and how to verify the combined result. Split out independently actionable work within the requested scope. Make each task understandable on its own. Include the decision and rationale, accepted limits, dependencies, observable completion criteria and a link to the parent.

Distinguish prerequisites for starting, integrating and releasing. When decisions change, identify affected tasks and update their scope, order or checks when authorized.
