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

Assigned leads proceed directly within their scope. Each PR owner directs implementation and decides how to resolve findings for that PR. The build lead owns decomposition, milestones, cross-PR review and decisions that span PRs. Resolve ambiguities from the request, project and available evidence. Revise decisions as evidence changes and report material assumptions at completion. Resolve blockers autonomously wherever possible and keep independent work moving.

Relay changed instructions promptly to affected agents. For long builds, maintain one short handoff outside the repository. Track current scope, target, remaining outcomes, owners, branches and PRs, reviewed revisions, pending checks and next actions. Replace superseded entries and link to detailed evidence separately. On resumption, reconcile the handoff with live worktrees, PRs and active owners before assigning work.

## Roles

Use the T3 Code orchestration tools. If a required tool is unavailable, report it and stop. Set each agent's model and effort explicitly. All Astra roles use `gpt-6.3-astra`. For `delegate_task`, put options in `target.options` and use a fresh `clientRequestId`. Astra delegates use provider `codex`.

- **Build lead** — Start one Astra `delegate_task` with `reasoningEffort: xhigh`, `role: implementation` and `isolation: shared`.
- **Part leads** — The build lead starts one Astra `delegate_task` per independent part with `reasoningEffort: xhigh`, `role: implementation`, `isolation: worktree` and `mode: async`. Part leads stay in their assigned worktree and do not start other part leads.
- **Implementer** — Each lead uses one native Astra implementer at a time in its checkout with `spawn_agent`, `fork_turns: none` and `reasoning_effort: high`. The implementer is the sole file writer. Its lead owns commits and pushes. Use `followup_task` while context remains useful. Start fresh when the work shifts substantially.
- **Opus review** — Use provider `claudeAgent`, model `claude-opus-5-6`, `effort: high`. Claude subagents use `opus` at high effort except for the Fable role below.
- **Codex reviews** — Delegate separately to Sol (provider `codex`, model `gpt-6.2-sol`) and a fresh Astra reviewer. Use `reasoningEffort: high` for both.
- **Neon review** — Use provider `antigravity`, model `gemini-4-neon`, `thought_level: xhigh`.
- **Independent designer** — Start a fresh Astra `delegate_task` with `role: design` and `reasoningEffort: xhigh`.

Use Astra at high reasoning effort for agents outside these roles.

## Parallel development

**Keep independent PRs moving concurrently.** Establish shared prerequisites early when they unlock parallel work. As capacity opens or dependencies clear, start the next ready part without waiting for unrelated PRs.

Before dividing the work, identify the requested behavior, supported uses and guarantees that must be preserved. Give each shared rule or piece of mutable state a clear owner. If several parts would independently decide the same question, settle that responsibility first.

Give each independently mergeable outcome one lead, one branch, one worktree and one PR. Keep coupled changes, callers, tests and documentation together. When review uncovers a separate outcome, give it its own PR if the task requires it. Record unrelated improvements for later. The build lead can own a single PR. If parallel work is likely, keep the shared checkout on the integration base and assign each PR to a part lead from the start.

- Give each part lead its outcome, boundaries, dependencies, concurrent owners and target branch. Assign shared interfaces and files such as lockfiles, registries and fixtures to one owner. Sequence conflicting edits.
- T3 worktrees start at the delegating checkout's commit. Verify prerequisites and exclude unrelated commits. For PRs, compare against the intended remote base. Uncommitted edits and ignored dependencies do not carry over.
- Stack separately reviewable work on an open PR only when the repository and CI support it. Start from the prerequisite head, target its branch, link each layer and recheck the base and diff after the prerequisite merges.
- The build lead adjusts concurrency to local resources, reviewer capacity, CI queues and integration risk. Account for reviewers' own agents. When CI backs up, stagger submissions across PRs, prioritizing fixes and prerequisites that unblock other work. Continue independent implementation and review.

## Implementation and CI

Keep related behavior together behind small interfaces. Share a rule when its callers must agree and change together. Similar code alone does not justify an abstraction. Add layers, options and fallbacks only for a demonstrated need.

Unless the user directs otherwise, keep **local checks small and focused across all agents and commands**. Reuse results for the same revision and reproduce disputed findings independently. Run local checks in the foreground with timeouts and verify they load the intended code.

Use the repository's GitHub Actions workflows for full suites, expensive builds, audits, benchmarks and campaigns. Before submitting, check which workflows the PR or merge will trigger for the target branch and changed paths, and which outcomes they enforce. If a required check cannot run, investigate the CI route, keep local checks focused, report the gap and continue independent work.

1. Define the outcome and how to verify it. Investigate difficult design choices early, using a focused design review or council when useful. Have the implementer build the simplest robust solution, add tests for changed behavior and run focused checks. If the brief forces a fragile workaround, return the problem and simpler options to the lead.
2. Commit coherent changes locally. Check the full diff against the intended base. Once focused checks pass and the change is reviewable, open or update its PR. Use a draft if required CI is blocked or a concrete decision needs early CI evidence. Start independent review on that revision without waiting for CI.
3. Batch related fixes from review and CI, then recheck affected behavior. For a fix intended to cover a class of failures, check a different case governed by the same rule and a case that should remain unaffected. Keep tests that provide distinct confidence. If a push or merge would cancel a run whose results are still needed, let it finish. Reuse automatic runs and avoid empty commits and duplicate dispatches.
4. Diagnose failures before rerunning anything. For a likely transient failure, retry only the affected jobs once. For reproducible failures, fix the cause before another run.

## Independent review

Review each PR as a whole. For integration, focus on changed interactions, shared contracts and conflict resolutions. At milestones, assess the cumulative design, results and omissions against the original request. Combine overlapping reviews when the same revision and scope are already covered.

Give reviewers the task, intended outcomes, exact baseline and candidate commits, relevant artifacts and changes since the last review. Keep initial assessments independent. In later rounds, focus on contract violations and regressions. Explain previously rejected classes of findings and reopen them only with new evidence. Reviewers and their agents inspect commits read-only and run reproductions in isolated copies of the pinned revision, with writes confined to scratch. Repeat affected checks if a copy changes. Pause affected work and report unexplained changes to a live checkout.

Use fresh `delegate_task` calls with `mode: async` and `role: review` for each round. Pass the instructions for reviewers below to every reviewer, including native subagents and Workflow participants. Inspect the candidate yourself while waiting. Judge the findings once each reviewer has returned or exhausted its retry.

- **Full review** for core or risky code, public contracts, numerical or durability mechanisms. Run Opus, Sol, Astra and Neon in parallel. Opus, Sol and Astra review directly by default. For broad or risky changes, each may use fresh, independent native subagents on its own model at high effort for distinct questions. Each review lead ensures someone assesses the whole target, including the design across modules. Neon always reviews it alone.
- **Milestone and final reviews** use the same four reviewers in parallel. Only at these stages must the Opus lead run a Claude Workflow, with `fable` at `effort: high` covering the whole target and `opus` at `effort: high` verifying findings.
- **Targeted review** for narrow changes, interactions and conflict resolutions. For each localized behavioral fix, even in previously reviewed core code, have one or two independent reviewers check the diff and its effects. Reopen full review when the design or a shared invariant changes, or material uncertainty remains. Inspect mechanical changes directly.
- **Documents, data and disposable probes** get one full factual review of evidence, calculations and decisions. Recheck accepted factual errors or contradictions. Inspect wording edits directly.

### Instructions for every reviewer

1. **Establish findings independently.** Check behavior and design within your scope, even when tests pass. Where could callers disagree about one rule? Which responsibilities are misplaced? What code, guards or tests could be removed? Explain the practical consequence of a design concern. Keep preferences advisory. A clean review is a valid outcome.
2. **Diagnose before proposing fixes.** For each defect, give the location, evidence, impact, a realistic trigger or explicit guarantee violated, and whether it predates the baseline. Distinguish observations from predictions. Group symptoms by cause. Trace them to the earliest mistaken assumption or decision you can substantiate. Identify the owning module and other affected paths. State what remains uncertain.
3. **Consider remedies separately.** Suggest a simpler way to prevent the failure class when you see one. Consider removing an invalid state, preserving information callers need or enforcing a rule once at its owner. Keep local mistakes local. Report a well-supported defect even if you have no solution.

### Review decisions

**Review leads** independently verify their agents' findings against the work. Try to disprove consequential claims, combine duplicates and look for shared causes across reports. Evaluate proposed remedies together and offer a better alternative where useful. Report credible disagreements and gaps in coverage. Bring in a separate verifier if an important dispute needs independent expertise.

**PR owners** independently verify claims across reviews and group findings by cause. For uncertain reachability or impact, use the smallest decisive check. Keep rare or constructed cases that disprove a required guarantee within its domain. Reject speculative hardening. Record unrelated pre-existing issues, permitted limitations and optional improvements separately. Choose a coherent remedy for related defects and regressions at the owning module or input boundary. Give the implementer the objective and design decision. Never waive a requested outcome.

### When to reconsider the design or PR scope

At first review and before each batch of fixes, compare the full diff with the PR's original outcome. Pause the affected work if scope or complexity has grown disproportionately or successive reviews keep expanding the change. Do the same when defects cluster, fixes introduce regressions or exceptions accumulate. A large, cohesive change can stay together. If several PRs address the same cause, reconsider their boundaries together.

**After two rounds of structural defects in the same mechanism, the responsible lead must obtain an independent design proposal before further implementation.** Do this earlier when a consequential design choice remains unsettled. Give a fresh designer (`delegate_task`, `role: design`) the task, constraints and representative failures. For the initial proposal, direct the designer to inspect only the pinned baseline (e.g. with `git show`) and supplied evidence. Withhold the current patch and suggested fixes until then. Seek additional independent alternatives when useful.

Ask what you would build now given the original task and the new evidence. Compare the current approach and alternatives against the same requirements, failures and valid cases. Choose whether to continue, simplify, replace, remove or split the work. Explain which failures the choice prevents, what complexity it removes or retains and why.

If accumulated patches stand in the way of a simpler design, prefer rebuilding from the intended base and required prerequisites in one or more focused replacement PRs. Carry forward the original requirements, reproducers, useful tests and unresolved findings. Run fresh reviews and checks on the replacements. Assess their combined scope against the original task. If the same cause survives a redesign or a replacement grows disproportionately again, the build lead must revisit scope and ownership before another patch or restart. Never dismiss a real defect because of the round count.

### Review failures

Retry a transient review error or content filter once. If it recurs, report the missing review and revision to the coordinator. Keep that candidate blocked and continue independent work. For a provider or model quota limit, retry once only if ambiguous. If confirmed, stop the build cleanly, preserve resumable state and report the blocker. Do not substitute providers.

## PR handoff and integration

On PR creation or takeover, send the coordinator the URL, base, head SHA, review status, checks and outstanding work. Report new pushes and review decisions. Use `t3_thread_send` in `auto` mode directly to the coordinator for mid-task handoffs. When only CI remains, return with its pending status. Delegated leads never watch or merge PRs.

The coordinator links each PR on receipt and routes fixes to the existing owner in its worktree. Resume interrupted work on the same branch with one writer unless the build lead has chosen to replace it. When waiting on checks or reviews, use `watch_pull_request` and follow T3's wake instructions. Check readiness on each wake and unwatch before handing back to the user.

When the build lead replaces a PR, stop updating it and exclude it from integration. Once the replacements are open, the coordinator links them to the original, accounts for every required outcome and redirects dependent work. The coordinator then unwatches the original and closes it as superseded, recording the reason and preserving the branch and review history. Leave pre-existing PRs open unless the user explicitly authorized their closure.

1. Prioritize PRs that unlock other work. Before declaring a PR ready or merging, verify the target and reviewed head against the live PR. Ensure accepted defects are resolved, required reviews are complete and applicable pre-merge checks passed. If the base moved, refresh the branch and checks only where conflicts, behavioral impact or repository rules require it. Review any resulting changes.
2. If the user requested PR-only work, hand back ready PRs and report outstanding integration checks. Otherwise merge ready PRs as they finish, one at a time using the expected head SHA. Avoid auto-merge settings that also accept later pushes.
3. Verify the reviewed revision merged into the intended target before treating it as integrated. Have the build lead refresh the shared base and start newly unblocked parts. Remove only merged task worktrees and branches with no outstanding work.
4. Run combined checks as often as the project requires and verify the final integrated revision. Preserve any required per-change evidence. If integration fails, pause unrelated merges into that target and restore passing checks through a reviewed correction.

## Completion

At each milestone, compare delivered behavior with every requested outcome. Inspect relevant measurements that CI reports without enforcing. Skipped jobs provide no verification. Distinguish intentional exclusions from missing required checks. Continue through remaining work. Finish with a whole-task review covering omissions and changes since prior reviews. Report outcomes with supporting evidence, PRs or commits, merge status, material decisions and limitations. Distinguish ready PRs, integrated work and verified completion.
