# Git workflow for Spendora

Apply the [repository instructions](../AGENTS.md) first. Use this guide independently in each repository. Keep the parent workspace local. Never initialize it as a Git repository.

## Choose a branch and a merge method

Keep master stable and integrate validated work in develop. Use a pull request (PR) for every integration, including solo work. Check the actual base in GitHub each time. The intended default is develop. Never assume that repository settings already match this guide.

| Source | Start from | PR target | GitHub method |
| --- | --- | --- | --- |
| feature/* for new behavior | develop | develop | Squash and merge |
| fix/* for regressions | develop | develop | Squash and merge |
| refactor/* for equivalent behavior | develop | develop | Squash and merge |
| chore/* for tooling and maintenance | develop | develop | Squash and merge |
| docs/* for documentation | develop | develop | Squash and merge |
| develop for a validated release | Permanent | master | Create a merge commit |
| hotfix/* for urgent production repairs | master | master | Squash and merge |
| master after an urgent repair | Permanent | develop | Create a merge commit |

Use a short English lowercase kebab-case name after the prefix, e.g. `feature/user-registration` or `chore/configure-github-actions`. Keep one objective per branch. Use the same name in both repositories for joint work. Do not reuse a squashed branch. Preserve both permanent branches. After a hotfix, open the return PR from master so develop receives the actual production commit. Check for changes unique to master before the next release.

### Conflicts between permanent branches

If a release or hotfix return PR conflicts, report the source, target and conflicting paths. Stop before attempting a resolution. With specific permissions for the actions involved, use a temporary `chore/reconcile-<source>-into-<target>` branch from the verified target tip. Merge the verified source tip into that temporary branch, preserving both parents. Resolve only authorized conflicts there, review the complete resulting diff and run affected checks. Never change a permanent branch directly.

Open a replacement PR from that branch to the original target. Link the original PR and recheck both tips before integration. If either changed, reassess scope and repeat relevant checks. Use **Create a merge commit** for this exception to the usual chore squash rule. Verify both original tips are ancestors of the result. For a release, check whether resolutions also need to reach develop. Coordinate any return via PR. Publishing, merging and closing PRs remain separately delegated actions.

## Authority and safety

| Action | Default authority |
| --- | --- |
| Inspect status, branches, logs, diffs, remote refs and upstreams. Suggest names, commit messages and PR text. | Autonomous within scope |
| Ordinary fetch from the expected origin without pruning | Autonomous during authorized maintenance or implementation. During read-only review or pending planning use read-only remote queries instead. |
| Create or switch branches, pull or resolve conflicts | Obtain explicit permission for the specific operation and repository first. |
| Stage, commit, push, publish or merge PRs, delete branches, change settings or deploy | The user performs each operation unless explicitly delegated for that action and scope. |

An implementation message may also authorize branch creation and switching if it says so explicitly. Never infer permission for another operation. Honor existing verified permissions without asking twice.

- Branch creation alone does not authorize switching. A combined instruction can specify both, e.g. “Implement revision 1 of the presented plan in spendora-api, create feature/user-registration from develop and switch to it.”
- Commit permission alone does not authorize staging. Check the index against the authorized scope. If empty or incomplete, request permission to stage the intended files or let the user stage them. If unrelated content is staged, stop without changing the index.
- Before switching, inspect staged, unstaged and untracked changes. Check for collisions between incoming paths and ignored local files or directories without printing their contents. Preserve compatible edits and the pending plan. Stop if preservation is uncertain. A clean status alone is insufficient.

- Before changing files, confirm the repository, intended branch, base and outstanding edits. Inspect both repositories before joint branch preparation. Report divergence, missing access or conflicting changes. Preserve unrelated work. Never commit or push directly to master or develop. Use PRs for integration.
- Never automatically stash, discard, overwrite or stage user edits. Codex must not rewrite history, even on request. Leave such operations to the user. This includes amending commits and rebasing. Never initiate a hard reset, forced clean, bulk restore, force push or forced branch deletion. Check the effective pull strategy and stop if it would rebase. For conflicts, report affected files and possible resolutions. Wait for authorization before resolving or aborting. Recheck the diff and affected tests afterwards.
- Keep TLS verification and revocation checks enabled. Never bypass repository protections. Avoid global or system configuration changes. Report connectivity failures without exposing tokens, private URLs or credentials. Keep secrets and personal financial information out of plans, commits, screenshots and PRs.

## From request to review

1. Classify the task under AGENTS.md. A review stays read-only. For approved routine maintenance, work on an appropriate task branch. If it is missing, propose its name and request branch permission. A branch label never changes the planning requirement.
2. For planned work, inspect read-only and create or update only the single Spanish plan and its directories. Present the revision and stop. No Git writes while approval is pending. Keep the plan private on every branch. Check ignore rules and tracking independently. Follow the [work method](work-method.md).
3. After explicit implementation approval, verify scope and branch permissions. If creating a branch from the current verified base, retain the pending plan at its path and verify its contents afterwards. If changing base might lose work, stop and explain the options. Do not silently relocate or duplicate a plan. Reuse an existing correct task branch.
4. Implement the authorized phase. Start with affected tests, then run broader checks required by the repository. Record failures and checks not run. Inspect tracked and untracked changes. Keep unrelated work out of the proposed commit.
5. Report results in Spanish. For each changed repository suggest an English commit message, PR title and body using the [PR template](../.github/pull_request_template.md). For planning-only turns, stop at the plan. For reviews, report findings only.
6. The user reviews the diff, stages, commits, pushes the task branch and opens the PR by default. Check scope, actual test results, required checks and resolved conversations before merging. Validate the integrated result before deleting the temporary branch. Release through a separate PR from develop to master.

## Commits and PRs

Use `type(optional-scope): imperative summary` in English. Omit the parentheses when there is no scope. Use a concise verb, no trailing period and a meaningful scope when useful. Use the same convention for PR titles and final squash subjects. Prefer fewer than 72 characters, optional lowercase feature scopes and no emoji. Suggest independent logical commits in order, naming exact files and exclusions for each repository. Keep Git-generated merge metadata intact.

| Type | Use | Example |
| --- | --- | --- |
| feat | New behavior | feat(auth): add user registration |
| fix | Correct a defect | fix(expenses): preserve decimal precision |
| refactor | Preserve behavior | refactor(auth): extract session lookup |
| test | Tests | test(auth): cover expired sessions |
| docs | Documentation | docs: document the Git workflow |
| chore | Maintenance | chore: refresh editor settings |
| ci | Automation | ci: validate pull requests |
| build | Builds and dependencies | build: update Angular dependencies |
| perf | Performance | perf(expenses): reduce query allocations |
| style | Formatting only | style: normalize indentation |
| revert | Reversal | revert: restore the previous date filter |

Write the whole PR body in English. Replace prompts with evidence. Mark inapplicable sections N/A or remove them. Exclude private plan identifiers, paths, links, approvals and prompts. Leave all five review boxes unchecked for the human reviewer. Aim for 5–15 lines for small descriptions, 15–35 for standard ones and 35–60+ for complex changes. Remove unused prompts. Distinguish local results from GitHub checks. Never claim checks passed without evidence.

## Joint changes

Keep the original plan private in its host repository. Record public PRs and ADRs there. Cross-link PRs only through verified public URLs once available. Never invent links or reference local material.

Implement and verify the API contract and tests before Angular within authorized phases. Keep commits, validation and PRs independent. Identify compatible client and API versions, safe merge order, rollback and intermediate states. Prefer additive API changes first, then consumer migration. Remove old contracts only under approved scope after consumers are ready. If neither order is safe, report the blocker.

## CI and repository settings to configure separately

Check actual workflows and settings separately against these targets for the repository owner. They grant no permission to edit settings or add workflows. Plan CI before implementation. Validate PRs targeting develop and master and pushes to both. Require successful checks only after the actual jobs have run and their names are known. Until then, document local results and pending remote checks.

Protect both permanent branches with required PRs, successful checks, resolved conversations, administrator enforcement and blocked force pushes and deletion. For solo work, require zero external approvals. Allow merge commits and squash merges. Leave mandatory linear history off. Before enabling strict up-to-date checks, verify the release and return PR paths work without direct writes to protected branches. Report any conflict between settings and this workflow.
