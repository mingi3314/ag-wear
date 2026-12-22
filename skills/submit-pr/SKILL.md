---
name: submit-pr
description: Create a GitHub pull request with a Korean title and a description that makes the purpose and approach easy to review.
---

# Submit PR

Use `gh` to create the pull request.

- Follow the repository's existing commit-title convention. If no clear convention exists, refer to previous merged PRs.
- Write the PR title and body in Korean.
- Find and follow the repository's pull request template (`.github/PULL_REQUEST_TEMPLATE.md`) if one exists.

## PR Description

Read and apply [better-docs](../better-docs/SKILL.md) when drafting the PR body. Check the body against the actual diff. Lead with the problem, what changed, and who is affected. Explain why the approach works and any tradeoff that matters to review. State what the checks demonstrated and where important uncertainty remains.

For example, “Two refunds on one payment caused the report to count the payment twice. The report now totals refunds per payment before joining, so each payment contributes once. The regression test covers two refunds. Historical reports have yet to be checked.”
