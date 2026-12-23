# Working on Spendora

Read [AGENTS.md](../AGENTS.md), the [Git workflow](git-workflow.md) and relevant [decisions](decisions/README.md). Each checkout stands alone. Follow applicable user instructions and repository rules. Accepted ADRs explain architectural decisions, guides define conventions, the authorized plan bounds the task and code and tests show actual behavior. Prior plans provide context only. Surface material contradictions before changing the affected area.

## Select the right level

Read-only review never changes files. For maintenance, apply the classification in AGENTS.md. For planned work use one [Spanish template](plans/_template/plan.md). Choose and briefly justify the level by impact, uncertainty and reversibility. Line counts are guidance, including for follow-up revisions.

| Level | Typical scope | Suggested lines |
| --- | --- | --- |
| Simple | Local, well understood, reversible change | 20–40 |
| Standard | Several components, clear dependencies or contract changes | 40–100 |
| Complex | Financial invariants, security, migration risk, coordinated releases or material uncertainty | 100–200+ |

Keep all nine topics. Compress simple cases, expand risk analysis where needed. No level waives approval. State feasibility, alternatives including deferral, evidence gaps and precise acceptance conditions. Assess ADR impact even when none is required.

## Privacy and continuity

Search the relevant local plan directories by task and scope, including ignored paths. Avoid reading unrelated plans. Keep one stable English kebab-case ID and one original file through closure, including cross-repository expansion. Only the official template belongs in Git. Verify ignore rules and tracking independently. Report a tracked plan privately without removing it. Never stage, force-add, commit, publish, move or delete a real plan. Preserve it across branch changes. Keep IDs, paths, links, revisions, prompts, approvals, personal data and internal reports out of public artifacts. A private plan may reference public evidence.

Multiple plans may coexist. Keep one active implementation per working directory and avoid overlapping writes. At session start or after interruption:

1. Read applicable instructions, branch, HEAD, status, index, outstanding edits and relevant plan, guides, decisions, code and tests. Compare reality with the last checkpoint. Preserve user edits and investigate mismatches.
2. Resume only from a verifiable user message explicitly authorizing the presented revision and phase. A recorded status, backup, agreement with design or silence cannot grant permission. If the message is unavailable or ambiguous ask once for concise confirmation. Honor verified permission.
3. If a known plan is missing, ask for access or permission to recover or reconstruct it. Never create a competing copy. A reconstructed plan returns to PendingApproval with gaps identified and no inherited authorization. Private backups, including a NAS, are optional. Never access or overwrite them without explicit permission.
4. Save a checkpoint in the plan at milestones, a block and session end. Include date, repository, branch, commit and local edits, completed work, work in progress, next step, checks and blockers. Keep progress updates brief and useful.

## Track authorization and evidence separately

- Draft → PendingApproval after presentation. Only explicit authorization moves the stated revision and phase to Approved. Move to InProgress when work begins. Record Blocked and its cause when progress is prevented. Recheck permission before resuming.
- PendingReview means ready for review. PendingIntegration means reviewed and awaiting integration. Completed requires confirmed integration for all affected repositories and documented closure. Record Cancelled for a withdrawn task or Superseded for a replaced task, with rationale. Preserve history.
- Material changes, including another repository, significant design changes or a newly required direct dependency, require a new revision in place. Clear current permission, retain history, return to PendingApproval and stop affected work. Editorial changes and evidence updates keep the revision.
- For each criterion and overall validation use NotStarted, PartiallyVerified, Verified, Failed or Blocked. Required must pass. Conditional must pass when its specified trigger applies. Record why a trigger does not apply. FollowUp may remain open with an explicit risk and next check. Never downgrade criteria to close a task.
- Close only after Required and applicable Conditional checks pass. Overall validation may remain PartiallyVerified for outstanding FollowUp work. Record date, revision, branches, PRs, integration commits, outcomes, omissions, remaining risks, ADRs and next steps. Never infer integration from a local commit.

## Execute and report

Run affected checks first, then required broader checks. For each result capture date, repository, branch, commit plus dirty snapshot description, command, environment, actual outcome and limitations. Separate local, simulated and remote results. Repeat affected checks when evidence becomes stale. Unrun checks stay explicit.

Investigate and fix in-scope errors you cause, including build and test regressions. Bound retries for external failures. Never weaken safeguards, remove tests to pass, expose secrets or hide failures. Stop the affected part for unresolved functional decisions, security concerns, new dependencies, architecture changes, significant risks or missing permissions. Continue independent authorized work where safe.

Update directly affected developer documentation within authorized scope. Distinguish Planned, Designed, PartiallyImplemented, Implemented and Deprecated where status matters. Change instructions, policy or templates only on explicit request. Apply the [ADR rules](decisions/README.md) during authorized implementation.

Report privately in Spanish, proportional to impact. Include branch, files, results, limitations, residual risks and next steps by repository. Explain new concepts, consequential choices and deviations briefly. For completed changes propose ordered commits with exact file lists and exclusions, and ready-to-use English PR text. Leave publication to the user unless delegated.
