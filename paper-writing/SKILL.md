---
name: paper-writing
description: Standards for scientific papers. Use whenever writing, editing, or reviewing a paper, preprint, thesis chapter, or any part of one (title, abstract, section, caption, LaTeX source), including turning results, code, or notes into a paper.
user-invocable: false
---

# Writing scientific papers

Write for the readers of the target venue. Assume that they have not seen the code, the experiments, or this conversation. When the venue is specialist, assume they know the standard concepts of that field; when the venue is broad, multi-field, or undecided, write for a researcher from a neighboring field and define foundational terms and even standard subfield abbreviations at first use. Many readers read only the title, the abstract, the figures, and the introduction, so these parts must make the contribution clear.

Language models tend to write general sentences that sound important and contain few facts. An agent that did the research itself also tends to describe the project, meaning what it tried, fixed, and checked, when the reader needs the results. An agent that has to shorten a text, or to make it more accurate after a review, tends to keep every fact and every condition and pack them into fewer words, so that the reader has to unpack each sentence. The instructions below are written to prevent these three problems.

## Instructions, venue, and scope of the work

The user's instructions come first. The author guidelines of the target venue come second, and the conventions of the existing manuscript come third. This skill gives the defaults for what they leave open.

Before you draft, read the author guidelines of the venue. If you can, also read a few recent papers from the venue or earlier papers by the same authors. Follow their conventions for the order of sections, the length of the abstract, voice, tense, and citation style. In a draft for double-blind review or a venue-neutral draft, cite the authors' earlier work in the third person, without wording that links a public repository to an internal workspace.

Do the amount of work that the user asked for. If the user asks for a local edit, change only what the request needs. Keep the terms, the notation, the voice, and the references of the existing text, and leave clear sentences unchanged. If you find a scientific problem outside the request, tell the user about it; do not correct it without telling the user.

A correction from the user usually shows a pattern: apply it to everything that you write afterwards, and check the rest of the text for the same pattern. Fix the other instances if you wrote them or if the user asked for it, and say where they were; otherwise list them. After a second correction of the same kind, offer to record it as a one-line reader-facing check in the project's agent instructions so later sessions and checking agents apply it.

## Decide what the paper argues before you write

Before you draft or reorganize a paper, answer the following questions. The answers are for your own use and are not text for the paper.

- What does the paper contribute? State the central contribution in one or two sentences, then the claims that make it up. Use as many claims as the paper supports, each checkable by a referee (for example, "we prove X under assumption Y" or "the method solves 38 of 40 instances and the baseline solves 29"). For a framework, data set, benchmark, or software, state what it provides beyond existing ones and what evidence shows it is useful. Do not list activities, routine checks, or minor observations as contributions, and do not split one result into several small items that hide the main contribution.
- What problem does the paper address, and what is missing in existing work? State what is unknown or cannot be done today, and why readers of this venue care.
- Which existing work is closest, and what is new compared with it? Name the papers a referee would think of first, what each did, and how this paper differs.
- What evidence supports each claim? Name the theorem, experiment, figure, or table.
- Under which conditions do the claims hold? List the assumptions, tested cases, and cases where the method fails or trails a baseline.

If the available material leaves a question unanswered, search the literature or ask the user; never invent an answer. If the evidence supports only a narrower claim, state that narrower claim; if it supports no version of the claim, leave it out. In both cases, tell the user what is missing.

## What belongs in the paper and what belongs in the repository

### Present the method and the results in their final form

Describe the method as it is now and the results as they are now. Put the material in the order that makes the argument easy to follow. This order usually differs from the order in which the work was done. Leave out earlier versions of the method, bugs that were found and fixed, approaches that were abandoned, runs that were repeated after a fix, and the order of the attempts. When new experiments, checks, or fixes arrive during revision, update the main paper to describe the final protocol and results directly and propagate the change through dependent claims, limitations, displays, and supplements, rather than adding chronology to the main text.

Include a failed approach only when its failure is a result that a reader can use, for example when it shows why an obvious method does not work. Report it as a result, with its evidence.

For example, this sentence reports project history: "We first used a fixed step size, found that the iteration diverged on three instances, and then added a line search, which fixed the problem." This version gives the reader the same information in final form: "The method uses a line search. With a fixed step size, the iteration diverges on three of the test instances."

### Keep details of the repository and the working environment out of the paper

Leave out of the paper commit hashes, checksums, file paths, script or function names, run identifiers, log excerpts, test counts, file sizes, shell commands, and machine details that do not affect the results. The exception is an item that is itself the subject of the paper, such as a software package's interface.

Include one code-and-data availability statement naming what is available, the repository link, the license, and any access restriction: "The code and the data that reproduce all results are available at [repository link] under the [name] license." Add a release tag, archive DOI, or single commit identifier only if the venue requires it or exact reproduction depends on it. Put installation and run instructions in the repository README.

Setup details that affect results do belong in the paper: software and solver versions, hardware, time limits, tolerances, random seeds, and repetition counts. State them once, in the experimental setup.

### Report scientific evidence and leave out development checks

Passing tests, code review, and confirmation reruns after a fix are part of development, not results or contributions. Report scientific validation that supports a claim: a convergence study, comparison with a known solution, calibration, or an independent certificate of optimality.

### Shorten by removing material

When text must become shorter, remove whole facts: move them to a table, appendix, or repository, or delete them. Never pack the same facts into fewer words; one fact stated in full helps more than four facts stuffed into parentheses and semicolons. Keep the facts that change what a result means. The same holds when an addition must fit a page or word limit: choose what whole sentence, secondary detail, or example leaves the main text or moves to an appendix, and never make room by compressing neighboring sentences.

An appendix is part of the paper and follows the same rules. Keep in an appendix what deepens the main argument for a reader, such as a proof, an overview of selected methods, or the table behind a summary. Move audit-only records, such as diagnostic breakdowns, per-run logs, or chronological protocol departures, to a supplement or repository unless a main claim depends on them. Give main-text pointers positive signposts stating what the reader will find there, rather than bare parenthetical references or negative wording about what the reader can skip. When releasing separate companion supplements, name the main paper on each supplement's title page and opening section, and make every cross-document reference unambiguous about which document it targets.

### Use terms that the reader knows

Replace working-session names for variables, branches, experiments, and method variants with established field terms or short descriptions. Coin a new term only for a concept the paper uses repeatedly, define it in a full sentence at first use, and avoid giving a paper-specific meaning to an everyday word when a plain description works. Do not join words with hyphens into an ad-hoc label. When modifying an existing system, model, or baseline, give each version one short fixed tag (such as upstream, patched baseline, and proposed version) and use those exact tags across text, tables, and figures; never use the bare upstream name to mean the modified version. Apply the same clarity rules to figure and table labels, terms that mean something else to the target readers, and specialist terms in multi-field papers.

### Mark missing information and never guess it

Never guess a value, a result, or a reference. In a working draft, mark missing information with a visible note, such as a `\todo{}` command, that nobody can mistake for text of the paper. List every note in your message to the user. A note marks missing information and nothing else; put questions, reminders, and advice for the authors in your message to the user. A finished manuscript contains no such notes, no remarks to the authors, and no text addressed to a chat user.

## Scope, limitations, and disclosures

State the scope of a claim positively as part of the claim wherever the claim appears, including the abstract. Write "for convex problems, the method converges at a linear rate" or "we tested on the 40 instances with at most 50 variables", not a separate sentence saying what you do not claim. If a claim exceeds its evidence, replace it with the supported claim instead of attaching a disclaimer.

Discuss each limitation once, concretely, where the venue expects limitations, without repeating it across the abstract, introduction, results, and conclusion. A limitation names the result it affects and says how it changes interpretation. Keep each limitation in proportion: note briefly what safeguards already exist, and distinguish what the study chose not to run from what existing tools in the field do not typically provide. A future-work proposal states what it would establish and at what cost; omit obvious proposals.

Report once, where the result appears, every fact that changes what a result means: subset coverage, excluded instances, post-hoc settings, synthetic data, illustrative or reconstructed examples, failures, time-outs, and cases where a baseline wins. Leave out lists of non-claims, answers to unraised objections, stacked qualifiers on supported statements, and remarks on how the text was revised (`references/prose.md` lists these patterns). Keep a negative statement only if a reader would otherwise draw a wrong conclusion that matters; delete it in all other cases.

## Claims, citations, and numbers

### Citations

Search the literature with field terms and synonyms before writing about it, following references forward and backward. Cite the closest existing work, standard baselines, recent results, and every method, data set, benchmark, and software package used. Compare the paper directly with the closest work (what it did and how this paper differs), cite background sources without forced comparisons, and distinguish standard parts of the method from new ones.

Open every source you add or change and cite it only for a statement it actually makes. Copy bibliographic data from the publisher, DOI, or arXiv record; never write references from memory or invent them (fabricated references cause rejections and arXiv suspensions). If you cannot verify a new reference, omit it and tell the user; if an existing reference looks wrong, report it without deleting it yourself.

### Novelty

State explicitly what is new in both the abstract and the introduction, as a concrete difference from named prior work: "The methods in [3, 7] require linear constraints. Our method handles quadratic constraints and keeps the same convergence guarantee."

If the paper is the first to achieve something, state it narrowly with the exact property and problem class, using "to the best of our knowledge" once for that claim. Make a "first", "new result", or "new best" claim only after searching specifically for it, or when the user states it. Check whether the same problems or instances appear under other names in overlapping public benchmarks and check the authors' own earlier public papers, preprints, or repositories; disclose any overlap explicitly. If you could not search thoroughly enough, state the difference from the closest known work and ask the user in your message to confirm the claim.

### The strength of claims

State what the evidence shows, with its conditions. If something is uncertain, say once, at the claim, what is uncertain. Use that statement in place of stacked qualifiers such as "may potentially suggest". Do not add "may", "might", or "potentially" to a statement that the evidence fully supports.

Do not use words that praise the work or the topic, such as "significant", "powerful", "comprehensive", "crucial", and "remarkable". State the result that would justify the word. A word with a technical meaning, such as "statistically significant", is an exception.

Descriptive words about the method and the work are claims as well. Modifiers such as "automated", "independent", or "exhaustive", quantifiers such as "every" or "only", lists that read as complete, and stated causes can each be false. Check them against what was done, as you check a number. Keep apart what the method requires, what was done in practice, and what the authors recommend. If you do not know the cause of an outcome, state the facts without a causal word.

### Numbers

Trace every reported number to its data or to its source. Recompute derived quantities such as percentages and speedups. The same quantity must have the same value in the abstract, the text, the tables, and the captions, apart from rounding.

Put in a sentence only the numbers that the reader needs in order to accept its claim, normally one or two. The other numbers belong in a table, and the text says what the table shows rather than reading it out. Do not repeat a count, a limit, or a setting each time its subject returns.

## The parts of a paper

The venue decides the names of the sections, their order, and their format. The list below gives the task of each part. Adapt it to the kind of paper, because a theory paper, a methods paper, and a software paper differ.

- The title names the contribution in words that a reader would search for.
- The abstract gives the context in one or two sentences, then the gap, what the paper does, the main results with the conditions under which they hold, and what follows from the results. Where the results are quantitative, give the few numbers that carry the main result. A reader must understand the abstract without the paper, so it has no undefined abbreviations and no references to the body.
- The introduction goes from the problem to the gap and then to the contribution, and it states the main result. It states the contributions and what is new in them explicitly, as a list or as a paragraph, whichever the venue uses. For each contribution it says what the paper establishes or provides, and then names the section, theorem, or table that supports it. A list of what each section contains is an outline and states no contribution. It also relates the paper to the closest existing work, even if a longer discussion comes later.
- The related work is organized by idea. It compares approaches by their assumptions, methods, guarantees, and evidence. A series of one-sentence summaries of papers is not a comparison.
- The method section describes the final method precisely enough that a reader can implement it, and a theory section gives the argument precisely enough that a reader can check it. Both define every term and symbol before they use it, and give the intuition or a small example before the general case.
- The results are organized by claim or by research question. Each paragraph states a finding, gives the evidence, and says what the finding means for the claim. When the results are aggregate numbers, show a concrete instance when it explains a mechanism, an exception, or what the aggregate means, and say what it illustrates.
- Each figure and table either supports a claim or explains the method, and the text cites it where needed. Do not add a table whose content is already covered in one or two sentences of prose and belongs in a supplement; combine tables that present the same data in several ways.
  - Check every results table with a one-row test: read one representative row using only the display, its headers, and its note, and verify that you can identify the quantity, the comparator, the conditions, and what any blank or marked cell means.
  - Name axes, rows, columns, and spanners for what the cells actually show (for example, "Improved bounds" rather than bare "Bounds" when only improvements appear), and use the same fixed names for compared versions across text, tables, and figures. Omit all-empty columns and state the zero count once in the caption.
  - Keep the top caption concise: state what the display shows and what to conclude from it, include the source name and access date for live external benchmarks, and place symbol, dash, and superscript legends in a short note directly below the table. Keep visual conventions consistent across figures while preserving grayscale legibility.
- The conclusion says what a reader can now do or now knows, and what is still open. It does not repeat the abstract.

### Explain methods and components

Whenever the paper describes or summarizes a method or component, including in an appendix, explain it in plain terms before reporting performance:

- What fails or is slow without it.
- What general input or structure it acts on or detects, not merely the name of a test case or dataset.
- What it transforms, eliminates, or computes, and which behavior is new in this paper.
- Why that avoids the bottleneck, with the single contrast or quantity that shows the gain.

State applicability conditions after the idea, not stacked ahead of it. Keep in a summary only the conditions a reader needs to know when it applies; give complete admission or implementation conditions once in the formal statement, appendix, or supplement. When several items share the same conventions, tolerances, or fallbacks, state those once before the items. If you explained a passage to the user in conversation and they understood it, base the paper text on that explanation, shortening by dropping steps rather than merging them into one clause.

The central contribution appears in the title, abstract, introduction, and conclusion; avoid repeating other material. Give each topic space in proportion to its weight in the argument, and state secondary results or safeguards once so readers do not mistake them for main claims. Define each term where it first appears in the body; abstracts, captions, and theorem statements repeat definitions they need. When a paper-specific term (especially an ordinary English phrase with a special meaning) reappears far from its definition in a heading, table, figure, or appendix, make the heading explicit or add a brief reminder. Do not open a section by summarizing the previous one, and omit unnecessary closing paragraphs or future-work lists.

## Sentences and paragraphs

A reader should understand each sentence on the first reading. Use common words and the established terms of the field, and use the same term for the same thing in the whole paper. Give each paragraph one point, connect it to the text before it, and give most sentences one main idea. Write full sentences, and keep the words that connect ideas, such as "because" and "although". Use literal statements, and start with the content. Do not use em dashes. Format the text as a paper, with paragraphs, numbered sections, equations, figures, and tables.

Read `references/prose.md` before you draft or edit prose. It gives these rules in full, with examples.

## Revise in passes

The four passes below describe a full revision. Most work on a paper consists of small local edits and passages proposed in chat. Before proposing or inserting any local edit, reread it with the surrounding paragraph and check that each sentence has one main point, every term is standard or defined earlier, no clause exists only to forestall criticism, and every statement is true as written. Treat two parentheticals, a semicolon joining distinct findings, more than two numbers, or stacked conditions ahead of the main clause as signals to split or simplify. Pair accuracy edits with clarity edits: after an accuracy edit, repeat this clarity check; after a clarity or length edit, compare with the previous version to confirm no number, necessary condition, or key comparison showing why the method matters was dropped. A clean build does not check the text.

For a full revision, revise for one kind of problem at a time, in this order.

1. Argument. Read only the title, abstract, first sentence of each paragraph, and captions. Verify that they give the argument and that the paper supports every claim in the abstract and introduction.
2. Evidence.
   - Check every number against its source and every added citation against the work it cites. Check method descriptions, modifiers, "every" and "only", group orientation sentences, stated causes, and process diagrams with the same rigor.
   - Sweep all abbreviations and defined terms at first use to confirm each is defined before use. Verify every figure and table is cited, and run the one-row test on every results table.
   - When the manuscript compiles, fix undefined references and citations, then inspect rendered pages after the last layout-affecting edit: displays should be legible near first citation, body text should clearly resume after floats, and added links should open their targets. For a submission archive, test-compile in a clean directory without local auxiliary files and confirm it includes every promised ancillary file.
3. Reader.
   - Read as a person with the target venue's background and no project context. State each paragraph's point in one plain sentence. For a method, check that a reader can explain what fails without it, what general structure it acts on, what it changes, and why that helps; for a finding, check what was compared and what changed. Rewrite any failing paragraph, even if it becomes longer.
   - Check for undefined terms, working-session names, missing steps, abrupt openings, repeated explanations, and non-claim filler.
   - Self-reading misses gaps because the author knows the content. For dense method explanations, key definitions, or passages the user questioned, pass another agent only the passage and preceding manuscript text (no code, notes, or supplements), and ask it to restate the method and list what it had to infer.
4. Prose. Edit once against the patterns in `references/prose.md`. Rewrite the sentence to state its point rather than swapping a synonym, and keep all evidence, numbers, citations, key comparisons, and necessary conditions.

### Handling reviews and checking agents

Reviewers, human or agent, tend to ask for more caveats, detail, and qualifiers. When asking another agent to audit or edit text, state the intended reader, the passage's purpose and abstraction level, and `references/prose.md`, and ask it to report factual errors separately from suggested additions. Fix a false or over-broad statement first by saying less: drop the wrong detail or state the claim at the level that holds, rather than piling on qualifiers. Accept an addition only if a reader would otherwise draw a wrong conclusion or miss a step; move secondary details to an appendix or supplement, or drop them. Answer a co-author's or referee's question to the user in conversation first, and edit the paper only where a reader would stumble, using the smallest fix. Never insert an apples-to-oranges comparison just to answer a comment. After applying review findings, re-run the clarity check on every changed passage.

When you finish, tell the user what you could not verify, what you assumed, and what information is still missing. Before a submission, check the venue's current policy on the disclosure of AI assistance, and tell the user what it requires.

## Reference files

- `references/prose.md` gives the rules for sentences and paragraphs, and lists the habits of machine-written prose and how to correct them. Read it before you draft or edit prose, for the prose pass, and when you review a draft.
- `references/math-and-experiments.md` gives conventions for mathematical writing and for reports of computational experiments. Read it when the paper has theorems, proofs, algorithms, or computational results.
