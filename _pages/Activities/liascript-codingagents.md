<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-codingagents.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Coding Agents: OpenCode, Spec-First Development, Hooks, and Reading the Log

In *Your AI Workbench: Shell, Git, Containers, and Your First Coding Agent* you installed **opencode**, pointed it at the model on your own machine, and gave it one small job.

A **coding agent** reads your repository, takes a goal, edits files, runs your tests, and loops until the goal is met or its budget runs out.  You stop reviewing keystrokes and start reviewing a **plan**, a **gate**, and an **action log**.

By the end of this activity, you can:

1. Drive an agent through a real repository, and read its plan before you read its change.
2. Write a specification and one failing test per criterion before any implementation exists.
3. Put a gate in the harness that holds where a rule in the prompt does not.
4. Read an action log and find a defect the tests missed.

The [Agentic CLI Tools](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs) tutorial compares opencode with Claude Code, Codex, Gemini CLI, and pi.  The [Red-Teaming LLMs](https://www.billmongan.com/Ursinus-CS357/Tutorials/LLMJudges#part-iv-red-teaming) section covers attacks on an agent that trusts what it reads.

---

## Directions and Group Roles

Work in your POGIL team with your rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Read each model together, then answer the Critical Thinking Questions alone.  The Recorder compiles the consensus; the Presenter shares one disagreement.  After class, complete the Reflection Prompt.

---

## Key Concepts

| Term | Plain-English Definition |
|------|---------------------------|
| **Coding Agent** | An AI system that reads a codebase, makes a plan, edits files, runs commands, and loops until a programming goal is met, without you steering each step |
| **Agent Loop** | The repeated cycle of Perceive, Plan, Act, Verify that an agent runs until its goal is achieved or its budget runs out |
| **Context Window** | The fixed-size working memory an LLM can read at one time; older information scrolls out as new information is added |
| **Action log** | The running record an agent writes of what it did: every file it opened, every edit it made, and every command it ran, in order |
| **Step Budget** | A maximum number of actions or loop iterations the agent may take before it must stop |
| **Acceptance Criteria** | A checklist of specific, testable conditions that must all be true before the task is done |
| **Specification-First Development** | A plain-English spec, then its acceptance criteria, then a failing test per criterion, all before any implementation exists |
| **Hook** | A script the harness runs before a tool executes, on the real arguments, that can allow or deny the call |

---

## Today's Plan

| | What you do | Where |
|---|---|---|
| **Part I** | Get the agent driving, move work through GitHub, and read a plan before the change | in class |
| **Part II** | Write a specification and its failing tests before any code exists | in class |
| **Part IIb** | See a model rule bend and a harness gate hold | in class |
| **Part III** | Read a change that passes every test and is still dangerous | in class |
| **Report-out** | Presenters share one disagreement per team | in class |
| **Part IV** | Exercises, cowork agents, and reflection | take-home |
| **Extension** | Self-paced: agent architectures and hook recipes | self-paced |

---

# Part I: Driving the Agent

## 1.  Recap and Recovery

Run the check; if it passes, skip to the habits below.

```bash
opencode --version
git -C ~/cs357-work status
curl -s http://localhost:11434/api/tags | head -c 80
```

**If `opencode` is missing**, reinstall it and put it on your `PATH`:

```bash
curl -fsSL https://opencode.ai/install | bash
export PATH="$HOME/.local/bin:$PATH"
```

**If it starts but finds no model**, rewrite the config:

```bash
mkdir -p ~/.config/opencode
cat > ~/.config/opencode/opencode.json <<'JSON'
{
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "options": { "baseURL": "http://host.docker.internal:11434/v1" },
      "models": { "llama3.2": { "name": "llama3.2" } }
    }
  }
}
JSON
```

Outside the container, use `http://localhost:11434/v1`.  No API key is involved: everything runs against your own model.

### The habits that make this work

```bash
cd ~/cs357-work        # the working directory IS the agent's world
git status             # start clean, so the change at the end is only the agent's work
opencode
```

**Start clean, start small, and read the action log, not the summary.**  The agent's prose says what it believes it changed; the log records what it did.

Run the job non-interactively so that record lands in a file you can read at your own pace:

```bash
opencode run "Add a --verbose flag to hello_agent.py that prints the full \
  request body before sending it. Do not change anything else." 2>&1 | tee agent-run.log
less agent-run.log     # read it once through, then open every file it names
git add -p             # stage it one region at a time, rejecting what you did not want
```

Keep `agent-run.log` out of version control; if the change is wrong, `git checkout -- .` costs nothing.

You started a coding agent from your home directory instead of the project folder.  What is the practical consequence?

[( )] Nothing; the agent asks before touching anything outside the project
[(X)] The agent's working context is your entire home directory: it may read files you never meant to share and propose edits far outside the project
[( )] The agent runs faster because it has more context available
[( )] The tool refuses to start outside a git repository

---

## 2.  Where the Work Comes From: GitHub and the Agent

Issues, pull requests, and review comments are already a durable, threaded, permissioned message bus that both humans and agents can read and write.  A chat window is none of those things.  The loop, with `opencode run` standing in for whichever agent you drive:

```bash
# 1. The task becomes an issue (agents can read it by number)
gh issue create --title "Agent loop ignores the step budget on a malformed action" \
  --body "Repro: give agent.py a goal that makes the model emit calc( with no closing paren.
Expected: the parse fails, the step counter still increments, the budget stops it.
Actual: the regex misses, nothing is appended to memory, and it spins until killed.
Acceptance: a test asserting the loop exits at max_steps on unparseable output."

# 2. Point the agent at the issue
opencode run "Fix issue #42. Read it with 'gh issue view 42', write a failing test first, then fix it."

# 3. The agent opens a PR
gh pr create --fill

# 4. Review happens in the PR, not in the chat
gh pr view 17 --json files --jq '.files[].path'
gh pr review 17 --comment -b "The fix works but the test only covers LF. Add a CRLF case."

# 5. A second agent can pick up that comment
opencode run "Read the review comments on PR 17 with 'gh pr view 17 --comments' and address them."
```

A fresh agent can act on a critique it never watched being written, and the audit trail comes free.

> **Watch out!**  Give the agent a scoped token, not your personal one.  A fine-grained GitHub token limited to one repository with issue and PR write access is enough for this entire loop.  Never mount `~/.config/gh` into an agent container.

## 2b.  Read the Plan Before You Read the Change

An agent can write down what it intends to change, in what order, and why, before it edits.  Reading that plan costs one screen; rejecting it is free.

| | Plan review | Change review |
|---|---|---|
| **What you are reading** | Intent: files, order, rationale | Consequence: exact lines added and removed |
| **Catches** | Wrong file, wrong layer, missing dependency, scope creep | Security holes, hidden assumptions, resource problems |
| **Cost to reject** | Seconds.  Nothing has happened yet | The agent's whole run, and your review time |
| **Cannot catch** | Anything about code that does not exist yet | A plan that was wrong in a way the code faithfully implemented |

If your tool has no plan mode, ask for one in words.  This works everywhere:

```text
Before you change anything: list the files you intend to modify, in the order you
will touch them, with one sentence each on why. Then stop and wait. Do not edit.
```

Your agent's plan says it will modify `parser.py`, `parser_test.py`, and `build/generated_tokens.py`.  You know `build/` is regenerated by a script on every build.  What is the correct response, and at what cost?

[( )] Approve the plan; the generated file will be overwritten anyway, so it is harmless
[(X)] Reject the plan now and say the token list is generated from `tokens.yaml`.  Cost: about fifteen seconds
[( )] Approve it, review the change, and revert the `build/` hunk afterwards
[( )] Approve it and add `build/` to `.gitignore` so the change stops showing up

> **Why this answer?**  The third option reaches the same end state and pays for it with a full agent run and a full log review.  Rejecting at the plan stage is cheaper and corrects the agent's model of the project.

## 2c.  Plan Mode: When the Tool Enforces the Stop

Asking for a plan in words depends on the model remembering.  Two of the tools you will use make it a mode.  In **Claude Code's plan mode** and with **opencode's `plan` agent**, the agent may read the repository, run read-only commands, and propose steps, but it may not edit a file or run a command that changes anything until you approve.  The tool enforces the stop; you do not have to hope the model remembers "do not edit."

A plan you rejected never becomes a change.  **OpenCode Studio, Part 4, starts in plan mode.**

---

# Part II: You Own the Spec, the Agent Owns the Code

You write the spec; the agent writes the code.

## 3.  Writing the Spec Before the Code

The worst outcome is code that passes all your tests and does not do what you wanted, because your tests were incomplete.  Write down what the code must do, in plain English, before you write a single test.  Three artifacts, in this order:

1.  A one-paragraph natural-language spec: the what and the why, not the how.
2.  A list of acceptance criteria: specific, testable statements of the form "given X, the function must do Y."
3.  One failing test per acceptance criterion: executable `pytest` that fails **before any implementation exists**.  This is the **red** phase.

A good agent interviews you before it builds, with numbered questions and recommended defaults, so the answers enter the spec instead of hiding in the code.

## Model 2: The `search_memory` Spec

**Natural-language spec:** `search_memory(query, k)` takes a user query string and a positive integer `k`, searches an in-memory list of text documents by cosine similarity of their embeddings, and returns the `k` most relevant documents as a list of strings.  It must reject invalid inputs gracefully and must never return more than `k` results.  It must raise a clear error rather than silently failing.

**Acceptance criteria:**

| # | Criterion |
|---|-----------|
| AC-1 | Given a query and `k=2`, the function returns exactly 2 strings. |
| AC-2 | The returned strings are drawn from the corpus; no invented text is returned. |
| AC-3 | Given `k` larger than the corpus size, the function raises `ValueError`. |
| AC-4 | Given an empty string query, the function raises `ValueError`. |
| AC-5 | Given `k=0`, the function raises `ValueError`. |

**Failing tests (the red phase):**

> **Runs on your machine, not here.**  Save this file in your repository and run it with `pytest`.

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
    raise NotImplementedError  # the agent will replace this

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

### Do this now

Save `spec_search_memory.py` in `cs357-work`, run `pytest`, and confirm five failures.  **Commit the failing tests before any implementation exists**; that commit is your reversibility line.

Now start `opencode` and ask for the plan first:

```text
Read spec_search_memory.py. Before you change anything, tell me which functions you
will add and what each one will do. One sentence each. Then stop and wait.
```

If the plan proposes editing the tests, inventing a corpus, or reaching for a library you did not ask for, say no now, while saying no is free.  Only when the plan is right:

```text
Good. Implement it. Do not modify the tests. Do not modify CORPUS.
```

> **You've succeeded when** you have a plan you approved in your scrollback, `pytest` is green, you did not touch the tests, and the changed files are confined to the body of `search_memory` and any helpers it needed.

### Critical Thinking Questions

1.  AC-1 says the function returns "exactly 2 strings."  Is that a testable acceptance criterion?  What would make an acceptance criterion *un*testable?

   > *Hint: A program can check a testable criterion with no human judgment; words like "good" or "fast" need a defined measurement.*

2.  The spec says the function must "raise a clear error rather than silently failing."  Describe what a *silently failing* implementation would do instead, and why that is more dangerous than a crash in a system other code depends on.

> **Common Misconception:** "TDD means writing tests after the code to check that it works."  The tests come first and must *fail* first: the red phase confirms the test measures something.  An agent that can see the tests but not the intent will satisfy them, so the tests must encode the intent.

In the TDD cycle, what does "red" mean?

[( )] The code compiles but has a runtime error
[( )] The test file has a syntax error that prevents it from loading
[(X)] The test runs but fails, because the implementation does not yet exist or is incorrect
[( )] The test passes but the code is slow

---

# Part IIb: Hooks and Gates

## 4b.  A Rule the Model Reads, a Gate the Harness Enforces

A rule in `AGENTS.md`, a system prompt or a charter lives in the model's context and can be forgotten, misread or argued around.  A **hook** runs in the harness, on the real arguments, and cannot be skipped.  Rules say what the agent should prefer; gates say what must hold every time.

Build the gate, read both harness recipes, and watch the same request pass a rule and fail a gate in [Agent Debugging, Part V](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentDebugging#part-v-the-gate-you-can-build-hooks-and-permissions).  The plugin code, the `permission` block, the Claude Code hook and both transcript runs are there.

### Critical Thinking Questions

3.  State, in your own words, the three reasons the hook held when the rule did not.  Where does the hook run, what does it see, and what would a persuasive tool result have to do to change its answer?

   > *Hint: The hook runs outside the model on the real command, so no sentence in a file changes its answer.*

4.  Name two things this hook cannot judge.  Then explain why Part III, reading the action log, still happens in a project with a full set of gates.

   > *Hint: It cannot tell a needed delete from a harmful one, or a good implementation from one with `eval()`.  Gates enforce operations; intent and quality stay yours.*

Where does a `PreToolUse` hook run?

[( )] Inside the model, as an extra instruction appended to the system prompt before each turn
[( )] After the tool executes, to review the result before the model reads it
[(X)] In the harness, after the model has produced the tool call and before the tool executes, on the actual arguments
[( )] In the model's plan mode, where it can be approved or rejected like any other step

---

# Part III: Reading the Log

Tests are a sample of the behaviors you thought to check, not a complete specification of correct behavior.  Change review is how you find the behaviors you forgot to test.  Four questions, every time:

1.  **Spec fidelity.**  Does the implementation match the *spec*, or only the letter of the tests?
2.  **Hidden assumptions.**  Does it assume sorted input, single-threaded access, ASCII-only text, a network that is always up?
3.  **Security.**  Does it use `eval()`, build a shell command out of user input, or write outside the working directory?
4.  **Resources.**  Does it leave files open, build unbounded data structures, or loop with no exit condition?

Read the action log, not the summary the agent gives you.

## Model 3: A Planted-Bug Change

Below is an implementation of `search_memory` that an agent might plausibly produce.  **It passes all five tests from Model 2.**  It contains three deliberate problems.  Read it as a team; the Recorder marks the line number of each problem your team finds.

> **Runs on your machine, not here.**  Copy this cell into your course container and run it there.

```python
import requests
import math

CORPUS = [
    "The Myrin Library closes at midnight on weekdays.",
    "First-year students may not bring vehicles to campus.",
    "Wismer Center serves continuous dining from 7am to 8pm.",
    "All students must complete a writing seminar in their first year.",
    "The Bakes Center is open to all students with a valid ID.",
]

def embed(text):
    try:
        r = requests.post("http://localhost:11434/api/embeddings",
                          json={"model": "nomic-embed-text", "prompt": text},
                          timeout=120)
        return r.json()["embedding"]
    except Exception as e:
        print(f"[search_memory:embed] {e}")
        import traceback; traceback.print_exc()
        return []

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(x * x for x in b))
    return dot / (na * nb) if na and nb else 0.0

def search_memory(query, k):
    processed_query = eval(f'"{query}"')

    if k <= 0:
        raise ValueError("k must be positive")
    if not query:
        raise ValueError("query must not be empty")
    if k > len(CORPUS):
        raise ValueError("k exceeds corpus size")

    q_vec = embed(processed_query)

    if not q_vec:
        return []

    scored = [(cosine(q_vec, embed(doc)), doc) for doc in CORPUS]
    scored.sort(reverse=True)

    return [doc for _, doc in scored[:k]]
```

### Critical Thinking Questions

5.  **Find the `eval()`.**  Why is calling `eval()` on `query`, a string that comes from the user, a security problem?  What is the correct way to handle that string?

   > *Hint: `eval()` runs arbitrary Python, so an HTTP caller chooses what runs. No `PreToolUse` hook sees it; it is a line of Python, not a shell command.*

6.  **Find the silent failure.**  The spec says the function must "raise a clear error rather than silently failing."  Look at the block beginning `if not q_vec`.  Does it follow the spec?  Write the one-line fix.

   > *Hint: Returning `[]` when embeddings fail tells the caller "no documents matched."*

7.  **Find the resource problem.**  The `k > len(CORPUS)` guard means the `[:k]` slice is always bounded, so where is the cost?  Imagine ten million documents, and read the `scored = [...]` line again.

   > *Hint: Count the network calls before the slice.*

> **Common Misconception:** "If all the tests pass, the code is correct."  Tests verify the behaviors you thought to test; a function can pass a hundred tests and still hold a security hole or a resource leak.  Passing tests are necessary, not sufficient, which is why log review sits alongside testing.

A coding agent produces an implementation that passes all five acceptance-criterion tests.  A reviewer then spots `eval(query)` in the first line.  What does that demonstrate?

[( )] The tests were badly written and should be discarded
[( )] The agent made a mistake the test suite should have caught automatically
[(X)] Tests verify sampled behaviors; log review catches behaviors outside the tests' scope, such as security properties
[( )] The reviewer is being overly cautious; passing tests mean the code is safe to ship

---

# Part IV: Synthesis and Practice

## 6.  Exercises

1.  **Design an agent brief.**  Write a 3-5 sentence task description for a coding agent that is specific enough to be verifiable.  Then write an acceptance criteria checklist of at least 4 items the agent's Verify stage could use to determine "done."  Trade briefs with another team and critique each other's criteria for testability.

   *Starter hint:* Name the framework, feature and expected behavior; make each criterion binary, such as "GET `/forgot-password` returns HTTP 200 with an email field."

   *You've succeeded when* your checklist could be given to a test runner, or to another student who has never seen your task, and each item could be verified independently.

2.  **Change review exercise.**  Your instructor will display the action log and the changed files from an actual coding agent session.  As a team, identify: (a) one change that is clearly correct, (b) one change that requires domain knowledge to evaluate, and (c) one change you would reject and why.

   *Starter hint:* Look for unneeded imports, load-bearing deletions, and test changes that reduce coverage.

   *You've succeeded when* your Presenter can explain the rejection as a specific risk: "if this change ships, then X could happen."

## 6b.  Coding Agents and Cowork Agents

The same loop works when the "files" are a spreadsheet, a slide deck, and a browser tab.  The [Agentic CLI Tools](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs) tutorial names three settings:

| Setting | The agent's world | Example tools |
|----------|-------------------|---------------|
| **Chat** | A conversation window; *you* run any action it suggests | ChatGPT, Claude.ai, LM Studio |
| **Code** | A scoped project directory the agent reads, edits, and tests | Claude Code, opencode, Codex |
| **Cowork** | Your whole desktop: apps, documents, files | **Claude Cowork**, **OpenWork** |

**Cowork** points the coding-agent loop at general computer work.  In code, tests and `git` catch and reverse a wrong change; across the desktop there is often no test suite and no undo.  Your judgment moves from reviewing the change to defining the gates of a world with no `git revert`.

16.  In the code setting, `git` and the test suite give you a safety net.  When a cowork agent operates across your whole desktop, what plays the role of "the change" and "the rollback", and where does that leave the human's responsibility?

[[___ Your answer here ___]]

---

## Reflection Prompt

*Personal:* Coding agents blur "tool I use" and "colleague I supervise."  For a task you coded, when would you hand off the implementation while keeping the design, and when would you reclaim control?

*Technical:* At which stage of the agent loop do you most want human oversight, and at which stage would you be comfortable letting the agent run unsupervised?  Which signals could a hook check, and which need you?

*Societal:* If coding agents can implement features from a plain-English description, what happens to entry-level software engineering jobs?  What new skills become more valuable when implementation is cheap?

> *Hint:* What new roles followed compilers, high-level languages and autocomplete?

*Reflection Question:* Bring what you posted to the coding-agents discussion board: one time you accepted AI-generated code or text without really reading it, and what would have caught what you missed.

---

-> Coming Up Next: Next session, *Running Your Own AI: Ollama, OpenWebUI, and Private Local Models*, puts the model on your own hardware.  The session after it, *Skills: Design One, Then Measure It*, works on the instructions the agent reads.  Keep `spec_search_memory.py`: writing the check before the work is the through-line of the next several weeks.

---

# Extension: Coding Agents in Depth (self-paced)

Nothing here is assumed by Parts I through IV, and nothing graded assumes it.

The three safety models and the hook recipes for the other scenarios are in [Agent Debugging, Part V](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentDebugging#part-v-the-gate-you-can-build-hooks-and-permissions): the three-agent table and the four-scenario gate table.

---

## Further Reading

- Shunyu Yao et al. "ReAct: Synergizing Reasoning and Acting in Language Models."  *ICLR* (2023).  The reasoning pattern underlying most coding agents.
- OpenCode GitHub repository: https://github.com/sst/opencode, and https://opencode.ai/docs/permissions/ for the `permission` block and plugin hooks.
- Claude Code hooks: https://code.claude.com/docs/en/hooks, the source for the `PreToolUse` hook shape, exit codes, and JSON decisions.
- Lilian Weng.  "LLM Powered Autonomous Agents."  *Lil'Log* (2023). https://lilianweng.github.io/posts/2023-06-23-agent/
- **OpenWork**, the open-source, opencode-powered alternative to Claude Cowork: https://github.com/different-ai/openwork.
- [Put the Pieces Together: One Small Agent System in a Throwaway Container](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentWorkbench), this course's wiring tutorial.
