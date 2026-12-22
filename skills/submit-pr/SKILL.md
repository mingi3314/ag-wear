---
name: submit-pr
description: Create a GitHub pull request with a Korean title and a description that makes the purpose and approach easy to review.
---

# Submit PR

Use `gh` to create the pull request.

- Follow the repository's existing commit-title convention. If no clear convention exists, refer to previous merged PRs.
- Write the PR title and body in Korean.
- Find and follow the repository's pull request template (`.github/PULL_REQUEST_TEMPLATE.md`) if one exists.

## Show what changes

Read and apply [better-docs](../better-docs/SKILL.md) when drafting the PR body. Check the title and body against the actual diff and available evidence. Label relevant inferences and omit unsupported details.

Name the affected area and the change in the title. Briefly explain the problem, its impact, and how behavior changes. For a refactor, name the structural change, its purpose, and the behavior it preserves. Keep any condition, exclusion, or rollout dependency that changes that conclusion in the opening. For a small change, build on the title in a few sentences without extra headings or repetition.

## Support the review

When it helps reviewers understand the change without reading the code, trace the main flow as implemented. Explain what each relevant component does and what it receives, sends, or stores. Use the evidence to explain which results callers can rely on and what happens on important failures. Mention internal algorithms or classes only when they affect a design choice or review decision.

When reviewers need to assess several topics, use Markdown headings that distinguish them, such as how the fix works and how it was verified. Explain design choices, tradeoffs, or release order only where they matter. Use an example or diagram if it clarifies a complex flow.

Distinguish what added tests assert from what execution records confirm. Report only verified results and flag material gaps. When several checks or gaps matter, give each a bullet that states its scope and status. Keep conclusions visible and collapse only long raw output worth retaining.
