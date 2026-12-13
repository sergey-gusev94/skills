---
name: t3-build
description: Complete substantial implementation tasks in T3 Code with Astra leads, independent reviews, parallel pull requests in separate worktrees and GitHub Actions verification.
disable-model-invocation: true
---

# T3 Build

The user's request defines the deliverable and scope. Invoking `$t3-build` in Codex or `/t3-build` in Claude Code or Antigravity authorizes the agents, reviews, local commits and local merges below.

For GitHub implementation tasks, invocation also authorizes pushing task branches to the same repository and opening or updating PRs. Do this by default unless the user directs otherwise. Reuse an assigned PR. **Only the top-level coordinator may merge a PR**, and only into a target the user or standing project instructions authorize for autonomous integration. Direct pushes to shared branches, force pushes, releases and deployments require separate authorization.

For local-only work or repositories without GitHub, use local branches in place of PRs and omit GitHub operations. Keep the same review and local testing rules. The coordinator may merge locally once required pre-merge checks pass. If those checks are unavailable, preserve the branch and report what remains unverified.

## Coordination

The invoking T3 thread coordinates delivery through completion. Identify the requested outcomes, starting revision, target branch, applicable checks and merge authority. Use the project's intended integration branch, which may differ from the default branch. Preserve unrelated work.

The coordinator starts one Astra build lead in the current checkout. Give it the user's request, context, standing instructions, permissions and absolute path of this file. Tell it to read this file, lead the work and relay each PR to the coordinator as it becomes available. The coordinator owns PR watches, integration and the final report.

If assigned as a lead, proceed directly with your scope. The build lead owns technical decisions, decomposition, milestones and cross-PR review. Each PR owner directs implementation, judges review findings and handles fixes on its branch. Resolve routine decisions autonomously. Ask the user only when available evidence cannot settle a material scope decision or additional authorization is needed. Continue independent work meanwhile.

For long builds, maintain a short current summary outside the repository. Track remaining outcomes, owners, branches and PRs, reviewed revisions, pending checks, key decisions and next actions. Keep detailed evidence and shared baselines separately. Do not commit workflow plans.

## Roles

Use the T3 Code orchestration tools. The Claude reviewer also needs Workflow. If a required tool is unavailable, report it and stop. Set each agent's model and effort explicitly. All Astra roles use `gpt-6.3-astra` at high reasoning effort. For `delegate_task`, put options in `target.options` and use a fresh `clientRequestId`. Astra delegates use provider `codex` and `reasoningEffort: high`.

- **Build lead** — Start with `delegate_task`, `role: implementation`, `isolation: shared`.
- **Part leads** — The build lead starts one Astra `delegate_task` per independent part with `role: implementation`, `isolation: worktree` and `mode: async`. Part leads stay in their assigned worktree and do not start other part leads.
- **Implementer** — Each lead uses one native Astra implementer at a time in its checkout with `spawn_agent`, `fork_turns: none` and `reasoning_effort: high`. The implementer is the sole file writer. Its lead owns commits and pushes. Use `followup_task` while context remains useful. Start fresh when the work shifts substantially.
- **Opus review** — Delegate a Workflow to provider `claudeAgent`, model `claude-opus-5-5`, `effort: high`. Workflow agents use `opus` with `effort: high`. Only the whole-target reviewer in milestone and final reviews uses `fable` with `effort: high`.
- **Codex reviews** — Delegate separately to Sol (provider `codex`, model `gpt-6.2-sol`, `reasoningEffort: high`) and a fresh Astra reviewer.
- **Neon review** — Use provider `antigravity`, model `gemini-4-neon`, `thought_level: xhigh`.

Use the Opus model and effort for agents outside these roles.

## Parallel development

**Keep multiple independent PRs moving concurrently whenever useful.** Look for work that can proceed during implementation, review and CI. Establish shared interfaces or prerequisites early when doing so unlocks independent work. As capacity opens or dependencies clear, start the next ready part without waiting for unrelated PRs.

Give each independently reviewable and mergeable outcome one lead, one task branch, one worktree and one PR. For a single PR, the build lead can work on the task branch in the current checkout. For parallel work, keep its checkout on the integration base and assign each PR to a part lead. Keep closely coupled changes, callers, tests and documentation together. Group small related edits. A PR can contain several commits.

- Assign one owner to each shared interface or file, including lockfiles, generated files, registries, migrations and fixtures. Sequence work that depends on an unsettled contract or requires conflicting edits.
- T3 worktrees start at the delegating checkout's commit. Before delegating, verify it contains the prerequisites and no unrelated branch changes. Refresh the base after relevant merges. Uncommitted edits and ignored dependencies do not carry over.
- Give each part lead the task, outcome, boundaries, dependencies, concurrent owners, target branch, standing rules and path of this file. Pass the applicable permissions and testing limits to every participant, including nested reviewers.
- Adjust concurrency to local resources, reviewer capacity, CI queues and integration risk. Account for reviewers' own agents. Implementation can proceed faster than CI. If checks back up, stagger submissions and prioritize finishing open PRs.

## Implementation and CI

Everyone may run **only small, bounded local checks** unless the user directs otherwise. Choose a focused test or reproduction that answers a specific question. Keep these checks in the foreground with timeouts. Verify that worktrees and review copies load the intended code. Avoid repeating another agent's checks without a distinct reason.

Use the repository's GitHub Actions workflows for broad validation, including full suites, expensive builds, audits, benchmarks and campaigns. Leave runner details to the repository. If a required check cannot run, record the gap, investigate the available CI route and continue independent work. Do not silently substitute a broad local run.

1. Define the outcome and how to verify it. Investigate difficult design choices early, using a focused design review or council when useful. Have the implementer build the simplest robust solution, add tests for changed behavior and run focused checks. If the brief forces a fragile workaround, return the concrete problem and simpler options to the lead.
2. Commit coherent changes locally. When focused checks pass and CI can give useful feedback, push the task branch and open or update its PR against the intended base. Use a draft PR for earlier evidence when a specific decision depends on CI. Run independent review and CI concurrently on the same candidate.
3. Consolidate accepted findings and CI failures into a fix batch. Recheck affected behavior and push the batch together. Let useful runs finish unless a confirmed defect makes the result obsolete. Avoid empty commits, duplicate dispatches and pushes for each small edit.
4. Diagnose failures before rerunning anything. For a likely transient failure, retry only the affected jobs once. For reproducible failures, fix the cause before another run.

## Independent review

Review each PR as a whole. For integration, focus on changed interactions, shared contracts and conflict resolutions. At milestones, assess the cumulative design, results and omissions against the original request. Combine overlapping reviews when the same revision and scope are already covered.

Give reviewers the task, intended outcomes, exact baseline and candidate commits, relevant artifacts and any changes since the last review. Keep initial assessments independent. In later rounds, explain previously rejected classes of findings and invite new evidence. Reviewers work read-only on a fixed revision with separate scratch space. If a review copy changes, repeat affected checks on a clean copy. Pause affected work and report unexplained changes to a live checkout. Preserve user edits.

Use fresh `delegate_task` calls with `mode: async` and `role: review` for each round. Inspect the candidate yourself while waiting. Collect every report before adjudicating.

- **Full review** for core or risky code, public contracts, numerical or durability mechanisms, major milestones and the final result. Run Opus, Sol, Astra and Neon in parallel. Opus runs a Workflow sized to risk, with whole-target coverage and verification of findings. For small diffs (roughly under 300 changed lines), use two Opus reviewers and a verifier, and have Sol and Astra review directly. For larger or riskier targets, Sol and Astra may each use fresh independent reviewers on their own model at high effort, with at least one covering the whole target. Each lead verifies findings. Neon always reviews the whole target alone.
- **Targeted review** for narrow changes, localized behavioral fixes, integration interactions and conflict resolutions. Use one or two independent reviewers on the relevant diff and its effects. Inspect mechanical changes directly. Reopen full review when the design or a shared invariant changes, or material uncertainty remains.
- **Documents, data and disposable probes** get one full factual review of evidence, calculations and decisions. Recheck accepted factual errors or contradictions. Inspect wording edits directly.

Require each finding to identify the location, evidence, realistic trigger, impact, whether it predates the baseline and a root-cause remedy. Ask which supported user, caller or environment encounters the failure and what breaks. Separate defects from advice. Ask what code, guards or tests could be removed.

Verify claims independently, combine duplicates and reject speculative hardening. Keep counterexamples that disprove a promised invariant or reflect a supported path. Fix defects at the root cause, in the owning module or at the input boundary. Record pre-existing issues outside scope. In later rounds, focus on contract violations and regressions.

When defects cluster, fixes introduce regressions or guards accumulate, stop patching and compare simpler designs against the reproducers. **If two rounds expose structural defects in the same mechanism, the responsible lead, including the build lead, must get an independent design assessment before another full round.** Reassess PR scope and simplicity. Never dismiss a real defect because of the round count.

Retry a transient review error or content filter once. If it recurs, continue independent work and report the missing review as incomplete. For a provider or model quota limit, retry once only if ambiguous. If confirmed, stop the build cleanly, preserve resumable state and report the blocker. Do not substitute providers or merge unverified changes.

## Integration and completion

- Delegated leads report each PR URL, head SHA, review status, checks and remaining work promptly. They never watch PRs or merge them. The top-level coordinator links the PRs and uses `watch_pull_request` when waiting on checks or reviews. Route fixes to the branch owner. If an owner stops, resume from its existing branch with one writer.
- Before merging or declaring a PR ready, ensure required reviews are complete, the current head matches the reviewed changes, applicable pre-merge checks passed for the intended candidate and base, and accepted defects are resolved. Investigate missing or skipped checks. Reassess affected interactions when the base moves. Check the size and simplicity of the solution against the outcome.
- Merge authorized PRs in dependency order, checking the expected head SHA. Otherwise leave them ready for the user. Verify the combined result through the project's required checks. Clean up only merged task worktrees and branches that contain no outstanding work.
- At each milestone compare delivered behavior with every requested outcome. Continue through remaining work. Finish with a whole-task review covering omissions and changes since prior reviews. Report outcomes, PRs or commits, merge status, verification, material decisions and limitations. Distinguish ready PRs, integrated work and verified completion. Identify any remaining blocker and its impact.
