---
name: explain-pr-changes
description: Draft or post author-side inline comments on a GitHub pull request to explain why specific changes were made.
---

# Explain PR Changes

Put the reason for a change where the reviewer needs it. Read the diff and enough surrounding context to find choices whose rationale matters to the review and would be hard to infer. Write for a teammate who has read neither the PR description nor the preceding conversations. Give enough context to understand the constraint or tradeoff from the comment and nearby code alone. Prefer a concrete failure scenario or a small code example when it makes the reason clearer. When referring to a past decision, explain which options were compared and what the team learned. Ground the explanation in evidence and make any inference clear.

Use the PR description for the overall story and inline comments for questions that arise while reading a specific change. Explain the rationale at the relevant line even when the PR description or a discussion elsewhere covers the same point. Keep lasting constraints in the code or tests. Pick one representative location per decision. If nothing needs an inline explanation, return zero comments.

Draft each comment with its file and the smallest relevant line or range in the diff.

## Review as a reader

Before posting or editing, reread each draft alongside its code without relying on the PR description or earlier conversations. Check that a new reader can identify the problem, why this choice helps, and any limits that affect the outcome. Verify claims against the implementation, especially failure cases and exceptions. Revise unclear wording or overstated guarantees.

## Publish

Post only when authorized. Before posting, confirm the PR head and anchors still match the draft and check for duplicate inline comments at the same location. Submit a comment review and verify the posted locations. If the result is uncertain, check GitHub before retrying.
