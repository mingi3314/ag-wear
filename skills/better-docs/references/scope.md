# Document Scope

| Document | What the reader uses |
| --- | --- |
| Product specification | User-visible behavior, eligibility, and outcomes that survive layout changes |
| User guide | Actual controls and steps |
| Technical guide or runbook | Preconditions, ordered actions, expected observations, and decision points |
| Design document | Responsibilities, interactions, and requirements that explain the structure |
| Decision record | Alternatives, tradeoffs, and evidence behind the decision |
| Issue or PR | The issue defines the problem, desired outcome, and open decisions. The PR records the implemented change, rationale, and verification limits. |

## Policy ownership

Identify the source that owns each shared rule. In a feature specification, state whether the rule applies and link to its source. Explain local exceptions and the reasons for them. In operational instructions, summarize the conditions people need at the point of action and link to the governing policy. Check those summaries when the policy changes.

A constraint earns space if a reader would act differently without it. For example, a monitoring runbook keeps a rule that stops operators from redirecting probe traffic to a shared endpoint during an outage. It gives the condition and the risk of overloading that endpoint.
