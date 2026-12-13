---
name: t3-build
description: Complete substantial implementation tasks in T3 Code with Astra leads, independent reviews, parallel pull requests in separate worktrees and GitHub Actions verification.
disable-model-invocation: true
---

# T3 Build

Invoking `$t3-build` in Codex or `/t3-build` in Claude Code or Antigravity authorizes **all actions needed to complete the requested build**, from planning and delegation through implementation, reviews, testing, commits, pushes, PRs, merges and final verification. **Proceed autonomously without asking the user any further questions or seeking additional approval.** Respect the user's scope and explicit overrides, including local-only work or stopping at PRs.

For GitHub implementation tasks, push task branches to the same repository and open or update PRs. The top-level coordinator merges the build's verified PRs into the intended integration branch by default.

For local-only work or repositories without GitHub, use local branches in place of PRs and omit GitHub operations. Keep the same review and local testing rules. The coordinator merges locally once required pre-merge checks pass. If those checks are unavailable, preserve the branch and report what remains unverified.

## Coordination

The invoking T3 thread coordinates delivery. Establish the requested outcomes and applicable checks. Use the user's named target. Otherwise infer the integration branch from the assigned PR's base, the current work and project conventions. Use the repository default only when nothing else identifies the target. Inspect the starting commits and local edits, reuse an assigned PR at its current head and exclude unrelated work from publication.

The coordinator starts one Astra build lead in the current checkout. Give every lead the user's request, relevant context, coordinator thread ID and absolute path of this file to read. In every delegation, name the roles the child may start and pass on the autonomous build instructions, integration target, user overrides and testing limits.

Assigned leads proceed directly with their scope. The build lead owns technical decisions, decomposition, milestones and cross-PR review. Each PR owner directs implementation, judges findings and handles fixes. Resolve ambiguities from the request, project and available evidence. Choose the best in-scope approach, revise it as evidence changes and report material assumptions at completion. Resolve blockers autonomously wherever possible and keep independent work moving.

Relay changed instructions promptly to affected agents. For long builds, keep a short current summary outside the repository. Track scope, target, remaining outcomes, owners, branches and PRs, reviewed revisions, pending checks and next actions. Replace superseded guidance. On resumption, reconcile the summary with live worktrees, PRs and active owners before assigning work. Keep detailed evidence separately.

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

**Keep independent PRs moving concurrently.** Establish shared prerequisites early when they unlock parallel work. As capacity opens or dependencies clear, start the next ready part without waiting for unrelated PRs.

Give each independently mergeable outcome one lead, one branch, one worktree and one PR. Keep coupled changes, callers, tests and documentation together across as many commits as useful. The build lead can own a single PR. If parallel work is likely, keep the shared checkout on the integration base and assign each PR to a part lead from the start.

- Give each part lead its outcome, boundaries, dependencies, concurrent owners and target branch. Assign shared interfaces and files such as lockfiles, registries and fixtures to one owner. Sequence conflicting edits.
- T3 worktrees start at the delegating checkout's commit. Verify prerequisites and exclude unrelated commits. For PRs, compare against the intended remote base. Uncommitted edits and ignored dependencies do not carry over.
- Stack separately reviewable work on an open PR only when the repository and CI support it. Start from the prerequisite head, target its branch, link each layer and recheck the base and diff after the prerequisite merges.
- The build lead adjusts concurrency to local resources, reviewer capacity, CI queues and integration risk. Account for reviewers' own agents. When CI backs up, stagger submissions across PRs, prioritizing fixes and prerequisites that unblock other work. Continue independent implementation and review.

## Implementation and CI

Unless the user directs otherwise, keep **local checks small and focused across all agents and commands**. Reuse results for the same revision and reproduce disputed findings independently. Run local checks in the foreground with timeouts and verify they load the intended code.

Use the repository's GitHub Actions workflows for full suites, expensive builds, audits, benchmarks and campaigns. Before submitting, check which workflows the PR or merge will trigger for the target branch and changed paths, and which outcomes they enforce. If a required check cannot run, investigate the CI route, keep local checks focused, report the gap and continue independent work.

1. Define the outcome and how to verify it. Investigate difficult design choices early, using a focused design review or council when useful. Have the implementer build the simplest robust solution, add tests for changed behavior and run focused checks. If the brief forces a fragile workaround, return the problem and simpler options to the lead.
2. Commit coherent changes locally. Check the full diff against the intended base. Once focused checks pass and the change is reviewable, open or update its PR. Use a draft if required CI is blocked or a concrete decision needs early CI evidence. Start independent review on that revision without waiting for CI.
3. Batch fixes from review and CI, then recheck affected behavior. If a push or merge would cancel a run whose results are still needed, let it finish. Reuse automatic runs and avoid empty commits and duplicate dispatches.
4. Diagnose failures before rerunning anything. For a likely transient failure, retry only the affected jobs once. For reproducible failures, fix the cause before another run.

## Independent review

Review each PR as a whole. For integration, focus on changed interactions, shared contracts and conflict resolutions. At milestones, assess the cumulative design, results and omissions against the original request. Combine overlapping reviews when the same revision and scope are already covered.

Give reviewers the task, intended outcomes, exact baseline and candidate commits, relevant artifacts and changes since the last review. Keep initial assessments independent. In later rounds, explain previously rejected classes of findings and invite new evidence. Reviewers and their agents inspect commits read-only and run reproductions in isolated copies of the pinned revision, with writes confined to scratch. Repeat affected checks if a copy changes. Pause affected work and report unexplained changes to a live checkout.

Use fresh `delegate_task` calls with `mode: async` and `role: review` for each round. Inspect the candidate yourself while waiting. Judge the findings once each reviewer has returned or exhausted its retry.

- **Full review** for core or risky code, public contracts, numerical or durability mechanisms, major milestones and the final result. Run Opus, Sol, Astra and Neon in parallel. The Claude Workflow covers the whole target and verifies findings using the models in Roles. For small diffs (roughly under 300 changed lines), use two reviewers and a verifier in the Workflow, and have Sol and Astra review directly. For larger or riskier targets, Sol and Astra may each use fresh independent reviewers on their own model at high effort, with at least one covering the whole target. Each lead verifies findings. Neon always reviews the whole target alone.
- **Targeted review** for narrow changes, interactions and conflict resolutions. For each localized behavioral fix, even in previously reviewed core code, have one or two independent reviewers check the diff and its effects. Reopen full review when the design or a shared invariant changes, or material uncertainty remains. Inspect mechanical changes directly.
- **Documents, data and disposable probes** get one full factual review of evidence, calculations and decisions. Recheck accepted factual errors or contradictions. Inspect wording edits directly.

Require findings to give a location, evidence, a realistic trigger for a supported caller or environment, impact, whether the issue predates the baseline and a root-cause remedy. Separate defects from advice and identify unnecessary code, guards or tests.

Verify claims independently, combine duplicates and reject speculative hardening. Keep counterexamples that disprove a promised invariant or reflect a supported path. Fix defects at the root cause in the owning module or at the input boundary. Record pre-existing issues outside scope and demonstrated limitations consistent with the contract. Never waive a requested outcome. In later rounds, focus on contract violations and regressions.

When defects cluster, fixes introduce regressions or guards accumulate, stop patching and compare simpler designs against the reproducers. **If two rounds expose structural defects in the same mechanism, the responsible lead, including the build lead, must get an independent design assessment before resuming implementation of that mechanism.** Reassess PR scope and simplicity. Never dismiss a real defect because of the round count.

Retry a transient review error or content filter once. If it recurs, report the missing review and revision to the coordinator. Keep that candidate blocked and continue independent work. For a provider or model quota limit, retry once only if ambiguous. If confirmed, stop the build cleanly, preserve resumable state and report the blocker. Do not substitute providers.

## PR handoff and integration

On PR creation or takeover, send the coordinator the URL, base, head SHA, review status, checks and outstanding work. Report new pushes and review decisions. Use `t3_thread_send` in `auto` mode directly to the coordinator for mid-task handoffs. When only CI remains, return with its pending status. Delegated leads never watch or merge PRs.

The coordinator links each PR on receipt and routes fixes to the existing owner in its worktree. Resume interrupted work on the same branch with one writer. When waiting on checks or reviews, use `watch_pull_request` and follow T3's wake instructions. Check readiness on each wake and unwatch before handing back to the user.

1. Prioritize PRs that unlock other work. Before declaring a PR ready or merging, verify the target and reviewed head against the live PR. Ensure accepted defects are resolved, required reviews are complete and applicable pre-merge checks passed. If the base moved, refresh the branch and checks only where conflicts, behavioral impact or repository rules require it. Review any resulting changes.
2. If the user requested PR-only work, hand back ready PRs and report outstanding integration checks. Otherwise merge ready PRs as they finish, one at a time using the expected head SHA. Avoid auto-merge settings that also accept later pushes.
3. Verify the reviewed revision merged into the intended target before treating it as integrated. Have the build lead refresh the shared base and start newly unblocked parts. Remove only merged task worktrees and branches with no outstanding work.
4. Run combined checks as often as the project requires and verify the final integrated revision. Preserve any required per-change evidence. If integration fails, pause unrelated merges into that target and restore passing checks through a reviewed correction.

## Completion

At each milestone, compare delivered behavior with every requested outcome. Inspect relevant measurements that CI reports without enforcing. Skipped jobs provide no verification. Distinguish intentional exclusions from missing required checks. Continue through remaining work. Finish with a whole-task review covering omissions and changes since prior reviews. Report outcomes with supporting evidence, PRs or commits, merge status, material decisions and limitations. Distinguish ready PRs, integrated work and verified completion.
