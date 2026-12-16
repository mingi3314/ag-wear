# Revision Examples

These examples generalize editing cases and use fictional policies and systems. Each comparison illustrates a decision in the [principles](principles.md).

## 1. Audience and purpose

A reader opening a guide wants to understand why totals doubled.

- **Don’t** — “The report has the fan-out issue discussed earlier.”
- **Do** — “Joining a payment to two refunds made the report count the payment twice.”
- **Better** — Start with that explanation for everyone. In the repair section for maintainers, explain how to sum refunds per payment before joining. Readers can find the explanation at the depth they need.

## 2. Document scope

A reconciliation guide describes local checks and production verification.

- **Don’t** — “We decided against a separate staging environment. Use test data locally and in CI, then reconcile live results in production.”
- **Do** — “Run regression checks with synthetic data locally and in CI. In production, compare the live totals with the ledger.”
- **Better** — Use two peer bullets labeled **Local and CI** and **Production**. Each tells the operator what evidence to check in that environment.

An incident rule belongs in the guide if removing it would change an action. “If the replica is unreachable, keep the reporting job paused. Redirecting the traffic to the primary would increase its load during the outage.” This gives operators the trigger, action, and reason.

## 3. Information hierarchy

An inventory guide covers verification in development and production.

- **Don’t** — Put “Check the inventory in each environment,” “Use a fixture in development,” and two production checks at the same depth.
- **Do** — Move the shared goal above the list. Use **Development** and **Production** as peer items.
- **Better** — Put the two production checks under **Production**. If both environments require a fresh export, state that precondition before the list.

## 4. Readability

A long Korean heading can move its trigger and action into the body.

- **Don’t** — “재고 갱신 중 입력 파일이 없다고 나올 때 담당자가 처리하는 방법”
- **Do** — Use “재고 파일 누락” and open with “갱신 중 재고 파일이 없다는 오류가 나오면 최근 내보내기 작업을 확인하세요.”
- **Better** — If the operator also needs to know why, connect the cause to the next action in the same paragraph. “내보내기가 끝나지 않았다면 완료 후 다시 갱신하세요. 먼저 갱신하면 일부 품목이 빠질 수 있습니다.”

For separate reader questions, give each answer room. “바코드 도입은 검토 중이며 현재 접수에 필요하지 않습니다” is accurate. “바코드 도입은 검토 중입니다. 지금은 바코드 없이 접수할 수 있습니다” makes both the decision status and today's action independently findable.

## 5. Format

An operator checks a device before closing a desk. Use numbered steps when order determines the result. Use descriptive bullets when readers come back to check independent rules.

**Don’t** — Compressed fragments hide the action and timing.

> - 마감 전 잠금 완료
> - 실패 시 당직 연락 및 대기

**Do** — Use complete statements.

> - 창구를 닫기 전에 보관함을 잠급니다.
> - 잠금에 실패하면 당직자에게 연락하고 창구에서 기다립니다.

**Better** — Put each complete statement under its retrieval cue, keeping the exception with its action.

> - **정상 마감** — 창구를 닫기 전에 보관함을 잠급니다.
> - **잠금 실패** — 당직자에게 연락하고 창구에서 기다립니다.

A short value such as a deadline can still be a fragment under a specific label. Full sentences help when a bullet carries a condition and an action.

## 6. Accuracy of meaning

A waiting-list clerk needs to know who can reserve a newly available seat and for how long.

- **Don’t** — “자리가 나면 대기자에게 이메일을 보냅니다. 30분 안에 예약할 수 있습니다.”
- **Do** — “자리가 나면 대기 순서에 따라 한 명에게 이메일을 보냅니다. 메일 발송 시각부터 30분 동안 그 사람만 해당 좌석을 예약할 수 있습니다.”
- **Better** — Keep the notification sentence and give each common question its own label. **예약 대상** — 안내 메일을 받은 사람만 예약 가능. **예약 기한** — 메일 발송 시각부터 30분.

A return guide recommends writing the date in pencil on the original envelope. A tag is allowed when the surface smudges.

- **Don’t** — “2. 원래 봉투에 연필로 반납일을 적으세요.” The numbered imperative changes a recommendation into a required step.
- **Do** — “원래 봉투에 연필로 반납일을 적는 것을 권장합니다. 글씨가 번지는 재질이면 꼬리표를 써도 됩니다.”
- **Better** — Put those two sentences under **반납일 표시**, outside the required checklist. The exception stays with the recommendation.

For attachment policy, a 35 MB limit and a recommendation to share a link above 20 MB answer different questions. Use **Maximum** and **Recommendation** labels and retain the recommendation's condition that the recipient already has access. If a proposed 40 MB pilot affects a future handoff, identify it as under review and give the current limit separately.

## 7. Maintenance

An add-on follows the shared refund policy and uses a calculation tool.

- **Don’t** — Copy the eligibility rules and the formula into both the refund policy and the add-on specification.
- **Do** — Put eligibility and the formula in the policy. The add-on specification states that the policy applies and links to it. The tool guide explains the inputs and how to read the result.
- **Better** — If desk staff rely on a short guide, include the eligibility conditions they need at the desk and link to the policy. When eligibility changes, check the guide alongside the governing text.
