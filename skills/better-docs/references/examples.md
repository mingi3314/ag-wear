# Principles in Practice

These examples use fictional policies and systems. The [principles](principles.md)
explain when to apply each technique.

## 1. Audience and purpose

A report joined one payment to two refunds and counted the payment twice.
Business readers need the cause and maintainers also need the repair.

**Don’t**

```markdown
The report has the fan-out issue discussed earlier.
```

Readers need the earlier discussion to understand the error.

**Do**

```markdown
The report matched one payment to two refunds and counted the payment
twice. To prevent double counting, sum refunds by payment before joining
them to the payment records.
```

The paragraph gives both the cause and the repair.

**Better**

```markdown
### Why revenue doubled

The report matched one payment to two refunds and counted the payment
twice.

### Repair the report

Sum refunds by payment before joining them to the payment records.
```

The headings let readers go straight to the explanation or the repair.

## 2. Document scope

A guide tells operators what to verify in each environment.

**Don’t**

```markdown
We decided against a separate staging environment. Verify calculation
rules and check for regressions using synthetic data locally and in CI.
In production, compare live totals with the ledger.
```

The discarded option delays the procedure.

**Do**

```markdown
Verify calculation rules and check for regressions using synthetic data
locally and in CI. In production, compare live totals with the ledger.
```

Both current checks remain.

**Better**

```markdown
| Environment | What to verify |
| --- | --- |
| Local and CI | Use synthetic data to check rules and regressions. |
| Production | Compare live totals with the ledger. |
```

The table is useful when operators look up the check by environment.

### A constraint that still applies

During an outage, the reporting job stays paused if the replica is
unreachable. Redirecting traffic to the primary would increase its load.

**Don’t**

```markdown
If the replica is unreachable during an outage, keep reporting paused.
```

The instruction leaves the fallback and its risk unstated.

**Do**

```markdown
If the replica is unreachable during an outage, keep reporting paused.
Redirecting reporting traffic to the primary would increase its load.
Keep that traffic off the primary during the outage.
```

The trigger, restriction, and reason stay together.

## 3. Information hierarchy

Both environments use a fresh export. Development uses a fixture.
Production checks row counts and flags missing items.

**Don’t**

```markdown
- Use a fresh export for every environment.
- Use a fixture in development.
- Check row counts in production.
- Flag missing items in production.
```

The list mixes a shared prerequisite with environment-specific checks.

**Do**

```markdown
Use a fresh export for every environment.

- **Development** — Use a fixture.
- **Production** — Check row counts and flag missing items.
```

The prerequisite sits above two peer items.

**Better**

```markdown
Use a fresh export for every environment.

- **Development** — Use a fixture.
- **Production**
  - Check row counts.
  - Flag missing items.
```

Production readers can scan each check on its own.

## 4. Readability

### Short headings

When an inventory refresh reports a missing input file, check the latest
export job.

**Don’t**

```markdown
### What to do when an input file is missing during an inventory refresh

Check the latest export job.
```

The condition makes the heading hard to scan in a contents list.

**Do**

```markdown
### Missing inventory file

If the refresh reports a missing inventory file, check the latest export
job.
```

The heading names the problem. The body gives the trigger and action together.

### Separate reader questions

Returns staff need to know whether barcode scanning is planned and whether
they can accept a return today.

**Don’t**

```markdown
Although we are considering barcode scanning, you do not need a barcode
to accept returns today.
```

Readers have to find the policy status and today's procedure in the same sentence.

**Do**

```markdown
We are considering barcode scanning. You can accept returns without a
barcode today.
```

Each sentence answers one question.

## 5. Format

Staff lock the storage cabinet before closing the desk. If the lock fails,
they contact the person on duty and wait at the desk.

**Don’t**

```markdown
- Lockup before closing
- On-duty contact and wait if unsuccessful
```

The fragments leave readers to infer what to lock and where to wait.

**Do**

```markdown
- Lock the storage cabinet before closing the desk.
- If the lock fails, contact the person on duty and wait at the desk.
```

Each item gives the condition or timing alongside the action.

**Better**

```markdown
- **Normal closing** — Lock the storage cabinet before closing the desk.
- **Lock failure** — Contact the person on duty and wait at the desk.
```

The labels let staff jump to the item for their situation.

## 6. Accuracy of meaning

### Reservation eligibility and deadline

When a seat opens, email one person in waitlist order. Only that person can
reserve the seat during the 30 minutes after the email is sent.

**Don’t**

```markdown
When a seat opens, email someone on the waitlist. There are 30 minutes
to reserve the seat.
```

Readers have to infer who may reserve the seat and when the clock starts.

**Do**

```markdown
When a seat opens, email one person in waitlist order. For 30 minutes
after the email is sent, only the recipient can reserve that seat.
```

The wording gives the notification order, eligibility, and deadline.

**Better**

```markdown
When a seat opens, email one person in waitlist order.

- **Eligibility** — Only the recipient can reserve that seat.
- **Deadline** — The reservation window closes 30 minutes after sending
  the email.
```

Each common question has an answer readers can find separately.

### Recommended return-date marking

Writing the return date in pencil on the original envelope is recommended.
If the writing would smudge on that surface, a tag is allowed.

**Don’t**

```markdown
1. Write the return date in pencil on the original envelope.
   You may use a tag if the writing would smudge on that surface.
```

The numbered instruction turns the recommendation into a required step.

**Do**

```markdown
### Marking the return date

We recommend writing the return date in pencil on the original envelope.
You may use a tag if the writing would smudge on that surface.
```

The preferred method and permitted alternative stay together.


### Attachment limit and link preference

Attachments have a 35 MB limit. For attachments over 20 MB, recommend a link
when the recipient already has access. A 40 MB pilot is under review and
matters to readers planning a later handoff.

**Don’t**

```markdown
### Attachments

Use a link for anything over 20 MB. The attachment limit is moving to
40 MB.
```

The rewrite makes the link mandatory, drops the access condition, and presents a proposal as policy.

**Do**

```markdown
### Attachments

- **Limit today** — Attachments up to 35 MB are accepted.
- **Recommendation** — For files over 20 MB, prefer a link if the
  recipient already has access.
- **Pilot** — A 40 MB limit is under review.
```

Each line has its own scope and force.

## 7. Maintenance

An add-on follows the shared refund policy. For this example, unused passes
qualify, and the refund equals the unused balance. A calculator accepts the
unused balance and shows the refund amount.

**Don’t**

```markdown
### Shared refund policy

Unused passes qualify. The refund equals the unused balance.

### Add-on specification

Unused passes qualify. The refund equals the unused balance.
Enter the unused balance in the calculator to see the refund amount.
```

A policy change can leave the duplicated rule out of sync.

**Do**

```markdown
### Shared refund policy

Unused passes qualify. The refund equals the unused balance.

### Add-on specification

The [shared refund policy](#shared-refund-policy) applies.

### Calculator guide

Enter the unused balance. The calculator shows the refund amount.
```

The specification points to the rule and the guide describes the tool. A desk guide that needs an immediate eligibility decision can summarize the condition and link to the policy. Check that summary when eligibility changes.
