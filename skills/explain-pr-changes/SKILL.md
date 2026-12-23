---
name: explain-pr-changes
description: Draft or post author-side inline comments on a GitHub pull request to explain why specific changes were made.
---

# Explain PR Changes

Put the reason for a change where the reviewer needs it. Read the diff and enough surrounding context to find choices whose rationale matters to the review and would be hard to infer. Explain the constraint or tradeoff in a sentence or two. Ground the explanation in evidence and make any inference clear.

Keep PR-wide decisions in the PR description and lasting constraints in the code or tests. Check the PR description and existing discussion for equivalent explanations. Pick one representative location per decision. If nothing needs an inline explanation, return zero comments.

Draft each comment with its file and the smallest relevant line or range in the diff. Post only when authorized. Before posting, confirm the PR head and anchors still match the draft and check for new duplicates. Submit a comment review and verify the posted locations. If the result is uncertain, check GitHub before retrying.
