<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-designfirst.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Design First: Plan Your Agent System Before You Build It

Your [Final Project Proposal](https://www.billmongan.com/Ursinus-CS357/Projects/FinalProjectProposal) is due Thursday, November 5, two weeks from today.  Today you turn it into a design someone else could build from: one row per agent, what each can touch, how you would know it failed, and how you undo it.  You do this on paper before any more of it runs.

The reason is cost.  In ordinary software a mistake gets cheaper to fix the earlier you find it.  An agent that sends email, writes to a database, or calls an external API can produce an **irreversible side effect** seconds after it starts, so a wrong design may be impossible to undo at all.

You already own one of the two artifacts this scales up: the charter you wrote in *How I AI*, which settles a project's recurring questions once.  The other is the start, stop, restart, and handoff protocol you write as a `SKILL.md` later in the term; today's protocol section is a first draft of it, written while the design is still cheap to change.  Both become rows in one table for the system your team proposed.

**Learning Goals:**
- Right-size the design of an agent system before building it.
- Fill the agent table: one row per agent, what it can touch, how it fails, and how you undo it.
- Run a pre-mortem and a cross-team design critique on the plan.
- Draft the start, stop, restart, and handoff protocol while the design is still cheap to change.

---

## Directions and Group Roles

Work in your POGIL (Process Oriented Guided Inquiry Learning) team with your rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Read each model on your own first, then talk it over.  The Recorder keeps the design draft current.  The Presenter walks the other team through your pre-mortem in the critique at the end.  The Reflector watches for a claim nobody has evidence for.

---

## Key Concepts

| Term | Plain-English Definition | Example You'll See Today |
|------|--------------------------|--------------------------|
| **Agent table** | One row per agent: its goal, inputs, outputs, tools, temperature, and predicted failure mode, written before the code exists | The three-row table in Model 1 |
| **Observed how** | What record an action leaves, and who reads it | A JSON line per loop phase, tied to a shared id (the trace you write later in the term) |
| **Reaches what** | Exactly which files, services, credentials, and network destinations the agent can touch | Read-only on `wiki/`, no outbound network |
| **Undone how** | The exact undo if the action was wrong, and who may perform it | A commit you can revert, versus an email you cannot unsend |
| **Reversibility class** | A label on each action: **free** (a file in git), **costly** (a database write with a backup), or **irreversible** (a sent message, a payment) | Filing an issue is costly; the notification it sends is not recallable |
| **Pre-mortem** | Imagine the project has already failed, name the most plausible causes, and mitigate them now while changing course is cheap | The seven-row table in Model 2 |
| **Adversarial test case** | A deliberately flawed input written before the system is built, to expose a weakness on purpose | A draft with planted fabricated citations, to see whether the critic catches them |
| **Right-sizing** | Choosing the cheapest tool that would still be correct for a step: stated-rule code, classical ML, a trained model, or a general LLM | Compute a total in code; ask a model only to describe what is unusual about it |
| **SQR card** | A peer-review card with one concrete Strength, one genuine Question, one Risk with a mitigation | The card you write on another team's design |

---

## Today's Plan

| Minutes | What we do |
|---|---|
| 0-12 | Why design first, and the three columns a good table is missing |
| 12-30 | Right-size six steps: which need a model at all (Model 0) |
| 30-55 | Draft your design: agent table (Model 1) and pre-mortem (Model 2) |
| 55-70 | Cross-team critique: swap drafts, exchange SQR cards (Model 3) |
| 70-75 | Log what you will change, and who does it by when |

---

## Three Columns a Good Table Is Missing

Model 1's table describes what each agent *does*.  Add these three, and it starts describing what happens when one is wrong.  Every row of your design must answer all three.

| Column | The question | Why it belongs at design time |
|---|---|---|
| **Observed how** | When this agent acts, what record is left, and who reads it? | If the answer is "the model explains itself in chat," there is no record.  You cannot bolt logging onto a decision nobody wrote down |
| **Reaches what** | Exactly which files, services, credentials, and network destinations can this agent touch? | The honest answer is usually wider than the intended one.  Narrowing it costs nothing on paper and is a rewrite once it ships |
| **Undone how** | If this action was wrong, what is the exact undo, and who may perform it? | This turns "irreversible side effect" from a vocabulary word into a design constraint |

Label every action **free**, **costly**, or **irreversible**.  Then apply the rule the labels imply: every irreversible action gets a human gate, and the gate goes in the design, not in a later hardening pass.

One move is worth knowing: convert irreversible into reversible before you gate it.  An agent that sends email is irreversible.  An agent that *drafts* email into a folder, with a human pressing send, is free to undo and keeps almost all the value.

Your team designs an agent that files issues in your project's GitHub repository when it finds a bug.  Classify its reversibility and decide whether it needs a gate.

[( )] Irreversible, so it needs a human gate before every filing
[(X)] Costly rather than irreversible: the issue can be closed and edited, but it notified everyone watching the repository and that cannot be recalled.  A gate is optional; a rate limit and an agent-filed label are not
[( )] Free, since issues can be deleted
[( )] It depends entirely on how good the model is

The notification settles it.  The artifact is editable, so the state recovers; the side effect on other people's attention does not.  Ask about both.

---

## Model 0: Right-Size Six Steps

Most systems that disappoint their builders assumed every step needs a model.  Ask the prior question first: *what is the cheapest thing that would be correct here?*

| | Deterministic code | Classical ML | A model you trained | A general LLM |
|---|---|---|---|---|
| Same input, same output | Always | Yes, once trained | Yes, once trained | No, by design |
| Testable with an assertion | Yes | Yes, plus held-out metrics | Yes, plus held-out metrics | Only statistically |
| Explains a decision | The code is the explanation | Feature weights | Sometimes | It produces an explanation, which is not the same thing |
| Fails how | Loudly, with a stack trace | Degrades measurably | Degrades measurably | Confidently and plausibly |
| Handles input you did not anticipate | No | Poorly | Poorly | Well, and this is the whole reason to use one |

That last row is the one you are buying, and you pay for it on every other row.  The pattern that survives production is narrow:

> Use the model where structure is missing.  Use code everywhere structure exists.

An agent that reads a messy email and files an expense should use a model for one step, turning prose into a structured record, then deterministic code for validating fields, checking the amount against policy, and writing the row.

Six steps from real student projects.  Decide the cheapest correct tool for each, and name what goes wrong with the tempting alternative.  Two are filled in.

| Step | Cheapest correct tool | What goes wrong if you reach for an LLM instead |
|---|---|---|
| Sort 10,000 tickets by creation timestamp | Deterministic code | The model cannot see all 10,000 at once, sorting is not a language task, and a sort right 97% of the time is not a sort |
| Classify an incoming ticket as billing, technical, or account access, given 8,000 labeled past tickets | Classical ML, or a fine-tune | You pay per call forever for accuracy a trained classifier likely matches on this distribution |
| Check whether a submitted student ID matches `A` followed by seven digits | | |
| Summarize an open-ended feedback comment into one sentence | | |
| Flag which of last term's 40,000 transactions are anomalous, with no labels | | |
| Extract the assignment due date from whatever phrasing a professor used | | |

Two rules of thumb for the last four: if you can state the rule, write the rule.  If the input is genuinely open-ended and the label set might change, the model earns its cost.

---

## Model 1: The Agent Table

One row per agent, and before you write code you should fill in every cell.  An empty cell is not a gap in the document; it is an unresolved risk.

| Agent Name | Role and Goal | System Prompt Skeleton | Inputs | Outputs | Temperature | Tools | Failure Mode | Observed / Reaches / Undone |
|---|---|---|---|---|---|---|---|---|
| **ResearchAgent** | Find and summarize the top 5 peer-reviewed sources on a topic | "Search only for peer-reviewed academic sources.  Do not fabricate citations.  Return structured JSON." | Topic string from the orchestrator | JSON list: title, authors, year, url, one-sentence summary | 0.2, for factual precision | `web_search`, `fetch_url` | Hallucinates a plausible citation that does not exist at that URL | One record per search with the query hashed, source count, and its rule; reaches the web and a temp file; undone by deleting the row |
| **WriterAgent** | Draft a 500-word section with inline citations | "Use only the sources provided.  Cite inline.  Do not introduce new claims." | Research JSON, plus the topic | Markdown, about 500 words, `[Author, Year]` citations | 0.7, some latitude in phrasing | None | Ignores the source list and writes from training memory | One record per draft with word count, citation count, and its rule; reaches one output file; undone by git |
| **CriticAgent** | Flag unsupported claims before the draft reaches a reader | "For each claim, identify which source supports it.  Flag claims with no source." | Draft markdown, plus the research JSON | JSON list: claim, `supported_by`, flag | 0.0, a verdict must not vary run to run | None | Passes a hallucinated claim because the confident phrasing sounds plausible | One record per verdict with flag count; reaches nothing but that record and its verdict file; undone by git |

Read the temperature column against the failure column.  The writer may vary; the critic may not.  A critic that returns a different verdict on the same draft is useless, and a writer that returns the same sentence structure every time is barely better.

Fill in a fourth row for a **FormatterAgent** that converts the approved draft to HTML.  Every cell, including its failure mode.  Then fill in its observed, reaches, and undone cells, and name the standing rule its one action would trace back to.

---

## Model 2: The Pre-Mortem

Imagine it is six months from now and this project failed.  Work backwards to the most plausible causes, and mitigate them now while the cost is low.  For agentic systems this matters more than usual, because an agent can fail in a way that looks like success: the system runs, and quietly produces wrong output.

| Component | What Could Go Wrong | How We Would Detect It | Mitigation |
|---|---|---|---|
| **ResearchAgent** | Returns 5 results, but 2 are predatory or retracted, polluting the pipeline | CriticAgent flags source quality against a domain whitelist; spot-check a sample | Add a `validate_source_credibility` tool and a whitelist in the prompt |
| **ResearchAgent** | Context fills before all candidates are processed, so it silently returns fewer than 5 without warning | Compare the output source count against the expected 5 | Paginate and batch, with a count assertion before returning |
| **WriterAgent** | Ignores the source list and writes from training memory | CriticAgent finds claims with no source; a high flag rate signals it | Cite inline as it writes; reject a draft with more than N flagged claims |
| **CriticAgent** | Approves everything, a failure called sycophancy | Inject a known-bad draft with planted claims and verify it flags them | Keep adversarial test cases and compare against a ground-truth flag list |
| **Orchestrator** | Passes payloads out of order or with the wrong keys, so agents act on the wrong data | Schema-validate every payload at each handoff; log inter-agent messages | Validate with Pydantic or JSON Schema before passing anything on |
| **The handoff** | An agent dies mid-run and the next one cannot tell what was verified, so it re-verifies some, skips others, and ships an unapproved draft | The session entry a fresh agent reads first has no Next Safe Action, or the action record names no rule | Apply the protocol you draft today: one record per phase, a dated entry on every stop, and the checklist run before submission |
| **The whole pipeline** | Runs 45 minutes and produces plausible output that is subtly wrong, because errors compounded across handoffs | Blind end-to-end review of a random 10%, compared with the cost of manual work | Define the rubric before building; run a blind comparison against human output |

Add one failure mode this table does not cover, with all four columns.  Consider what happens when an agent receives an unusually long input near its context limit, or when two agents receive slightly different versions of the same source document.

---

## Model 3: Cross-Team Design Critique

Twenty minutes, one card each way, while there is still time to change course.  Pair with the team I name and swap design drafts.  Write one [SQR card](https://www.billmongan.com/Ursinus-CS357/Tutorials/DemoDay#part-i-structured-peer-review-sqr-cards-and-check-ins) for the other team.

| Minutes | Step |
|---|---|
| 2 | Swap drafts; each team names the section it most wants read |
| 8 | Read silently, for three things: does every row answer observed, reaches, and undone; does each design decision name its rejected alternative; what has the team decided *not* to do |
| 5 | Write the card, all three fields filled |
| 3 | Exchange; the receiving team restates the card in its own words before responding |
| 2 | Log what you will change: who, what, by when |

| Part | What it must contain | What it must not be |
|---|---|---|
| **Strength** | One concrete thing that works, with evidence: point at the row or decision and say what it accomplishes | Generic praise with no location |
| **Question** | One genuine question whose answer would improve the design | Criticism disguised as a question |
| **Risk** | One way this design could fail, with a suggested mitigation | A complaint with no exit |

Restating the card before you answer it separates the diagnosis from the prescription.  A risk your team believes and a mitigation it cannot afford are two different things, and you may keep the first and decline the second.

Turn the card into decision-log rows: the Risk becomes a `DECISIONS.md` row with the mitigation you chose, the alternative you rejected, and a Revisit When.

---

## Exercises

1. **Write a one-page design document** for one of these: a ticket triage system that classifies requests and drafts responses, a code review system that reads a pull request and flags bugs, or a meeting summarizer that transcribes audio and extracts action items.  Complete agent table, plus a five-row pre-mortem in Model 2's format.
   *You've succeeded when:* every cell holds a complete sentence or value, and the pre-mortem includes at least one failure where agents interact in an unexpected way rather than failing alone.

2. **Minimum viable design.**  As a team, rank the design artifacts from "never skip" to "skip if pressed": agent table, data flow diagram, pre-mortem, evaluation rubric, system prompt drafts.  Vote silently first between the agent table and the rubric, then reconcile a split by having each side name the most expensive failure its artifact would have prevented.
   *You've succeeded when:* the team can defend the top item with a concrete failure it would have prevented.

3. **Evaluate a sample design document** I share from a previous semester.  Find two failure modes the original team missed, each in the four-column format.
   *You've succeeded when:* each has a detection mechanism you could check before or during a run, not "run it and see".

---

## Reflection Prompt

Respond to all three levels in your notebook.

**Personal:** Describe a time when skipping planning cost you more than planning would have taken.  What conditions made you skip it, and what would have made you plan?

**Technical:** Design-first is in tension with agile practice, which favors working software over documentation.  Adapt the agent table and pre-mortem to a two-week sprint.  What is the smallest version of each that still protects you?

**Societal:** In a large organization a design review can become bureaucracy that slows work without improving it.  What governance makes design-first protective rather than performative?

---

-> **Coming Up Next:** *Orchestration and Multi-Agent Patterns* (the next two classes) wires the agents you just designed into pipelines, routers, and planner-led workflows.  Commit your table, pre-mortem, and the decision-log rows from the critique to your project repository.  Your Final Project Proposal is due Thursday, November 5.
