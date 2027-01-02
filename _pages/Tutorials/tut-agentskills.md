---
layout: textbook
permalink: /Tutorials/AgentSkills
title: "CS357: Foundations of Artificial Intelligence - Agent Skills, Plugins, and AI-Assisted Development"
redirect_from:
  - /Tutorials/VibeCoding
info:
  coursenum: CS357
  purpose: "To explain what an agent skill is, how it differs from a system prompt, a context file, a plugin, and a tool, where opencode and pi find skills on disk, how to write one that fires reliably and enforce what it asks for, how to publish one, and how to review the code an agent writes from a spec."
  eyebrow: "Tutorial"
tags:
- skills
- agents
- opencode
- pi
- hooks
- review
---

## About This Tutorial

A skill is a named, reusable instruction set that an agent loads and follows.  This tutorial is the reference for writing one, and it closes with the review discipline that tells working code from correct code when an agent writes your program from a few sentences of English.  We take it in this order: **the spectrum of instruction -> how skills are stored -> authoring one that fires -> enforcing it -> publishing it -> supervising agent-written code -> reviewing it against a spec**.
{: .tb-lede}

---

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|------|--------------------------|----------------------|
| **Skill** | A named instruction set an agent can invoke on demand, scoped to one purpose | A `code-review` skill that checks for hardcoded secrets |
| **Plugin / extension** | Harness-specific executable code that adds capability to the agent itself | `pi install npm:@billjr99/pi-openai-compat` adds provider support |
| **System prompt** | An always-on instruction injected before every turn | Loaded automatically, not invokable by name |
| **Context file** | A project file (`AGENTS.md`, `CLAUDE.md`) read at startup | Section 1 |
| **`opencode.json`** | OpenCode's configuration file; holds model routing and `permission`, not skills | Section 2 |
| **`SKILL.md`** | The file that *is* the skill, in a directory named for it | Section 2 |
| **Tool (function call)** | Executable code the agent calls and gets structured data back | Section 1 |
| **Description-as-trigger** | The agent matches your request against the skill's `description`; there is no separate trigger field | Section 2 |
| **Hook** | Code the harness runs at a fixed point in the agent loop, which can inject text or refuse an action | Section 4 |
| **Vibe coding** | Giving an agent a spec and letting it implement the feature, then reviewing the result | Section 6 |
| **Specification-first** | Writing the spec, acceptance criteria, and failing tests before any code exists | Section 7 |

---

## The Spectrum of Agent Instruction

There are four ways to give an agent standing guidance, and they differ in scope, trigger, and encoding.  A team handbook everyone consults is a system prompt.  A note left on one project folder is a context file.  A checklist for code review is a skill.  A calculator that returns an answer is a tool.

| Instruction Form | Scope | Always Active? | Invoked How? | Encoded As |
|-----------------|-------|----------------|--------------|------------|
| System prompt | Global, every turn | Yes | Automatically | Text injected before the conversation |
| Context file (`AGENTS.md`, `CLAUDE.md`) | Project, read at startup | Yes | Automatically at launch | Markdown in the project root |
| Skill | Named, surfaced on demand | No | By name, or by matching its `description` | A directory containing `SKILL.md` |
| Tool (function call) | Named, executes real code | No | By name, returns data | Code registered with the runtime |
{: .tb-full}

A skill is an instruction template; a tool is executable code.  A skill says "when reviewing a change, follow steps 1-4"; a tool says "call `run_tests()` and here is the exit code."  Being on disk only *surfaces* a skill: the agent invokes it when it recognizes the situation, or because you name it.  For always-on behavior, use a context file.

---

## How Skills Are Stored: Directories, Not Config Entries

A skill is a directory containing a `SKILL.md`, discovered from the filesystem.  There is no registry and no install command.  Both tools walk up from your working directory to the repository root, then fall back to your home directory:

| | Project-level | User-level |
|---|---|---|
| **opencode** | `.opencode/skills/`, `.claude/skills/`, `.agents/skills/` | `~/.config/opencode/skills/`, `~/.claude/skills/`, `~/.agents/skills/` |
| **pi** | `.pi/skills/`, `.agents/skills/` | `~/.pi/agent/skills/`, `~/.agents/skills/` |
{: .tb-full}

Both read `.agents/skills/`, so one directory works in either tool with no porting step.  This course uses the **project** path, `.agents/skills/` at the repository root, so the skill travels with the code and is reviewable in a pull request.

The `SKILL.md` front matter is short.  `name` is required, must be 1-64 lowercase alphanumerics with single hyphens, and must match the directory name.  `description` is required and runs to 1024 characters.  **The description is the trigger**: the agent reads it to decide *when* to load the skill, so write it as *when to use this* in the words a user would type.  "Safety utilities" never fires; "Use when the user asks to delete, remove, overwrite, or drop anything" does.  A skill missing either field, or whose directory name disagrees with `name:`, silently never loads.

Permissions live in `opencode.json`, not in the skill:

<!-- run: id=cs357-tut-agentskills-1 viz=show -->
```json
{
  "permission": {
    "skill": {
      "*": "ask",
      "pr-review": "allow",
      "experimental-*": "deny"
    }
  }
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentskills-1) <!-- code-viz link -->

`allow` loads without asking, `deny` hides the skill from the agent, and `ask` prompts first.  The last matching rule wins, so order general to specific.  Once anything in a discovery path came from someone else, `"*": "ask"` means no stranger's instructions reach the model without you saying yes that time.

---

## Writing a Skill That Fires

A vague skill is applied inconsistently.  Three principles make one reliable:

- **One clear purpose.**  A skill that does code review, security scanning, and documentation will do all three poorly.  If you cannot name its purpose in ten words, split it.
- **Explicit constraints.**  Not "be careful" but "never proceed without listing all affected files first."  Concrete constraints can be tested; abstract ones cannot.
- **A concrete output format.**  Name the headings, labels, and order, so the output can be piped to another tool.

A common shape is the **menued-question** skill: it asks numbered multiple-choice questions, each with a recommended default, before the agent builds anything, so it collects decisions up front instead of guessing.  Replace "follow best practices" with the exact linting rule, naming convention, or checklist item you mean.

When a skill fires, the agent has already read every `SKILL.md` at startup, matches your request against the descriptions, loads the matching body, and follows it.  A skill costs almost nothing until it fires, and its full length on every call after.

---

## Enforcing What a Skill Asks For

A skill is text the model reads.  The `description` is matched by the model, the body is interpreted by the model, and **every clause in a `SKILL.md` is a request, not a rule.**  Enforcement comes from outside, in a hook the harness runs at a fixed point in the loop.  Hooks do two jobs:

- **Load-time injection.**  A `SessionStart` or `UserPromptSubmit` hook prints text that is placed in the model's context, removing the dependence on description matching.
- **Exit-time verification.**  A `Stop` hook runs when the agent wants to end its turn; if it exits 2, the agent does not stop and the hook's stderr is returned as the reason.  This is the only job that enforces anything, because a program, not the model, renders the verdict.

| Event | Runs when | What it can do for a skill |
|---|---|---|
| `SessionStart` | The session begins | Put the rules in context regardless of description matching |
| `UserPromptSubmit` | You press enter | Re-inject the rules; reject a prompt |
| `PreToolUse` | Before a tool runs | Block an operation the skill said not to perform |
| `PostToolUse` | After a tool runs | Record what happened; rewrite a tool result |
| `Stop` | The agent wants to end its turn | Refuse the stop while the skill's contract is unmet |
{: .tb-full}

Three limits: a gate sees state, not intent; injection is not compliance; and a hook that asks a model is not a gate.  When you draft a skill, ask of each important clause what a program would look at to decide whether it held, and rewrite the ones with no answer.  The full hook recipes are in the *Coding Agents* session.

---

## Installing and Publishing a Skill

Read a skill before you install it: a skill is instructions your agent will follow, and its directory may ship a `scripts/` folder its instructions tell the agent to run.  Clone into a scratch directory and read the whole thing, then copy out the one directory you want:

<!-- run: id=cs357-tut-agentskills-3 viz=show -->
```bash
git clone --depth 1 https://github.com/someone/their-skills /tmp/their-skills
less /tmp/their-skills/skills/commit-tidy/SKILL.md     # read it BEFORE it is installed
ls /tmp/their-skills/skills/commit-tidy/scripts        # and read anything executable
mkdir -p .agents/skills
cp -r /tmp/their-skills/skills/commit-tidy .agents/skills/
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentskills-3) <!-- code-viz link -->

pi installs from npm or a Git host: `pi install git:github.com/someone/their-skills` (add `-l` for project-local).  Prefer the skill you wrote: it costs almost nothing to write, and a downloaded one competes with your own descriptions for every trigger.

To publish, put the skill directories in a repository with a `README.md` for humans and a `SKILL.md` in each directory for the agent, then let a classmate clone it into a discovery path.  The directory name must match `name:`.  If a skill does not load, check in order: `SKILL.md` is spelled in capitals; the directory name matches `name:`; both `name` and `description` are present; the name is unique; the directory is in a path the tool reads; no `permission` rule denies it; and you restarted.

### The Handoff Skill and the Claim Protocol

When two agents share a medium, a handoff skill must specify, in enforceable terms: how an agent **claims** an item before working on it; what a second agent does when it sees a claimed item; what makes a claim **stale** and who may break it; and what **done** looks like in the medium.  State each rule as a path and a condition, not a sentiment.  The *Agents That Talk, Observability, and Handoff Protocols* session writes this protocol in full.

---



## Self-Paced Extensions

These two extensions come from the [Skills: Design One, Then Measure It](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-skills.md) deck; the deck parts, model numbers, the rubric and the exercises they name are there.

### Extension: A Skill Big Enough to Need a Filing System (self-paced)

Optional; nothing above assumes it.  Inspect [small-model-orchestrator.skill](https://www.billmongan.com/Ursinus-CS357/files/small-model-orchestrator.skill) (a zip archive) before installing it:

```bash
unzip -l small-model-orchestrator.skill
unzip -p small-model-orchestrator.skill small-model-orchestrator/SKILL.md | head -40
```

```yaml
---
name: small-model-orchestrator
description: Reliability and orchestration protocol for difficult coding, tool-use,
  research, data, document, and mixed tasks, especially with small local or offline
  language models. Use when correctness matters more than latency or token cost and
  the agent should plan progressively, keep an always-current RESUME.md handoff
  checkpoint, version its work with Git, compact context proactively, verify every
  consequential action, diagnose failures, retry and replan, and perform adversarial
  gauntlet review before declaring success.
license: MIT
metadata:
  author: Bill + OpenAI
  version: "0.4.0-platform-agnostic"
  primary-use-case: "local-offline-private-models"
  optimization-target: "maximum-verified-task-success"
---
```

Install into `.agents/skills/` (exactly one folder deep, `.agents/skills/small-model-orchestrator/SKILL.md`; on Windows rename to `.zip` and run `Expand-Archive`):

```bash
mkdir -p .agents/skills
unzip -q small-model-orchestrator.skill -d .agents/skills/
ls .agents/skills/small-model-orchestrator/SKILL.md
```

**Gate third-party skills:** set `"skill": { "*": "ask" }` in `opencode.json` and allow only your own skills by name, so no stranger's skill or `scripts/` loads without your approval.

| What you see | What is actually going on |
|---|---|
| Forgets an early rule | Working memory filled and oldest context was silently compacted |
| Stops mid-sentence | Hit the output token ceiling |
| Announces completion when unfinished | Nothing checked; a fluent summary reads like proof |

> A fluent response, successful command, or generated file is not proof of completion.

Five habits break the small-model failure chain (drifting notes -> skipped checkpoints -> editing from memory -> unversioned delete):

1.  **Checkpoint to disk** (`RESUME.md`) at fixed moments so compaction cannot erase state.
2.  **Record intent before acting, mark result unknown** (a lost reply does not prove nothing happened).
3.  **Commit each verified step locally** on a branch (never push, merge, or delete branches unasked).
4.  **Prove, do not assert:** read files back and prefer independent tests.
5.  **Adversarial review before done:** hunt for fake completeness (TODOs, stubs, skipped tests).  Plus one reflex: **never edit from memory**; re-read exact lines first.

To avoid overwhelming context, the main `SKILL.md` stays short and acts as a switchboard loading one of its sixteen reference docs only for the active phase, and explicitly documents what it cannot do.  Try it on a 6-7 step task in Part III's with/without harness.

- Technical treatment: [A Skill That Scaffolds a Small Model](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell)
- Container run: [One Script Instead of an Image, and What That Convenience Costs](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell)

---

### Extension: Making the Skill Load Every Time (self-paced)

Optional; closes the gap Exercise 3 leaves open ("touch no file" is invisible in reply text).

1.  Install `require-kickoff.js` from Model 1b in `.opencode/plugins/` and read the gate: it blocks `edit`, `write`, and `bash` while `.ai/CURRENT_TASK.md` is missing, and lets a write or edit through when its path is that file.
2.  Delete `.ai/CURRENT_TASK.md`, ask for an ordinary edit (`"add a --verbose flag"`), and check that the gate refuses before any edit.
3.  Let the agent write `.ai/CURRENT_TASK.md` (the gate allows that path), then rerun the same request and check that the edit goes through.
4.  Score both transcripts with item 5 decided by whether the gate refused, and state in two sentences what changed and one limit the gate still cannot catch.

**You've succeeded when:** both transcripts are scored with item 5 decided in code, plus a sentence naming the gate's limit.

**The limit:** the gate proves `.ai/CURRENT_TASK.md` exists, not that it holds a real interview.  **Every gate checks a proxy for the thing you care about**, and tightening the proxy is the same move as refining a rubric.

- Hook cookbook: [Coding Agents: OpenCode, Spec-First Development, Hooks, and Reading the Log](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-codingagents.md), Extension B.
- Authoring for enforcement: [Agent Skills and Plugins](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentSkills#enforcing-what-a-skill-asks-for).

---

# Part II: Reviewing the Code an Agent Wrote

## 6.  Three Supervision Levels

Coding agents can write working programs from a few sentences, but "working" and "correct" are not the same thing.  Andrej Karpathy coined **vibe coding** for giving an agent latitude to implement a feature while you focus on the specification and the review.  Humans are better at writing specs than reviewing arbitrary code; models are better at writing code than writing specs.  You own the specification; the agent owns the implementation.

| Supervision Level | What the human reviews | Appropriate for |
|---|---|---|
| **Autocomplete** | Every token as it is accepted | Boilerplate, well-understood APIs |
| **Pair** | Every changed file, every line | New features in production code, security-sensitive modules |
| **Vibe** | The spec, the test results, and the behavior when run | Well-tested utility code, prototypes, complete acceptance criteria |
{: .tb-full}

At vibe level you delegate the implementation and keep the specification and the standard the result is accepted against.  The specification and the test suite are not optional extras; they are what makes "let me cook" safe rather than reckless.

## 7.  Specification-First Development

The worst outcome is shipping code that passes every test but does not do what you wanted, because the tests were incomplete.  Write the spec first: a one-paragraph natural-language "what and why"; a list of acceptance criteria in the form "given X, the function must do Y"; and a failing test per criterion, before any implementation exists.  The **red** phase confirms the test measures something.

For example, `search_memory(query, k)` searches an in-memory corpus by embedding similarity and returns the `k` most relevant documents.  Its acceptance criteria: returns exactly `k` strings; results are drawn from the corpus; `k` larger than the corpus raises `ValueError`; an empty query raises `ValueError`; `k=0` raises `ValueError`.  The five failing tests:

<!-- run: id=cs357-tut-karpathycoding-1 viz=show -->
```python
import pytest

CORPUS = [
    "The Myrin Library closes at midnight on weekdays.",
    "First-year students may not bring vehicles to campus.",
    "Wismer Center serves continuous dining from 7am to 8pm.",
    "All students must complete a writing seminar in their first year.",
    "The Bakes Center is open to all students with a valid ID.",
]

def search_memory(query, k):
    raise NotImplementedError  # agent will replace this

def test_returns_k_results():
    results = search_memory("library hours", k=2)
    assert len(results) == 2

def test_results_are_from_corpus():
    results = search_memory("library hours", k=2)
    for r in results:
        assert r in CORPUS

def test_k_exceeds_corpus_raises():
    with pytest.raises(ValueError):
        search_memory("dining", k=100)

def test_empty_query_raises():
    with pytest.raises(ValueError):
        search_memory("", k=2)

def test_k_zero_raises():
    with pytest.raises(ValueError):
        search_memory("library", k=0)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-karpathycoding-1) <!-- code-viz link -->

## 8.  Reviewing What the Agent Produced

Tests are a sample of behaviors you thought to check, not a complete specification.  Reading the implementation against the spec is how you find the behaviors you forgot to test: spec fidelity, hidden assumptions, security issues, and resource issues.  The same checklist decides what a reviewer must look at before accepting a patch:

<!-- run: id=cs357-tut-karpathycoding-practice-viz viz=env -->
```python
changes = [("fix a typo", "text"), ("change write access", "permission")]
for change, category in changes:
    needs_manual_review = category == "permission"
    print(change, "manual review:", needs_manual_review)
```

[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-karpathycoding-practice-viz) <!-- code-viz link -->

A plausible implementation of `search_memory` passes all five tests and still contains three issues:

1.  It calls `eval()` on the user's query.  The f-string happens to keep a bare payload inside a string literal, but a query containing a double quote closes the literal early and everything after it is evaluated as code.  That is an accident of the quoting, not a defense.
2.  It returns `[]` when the embedding call fails, which is silent failure; the spec says raise a clear error.
3.  It embeds and scores every document in the corpus before slicing to `k`, so the work is proportional to the corpus, not to `k`.

For each, write the test that catches it: a quote-breakout injection probe with a harmless observable effect, an embedding-failure test that asserts an exception rather than an empty list, and a large-corpus case that makes the full scan visible.  Passing tests are necessary but not sufficient for correctness, which is why reading the implementation exists alongside testing.

---

## Exercises

1.  *Write a skill that fires.*  Write two skills with identical bodies and different descriptions: one naming an occasion ("use when the user asks for a commit message"), one naming a topic ("about git").  Ask for a commit message and record which loads.  *You've succeeded when:* you can state the description-as-trigger rule and why the second skill never fired.

2.  *Find and fix the three bugs.*  Copy the `search_memory` implementation, remove the `eval`, raise on an empty embedding, and note the full-scan cost.  Run `pytest`.  *You've succeeded when:* all five tests pass and the three issues are gone.

3.  *Design a three-test minimum suite.*  For any function you wrote, write a happy-path test, a boundary test, and a security-property test.  *You've succeeded when:* you can say which category of failure each guards against.

## Reflection Prompt

**Personal:** Looking back at the three planted bugs, did you spot all of them before reading the questions?  What made the dangerous one easy or hard to see?

**Technical:** How does writing tests before the agent generates code change the cost of an AI error?  At what point is a bug caught compared with a workflow with no pre-written tests?

**Societal:** If a team ships a grade portal with vibe coding and a bug displays incorrect grades, who is responsible: the spec author, the agent, the reviewer, or the institution?  Argue one answer and name the weakest link.

## Where This Goes Next

*Coding Agents* writes a hook and drives the issue-to-pull-request loop.  *Governing Coding Agents* applies these rules to a multi-agent project.  *Testing Agents* builds the harness that runs the held-out tests a reviewer cannot see.  *MCP* builds a tool server from nothing.

## Further Reading

- Andrej Karpathy.  "Software 2.0."  *Medium* (2017).
- Kent Beck.  *Test-Driven Development: By Example*.  Addison-Wesley (2002).
- OWASP. "Top 10 for Large Language Model Applications."  https://owasp.org/www-project-top-10-for-large-language-model-applications/
- This course: [Coding Agents]({{ site.baseurl }}/Tutorials/AgentCLIs), [Governing Coding Agents]({{ site.baseurl }}/Tutorials/AgentCaseStudies), [Testing Agents]({{ site.baseurl }}/Tutorials/TestingAgents).
