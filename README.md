# Agent skills and shared instructions

## Skills

Nine related multi-agent skills:

- **`council/`** — Codex skill (`$council`): a five-subagent inquiry for a question, decision, plan, or investigation, synthesized by the lead.
- **`review-council/`** — Codex skill (`$review-council`): the five-subagent code-review variant.
- **`hybrid-council/`** — Claude Code skill (`/q`): combines Fable, Opus, and the Codex `$council`, then synthesizes one answer.
- **`hybrid-review/`** — Claude Code skill (`/hybrid-review`): the code-review variant of `hybrid-council`.
- **`hybrid-implement/`** — Claude Code skill (`/imp`): a write-enabled implement, review, and fix loop.
- **`build/`** — Codex skill (`$build`): completes a file-based task through adaptive work selection, coherent commits, and independent Codex and Claude reviews at increment, milestone, and final scope.
- **`t3-build/`** — Claude Code skill (`/t3-build`) for T3 Code: the lead commits Opus-implemented increments reviewed proportionally (full Opus workflow, Sol- and Astra-led Codex reviews, and a single Neon review for core/risky code and wave/milestone/final reviews; targeted delta reviews for localized behavioral fixes; single-round factual reviews for docs/data/probes), with realistic-trigger triage and root-cause redesign checks. Independent parts are built in waves by Fable leads in worktrees, then merged and reviewed together.
- **`literature/`** — Codex skill (`$lit`): discover literature with researchers and readers, or add identified sources directly in the invoking agent. Both paths use the deterministic `scripts/lit.py` tool for initialization, deduplication, ingest, validation, and generated indexes.
- **`topic-research/`** — Codex skill (`$topic`): question-driven web research coordinated by a lead and researchers, with a derived scope, dated source evidence, optional subject profiles, synthesis, and deterministic initialization, deduplication, and validation.

Skills for Claude Code, Codex, and Antigravity with no command, loaded by the agent itself from their descriptions:

- **`t3-council/`** — used whenever the user asks to use the council. In a T3 Code thread, Opus, Fable, Sol, Astra, and Neon advisers work on the same request independently; a Fable synthesizer treats their answers as evidence and returns one result to the invoking agent, which stays responsible for the task. It needs the `t3-code` MCP tools (`delegate_task`); model IDs are named once in the skill's Roles table. It is separate from the explicit `$council` and `/q` skills.
- **`paper-writing/`** — the agent loads it from its description whenever it writes, edits, or reviews a scientific paper. `SKILL.md` covers the argument, agent-specific write-up mistakes, citations, and prose; `references/` holds the rules and revision patterns for prose and the conventions for mathematics and computational experiments.

`hybrid-review` and `hybrid-implement` reuse `hybrid-council`'s runner through in-repository relative symlinks, so the runner has one source file.

## Shared global instructions

[`global/AGENTS.md`](global/AGENTS.md) is the source of truth for instructions shared by Codex and Claude Code. The installation block links it to Codex's global instruction location, `~/.codex/AGENTS.md`.

To load the same instructions in Claude Code, ensure `~/.claude/CLAUDE.md` contains:

```text
@~/.codex/AGENTS.md
```

Start a new Codex or Claude Code session after changing shared instructions.

## Install

The repository is the source of truth; the tools discover these paths through symlinks. Before first installation, merge or back up an existing `~/.codex/AGENTS.md` because this command replaces that path with a symlink.

```sh
mkdir -p ~/.codex/skills ~/.claude/skills ~/.claude/agents ~/.gemini/config/skills

ln -sfn ~/repo/skills/global/AGENTS.md ~/.codex/AGENTS.md

ln -sfn ~/repo/skills/council ~/.codex/skills/council
ln -sfn ~/repo/skills/review-council ~/.codex/skills/review-council
ln -sfn ~/repo/skills/build ~/.codex/skills/build
ln -sfn ~/repo/skills/literature ~/.codex/skills/lit
ln -sfn ~/repo/skills/topic-research ~/.codex/skills/topic
ln -sfn ~/repo/skills/t3-council ~/.codex/skills/t3-council
ln -sfn ~/repo/skills/paper-writing ~/.codex/skills/paper-writing

ln -sfn ~/repo/skills/hybrid-council ~/.claude/skills/q
ln -sfn ~/repo/skills/hybrid-review ~/.claude/skills/hybrid-review
ln -sfn ~/repo/skills/hybrid-implement ~/.claude/skills/imp
ln -sfn ~/repo/skills/t3-build ~/.claude/skills/t3-build
ln -sfn ~/repo/skills/t3-council ~/.claude/skills/t3-council
ln -sfn ~/repo/skills/paper-writing ~/.claude/skills/paper-writing

ln -sfn ~/repo/skills/t3-council ~/.gemini/config/skills/t3-council
ln -sfn ~/repo/skills/paper-writing ~/.gemini/config/skills/paper-writing

ln -sfn ~/repo/skills/hybrid-council/agents/council-fable.md ~/.claude/agents/council-fable.md
ln -sfn ~/repo/skills/hybrid-council/agents/council-opus.md ~/.claude/agents/council-opus.md
```

After first installation, `ln -sfn` makes the block safe to rerun. Verify the global link with `readlink -f ~/.codex/AGENTS.md`; it should resolve to this repository's `global/AGENTS.md`.

Renaming or removing a skill requires deleting its old symlinks. When migrating from the former Claude `/build`, remove its old `~/.claude/skills/build` symlink.

## Requirements

- Codex CLI on `PATH` (tested with 0.153.4). The council skills need Codex's stable, default-on `multi_agent` feature; check with `codex features list`.
- The hybrid skills and `$build` require the Claude Code CLI.
- `$lit` discovery uses native subagents. Set `[agents] max_concurrent_threads_per_session` to at least 11 for the lead and ten researchers. Every child spawned by `$lit` pins `gpt-6-luna`, maximum reasoning effort, and a fresh context. Adding identified sources requires no child agents; the invoking agent handles the supplied batch directly.
- `literature/scripts/lit.py` needs `uv` and `curl`; it also provides the paced `get` fetch for scholarly APIs. `pdftotext` is optional for ingest but required by the test suite.
- Run the literature tests with `uv run --with pymupdf4llm==1.28.2 --with pyyaml==6.0.2 python -B -m unittest discover -s literature/tests -v`.
- `$topic` uses native subagents and the native Codex web search tool, which subagents inherit. Web search defaults to live results under a full-access sandbox (the user's configuration); otherwise set `web_search = "live"` or pass `--search`.
- `topic-research/scripts/research.py` needs `uv`. Its KB is ordinary tracked text and is not git-ignored, unlike `$lit`'s.
- Run the topic research tests with `uv run --with pyyaml==6.0.2 python -B -m unittest discover -s topic-research/tests -v`.
- The optional Semantic Scholar key is a single line in `~/.config/lit/semantic-scholar.key`; run `chmod 600 ~/.config/lit/semantic-scholar.key`, and only `lit.py get` reads it. `get` works keyless when the file is absent.
- `hybrid-council` invokes `$council`, and `hybrid-review` invokes `$review-council`, so their Codex skill symlinks must be installed.
- `hybrid-implement` needs the `hybrid-review` symlink and therefore `review-council`.
- The general council and implementation runners default to `gpt-6.2-astra`; override per run with `CODEX_COUNCIL_MODEL` or `CODEX_IMPLEMENT_MODEL`. Direct Codex skill invocations use the active model except for the required `$lit` and `$topic` child pins.
- Read-only and write scopes are enforced by instruction rather than sandboxing. `$lit` children inherit the interactive session's sandbox and tools.
- `run-codex-council.sh` reports `STATUS=ok|failed` and a self-reported `SUBAGENTS=<n|unknown>` count.
- `run-codex-implement.sh` is write-enabled and checks the resulting tree against git. It never commits; the lead commits only when the user asks directly or through a user-invoked enclosing skill whose contract commits each gated increment.
- `$build` is instruction-only and explicitly invoked. Codex delegates one implementation increment at a time, uses proportional native Codex reviewers (up to five) and `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0 claude --model fable --effort high -p` for an independent review with one Fable and one to three Opus subagents, with targeted delta reviews for localized behavioral fixes and single-round factual reviews for docs/data/probes. The variable removes print mode's default 600-second wait for background subagents, which otherwise terminates slow reviewers. It requires no hybrid skill runners or council agent definitions.
- `/t3-build` is instruction-only, explicitly invoked, and runs only inside a T3 Code thread. It needs the `t3-code` MCP tools (`delegate_task`) for the Codex reviews (`gpt-6.2-sol` and `gpt-6.2-astra`, high reasoning) and the single Neon review (`gemini-4-neon`, extra high reasoning), and the Claude Code Workflow tool for the Opus review. Every agent the skill starts runs at high reasoning effort except the Neon review, which runs at extra high. The implementer is always a native Opus subagent. The Opus workflow's whole-target agent runs on Fable in milestone and final reviews. Apart from the leads' own sessions, that is the only agent the skill runs on Fable. Independent parts run in waves under Fable part leads started with `delegate_task` in worktrees (one implementer at a time, no side worktrees, bounded by machine CPU, memory, and shared-slot headroom); each part lead reads the skill file and follows it for its part, and the invoking lead merges the branches and runs wave interaction and final reviews. Reviews use realistic-trigger triage, root-cause redesign triggers, and proportional tiers (full four-way, targeted delta, and single-round factual for docs/data/probes), and pause cleanly on provider usage limits. Model IDs are named once in the skill's Roles section.
- Run artifacts accumulate under `${TMPDIR:-/tmp}` as `hybrid-council.*` and `hybrid-implement.*` directories. They are not deleted automatically.
