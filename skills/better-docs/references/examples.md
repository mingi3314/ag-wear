# Revision Examples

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

### 짧은 제목

갱신 중 재고 파일이 없다는 오류가 나오면 최근 내보내기 작업을 확인한다.

**Don’t**

```markdown
### 재고 갱신 중 입력 파일이 없다고 나올 때 처리하는 방법

최근 내보내기 작업을 확인하세요.
```

제목에 조건이 길게 달려 있어 목차에서 훑어보기 어렵습니다.

**Do**

```markdown
### 재고 파일 누락

갱신 중 재고 파일이 없다는 오류가 나오면
최근 내보내기 작업을 확인하세요.
```

제목은 찾을 말을 앞에 두고, 본문은 조건과 행동을 함께 알려 줍니다.

### 다른 질문에는 다른 문장

반납 담당자는 바코드 도입 여부와 지금 접수할 수 있는지를 확인한다.

**Don’t**

```markdown
바코드 도입을 검토하고 있으나 현재 접수에 필요하지는 않습니다.
```

검토 상태와 지금 할 수 있는 일을 한 문장에서 찾아야 합니다.

**Do**

```markdown
바코드 도입은 검토 중입니다.
지금은 바코드 없이 접수할 수 있습니다.
```

한 문장은 검토 상태에, 다른 문장은 현재 접수 조건에 답합니다.

## 5. Format

창구를 닫기 전에 보관함을 잠근다. 잠금에 실패하면 당직자에게 연락하고
창구에서 기다린다.

**Don’t**

```markdown
- 마감 전 잠금 완료
- 실패 시 당직 연락 및 대기
```

무엇을 잠그고 어디서 기다리는지 항목만 읽어서는 알기 어렵습니다.

**Do**

```markdown
- 창구를 닫기 전에 보관함을 잠급니다.
- 잠금에 실패하면 당직자에게 연락하고 창구에서 기다립니다.
```

조건과 행동을 한 항목에서 읽을 수 있습니다.

**Better**

```markdown
- **정상 마감** — 창구를 닫기 전에 보관함을 잠급니다.
- **잠금 실패** — 당직자에게 연락하고 창구에서 기다립니다.
```

상황을 나타내는 말만 강조하면 필요한 항목을 바로 찾을 수 있습니다.

## 6. Accuracy of meaning

### 예약 대상과 기한

자리가 나면 대기 순서에 따라 한 명에게 이메일을 보낸다.
발송 시각부터 30분 동안 그 사람만 해당 좌석을 예약할 수 있다.

**Don’t**

```markdown
자리가 나면 대기자에게 이메일을 보냅니다.
30분 안에 예약할 수 있습니다.
```

누구에게 예약 권한이 있고 언제부터 30분을 세는지 불분명합니다.

**Do**

```markdown
자리가 나면 대기 순서에 따라 한 명에게 이메일을 보냅니다.
메일 발송 시각부터 30분 동안
그 사람만 해당 좌석을 예약할 수 있습니다.
```

발송 순서와 예약 대상, 기한이 모두 드러납니다.

**Better**

```markdown
자리가 나면 대기 순서에 따라 한 명에게 이메일을 보냅니다.

- **예약 대상** — 메일을 받은 사람만 해당 좌석을 예약할 수 있습니다.
- **예약 기한** — 메일 발송 시각부터 30분입니다.
```

문의 내용에 따라 대상과 기한을 따로 찾을 수 있습니다.

### 반납일 표시 권고

원래 봉투에 연필로 반납일을 적는 방법을 권장한다.
글씨가 번지는 재질이면 꼬리표를 써도 된다.

**Don’t**

```markdown
1. 원래 봉투에 연필로 반납일을 적으세요.
   글씨가 번지는 재질이면 꼬리표를 써도 됩니다.
```

번호와 명령형 어미 때문에 권고가 필수 절차처럼 읽힙니다.

**Do**

```markdown
### 반납일 표시

원래 봉투에 연필로 반납일을 적는 것을 권장합니다.
글씨가 번지는 재질이면 꼬리표를 써도 됩니다.
```

권고와 대안을 같은 절에 둡니다.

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
