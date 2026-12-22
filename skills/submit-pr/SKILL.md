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

Name the affected area and the change in the title. Read the title and first sentence together. Can a reviewer tell what problem the change addresses and why it matters? If the next sentence explains why an opening example matters, lead with that explanation. Keep the example only if it adds insight. Make clear in prose alone how behavior changes and who or what is affected. For a refactor, name the structural change, its purpose, and the behavior it preserves. Keep conditions, exclusions, and rollout dependencies that change the conclusion up front. Put deployment steps with the implementation details. For a small change, build on the title in a few sentences without extra headings or repetition.

## Support the review

When it helps reviewers understand the change without reading the code, trace the main flow as implemented. Explain what each relevant component does and what it receives, sends, or stores. Use the evidence to explain which results callers can rely on and what happens on important failures. Mention internal algorithms or classes only when they affect a design choice or review decision.

When reviewers need to assess several topics, use Markdown headings that distinguish them, such as how the fix works and how it was verified. Explain design choices, tradeoffs, or release order only where they matter.

Distinguish what added tests assert from what execution records confirm. Report only verified results and flag material gaps. When several checks or gaps matter, give each a bullet that states its scope and status. Keep conclusions visible and collapse only long raw output worth retaining.

## Visual aids

When reviewers would have to piece together branches, merges, or retries across steps or actors, place a small Mermaid diagram beside the relevant explanation. Use a table or list for simple comparisons across conditions. Prose usually suffices for a small change.

Focus each diagram on one question. Trace a concrete input or action to an observable outcome. Aim for 4–8 nodes and prefer a left-to-right layout when it reads easily. Keep key exceptions and limits in the prose without repeating the diagram step by step.

Check each arrow, branch, and guarantee against the evidence. Omit unsupported outcomes. For example, a wait limit alone does not establish success at timeout.
