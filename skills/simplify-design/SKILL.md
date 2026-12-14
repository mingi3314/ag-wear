---
name: simplify-design
description: Find the simplest complete way to change behavior when proposing a design, reviewing design decisions, or resolving feedback that adds complexity.
---

# Simplify Design

What would you change given only the agreed requirements and the code before this change? Trace the closest existing behavior and identify what prevents it from meeting the goal. Check whether reusing that path or relaxing a constraint is sufficient and safe.

Justify new concepts by the concrete requirement or guarantee the simpler approach cannot satisfy. Compare alternatives against the same callers, data, and operating conditions. Preserve necessary safeguards and verification even when they cost more code.

When a design creates a problem, consider removing the decision that caused it before adding another workaround. Ground any proposed simplification in what can go away, how the remaining design still works, and which trade-offs matter.
