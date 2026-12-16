# Document Writing Principles

A good document lets readers who missed the discussion find what they need, understand it as they read, and make their own decisions.

## 1. Audience and purpose

- **Find the reader's question.** A reader doing a task needs the first condition to check and the next action. A reader learning a concept needs a familiar situation that shows why it matters. A reader evaluating a decision needs the problem and the evidence behind the choice.
- **Supply the necessary premises.** Replace phrases like “as agreed” and “same as before” with the actual behavior. State a premise where the reader first encounters the conclusion that depends on it. Put conditions and exceptions beside the rule so readers can apply it when they open a section directly.
- **Match the depth to the decision.** A business reader asking why revenue doubled needs to know one payment was counted twice when matched to two refunds. An engineer preventing the error needs to know to sum refunds by payment before joining them. Give mixed audiences the shared conclusion first and put queries or implementation details in a separate section.
- **Use the reader's background.** Keep familiar technical terms and repository conventions. Explain unfamiliar terms at first use and make any premise or scope boundary they conceal explicit. If the audience is unspecified, assume a technically capable teammate who knows the repository and is new to this decision. Use private discussion to recover only the premises the reader needs.

## 2. Document scope

| Document | What readers need |
| --- | --- |
| Product specification | User-visible behavior, eligibility, and outcomes that survive layout changes |
| User guide | Actual control names and steps in the interface |
| Development guide or runbook | Preconditions, ordered steps, expected observations, and criteria for decisions along the way |
| Design document | Component responsibilities and relationships, and the requirements that explain the structure |
| Decision record | Alternatives considered, tradeoffs, and the evidence behind the choice |
| Issue | The problem, desired outcome, and decisions still open |
| PR | Implemented behavior, rationale, verification results, and unverified scope |

Ask whether the reader would need a detail if the design had worked this way from the start. Keep constraints and exceptions that change action today. Give the trigger and reason for a prohibition. Move abandoned approaches and superseded requirements out of the current procedure. Link to the decision record if the rationale or alternatives are useful. The [verification and incident examples](examples.md#2-document-scope) illustrate both choices.

## 3. Information hierarchy

Peers in a list should answer the same question at the same level of detail. Use one organizing criterion per level, such as reader goal or environment. Move an item that covers all its peers above the list. A subitem should develop the point immediately above it. Put a condition or exception that applies to one step underneath that step. State a condition that applies to several steps before the procedure. See [parallel items](examples.md#3-information-hierarchy).

## 4. Readability

- **Headings and emphasis.** Keep headings short and put the distinguishing term first so adjacent entries in a contents list are easy to tell apart. Place conditions and explanations in the opening prose. Emphasize only the terms that distinguish list items during a scan.
- **Paragraph density.** Give each paragraph a central thought. Split independently consulted rules into items. Keep sentences together when the reader needs both, as with a cause and its consequence. Remove repeated headings, recaps of the preceding sentence, and previews when a heading or link already shows what follows.
- **Sentence flow.** Name the actor again when responsibility changes. Use concrete actors and verbs when abstract nouns hide the action. Give separate sentences to distinct reader questions, such as the status of a proposed feature and what readers can do today. Use consistent terms. Group conditions first if the reader would otherwise have to hold several in mind to finish the sentence. When a transition feels abrupt, check for a missing premise.

See [headings and sentence flow](examples.md#4-readability).

## 5. Format

- Use bullets for independently consulted items. Number ordered steps and nest unordered checks inside the step where they apply.
- Use a table to compare cases on common criteria. Put a rule shared by all rows before the table.
- Use prose to explain how a cause leads to an effect.
- Use an example to make the result of an abstract rule concrete. Prefer one ordinary case and add an exception when it changes how the rule applies. Avoid analogies that need their own explanation.
- In code snippets, show which inputs change and what result to expect. Omit settings irrelevant to the decision.
- Use a diagram when readers need to see relationships or branching paths at a glance. Make clear whether an arrow means sequence or dependency. Omit visual material when reading the prose alone is equally easy.

See [line-oriented guidance](examples.md#5-format) for a Korean example of how bullet phrasing affects retrieval.

## 6. Accuracy of meaning

A reader should make the same decision after an edit. Compare the result with the source and preserve the reasons and conditions that could change the conclusion.

- **Scope.** Preserve who acts, what triggers the rule, how long it applies, and its exceptions. If a shift lead must count seals and confirm the count with the receiver, preserve the lead's responsibility and both obligations.
- **Obligation and recommendation.** Keep required actions, permitted alternatives, and preferred methods distinct. An imperative or a numbered step can make a recommendation look mandatory. Label recommendations where readers encounter them.
- **Decision and proposal.** State what applies today. Mark unresolved proposals as such when a reader's planning depends on them.
- **Fact and estimate.** Preserve uncertainty. Identify what needs confirmation when that uncertainty changes a decision.

See [reservation timing and recommendation strength](examples.md#6-accuracy-of-meaning).

## 7. Maintenance

Give each policy one governing source. Feature specifications state whether the shared policy applies and link to it. Explain the scope and rationale of local exceptions. Operational guides summarize the conditions and exceptions people need at the point of action, with a link to the governing policy. When the policy changes, check the summaries that depend on it. See [policy and tool guidance](examples.md#7-maintenance).

## Review questions

Choose a real problem the reader would solve using the document. Use these questions to diagnose where they hesitate.

1. **Scan** — Can readers find the needed section from the short headings? Does an item at the same level cover all the others?
2. **Read** — Can readers find each premise in time without the discussion? Does a paragraph carry several independent rules? What did readers have to infer or go back to check?
3. **Apply** — Do the instructions match the actual agreement in both an ordinary case and an exception? Could human readers struggle with a passage that an AI reads easily?

## Sources

- ISO 24495 public material on [general principles](https://webstore.ansi.org/preview-pages/ISO/preview_ISO%2B24495-1-2023.pdf), [legal communication](https://webstore.ansi.org/preview-pages/ISO/preview_ISO%2B24495-2-2025.pdf), and [scientific writing](https://www.iso.org/standard/86938.html).
- Toss on [eight writing principles](https://toss.tech/article/8-writing-principles-of-toss) and [how technical writers improve documentation](https://toss.tech/article/technical-writing-5).
- Diátaxis on [identifying what the reader needs](https://diataxis.fr/compass/).
