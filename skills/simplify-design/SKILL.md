---
name: simplify-design
description: Find the simplest complete way to change behavior when proposing a design, reviewing design decisions, or resolving feedback that adds complexity.
---

# Simplify Design

Start from the closest behavior that works. When extending an action to a new case, first try changing only when or where it is available. Choosing an action and overriding how it works are separate capabilities. Follow existing inputs through to completion. Recompute derived values with the existing rules, even if that changes the result in your example.

What required case would still fail? Before changing who decides a value, relaxing a check, or adding state, trace that need to the request, an agreement, or an actual constraint. An example you invented cannot establish a requirement. Check the scope of relevant sources.

Compare alternatives under the same conditions. If adjusting a requirement would simplify the design, explain what it would save and what would change. Preserve necessary guarantees and verification. When a design creates a problem, consider removing the decision that caused it before adding a workaround.
