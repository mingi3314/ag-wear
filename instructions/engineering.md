# Engineering Principles

## Design

- Prefer the simplest design that provides the required guarantees.
- Design interfaces around the needs of their consumers.
- Review decisions more closely when they have broad impact or are hard to reverse.

## Scope

Include structural changes needed for the requested outcome. Keep unrelated cleanup separate.

## Reliability and testing

- Match safeguards and verification effort to risk.
- Avoid changing production interfaces solely to make testing easier.
- Show representative inputs, actions, and expected outcomes before edge cases in tests.

## Documentation

Write for readers who were not part of the conversation.

Apply the `write-docstrings` skill when writing or revising docstrings.

# Browser use

For browser interaction, follow the `ego-browser` skill by default unless the user names a different browser or the task requires a tool `ego-browser` cannot provide.
