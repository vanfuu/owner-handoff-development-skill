---
name: owner-handoff-development
description: Manage delegated software development and independent evidence-first audits where Codex acts as the single engineering Owner. Covers safe-copy implementation handoffs, candidate-package acceptance, read-only snapshot audits, release-gate decisions, environment bootstrap, patch review, verification, integration, GitHub delivery, durable state, and copy-ready main-thread handoffs. Use when the user asks for an Owner handoff workflow, safe-copy development, new-machine setup, Claude handoff tasks, candidate or patch review, independent repository audit, audit-package closure, staged GitHub integration, or multi-agent engineering execution.
---

# Owner Handoff Development

## Purpose

Use this skill to run an engineering workflow where Codex owns architecture, task breakdown, review, verification, integration, GitHub delivery, and project memory, while implementation agents only modify a controlled safety copy.

The standard is complete delivery: read context first, make durable fixes, test before shipping, document state changes, and never treat an implementer's self-reported verification as final.

For an independent audit, candidate acceptance review, or release-readiness decision, keep discovery separate from remediation. Do not modify project source merely because a defect is easy to fix. Read `references/independent-audit-handoff.md` before acting.

## New Machine Bootstrap

Read `references/environment-bootstrap.md` on a new machine or when paths or tools are uncertain. Inspect the current project configuration and required tools read-only first. Separate required dependencies from optional conveniences. Use an available supported route if it satisfies the same acceptance criteria.

## Required Confirmation Gates

- For read-only work, respect the agreed read boundary. Do not require approval for unrelated setup, writes or installations. Treat a test, report or checkpoint that writes files as a write.
- Before creating, cloning, copying, configuring, writing, deleting or installing, verify explicit approval for every affected absolute path and the specific operation. Show the resolved targets together if approval is missing. Relative paths, unresolved variables, inferred roots, config values, examples and remembered preferences cannot establish approval.
- Within the current run, reuse an explicit confirmation for the same machine, workspace, resolved targets and operation scope. Recheck these before acting. Ask only about missing or changed scope. A machine or workspace change invalidates the prior path confirmation. Stop if approval is revoked. Never infer permission for deletion, publishing or overwriting unrelated work from ordinary write access.
- Installation separately requires an approved exact plan and approved paths. Follow the bootstrap reference for the plan contents and inspector flags. A flag records an approval already given by the user.
- Pause only the affected actions. Continue independent, authorized checks and preparation unless the user explicitly requires a stop. State what remains blocked and why. Obtain agreement before changing the deliverable, dropping checks or lowering acceptance criteria.

## Interruption And Resume Policy

If work is interrupted by quota exhaustion, time-window limits, rate limits, model/session cutoff, tool failure, or any similar external stop, do not claim the task is complete unless the requested outcome was actually finished and freshly verified.

Before stopping, record a checkpoint in the authorized state file or handoff notes. If writes are disallowed, provide the checkpoint in the response within the agreed disclosure scope. Include:

- current task ID and objective
- current repository, branch, and `git status`
- files changed or suspected changed
- commands already run and their results
- validation not yet run or not yet trusted
- unresolved work
- exact next action to resume
- any user confirmation still required

Tell the user the true status plainly: completed, partially completed, blocked, or interrupted. When interrupted, identify the checkpoint location or include the resumable details inline. Never claim to have saved an unwritten file.

When the user returns, first read the checkpoint/current state, report the resumable task and next action, then continue from that point. Never use an interruption as a reason to mark work complete, skip tests, omit docs, or hide uncertainty.

## Core Roles

- **User**: states goals, principles, priorities, product ideas, and final product decisions.
- **Codex Owner**: converts goals into tasks, writes acceptance criteria, gives copyable implementer instructions, reviews delivery, fixes small integration issues, runs verification, commits, pushes, opens PRs, and updates state.
- **Implementer agent**: writes code only in the safety copy, does not commit or push, and returns a delivery packet.

Do not let implementer agents directly modify the formal repository or publish changes. Delivery cadence never grants permission for external actions.

## Project Lanes

For delegated implementation, identify the paths needed for the task:

- `<formal_repo>`: authoritative project repository that Codex Owner integrates and commits.
- `<owner_handoff_root>`: project-level collaboration container under the implementer workspace root.
- `<safe_copy>`: disposable or refreshable implementation copy used by Claude, DeepSeek, or another implementer.
- `<handoff_root>`: shared handoff area containing task files, outgoing delivery packets, rejected work, and state files.
- `<state_file>`: current state ledger for task status, branches, commits, PRs, verification, and next action.
- `<reports_dir>`: optional user-facing stage reports.

Map these roles to the approved project layout. Resolve missing targets through the confirmation gates above.

If a project already has a bridge protocol, read it before acting. For delegated implementation without one, create it only in an approved location using `references/state-template.md`.

## Workflow

Choose exactly one primary lane before acting:

- **Delegated implementation**: follow the workflow below when an implementer edits a safety copy and returns a patch.
- **Independent audit or candidate acceptance**: follow `references/independent-audit-handoff.md`; preserve the declared no-write boundary, bind conclusions to an exact snapshot, and close the evidence package before recommending remediation.

1. **Bootstrap environment**: check existing setup and resolve only outstanding requirements under the gates above.
2. **Rebuild context**: read the bridge protocol, current state, README, roadmap/spec files, and repo status for both formal repo and safe copy.
3. **Decide the next task**: choose the smallest coherent unit that advances the project without leaving architecture debt.
4. **Write the task file**: include background, goal, allowed scope, forbidden scope, acceptance criteria, required tests, delivery directory, and rework triggers. Use `references/task-template.md`.
5. **Give copyable instructions**: paste a concise command-style prompt in the chat for the user to give the implementer. Do not create a separate copy-to-implementer file unless requested.
6. **Review delivery**: check the task ID and baseline against the actual delivery. Require `summary.md`, `changed-files.txt`, `verification.md`, and `patch.diff`; inspect the patch and compare it with the task. Use `references/review-checklist.md`.
7. **Choose owner action**: apply small safe corrections directly; send large rewrites or wrong architecture back as a rework report.
8. **Integrate formally**: apply reviewed changes to `<formal_repo>`, run fresh verification, scan for secrets, and make reviewed local commits when appropriate.
9. **Deliver to GitHub by cadence**: decide whether to push/open PR now based on the project's development docs, roadmap, stage boundaries, risk level, and `references/github-delivery-policy.md`.
10. **Update state**: record task status, stage status, formal branch, local commit, push/PR decision, verification results, risks, and next task in `<state_file>`.
11. **Refresh safe copy**: check for outstanding work before refreshing the approved safety copy. Preserve pending changes and avoid destructive resets. Verify the new baseline before issuing another task.

## Repository Delivery Cadence

Do not push every small update by default. Use a layered cadence:

- Local commit after reviewed task-level integration.
- Remote push after a coherent feature slice, risk checkpoint, cross-machine handoff need, or stage closure.
- Draft PR after a stage closes against its documented Definition of Done.
- Merge/tag only after milestone, release, or user-approved closure.

Project development documents, roadmap, and stage task plans define the normal push/PR frequency. If those documents are missing, define the delivery criteria within the authorized scope. Keep the decision inline when file writes are out of scope.

Push early only for explicit exceptions: security fixes, high-risk persistence/schema/permission changes, machine migration, collaboration handoff, CI-only verification needs, or interruption risk.

## Review Policy

Codex Owner must maintain global architecture judgment. If the implementer chooses the easiest local implementation but it weakens future architecture, correct it or request rework.

Apply owner fixes directly when the change is small, localized, and clearly safer than round-tripping. Request implementer rework when changes are broad, directionally wrong, under-tested, security-sensitive, or likely to hide defects.

Trigger an additional PR-level review only for high-risk changes: schema or persistence changes, permissions/security/secrets/shell/external services, large refactors, task scheduling, memory, decision flow, insufficient tests, or unstable behavior.

## Verification Policy

Never claim completion from implementer notes alone. Run the project's canonical checks in the formal repo after integration. At minimum, prefer:

- formatter/linter checks
- focused tests for changed behavior
- full test suite when feasible
- contract/registry/drift checks if the project has them
- secret scan
- `git diff --check`
- GitHub Actions status after PR creation, when available

Check each acceptance criterion against the integrated result. Reproduce the original defect when feasible, exercise the corrected workflow, and check related behavior. For an artifact, reopen it and inspect its relevant contents. Record the tested revision, working-tree state, sanitized commands, observed results and any skipped checks with reasons in the authorized state file. Recheck affected behavior after further edits. A missing required check prevents a pass.

## Reference Files

- Read `references/environment-bootstrap.md` before first use on a new machine or when paths/tools are unknown.
- Read `references/github-delivery-policy.md` before creating a repository, pushing project work, opening PRs, tagging, or deciding delivery cadence.
- Read `references/task-template.md` when creating a new implementer task.
- Read `references/review-checklist.md` when reviewing a delivery packet or integrating code.
- Read `references/independent-audit-handoff.md` when conducting a read-only repository audit, candidate-only acceptance review, evidence-package closure, release/readiness gate, or copy-ready audit handoff.
- Read `references/state-template.md` when setting up this workflow in a new project.
