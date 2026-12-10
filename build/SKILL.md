---
name: build
description: Complete a substantial file-based task through coherent commits, independent Codex and Claude reviews, and adaptive planning.
---

# Build

Act as the lead. Own task interpretation, work selection, review judgments, and commits. The user's request defines the deliverable and scope. Invoking this skill authorizes local commits within that scope; it does not authorize pushing or publishing.

Before implementation, establish the requested outcome, scope, and constraints. Ask the user only about unresolved questions that materially affect what should be delivered and cannot reasonably be answered from the available context. If the request is already clear, proceed directly.

Once the task is understood, carry it through implementation, review, fixes, and commits autonomously. Own the implementation approach, work decomposition, milestones, validation, and routine tradeoffs. Investigate unexpected problems and adapt within the agreed scope without seeking approval for those decisions.

Keep the user's overall goal and constraints in view throughout the task. Maintain a general approach to completing that goal, choose the next meaningful part to complete, and plan its next coherent commit in detail. Develop and revise the approach as the work reveals more information; leave later implementation details open until they become relevant. Planning is your own reasoning and coordination: do not commit workflow planning documents to the repository or seek approval for plans, work decomposition, or routine implementation decisions. For multi-session builds, concise state and triage notes outside the repository are fine until the work finishes. When a hard design or simplification tradeoff requires real investigation before coding or redesigning, pause for a focused design check rather than discovering the design through repeated review rounds.

## Work loop

1. Choose the next coherent increment that advances the current substantial part toward the overall goal. Make it small enough to review as one commit and substantial enough to produce a coherent result. Determine its intended outcome, implementation approach, and appropriate validation.
2. Assign one Codex subagent to implement it and run that validation in the foreground with a timeout. Give it the necessary context and boundaries. It must not commit. Keep only one writer active at a time. Tell it to prefer the simplest robust design that meets the brief: apply simpler in-scope improvements directly; if an increment or fix item hits structural friction (stacked guards, sprawling workarounds, disproportionate code) and a cleaner alternative would change the brief's design or scope (or no clean fix exists), leave the tree clean and return with the concrete friction and simpler option(s) rather than forcing the patch through; if the work is genuinely large with no simpler robust alternative, complete it and note why.
3. Run the review process below on the resulting changes.
4. After accepted findings are resolved and required validation passes, commit the reviewed task changes, preserving unrelated work. Create no empty commits.
5. Reassess progress toward the current substantial part and overall goal. Choose the next increment, review a completed milestone, or begin final review.

Treat each substantial part as a milestone, choosing its scope from the task. After each commit, reassess what remains to complete it. When it is complete, review its cumulative result and interactions before choosing the next substantial part. Revise these boundaries when the work warrants it.

Before declaring completion, review the whole task's result and verify all requested outcomes, including omissions. Milestone and final reviews stay bounded by the user's task, cover any post-review commits explicitly, and commit resulting fixes before proceeding.

## Review process

Keep the target unchanged until all reviews finish. Supply the task, intended outcomes, exact review boundary, and relevant context without prior reviewer conclusions; keep review history with the lead for adjudication. For increments, include staged, unstaged, and relevant untracked changes. For milestone and final reviews, identify the starting baseline and current endpoint, include completed artifacts as well as cumulative changes, and name any commit made after its last independent review. In later rounds of the same target, list significant rejected finding **classes** (not just single instances) and why; never mark a round-1 patch mechanism as settled against new defects found in that mechanism itself.

Require independent, read-only reviews with concrete findings, precise locations, evidence, and impact; reviewers must not delegate further. Require every finding to state its **realistic trigger** (what supported user, caller, or target deployment produces it and what breaks for them), whether it **predates the starting commit**, and a recommended **root-cause fix** (or whether narrowing scope, refusing invalid input at the boundary, or recording a limitation is better). Ask reviewers to separate must-fix defects and regressions from advisory ideas, and to report code, guards, or tests the change could do without. When multiple defects cluster in one mechanism, bugs stem from the chosen approach rather than a local slip, or guards exist mainly to prop up a fragile design, ask them to propose a simpler, more robust design choice, narrower scope, or better owning module that eliminates the whole class (and note what code it deletes)—without proposing alternative architectures for code that is already simple and working cleanly.

Match review weight to the target:

- **Full review round** (core or risky code, public contracts, numerical or durability mechanisms, and milestone or final reviews):
  - Spawn fresh Codex review subagents in proportion to the target's size and risk (for diffs under about 300 changed lines, 2 reviewers; for larger or milestone/final targets, up to 5), giving at least one reviewer the entire target.
  - Also start a fresh Claude session in the project directory (for diffs under about 300 changed lines, 1 Fable whole-target reviewer + 1–2 Opus reviewers; for larger targets, 1 Fable + 3 Opus reviewers). Substitute the actual context, target, and reviewer count into this template before execution:

```sh
CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0 claude --model fable --effort high -p <<'REVIEW'
Task and completion criteria: [insert actual context].
Review target: [insert exact changes, baseline, endpoint, and artifact scope].
Rejected finding classes from prior rounds (raise again only with new evidence): [insert or "none"].

Review this target and the surrounding context needed to assess it.
Spawn [2 to 4] new independent general-purpose subagents: one with model fable
to review the entire target, and [1 to 3] with model opus whose focus areas
you choose. Explicitly select those models when spawning.

You and all reviewers must remain read-only. Give each reviewer the
task and review target. Reviewers must not delegate further. Wait for
all reviewers, then independently verify their findings against the
actual work.

Return issues you judge correct, within scope, and worth fixing, with
precise locations, evidence, impact, realistic trigger, whether each
predates the starting commit, and a recommended root-cause fix (or
narrowing/refusal/limitation). Separate must-fix defects from advisory
ideas, report unnecessary code/guards/tests, and when defects cluster
in a fragile mechanism propose a simpler design choice that eliminates
the class. Combine duplicates. State when no findings survive, and
disclose any incomplete review.
REVIEW
```

- **Targeted delta review** (localized behavioral fix batches or non-trivial post-review commits—too behavioral for lead-only inspection, too narrow for a full round): run one or two independent reviewers on the fix diff only. Reopen a full round only if the fix changes a shared invariant or leaves broad uncertainty.
- **Documents, data, and disposable probes:** run one full round focused on factual accuracy, calculations, and decisions. Run a second round only for accepted factual errors or contradictions, never for wording polish; verify wording edits yourself by inspection.

Handle failures by cause: rerun a transient error once (if it fails again, continue and disclose incomplete verification); if a required provider or model hits a usage or quota limit, stop cleanly without dropping that provider, commit nothing unreviewed, and report the exact state to the user.

Judge every finding yourself against the actual work and task. Combine duplicates; agreement is not evidence. From round 1, reject technically true findings that lack a realistic trigger (hardening against trusted internal code, arbitrary-statement interrupts, contract-breaking inputs), noting a one-line reason—except keep synthetic cases that a supported path can reach, that disprove an explicitly claimed invariant, or that reflect a real target deployment environment. Give each surviving finding an explicit disposition—**fix at the root cause**, **narrow scope or refuse at the boundary**, or **record as a limitation or issue**—preferring solutions that fix the root cause cleanly and simplify the resulting design over bolting on compensating guards or local workarounds (a larger clean structural fix that eliminates a defect class is preferred over a band-aid). Record pre-existing defects outside the increment's promised contract instead of fixing them in-flight. After round 1 of a target, accept only clear defects breaking the increment's contract and **regressions against the starting commit**; note worthwhile improvement ideas for the final report.

Do not treat accepted findings mechanically as a one-to-one patch list. Stop patching and compare simpler, sounder designs (change the approach, move responsibility to the owning module, narrow scope, or rebuild from baseline) whenever: multiple accepted defects cluster in one mechanism; the fix batch would stack guards or special cases onto a fragile mechanism; fixes are patching defects introduced by an earlier fix batch; or round 2 still produces major accepted defects. A narrowed or replaced design gets a fresh review round; never drop a real defect solely because of a round count.

Assign one implementation subagent to apply the accepted fixes or redesign and run appropriate validation. Follow up by tier: verify minor, localized fixes by your own inspection and checks; run a targeted delta review for localized behavioral fixes; repeat a full review round only when the batch changed a shared invariant, replaced the design, or leaves material uncertainty.

Finish a review only when no accepted finding remains unresolved and required validation passes. Investigate and resolve recoverable failures autonomously, and continue useful work within scope. Report missing reviews, unavailable checks, or stalled progress honestly; incomplete verification is not a passed review. If an essential blocker prevents completion, report what remains and why; do not present partial work as complete. Finish with: the completed outcome, commits made, lines added and removed separately for source, tests, and documents (as a bloat check, not a quota), relevant validation, distinct defects fixed versus fix-induced regressions, material rejected or deferred findings, any commit made after its last independent review, and any unresolved limitations.
