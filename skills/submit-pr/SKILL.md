---
name: submit-pr
description: Create a GitHub pull request or revise its description with a Korean title and a description that makes the purpose and approach easy to review.
---

# Submit PR

Use `gh` to create or update the PR when authorized. Write the title and body in Korean. Follow the repository's commit-title convention. If the convention is unclear, check recent merged PRs. Use the repository's PR template when present.

Read and apply [better-docs](../better-docs/SKILL.md) to the body. Check the draft against the actual diff and verification records.

## Explain the change

Name the affected area and change in the title. Open with the problem, who it affects and what changes for them. Put material limits and rollout dependencies up front. Keep small changes brief. For refactoring, explain the structural change and the behavior it preserves.

Give reviewers enough context to follow the main path, including important failures and guarantees. Explain tradeoffs where they affect a decision. Use a small Mermaid diagram for branches, retries or handoffs that are hard to follow in prose. Check each transition against the implementation.

## Report verification

Distinguish tests added from checks actually run. State results, material gaps and any unverified assumptions. Describe expected benefits as goals until measured.

Before publishing, check that the title and body alone explain the change and its limits to a new reader.
