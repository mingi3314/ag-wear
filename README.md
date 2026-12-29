![Agwear](docs/agwear.png)

# Give agents autonomy. Keep developers in control.

Agwear brings [engineering principles](instructions/engineering.md) and reusable skills to Codex. You decide how the software should behave. Codex handles the implementation.

## Philosophy

- **Start with behavior.** Understand each interface’s inputs, outputs and failure modes before changing it.
- **Keep it simple.** Add an abstraction only when a real requirement calls for it.
- **Check review findings.** Reproduce the problem when possible, then weigh its impact against the cost of a fix.
- **Write for the next reader.** Explain what changed and why without assuming anyone saw the conversation.

## Get started

Ask your agent to install Agwear.

> Install Agwear for Codex from <https://github.com/mingi3314/ag-wear> and preserve existing settings.

The shared instructions use the `ego-browser` skill by default for browser tasks. Install it separately if you plan to use that default.

Then try a change in your project.

```text
$discuss-build-review
Add undo for deleted drafts.
```

**Should undo survive a reload?** You and Codex settle questions like this before coding. Codex then implements and verifies the change.

By default, one independent reviewer takes one pass. Codex assesses the findings, makes any needed fixes in scope and verifies them.

## Skills

- [discuss-build-review](skills/discuss-build-review/SKILL.md) takes a feature from an open question to a verified change.
- [simplify-design](skills/simplify-design/SKILL.md) finds the smallest design that meets the requirements.
- [pr-review-v2](skills/pr-review-v2/SKILL.md) traces how a proposed change could fail.
- [evaluate-review-feedback](skills/evaluate-review-feedback/SKILL.md) helps decide which findings warrant a fix.
- [better-docs](skills/better-docs/SKILL.md) drafts and reviews guides for readers new to the project.

[Browse all skills](skills/)
