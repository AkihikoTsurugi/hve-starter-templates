---
name: artifact-workflow
description: "Manage the research-to-implementation artifact workflow, including the optional cloud deployment lane. Use when starting, continuing, gating, reopening, or handing off processes through project brief, research, requirements, architecture, delivery, implementation, cloud deployment, and review."
argument-hint: "Current process or desired workflow action"
---

# Artifact Workflow

## Source of State

Read `docs/project-status.md` first. It is the only process-status and approval ledger. Artifacts describe work; they do not grant their own approval.

Use plain Japanese in user-facing status and guidance. Prefer 工程, 作るもの, 完了の目安, 確認待ち, and 入力待ち（HIL） over phase, artifact, exit criteria, gate, and blocked.

## Processes

Run the processes in this order. Templates are in `docs/templates/`; outputs are under `docs/` unless a path says otherwise.

| # | 工程 | Owner | Template | Output path |
| --- | --- | --- | --- | --- |
| 1 | 開始準備 | `Hyper Velocity Engineering Lead` (`hve-kickoff`) | `project-brief.md` and the registers | `project/project-brief.md`, `project/source-register.md`, `project/decision-log.md`, `project/risk-register.md`, `project/traceability-matrix.md` |
| 2 | 調査 | `Market Researcher` | `research-report.md` | `research/01-market-landscape.md`, `research/02-alternatives.md`, `research/03-industry-patterns.md`; sources in `project/source-register.md` |
| 3 | 現状整理 | `Business Analyst` | `current-state-analysis.md`, `kpi-catalog.md` | `research/04-current-state.md`, `requirements/kpi-catalog.md` |
| 4 | 作るものの決定 | `Product Planner` | `product-requirements.md`, `mvp-prioritization.md` | `requirements/product-requirements.md`, `requirements/mvp-prioritization.md` |
| 5 | 設計 | `Solution Architect` | `data-design.md`, `architecture-decision.md`, `api-design.md`, `technology-selection.md` | `architecture/data-design.md`, `architecture/ADR-001-solution-architecture.md`, `architecture/api-design.md`, `architecture/technology-selection.md` |
| 6 | 実装準備 | `Delivery Planner` | `delivery-plan.md`, `test-strategy.md`, `implementation-task.md` | `delivery/delivery-plan.md`, `delivery/test-strategy.md`, `delivery/tasks/TASK-NNN-short-title.md` |
| 7 | 実装 | `Implementation Engineer` (`vertical-slice-implementation`) | The approved `TASK` file | `src/`, `tests/`, and the task's evidence section |
| 8 | クラウド構成 | `Cloud Engineer` | `deployment-plan.md` | `delivery/deployment-plan.md`, repository-root `infra/` (an AWS CDK app by default, or Terraform when the ADR names it) |
| 9 | 最終確認 | `Quality Reviewer` (`deliverable-quality-gate`) | None; read-only | Findings and one verdict returned to the HVE Lead |

クラウド構成 runs only when the kickoff records a `デプロイ先`; otherwise its row is `対象外`. It is a parallel lane, not a step between 実装 and 最終確認, as `Cloud Deployment Lane` describes.

Every process also updates `project/traceability-matrix.md` and, when affected, the decision log and risk register.

## Process Rules

These rules apply in both modes. They exist because speed pressure tends to cause three failures: skipped processes, reordered work, and documents updated after the fact.

1. **No skipped or reordered process.** Run every process in the order above through its owner. Time pressure shortens what a process produces; it never removes a process, changes its owner, or changes the order. Only クラウド構成 may be `対象外`, and only when no `デプロイ先` is recorded.
2. **The Lead does not write specialist outputs.** The HVE Lead writes the kickoff documents and `docs/project-status.md` only. Every other output comes from its owner, so each keeps its specialist's judgment.
3. **Write as you go.** A specialist writes each output file as soon as its content is decided, not in a batch at the end. An output is done only when all of these hold:
   - The file exists at its output path.
   - Its `実行記録` row has an end datetime.
   - `docs/project/traceability-matrix.md` contains every ID the work created or changed.
   - Its `作業ログ` row in `docs/project-status.md` is `終了`.

   The read-only `Quality Reviewer` is exempt: its output is the returned findings and verdict, which the Lead records.
4. **Parallel only where listed.** Run work in parallel only in these cases, because their outputs do not overlap:
   - 調査 with 現状整理.
   - クラウド構成 (準備) with 実装準備 and 実装.

   Everything else runs in order.
5. **Shared files and IDs.** `docs/project-status.md` and `docs/project/traceability-matrix.md` may be edited by parallel workers. Re-read the file immediately before each edit and change only your own rows. When parallel work creates IDs of the same type, the Lead reserves them in each handoff and writes them in the `作業` column of that `作業ログ` row, for example `予約ID: TEST-002`. Use your reserved IDs; when choosing a new ID, skip every ID reserved in `作業ログ`.
6. **Close, check, then start.** Close each process in this order, and start work that depends on it only after the last step:
   1. The owner returns, and its outputs meet rule 3.
   2. The Lead runs the transition check below. If any item fails, send the work back to its owner.
   3. The Lead records the end datetime and duration in `工程一覧` and sets the state the mode requires: `仮完了`, `入力待ち（HIL）`, or `確認待ち`.
   4. Dependent work may start once the process is `仮完了` or `完了`. A process in `入力待ち（HIL）` or `確認待ち` waits for the person.

   Transition check:
   - Each required output exists, or its skip is recorded in `省略した作業`.
   - Every `作業ログ` row of the process is `終了`.
   - The traceability matrix contains the IDs the process created.

### Completing a process in `通常`

1. Run each required template checklist, and check links, stable IDs, evidence, assumptions, and unresolved risks.
2. Request an independent quality review.
3. Close the process as rule 6 describes, with `確認待ち` as its state. Never invent a person's confirmation.
4. After explicit approval, record the approver and confirmation datetime, update the decision log, mark the row `完了`, and start the next process.

## 短時間試作

This section is the single definition of `短時間試作`. Agents and other skills refer to it instead of restating it.

Use this mode for a prototype or small MVP whose purpose is learning, demonstration, or usability checks. The kickoff confirms the outcome, one primary user flow, the time limit, excluded scope, `確認方法` (`工程ごとに確認` or `最後にまとめて確認`), and, only when the user asks for it, the `デプロイ先`.

```mermaid
flowchart LR
    K[開始準備] --> R[調査]
    K --> A[現状整理]
    R --> P[作るものの決定]
    A --> P
    P --> D[設計]
    D --> T[実装準備]
    T --> I[実装]
    I --> Q[最終確認]
    D -. デプロイ先があるとき .-> C1[クラウド構成: 準備]
    C1 --> C2[クラウド構成: デプロイ]
    I --> C2
    C2 --> Q
```

### Scope limits

At most two research questions that can change the prototype decision, one primary flow, and no more than three `REQ` IDs. Choose the simplest reversible design and add no optional infrastructure, integrations, or abstractions.

### Compact outputs

Each process keeps its owner from `Processes` and produces only this compact output:

| 工程 | Owner | Compact output |
| --- | --- | --- |
| 調査 | `Market Researcher` | One report at `research/01-market-landscape.md` covering all questions, and its sources in `project/source-register.md` |
| 現状整理 | `Business Analyst` | A short `research/04-current-state.md`; only the KPIs the success check needs, which may sit in that file. Research-dependent points are assumptions. |
| 作るものの決定 | `Product Planner` | `requirements/product-requirements.md` with up to three `REQ` IDs, acceptance criteria, and the MVP boundary |
| 設計 | `Solution Architect` | `architecture/ADR-001-solution-architecture.md` with the simplest reversible design and only the data and API detail the primary flow needs; with a `デプロイ先`, also the hosting choice and runtime contract |
| 実装準備 | `Delivery Planner` | One `delivery/tasks/TASK-NNN-short-title.md` with linked `REQ` and `TEST` IDs, acceptance criteria, a focused test plan, and a validation command |
| 実装 | `Implementation Engineer` | The working primary flow and its automated checks |
| クラウド構成 | `Cloud Engineer` | `delivery/deployment-plan.md`, the IaC, and the deployed prototype with its smoke-check result |
| 最終確認 | `Quality Reviewer` | One consolidated verdict |

Keep stable IDs only for the primary flow: at least one `REQ`, `TASK`, and `TEST`, plus an `ADR` when a material design choice exists. Skip other documents and record each skip, its reason, its effect, and when to create it later in `docs/project-status.md`.

Specialists accept an upstream process that is `仮完了` as their entry criterion and run their own lightweight self-check. The `Quality Reviewer` runs only the final review.

### Confirmation method

- `最後にまとめて確認`: close the process as `仮完了` (`Process Rules` rule 6) and start the next one without stopping.
- `工程ごとに確認`: close the process as `入力待ち（HIL）` (`Process Rules` rule 6), show the outputs, check result, omissions, risks, and assumptions adopted, and ask for `承認` or `修正` as `Wait for Human Input (HIL)` describes. After `承認`, record the approver and datetime, mark the row `完了`, clear HIL, and start the next process. After `修正`, capture a new start time, set the process to `作業中`, apply the changes, rerun the check, and ask again.
- Either way, 最終確認 ends at `確認待ち`.

An incomplete optional document is not a reason to stop: record the gap, protect the runnable primary flow, and carry the gap to 最終確認. With `工程ごとに確認`, also include the gap in that process's confirmation.

### Time budget

Each time the clock command runs, compute the elapsed time since the kickoff start and write `経過 X分 / 制限 Y分` in the `経過時間` row of `現在の状況`. When time runs short, shorten outputs and move optional behavior to known limitations. Never drop a process, a handoff, a status update, or the primary-flow tests to save time.

## Cloud Deployment Lane

Use this lane only when the kickoff records a `デプロイ先`, for example AWS. It applies in both modes.

### Nothing cloud-related before the architecture

Until 設計 is `仮完了` or `完了`, nobody inspects or changes a cloud environment. This means no `aws`, `cdk`, or `terraform` commands, no cloud MCP tools that read or change an AWS account, no account, quota, region, or Bedrock model-access queries, and no cloud deployment skills. Documentation-only tools, such as the AWS Knowledge MCP server, are allowed. The kickoff only records the target.

The needed resources are unknown until the architecture is fixed, so earlier checks waste time and may pick resources the design will not use.

### Lane steps

The lane has one `工程一覧` row, クラウド構成, with two `作業ログ` rows: 準備 and デプロイ. The row becomes `作業中` when 準備 starts and closes only after デプロイ, so it stays open while 実装準備 and 実装 move on. Each step waits only for the processes named in it.

1. **設計** (`Solution Architect`): choose the hosting service in the ADR from documentation only, with the region (`ap-northeast-1` unless the kickoff names another) and, when the app uses Amazon Bedrock, the model or inference profile and the regions where it may process data. Record the runtime contract the app must meet, such as listening port, configuration through environment variables, health-check path, and build output. The Delivery Planner puts the contract into the `TASK`, so the Implementation Engineer builds it in from the start.
2. **準備** (`Cloud Engineer`): start once 設計 is `仮完了` or `完了`, in parallel with 実装準備 and 実装. Create no resource in this step:
   - Write the resource list from the ADR into `delivery/deployment-plan.md` first, so the IaC has an approved list to follow.
   - Write the IaC for those resources.
   - Run read-only preflight checks: signed-in identity and account, region, availability of the planned services and sizes, Bedrock model availability when used, quota, and CDK bootstrap status.
   - Validate the IaC with `cdk synth` and `cdk diff`, or `terraform validate` and `terraform plan`.
   - Add the results and the cost estimate to `deployment-plan.md`.

   The Cloud Engineer does not edit `src/` or `tests/`. A runtime-contract gap goes to the Lead, who routes it to the `TASK` owner.
3. **デプロイ** (`Cloud Engineer`): start when 実装 is `仮完了` or `完了` with passing validation and the 準備 row is `終了`. Apply the approval rule below, then provision, deploy, run the smoke check, and record the endpoint and the cleanup command. Then close クラウド構成 as `Process Rules` rule 6 describes.
4. **最終確認** starts only when both 実装 and クラウド構成 are `仮完了` or `完了`, and includes the deployment evidence.

The smoke check uses one `TEST` ID that the Lead reserves for the Cloud Engineer. It links to the implementation `TASK` and its `REQ` IDs, because it verifies the same primary flow in the deployed environment. The Delivery Planner lists it in the `TASK` as run by the Cloud Engineer.

### Approval for creating resources

- `通常`: one `入力待ち（HIL）` right before provisioning. Show the resource list, region, types and sizes, cost estimate, `cdk diff` result with its IAM and security changes, `cdk bootstrap` when needed, any permissions on existing resources, and the cleanup and revoke steps.
- `短時間試作`: a kickoff request that names the `デプロイ先` is the user's approval to create the planned prototype resources, so there is no additional HIL. These guardrails apply:
  - Use one new, dedicated CloudFormation stack (or Terraform state) for this project and environment, named `<project>-<environment>`, with every resource tagged `Project` and `Environment`.
  - Deploy a non-production environment only: no real confidential or personal data and no custom domain or production traffic.
  - Use the lowest-cost or free options that satisfy the ADR, and only the resources in `deployment-plan.md`.
  - Use the AWS CLI profile in effect and its account, in the region the ADR records (`ap-northeast-1` by default). Record the profile name and the account alias or ID, never access keys or session tokens. Never create IAM users or access keys.
  - Inside the dedicated stack, create and update the planned resources freely, including redeploys and retries. Never modify or delete anything outside the stack, except the CDK bootstrap and the access below, and never run cleanup automatically.
  - CDK bootstrap: when the account and region have no `CDKToolkit` stack and `deployment-plan.md` lists the bootstrap, run `cdk bootstrap` once for that account and region. It creates a shared stack outside the dedicated stack, so record it and note that cleanup of the dedicated stack does not remove it. Never run it again when `CDKToolkit` already exists, because that updates a shared resource.
  - Access to an existing resource: when the kickoff request names an existing resource that the app uses, for example an existing S3 bucket or Bedrock inference profile, and `deployment-plan.md` lists the access, grant it. All of these must hold:
    - The grant is a statement in the policy of an IAM role created for the app in the dedicated stack.
    - The `Resource` is that resource's ARN, or a narrower path inside it, not a wildcard over the account or service.
    - The actions are the least-privileged data actions the ADR needs, for example `bedrock:InvokeModel` or `s3:GetObject`. Never `*`, `iam:*`, `iam:PassRole`, any action that can change the resource or its policy or grant access to others, or a broad managed policy such as `AdministratorAccess` or `PowerUserAccess`.
    - The existing resource is referenced read-only. Never change its settings or its resource-based policy, such as a bucket policy or KMS key policy, and never change other identities' permissions.
    - Record how to revoke it in `deployment-plan.md`. Because the grant lives in the dedicated stack, removing the statement and redeploying, or cleaning up the stack, removes it.

  Do not stop for any of these. Skip that operation, finish what the guardrails allow, record the skipped operation with the reason and the command to run it later in `deployment-plan.md`, and carry it to 最終確認:
  - Sign-in or credential input is needed.
  - The deployment needs a resource, size, or region outside the plan, or a change to the architecture.
  - Bedrock model access must be requested, or a use-case form or terms must be accepted.
  - An operation would change or delete a resource that existed before this lane, other than the CDK bootstrap and existing-resource access above, or delete a resource in the dedicated stack. Running `cdk bootstrap` again on an existing `CDKToolkit` stack counts as a change.
  - A permission falls outside the existing-resource rule above, or the signed-in identity lacks permission to deploy the stack.
  - The signed-in account looks like a production account, or the work leads toward a production release.

## Record Execution Time

This section is the single definition of execution-time recording. Apply it to every project-output creation, update, or review. The records are used to compare effort and to pace `短時間試作`, so every value must come from an actual clock call. Keep session-specific rows out of repository templates, README files, instructions, skills, and the uninitialized `docs/project-status.md`.

1. `execute` is the tool set that exposes terminal execution. Call whichever terminal tool the runtime provides; its display name may differ. Whether the command can run is known only from an actual call result, so always make the call.
2. Before the first edit or review action, run this exact PowerShell command on Windows:

   ```powershell
   $now = [DateTimeOffset]::Now; [pscustomobject]@{ datetime = $now.ToString('yyyy-MM-dd HH:mm:ss zzz'); epochMilliseconds = $now.ToUnixTimeMilliseconds() } | ConvertTo-Json -Compress
   ```

   On Linux or macOS, run a platform-equivalent command that returns local datetime with UTC offset and Unix epoch milliseconds. The conversation date, file timestamps, and estimates are not substitutes.
3. Accept the result when the call succeeded, `datetime` matches `YYYY-MM-DD HH:mm:ss ±HH:mm`, and `epochMilliseconds` is numeric. Append the start row to the output document, write the start to your `作業ログ` row, and keep the epoch value.
4. If the Windows command returns an error, retry once with `Get-Date -Format "yyyy-MM-dd HH:mm:ss zzz"`.
5. After the substantive work and its validation, but before the final status edit, run the same command again. Record the end datetime and the elapsed duration from the two epoch values, or from the two datetimes with offsets when the fallback was used.
6. Append records. Never replace earlier rows. The HVE Lead also updates the `工程一覧` row: the start when it becomes `作業中`, and the end and duration when it is closed.
7. Leave running work without an end datetime. Before entering HIL, capture an end time; after resuming, capture a new start time. Do not count waiting time unless the record says so.
8. Use `時刻未記録` only when the runtime has no terminal tool, or when both commands actually returned errors. Record the attempted commands and errors, set duration to `未記録`, and report the failure.
9. Specialists record their own times with their own calls and return the captured values, duration, and any command errors in their result.

## Update the Status Ledger

This section is the single definition of when and by whom `docs/project-status.md` is updated. It exists so the user can watch every agent's progress in the file while the work runs, including parallel work.

1. **Writers.** Each piece of work has one `作業ログ` row with a `W-NNN` ID. The specialist named in a row updates only that row. The read-only `Quality Reviewer` has no edit tool, so the HVE Lead sets its row to `実行中` at handoff and fills in its returned times at the end. The HVE Lead writes everything else: new rows, `現在の状況`, `工程一覧`, HIL, open questions, assumptions, skipped work, and `次にすること`.
2. **Specialist updates**, each made right away:
   - At start: capture the clock, then set `開始日時`, `実行中`, and `最新の進捗`.
   - After each output file or other milestone named in the handoff: update `最新の進捗` with the time and what was finished, for example `14:05 research/01-market-landscape.md を作成（1/1）`.
   - At the end, before returning: capture the clock, then set `終了日時`, `所要時間`, `終了`, and the final `最新の進捗`.
3. **Safe edits.** Re-read the file immediately before each edit and replace only the line that contains your `W-NNN`. If the edit fails, re-read and retry once. If it still fails, report the missed update in your result.
4. **Lead updates**, each made before the tool call that starts the next piece of work:
   - Before a handoff: add the `W-NNN` row with process, work, owner, output, and `依頼済み`, and pass the ID in the handoff. Set `現在の状況` and the `工程一覧` row when the process changes.
   - Right after a specialist returns, before any other work: check that its row shows `終了` (or set `差し戻し`) with times, fill in anything missing, and refresh `経過時間`. When several results arrive together, check each one before acting on any of them.
   - Before switching processes: close the current process as `Process Rules` rule 6 describes, then set the next `工程一覧` row to `作業中`.
   - For work the Lead does itself, add its own row and update it the same way.
5. **Done rule.** Work that depends on a piece of work does not start until that work's row is `終了`.
6. **Before ending a turn**, check that no finished work is still `依頼済み` or `実行中` and that `最終更新日時` is current.

## Wait for Human Input (HIL)

Only the HVE Lead asks the user, and only in the main chat. A question raised inside a subagent or a nested model pass appears only in that nested view, so the user may never see it before it times out.

- **Specialists never ask the user.** When a missing decision blocks the work, a specialist stops and returns an `入力が必要` request to the Lead: what must be decided, why it blocks the work, 2-4 choices with their consequences, and a recommendation. When the decision involves a risky operation (`Risky operations`), the recommendation is the safe alternative. The Lead asks it as described below, or adopts the recommendation in `短時間試作`. The specialist ends its `作業ログ` row as `終了` with `入力が必要` in `最新の進捗`; after the answer, the Lead adds a new row to resume the work.
- **Ask before delegating.** Ask blocking questions before starting the work that needs the answer. Do not start subagents in the same turn as a blocking question.

Steps:

1. Confirm the answer is truly blocking and cannot be found in existing documents or research.
2. Set the current status to `入力待ち（HIL）` before asking.
3. Fill in what must be decided, why, answer format, recommendation, what starts after the answer, owner, and a resume prompt.
4. List 2-4 choices with their consequences when the decision is selectable.
5. Write the question and numbered choices in the chat message, then ask through VS Code `askQuestions` using the same wording. The written choices let the user answer by number or free text even when the question UI is not shown.
6. Handle a question that gets no explicit answer (a timeout, a skip, or an empty result) by mode. Use the `通常` rule while the mode is not yet set.
   - `通常`: it is not an answer. Keep `入力待ち（HIL）`, end the turn with the choices shown, and wait for a reply. Never continue with a default.
   - `短時間試作`: continue with the recommended choice. Record it as an assumption (`タイムアウトのため推奨を採用`) in the owning document and in `docs/project-status.md`, say so in the chat with how to change it, clear HIL, and continue. This applies to the kickoff question. A process confirmation under `工程ごとに確認` is the exception: a timeout is not an answer, so keep `入力待ち（HIL）`, end the turn with the choices shown, and wait for `承認` or `修正`. A timeout never counts as a person's `承認` and never closes 最終確認. Questions in the middle of a run are not asked at all in this mode; see `No mid-run stops in 短時間試作`.
   - If `askQuestions` is unavailable, no timeout happens: end the turn with the choices shown and wait, in both modes.
7. After the answer or the `短時間試作` timeout default, record it in the owning document, clear the HIL entry, return to `作業中`, and continue.

Never leave the user with only `Blocked`, `Waiting`, or `Need input`. Always show a concrete answer example and the next work it unlocks.

### Risky operations

These operations are risky: production release, real confidential or personal data, regulated or safety-critical behavior, destructive operations, credentials, paid-resource creation, and irreversible architecture choices.

- `通常`: always stop with HIL before them and wait for an explicit answer, even after a timeout.
- `短時間試作`: never stop mid-run for them. Do not perform them. Take the safe alternative instead: dummy data instead of real data, no production release, no credential input, no deletion, and a reversible design. Record what was skipped, why, and how to do it later as an assumption in `docs/project-status.md`, and list it in 最終確認. The only allowed operations are the prototype resource creation, the first CDK bootstrap, and the existing-resource access that `Cloud Deployment Lane` permits under its guardrails.

### No mid-run stops in 短時間試作

In `短時間試作`, only the kickoff and 最終確認 wait for the user, plus the per-process confirmations when the user chose `工程ごとに確認`. With `最後にまとめて確認`, the run never stops between kickoff and 最終確認. Everywhere else the Lead does not ask. When a specialist returns `入力が必要`, the Lead adopts the recommended choice, records it as an assumption (`短時間試作のため推奨を採用`) in the owning document and `docs/project-status.md`, says so in the chat with how to change it, and continues. Every assumption adopted this way is listed in 最終確認.

## Show the Next Action

Whenever status changes, update `次にすること` with action, start condition, owner, prompt candidate, and completion guide. Recommend one prompt and list no more than two alternatives.

## Reopen a Process

When new evidence invalidates confirmed work, record the triggering evidence, affected IDs, impact assessment, and decision in the log. Set the earliest affected process to `作業中`; later documents remain visible but are no longer authoritative until reviewed.

## Handoff Contract

A handoff states all of the following:

- The current process, approved inputs, and the exact output path.
- Completion criteria, including the `Write as you go` rule in `Process Rules`.
- Reserved and affected stable IDs.
- Constraints, open questions, and prohibited scope.
- The `W-NNN` ID of the specialist's `作業ログ` row and the milestones to report.
- That a blocking question comes back to the Lead as an `入力が必要` request, not to the user.

Require the specialist to record its own times as `Record Execution Time` describes and to update only its own row, as `Update the Status Ledger` describes. Do not assign concurrent edits to the same output file.
