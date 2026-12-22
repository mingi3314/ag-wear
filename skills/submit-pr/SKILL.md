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

Name the affected area and the change in the title. Open with the problem, who or what it affects, and why the change matters. Show how the experience or behavior changes. For a refactor, name the structural change, its purpose, and the behavior it preserves. Keep any condition, exclusion, or rollout dependency that changes that conclusion in the opening.

## Support the review

Add only what reviewers need to assess the diff, such as why the design works, which tradeoffs matter, or what must ship first. Distinguish what added tests assert from what execution records confirm. Report only verified results and flag material gaps. For small changes, build on the title in a few sentences without repeating it. For a complex flow, use an example or diagram if it makes the behavior easier to check. Keep conclusions visible and collapse only long raw output worth retaining.
