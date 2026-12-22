# Install Agwear

With Git and Node.js 20+, install [Skul](https://github.com/sjquant/skul) and preview a global Codex install.

```sh
npm install --global @solaqua/skul@0.4.3
skul add mingi3314/ag-wear --global --agent codex --dry-run
```

**Back up your setup before applying.** The preview may show only the source and targets. Global changes affect all projects. Save the instruction file and any directories or links matching [these skills](../skills/) outside the install paths. Record symlink destinations and preserve local edits there too.

- **Codex** — `~/.agents/skills/` and `~/.codex/AGENTS.md`
- **Claude Code** — `~/.claude/skills/` and `~/.claude/CLAUDE.md`

Skul appends the [engineering principles](../instructions/engineering.md) by default. If you already have them, [install only skills](#choose-skills). Use `--root-instruction-mode replace` only to replace the **entire** instruction file.

## Apply to Codex

```sh
skul add mingi3314/ag-wear --global --agent codex
skul status --global
```

Restart Codex if needed, then try the [example](../README.md).

## Choose skills

For review alone, preview this selection and remove `--dry-run` to apply. Omit `--include root-instruction` to leave global instructions untouched.

```sh
skul add mingi3314/ag-wear --global --agent codex --dry-run \
  --include skills/pr-review-v2 \
  --include skills/simplify-design \
  --include skills/evaluate-review-feedback
```

Repeat `--include skills/<name>` for each dependency in the same skill directory.

- **Development.** For `discuss-build-review`, include the three review skills above plus `explain-clearly` and `track-pr-follow-ups`. For GitHub follow-ups, add `create-github-issue` and `better-docs`.
- **Writing.** `derive-tasks-from-decisions` uses `create-github-issue` for filing issues. Both `create-github-issue` and `submit-pr` use `better-docs`. The engineering principles call for `write-docstrings` when editing docstrings.
- **QA.** `feature-qa` uses `generate-qa-scenarios` and `run-staging-qa`. Staging browser runs need the separate `ego-browser` skill and ego lite CLI.
- **Services.** Configure GitHub CLI (`gh`) for GitHub workflows and its `gh stack` extension for `use-gh-stack`. `use-logfire` needs `logfire-cli` and `use-sentry` needs `sentry`. Keep credentials outside the repository.

## Claude Code

Replace `--agent codex` with `--agent claude-code` or pass both flags to target both tools. Preview before applying. Skul copies the same skills, so check for Codex-specific tools and delegation requirements. Invoke skills with `/better-docs` in Claude Code or `$better-docs` in Codex, for example.

## Update and edit

Skul installs copies. Before updating, move intentional edits back to a clone of [the source](https://github.com/mingi3314/ag-wear) or your fork. Commit and push to a repository you control, then use its owner and name once changes reach the default branch.

Skul 0.4.3 limits `skul update` to project installs. For global updates, repeat your original `skul add` with the same agents and selections. Preview with `--dry-run` first and check `skul status --global` afterward.
