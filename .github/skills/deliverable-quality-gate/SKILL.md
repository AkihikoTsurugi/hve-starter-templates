---
name: deliverable-quality-gate
description: "Review phase deliverables or implementation evidence for completeness, consistency, source quality, traceability, risk, and validation. Use for PASS, CONDITIONAL, or FAIL gate decisions."
argument-hint: "Phase name or TASK-NNN"
---

# Deliverable Quality Gate

This is a read-only review procedure. The reviewer reports defects and evidence; the user owns approval.

## Common Checks

1. Required artifacts exist and preserve mandatory template sections.
2. Approved upstream inputs are used without silent contradiction.
3. Facts, inferences, assumptions, recommendations, and open questions are distinguishable.
4. Stable IDs resolve in both directions and orphan checks are complete.
5. Critical risks have owners, responses, triggers, and verification.
6. Claims of completion are supported by reviewable evidence.
7. Current-operation execution records follow `artifact-workflow` > `Record Execution Time`: start and end datetimes with UTC offsets from actual clock calls and a consistent elapsed duration. An unattempted clock call is a procedure finding. `時刻未記録` is acceptable only with recorded evidence that the terminal tool was absent or both commands failed; historical records whose time cannot be recovered are not findings.
8. `docs/project-status.md` follows `artifact-workflow` > `Update the Status Ledger`: every piece of work has a `作業ログ` row, no reviewed work is still `依頼済み` or `実行中`, and the `作業ログ` and `工程一覧` times match the order in which the work actually ran.
9. `artifact-workflow` > `Process Rules` were followed:
   - Every process ran through its owner, in order.
   - Parallel work ran only where those rules allow it.
   - No specialist output was written by the HVE Lead.
   - Each output's first creation record in `実行記録` ends no later than the start of the work that depends on it. Later update or review rows do not count.

   A skipped, reordered, or Lead-written process is a High finding.

## 短時間試作 Review

When `docs/project-status.md` selects `短時間試作`, review the prototype outcome using its `確認方法`. With `最後にまとめて確認`, review the consolidated outcome instead of failing each intermediate process for intentionally skipped documents. With `工程ごとに確認`, verify that each completed process has a recorded approval and that requested changes were resolved.

Require all of the following:

1. The kickoff-confirmed primary flow and exclusions are visible.
2. At least one `REQ`, `TASK`, and `TEST` connect the flow to actual validation evidence.
3. The focused validation command was executed and its real result is recorded.
4. Assumptions, skipped work, known limitations, and next risks are explicit.
5. No unresolved critical safety, security, privacy, compliance, destructive-operation, credential, or paid-resource decision is hidden.
6. Every process from 開始準備 to 最終確認 has a `作業ログ` row from its owner. Only クラウド構成 may be `対象外`.

For this mode:

- `PASS`: the primary flow meets its observable success check, validation passed, and no unresolved critical finding remains.
- `CONDITIONAL`: the primary flow was validated and is useful for learning, but documented non-critical limitations remain.
- `FAIL`: the primary flow is not runnable, required validation did not run or failed, evidence is fabricated or contradictory, or a critical safety condition remains.

Missing optional documents or broad coverage is not by itself a failure when the omission and impact are recorded. Do not lower the severity of security, privacy, data-loss, compliance, or fabricated-evidence findings.

## Phase Checks

### Research and Analysis

- Material claims have appropriate sources, dates, and confidence.
- Findings answer research questions and limitations are visible.
- Baselines have sources, units, periods, and owners.

### Product Definition

- Requirements trace to evidence and have observable acceptance criteria.
- Non-functional requirements are measurable.
- MVP inclusions and exclusions form a coherent outcome and have rationale.

### Architecture

- All approved MVP requirements have coverage.
- Material alternatives and trade-offs are compared.
- Security, data, operations, recovery, cost, migration, and proof activities are explicit.

### Delivery Planning

- Milestones have entry, exit, validation, and rollback criteria.
- MVP requirements map to dependency-ready tasks and planned tests.
- Estimates expose ranges and assumptions.

### Implementation

- Changes stay within approved task scope.
- Acceptance criteria have actual test or inspection evidence.
- Commands and results are recorded; skipped validation is not reported as passing.
- Documentation, task status, and traceability are updated.

### Cloud Deployment

Apply these checks only when a `デプロイ先` is recorded.

- No cloud command, cloud tool, or cloud skill ran before 設計 closed.
- Resources match the ADR and `delivery/deployment-plan.md`, and use the lowest-cost options that meet it.
- Preflight and preview results are recorded from actual runs.
- Approval follows `Cloud Deployment Lane`: one HIL in `通常`, or kickoff approval within the guardrails in `短時間試作`.
- Any access to an existing resource targets a resource the kickoff named, is listed in `deployment-plan.md`, is granted only through the app IAM role in the dedicated stack with least-privileged actions on that resource's ARN, leaves the existing resource and its resource-based policy unchanged, and has a recorded revoke method.
- No IAM user or access key was created, and no broad managed policy such as `AdministratorAccess` is attached.
- Every resource carries the `Project` and `Environment` tags, and resources that cleanup leaves behind are recorded.
- When Amazon Bedrock is used, the model or inference profile and the regions where it may process data match the ADR.
- The smoke check ran against the deployed endpoint, and its real result is recorded.
- The cleanup command is recorded.
- No secret appears in files, logs, or results.

## Severity

- **Critical**: unsafe outcome, fabricated evidence, approval bypass, or unrecoverable data/security risk.
- **High**: required artifact, acceptance evidence, major coverage, or decision rationale is missing.
- **Medium**: ambiguity or inconsistency that can materially affect implementation or verification.
- **Low**: localized clarity or maintainability issue with limited decision impact.

## Verdict

- `PASS`: exit criteria are met with no unresolved critical or high finding.
- `CONDITIONAL`: only explicit non-critical actions remain, with owners and due conditions.
- `FAIL`: required evidence, coverage, consistency, or validation is absent or contradictory.

List findings first, then coverage summary, verdict, required actions, and residual risks.
