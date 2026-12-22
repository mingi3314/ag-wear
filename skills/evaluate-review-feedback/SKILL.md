---
name: evaluate-review-feedback
description: Evaluate potential findings before reporting them or received feedback before acting. Check accuracy, reachability, impact, priority, and the cost of proposed remedies.
---

# Evaluate Review Feedback

Reviewers decide whether a finding is worth sharing. Authors independently decide whether and how to act on received feedback. Apply the relevant criteria yourself in either role. A valid problem can merit attention even when the suggested remedy costs too much.

For example, if a caller can silently lose a failed write, report the loss even if a proposed retry queue is excessive. If the caller already handles errors, propagating the failure may suffice.

## Evaluation criteria

- **Facts.** Check the relevant revision and supported versions. Distinguish public contracts, tested behavior, and expectations.
- **Reachability.** Verify the mechanism and its prerequisites separately. For runtime claims, trace a plausible production path. When dependency behavior matters, prefer matching upstream source and a real reproduction. Mocks only show control flow. For comprehension costs, identify the task and the hidden obligation or missing context.
- **Impact.** Consider likelihood under failure conditions, severity, blast radius, detectability, and recovery. Keep rare catastrophic or silent failures visible. State assumptions where evidence runs out.
- **Remedy.** Compare leaving the behavior alone, clarifying the contract, a smaller repair, or an upstream fix. Weigh the benefit against regression risk and maintenance costs such as new states, cancellation paths, compatibility obligations, and tests.

Explain the decisive evidence and remaining uncertainty. Keep validity, priority, and recommended action separate. Authors may use these outcomes when useful.

- `ACCEPT`: implement substantially as requested.
- `ACCEPT_SIMPLIFIED`: address the issue with a smaller change.
- `CONTRACT_ONLY`: clarify the contract or seek agreement to revise it.
- `DEFER_NEEDS_EVIDENCE`: require stronger reachability or operational evidence.
- `UPSTREAM`: avoid local complexity until the dependency provides the needed primitive.
- `REJECT`: the claim or its prerequisites do not hold.

For a standalone assessment, default to analysis only. Within an authorized implementation, apply these criteria to guide repairs. Posting or resolving GitHub comments and submitting reviews each require authorization.
