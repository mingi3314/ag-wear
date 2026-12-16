# Document Writing Principles

Readers who missed the discussion should be able to find what they need, understand it as they read, and make their own decisions.

## 1. Audience and purpose

### Reader questions

- Give a reader doing a task the first condition to check and the next action.
- Show a reader learning a concept why it matters in a familiar situation.
- Give a reader evaluating a decision the problem and the evidence behind the choice.

### Premises

- Replace references such as “as agreed” and “same as before” with the actual behavior.
- State a premise where readers first need it to understand a conclusion. Put conditions and exceptions next to the rule so readers can apply it from that section alone.
- Recover the premises the reader needs from the discussion and keep the private exchange out of the document.

### Depth

- Match the detail to the decision. A reader asking why revenue doubled needs to know that the report counted a payment twice when it matched two refunds. A maintainer needs to know to sum refunds by payment before joining.
- Give mixed audiences the shared conclusion first. Put queries and implementation details in a section for the readers who use them.
- When the audience is unspecified, write for a technically capable teammate who knows the repository and is new to the decision.

## 2. Document scope

### Document roles

| Document | What readers need |
| --- | --- |
| Product specification | Behavior, eligibility, and outcomes that survive layout changes |
| User guide | Actual control names and steps |
| Development guide or runbook | Preconditions, ordered steps, expected observations, and decision criteria |
| Design document | Component responsibilities, relationships, and the requirements behind the structure |
| Decision record | Alternatives, tradeoffs, and evidence behind the choice |
| Issue | The problem, desired outcome, and open decisions |
| PR | Implemented behavior, rationale, verification results, and unverified scope |

### Current design and history

- Ask whether readers would need the detail if the design had worked this way from the start.
- Keep constraints and exceptions that change action today. Give the trigger and reason for a prohibition.
- Move abandoned approaches and superseded requirements out of the current procedure. Link to the decision record if readers need the alternatives or rationale.

See [verification and incident guidance](examples.md#2-document-scope).

## 3. Information hierarchy

- Make peers answer the same question at the same level of detail.
  - Use one organizing criterion at each level, such as reader goal or environment.
  - Move an item that covers all its peers above the list.
- Put details beneath the item they develop.
  - Put a condition or exception for one step underneath that step.
  - State conditions shared by several steps before the procedure.

See [parallel items](examples.md#3-information-hierarchy).

## 4. Readability

### Headings and emphasis

- Keep headings short. Put the distinguishing term first so readers can tell adjacent headings apart.
- Move conditions and explanations into the opening prose.
- Emphasize the terms that distinguish items during a scan.

### Paragraphs

- Give each paragraph one central thought. Split independent rules into separate items when readers consult them separately.
- Keep sentences together when readers need both, as with a cause and its effect.
- Remove repeated headings, recaps of the preceding sentence, and previews that repeat what the heading or link already tells readers.

### Sentences

- Name the actor when responsibility changes. Use concrete subjects and verbs when abstract nouns hide an action.
- Give distinct questions their own sentences. Readers may need both the status of a proposed feature and what they can do today.
- Use the same term for the same concept. Keep familiar domain vocabulary, explain unfamiliar terms on first use, and reveal any premise or scope boundary that a term hides.
- Group conditions before the conclusion when readers would otherwise have to hold several in mind.
- Look for a missing premise when a transition feels abrupt.

See [headings and sentence flow](examples.md#4-readability).

## 5. Format

### Prose, lists, and tables

- Use bullets for items readers consult independently.
- Number steps readers follow in order. Nest unordered checks under the step where they apply.
- Use a table to compare cases on shared criteria. State rules that apply to all rows before the table.
- Use prose to explain how a cause leads to an effect.

### Examples and visuals

- Use a concrete example to show the effect of an abstract rule. Start with an ordinary case and add an exception if the reader would apply the rule differently. Skip analogies that need their own explanation.
- Show which inputs change and what result to expect in a code snippet. Omit settings unrelated to the decision.
- Use diagrams for relationships or branching paths. Make clear whether arrows represent sequence or dependency.
- Omit an example or visual when the prose alone is equally easy to understand.

See [list phrasing and scan cues](examples.md#5-format).

## 6. Accuracy of meaning

Compare an edit with its source. The reader should reach the same decision from the reasons and conditions that matter.

- **Scope.** Preserve the actor, trigger, time limit, and exceptions. If a shift lead must count seals and confirm the count with the receiver, keep both duties with the lead.
- **Obligation and recommendation.** Keep required actions, preferred methods, and permitted alternatives distinct. Label a recommendation where it appears, especially in a required procedure.
- **Decision and proposal.** State what applies today. Mark an unresolved proposal when a reader's plans depend on it.
- **Fact and estimate.** Preserve uncertainty. Say what needs confirmation when it affects a decision.

See [reservation timing and recommendation strength](examples.md#6-accuracy-of-meaning).

## 7. Maintenance

- Give each shared policy one governing source.
- State whether it applies in the feature specification and link to it. Explain the scope and rationale of local exceptions.
- Summarize the conditions and exceptions needed at the point of action in operational guides. Link to the governing policy.
- Check dependent summaries when policy changes.

See [policy and tool guidance](examples.md#7-maintenance).

## Review questions

Choose a problem the reader would solve using the document.

1. **Scan**
   - Can readers find the needed section from the short headings?
   - Does one item cover all the others at its level?
2. **Read**
   - Can readers find the premises in time without the discussion?
   - Does a paragraph carry multiple independent rules?
   - Where did readers have to infer a detail or go back to check?
3. **Apply**
   - Do the instructions match the actual agreement in an ordinary case and an exception?
   - Could human readers struggle with a passage that an AI reads easily?

## Sources

- ISO 24495 public material on [general principles](https://webstore.ansi.org/preview-pages/ISO/preview_ISO%2B24495-1-2023.pdf), [legal communication](https://webstore.ansi.org/preview-pages/ISO/preview_ISO%2B24495-2-2025.pdf), and [scientific writing](https://www.iso.org/standard/86938.html).
- Toss on [eight writing principles](https://toss.tech/article/8-writing-principles-of-toss) and [how technical writers improve documentation](https://toss.tech/article/technical-writing-5).
- Diátaxis on [identifying what the reader needs](https://diataxis.fr/compass/).
