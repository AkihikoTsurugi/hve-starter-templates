# Project Guidelines

These rules apply to every chat in this repository. Detailed procedures live in one place each; this file states the rule, why it exists, and where the procedure is.

| Procedure | Owner |
| --- | --- |
| Process order and rules, workflow modes, cloud deployment lane, HIL, execution-time recording, status-file updates | `.github/skills/artifact-workflow/SKILL.md` |
| Project kickoff | `.github/skills/hve-kickoff/SKILL.md` |
| `src/README.md` content | `.github/instructions/source-code.instructions.md` |
| Review verdicts | `.github/skills/deliverable-quality-gate/SKILL.md` |

## Workflow

- Read `docs/project-status.md` before creating or changing project artifacts. It is the only ledger for phase status and approval.
- Run every process in order through its owner agent, in both modes. Time pressure shortens what a process produces; it never skips a process, reorders processes, or moves a specialist's output to the `Hyper Velocity Engineering Lead`. Skipped or late steps hide gaps that the final review then cannot trace. The rules and the transition check are in `artifact-workflow` > `Process Rules`.
- Write each document, and its traceability rows, as soon as its content is decided, not at the end.
- Progress in `docs/project-status.md` is updated while work runs, so the user can watch every agent, including parallel ones. Each specialist updates only its own `作業ログ` row at start, after each output, and at the end; the `Hyper Velocity Engineering Lead` writes everything else, before each handoff and right after each result. The procedure is `artifact-workflow` > `Update the Status Ledger`.
- Do not inspect or change a cloud environment before the architecture process closes: no `aws`, `cdk`, or `terraform` commands, no cloud MCP tools that read or change an AWS account, and no cloud deployment skills. Documentation-only tools, such as the AWS Knowledge MCP server, are allowed. The needed resources are unknown until then. After that, the `Cloud Engineer` runs the work in parallel with implementation, as `artifact-workflow` > `Cloud Deployment Lane` describes.
- Reuse approved upstream artifacts. Do not silently replace approved decisions.
- Use `通常` unless `docs/project-status.md` selects `短時間試作`. In `短時間試作`, the kickoff records `確認方法` as `工程ごとに確認` or `最後にまとめて確認`, and `artifact-workflow` defines what each one does.
- In `通常`, a process is complete only after its completion guide is met and a person's confirmation is recorded.
- Production release, real confidential or personal data, regulated or safety-critical behavior, destructive operations, credentials, paid-resource creation, and irreversible decisions can cause harm that a later review cannot undo. In `通常`, always stop for a person before them. In `短時間試作`, never stop mid-run: do not perform them, take the safe alternative, record what was skipped, and list it in 最終確認. The one exception: a `短時間試作` kickoff request that names a deployment target approves creating the planned non-production prototype resources, and, for an existing resource the request names, granting the new app's IAM role least-privileged actions on that resource only, within the guardrails in `artifact-workflow` > `Cloud Deployment Lane`. The rules are in `artifact-workflow` > `Risky operations`.
- Record missing information as an open question or explicit assumption instead of inventing facts.
- When a person's input blocks progress, fill in the `入力待ち（HIL）` section of `docs/project-status.md` before asking, so the user can answer later from the file alone. Only the `Hyper Velocity Engineering Lead` asks, in the main chat, with the choices written in the message. A question from a subagent may never reach the user. In `通常`, a timeout is not an answer; in `短時間試作`, only the kickoff, 最終確認, and the per-process confirmations of `工程ごとに確認` ask; a timeout continues with the recommended choice, recorded as an assumption, except for `工程ごとに確認` confirmations and 最終確認, which wait for an explicit answer; and mid-run decisions use the recommended choice without asking. The procedure is `artifact-workflow` > `Wait for Human Input (HIL)`.

## Agent Tools

- Each custom agent's `tools` field is the single source of truth for that role's capabilities. Keep it at least privilege.
- `execute` is the tool set that exposes terminal execution. When a procedure needs `execute`, call the available terminal tool.

## Evidence

- Separate verified facts, inferences, assumptions, and recommendations.
- Prefer primary and current sources. For material external claims, record the URL, publication or update date when available, access date, and confidence.
- Never fabricate citations, metrics, customer examples, benchmarks, test results, or approvals. Readers act on these records as if they were checked.

## Traceability

- Use stable IDs: `INSIGHT-NNN`, `KPI-NNN`, `REQ-NNN`, `ADR-NNN`, `TASK-NNN`, and `TEST-NNN`.
- Link requirements to insights or KPIs, decisions to requirements, tasks to requirements, and tests to tasks and requirements.
- Update `docs/project/traceability-matrix.md` when adding or changing a tracked item.

## Implementation

- Change `src/` and `tests/` only for an approved implementation task. In `短時間試作`, a task inside the kickoff-confirmed primary flow is approved when it has linked `REQ`, `TASK`, and `TEST` IDs and an explicit validation command.
- `infra/` and deployment configuration change only through the `Cloud Engineer`, as `.github/instructions/infrastructure.instructions.md` specifies.
- The deployment target is AWS. Unless the kickoff or the ADR says otherwise, use the `ap-northeast-1` region and AWS CDK in TypeScript; Terraform is used only when the kickoff or the ADR names it.
- Follow the selected architecture and existing patterns. Keep changes within the task and add no credentials or production data.
- Add or update tests for every behavioral change, run the task's validation, and record the actual commands, results, and remaining risks in the task.

## Documentation

- In `通常`, start from `docs/templates/` and keep required sections. In `短時間試作`, keep only documents needed to build and verify the primary flow, and record skipped documents in `docs/project-status.md`.
- Record the start datetime, end datetime, and elapsed time of every project-output creation, update, or review from actual clock calls before the first edit and after validation. On Windows, run `$now = [DateTimeOffset]::Now; [pscustomobject]@{ datetime = $now.ToString('yyyy-MM-dd HH:mm:ss zzz'); epochMilliseconds = $now.ToUnixTimeMilliseconds() } | ConvertTo-Json -Compress`; always make the call, because whether it works is known only from its result. The fallback and failure handling are in `artifact-workflow` > `Record Execution Time`. Time is measured, not estimated, because the records are used to compare effort and to pace `短時間試作`.
- Keep templates, README files, instructions, skills, and the uninitialized `docs/project-status.md` free of session-specific records.
- Match document length to what the reader needs. Do not pad with filler sections, repeated summaries, or boilerplate.
- Write user-facing text in plain Japanese with short sentences. Prefer `工程`, `作るもの`, `完了の目安`, `確認待ち`, and `入力待ち（HIL）`, and explain unavoidable abbreviations at first use.
- Use Mermaid for diagrams and relative links. Update affected indexes and decision records.
- End user-facing progress reports with the recommended next action, required input, what starts next, and one to three prompt candidates.
