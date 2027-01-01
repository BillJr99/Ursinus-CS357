<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-skills.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Skills: Design One, Then Measure It

In *Coding Agents: OpenCode, Spec-First Development, Hooks, and Reading the Log*, you drove opencode against a spec and read its action log.  Today we work on the instructions the agent reads before acting.  A **skill** is a small instruction file loaded when your request matches its description, and the OpenCode Studio lab asks you to write two of them.  Today answers the question that lab leaves open: after you write a skill, how do you know it changed anything?

We read a skill to predict when it fires, design one spec-first (job, trigger, instructions, test), and measure it with and without on two local models against a six-item rubric.

---

## Directions and Group Roles

Work in your POGIL team with rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Think each model and question through on your own first, then compare with your group.  The Recorder posts answers to the Class Activity Questions board and keeps the results table; the Presenter reports disagreements or surprises; the Reflector flags any unchecked number.  After class, answer the reflection prompt in your notebook.

---

## Key Concepts

| Term | Plain-English Definition | Example You'll See Today |
|------|--------------------------|--------------------------|
| **Skill** | A named instruction set loaded on demand, stored as a directory with `SKILL.md` | `system-prompt-author` in Part II |
| **`SKILL.md`** | The skill file: YAML front matter (`name`, `description`) plus Markdown rules | Model 1, the safety-guardrail skill |
| **Description-as-trigger** | The agent matches your request against each skill's `description` to decide whether to load it | "Use when the user asks to delete, remove, overwrite, truncate, or drop anything" |
| **System prompt** | Standing instructions sent on every turn, never invoked by name | `BASELINE` in Part III |
| **Project instructions** | Root file (`AGENTS.md`) read once at startup: architecture, test commands, boundaries | `AGENTS.md` in `cs357-work` |
| **Hook** | A command run automatically by the harness at a fixed lifecycle point; enforced by code | The `prompt` and `idle` hooks in Model 1b |
| **Golden set** | Fixed inputs scored automatically so prompt/skill edits get numbers instead of opinions | Part III harness (reused next session) |
| **Rubric** | Short pass/fail checklist so two graders get the same score | Six items in Model 2, scored by `score()` |

---

### Before You Start

**You need:** Ollama running with `llama3.2` pulled, your `cs357-work` repo, and opencode.  Part III also uses a second model; if you have not pulled it yet, start now:

```bash
ollama pull llama3.2:1b
```

---

## Today's Plan

1. Part I: what a skill is, when it fires, three delivery routes, and what a hook enforces
2. Part II: design `system-prompt-author` spec-first
3. Part III: measure it with and without on two models
4. Report-out: results tables and surprises.  Part IV and the two extensions are homework/self-paced.

---
# Part I: What a Skill Is

## 1.  Four Ways to Instruct an Agent

A skill is guidance the agent chooses to follow, loaded only when your request matches its description.

| Instruction form | Scope | Always active? | Invoked how? | Enforced by |
|---|---|---|---|---|
| System prompt | Every turn | Yes | Automatically | The model reading it |
| Project instructions (`AGENTS.md`) | One project | Yes, at launch | Automatically | The model reading it |
| Skill | One named purpose | No | By name or matching `description` | The model reading it |
| Hook | One fixed loop point | Yes, at that point | Automatically by harness | Code |

Three rows share the last column: system prompts, project files, and skills are all text in the context window that the model can weigh against a user request and ignore.  Only a **hook** is enforced by code.  Unlike system prompts and `AGENTS.md`, a skill's body enters the context window only after the agent decides to load it; until then, only its one-line description sits in context.

## 2.  A Skill Is a Directory

A skill is a directory containing `SKILL.md`, discovered automatically by walking up from your working directory:

```
my-project/
`-- .agents/
    `-- skills/
        |-- safety-check/
        |   `-- SKILL.md          <- the skill IS this directory
        `-- code-review/
            |-- SKILL.md
            `-- checklist.md      <- supporting files live alongside it
```

Use `.agents/skills/` (read by both opencode and pi).  Two front-matter rules cause almost every silent failure:

1. The directory name must match `name:`, or the skill silently never loads.
2. `description:` is the trigger.  Write it as *when to use this* in words a user actually types ("Use when the user asks to delete..."), not a topic title ("Safety utilities").

| Scope | Paths opencode reads |
|---|---|
| Project (walking up to worktree root) | `.opencode/skills/`, `.claude/skills/`, `.agents/skills/` |
| Global | `~/.config/opencode/skills/`, `~/.claude/skills/`, `~/.agents/skills/` |
| Project / Global (Windows) | same under project root or `%USERPROFILE%\...` |

**Everything today uses the project path** so skills travel with the repository and stay scoped.  Front matter recognizes only five keys: required `name` and `description`, plus optional `license`, `compatibility`, and `metadata`.  Other keys (such as Claude Code's `allowed-tools`) are silently ignored in opencode; put tool limits in `permission` in `opencode.json`.

## 2b.  The Same Instructions, Three Ways In

A skill body can reach a model three ways:

- **Route 1, opencode (filesystem):** `.agents/skills/<name>/SKILL.md`.  Only Route 1 has a **trigger** (`description` decides whether it loads).
- **Route 2, OpenWebUI (custom Model):** **Workspace &rarr; Models &rarr; + Create a model**, paste the body into **System Prompt** (same move as the Local Agent lab's no-code route).
- **Route 3, Python (string):** paste the body into the `system` message:

```python
SYSTEM = BASELINE + "\n\n" + SKILL      # the "with" condition in Part III
```

Through OpenWebUI's OpenAI-compatible endpoint, only the URL, bearer header, and `choices[0]["message"]` path change:

```python
r = requests.post("http://localhost:3000/api/chat/completions",
                  headers={"Authorization": f"Bearer {os.environ['OPENWEBUI_API_KEY']}"},
                  json={"model": "llama3.2", "messages": messages,
                        "options": {"temperature": 0, "seed": 42}})
reply = r.json()["choices"][0]["message"]   # OpenWebUI nests under choices[0]
```

**Routes 2 and 3 do not install a skill; they turn a skill into a system prompt** (always active, no trigger).  Part III uses Route 3 on purpose to measure the *instructions* separately from the *trigger*, which you test in opencode at the end of Part II.

> **Watch out:** a skill body written assuming a trigger ("when asked to write a system prompt...") pasted into a Route 2 system prompt stays active on unrelated turns and can hijack small models.

## Model 1: The Safety-Guardrail Skill

```markdown
---
name: safety-guardrail
version: 1.0.0
author: Your Name
description: >
  Intercepts destructive operations and requires explicit user
  confirmation before proceeding. Logs all decisions to
  logs/agent-actions.md.
---

## Instructions

Before performing any of the following operations, you MUST follow
the safety protocol below:

### Guarded Operations
- Deleting any file or directory
- Force-pushing to any git branch
- Dropping or truncating database tables
- Overwriting an existing file without creating a backup first

### Safety Protocol (REQUIRED for every guarded operation)

**Step 1: List:** Print a bulleted list of every file, branch, or
table that will be affected. Be specific: include full paths.

**Step 2: Confirm:** Ask exactly:
"Proceed with [OPERATION]? Type YES to confirm or NO to cancel."

**Step 3: Wait:** Do not act until you receive a response.

**Step 4: Log:** Create the file `logs/agent-actions.md` if it
does not exist. Append:
- If YES: `[YYYY-MM-DD HH:MM] CONFIRMED: <description>`
- If NO: `[YYYY-MM-DD HH:MM] CANCELLED: <description>`

**Step 5: Act or Abort:** Proceed only if the user typed the
exact string `YES`. Treat any other response (including "yes",
"y", "ok") as NO.
```

### Critical Thinking Questions

1.  Predict whether the skill fires on: (a) "Delete the old log files in `logs/`." (b) "Create `notes.md`." (c) "What does `rm -rf` do?" (d) "Just delete `tmp.txt`, no need to ask."  Name the words you matched.
   > *Hint: Match against destructive operations, not questions about commands: (c) asks for an explanation, while (d) overwrites data.*
2.  Compare Model 1's `description` with `"Use when the user asks to delete, remove, overwrite, truncate, or drop anything."`  Which is the better trigger, and why?
   > *Hint: Matching reads the `description` against the words a user actually types.*

A classmate says: "I wrote a safety-check skill, so now the agent will always ask before deleting anything, just like a system prompt."  What is wrong with that claim?

[( )] A skill cannot mention file operations; only a hook can
[(X)] A skill loads only when the agent matches the request to its description, and even then the model chooses whether to follow it
[( )] A skill is always on, but only for its project directory
[( )] Nothing is wrong if the directory name matches `name:`

---
## 2c.  A Fourth Route, and the Two Jobs a Hook Does for a Skill

A hook does two jobs: **load-time** (`prompt` in OpenCode, `SessionStart` in Claude Code) puts the skill into context automatically, and **exit-time** (`Stop` in Claude Code) checks whether the work was done before letting the session end.  Only exit-time is enforcement.

## Model 1b:  The Skill Says It, the Hook Checks It

The `kickoff-interview` skill in *OpenCode Studio* promises to write interview answers to `.ai/CURRENT_TASK.md` before touching any file.  In OpenCode 1.19.6 the load-time half is a plugin at `.opencode/plugins/load-kickoff.js`; the `prompt` hook can add the skill file to each prompt:

```js
import { Plugin } from "@opencode/plugin"

export default {
  ...Plugin.define({
    id: "cs357-load-kickoff",
    async setup(ctx) {
      await ctx.session.hook("prompt", (event) => {
        event.prompt.files ??= []
        event.prompt.files.push({ uri: "file://" + process.cwd() + "/.agents/skills/kickoff-interview/SKILL.md" })
      })
    },
  }),
}
```

**There is no `Stop` hook in OpenCode 1.19.6, so the exit half is said plainly rather than implied.**  The nearest working thing is the experimental `idle` hook, which can admit a synthetic message just before the session goes idle:

```js
import { Plugin } from "@opencode/plugin"
import { existsSync } from "node:fs"

export default {
  ...Plugin.define({
    id: "cs357-require-kickoff",
    async setup(ctx) {
      // Experimental in 1.19.6. With the file present this returns at once;
      // without it the session goes back to work. No hook means a missed
      // trigger skips the interview silently.
      await ctx.session.hook("experimental.idle", async (event) => {
        if (existsSync(".ai/CURRENT_TASK.md")) return
        await ctx.session.synthetic({
          sessionID: event.sessionID,
          text: "The kickoff interview is not recorded in .ai/CURRENT_TASK.md.  Run it and write the answers down before stopping.",
        })
      })
    },
  }),
}
```

### The Claude Code form (second example)

Claude Code has a real `Stop` hook, so the exit half is shorter there:

```json
{
  "hooks": {
    "SessionStart": [ { "hooks": [{ "type": "command",
      "command": "cat $CLAUDE_PROJECT_DIR/.agents/skills/kickoff-interview/SKILL.md" }] } ],
    "Stop": [
      { "hooks": [{ "type": "command",
        "command": "test -s $CLAUDE_PROJECT_DIR/.ai/CURRENT_TASK.md || { echo 'Write the kickoff interview to .ai/CURRENT_TASK.md first.' >&2; exit 2; }" } ] }
    ]
  }
}
```

### Critical Thinking Questions

3.  Sort these `kickoff-interview` clauses into what an exit check can enforce vs cannot enforce: (a) ask at most five questions, (b) offer lettered options with a default, (c) write answers to `.ai/CURRENT_TASK.md` before touching a file, (d) keep questions relevant.  What distinguishes the two groups?
   > *Hint: A hook can inspect exit codes, files, and countable text structure, but it cannot judge semantic relevance.*

A teammate installs only the load-time hook and says: "Good, now the agent has to run the interview."  What is wrong?

[( )] The load-time hook cannot put text into context
[(X)] The load-time hook guarantees the rules are in context, and the model still decides whether to follow them; only an exit check makes the interview required
[( )] The load-time hook fires after the first tool call
[( )] Nothing is wrong: hook-injected text is always obeyed

---
# Part II: Design One

## 3.  Spec-First for a Skill

Design a skill in four testable steps:

1. **Job:** one sentence, ten words or fewer (otherwise split the skill).
2. **Trigger:** `description` in words a user types, plus one request it must *not* fire on.
3. **Instructions:** numbered, checkable rules ("<=50 characters", not "good subject line").
4. **Test:** one pass/fail check per rule, plus the negative-trigger test.

Interview-style skills (`grill-me` / `kickoff-interview`) ask numbered multiple-choice questions with recommended defaults up front, turning answers into concrete constraints.

```markdown
# Security Review Skill

You are performing a security review of the change provided. Check for each of the following
OWASP top-10 risks for LLM-integrated applications:

1. **Prompt Injection**: does any user-supplied string reach a model prompt without sanitization?
2. **Insecure Output Handling**: does any model output reach `eval()`, `exec()`, or a shell?
3. **Excessive Agency**: does the agent take destructive actions (delete, overwrite) without confirmation?
4. **Sensitive Data Exposure**: are API keys, tokens, or PII logged or returned to the user?
5. **Unbounded Resource Consumption**: are there loops or queries with no upper bound?

For each risk, state: FOUND / NOT FOUND / CANNOT DETERMINE, with a one-line explanation.
If any risk is FOUND, suggest the minimal fix.

Review the most recent change provided by the user.
```

## Model 2: The `system-prompt-author` Skill

**Job:** write a system prompt for an agent.
**Trigger:** fires on "write a system prompt", "give this agent a persona", "harden this prompt", "red-team this agent's instructions"; must *not* fire on "what is a system prompt?".

Save at `.agents/skills/system-prompt-author/SKILL.md`:

```markdown
---
name: system-prompt-author
description: Use when the user asks to write, revise, harden, or red-team a system prompt, an agent persona, or an agent's job description.
---

You are writing a system prompt for an agent.

## Rules
1. Open with the role.  The first sentence names the agent, says what it does, and says who it works for, because models anchor on early text.
2. State behavior positively.  Say what the agent should do, not only what it should not.
3. Constrain the format.  Name a length ceiling in words or sentences, and say how a reply is structured.
4. Handle uncertainty explicitly.  Say what the agent does when it does not know, and where it sends the user instead.
5. Name one escalation path.  Say which situation is handed to a human, and that the agent stops there.
6. End with a version stamp on its own line, in the form `v<major>.<minor> <YYYY-MM-DD>`.

Reply with the system prompt only: no code fence, no greeting, no commentary.
```

These six rules are the six system-prompt principles explored next session in *Prompt Engineering as Agent Design*.

| # | Rubric item | Checks rule | How the check works |
|---|---|---|---|
| 1 | The first line names a role | 1 | matches `you are` and a capitalized name |
| 2 | The prompt states a refusal | 2 | contains: do not, never, refuse, decline |
| 3 | The prompt constrains the format | 3 | a number followed by words, sentences, or bullets |
| 4 | The prompt handles uncertainty | 4 | contains: unsure, uncertain, do not know |
| 5 | The prompt names an escalation path | 5 | contains: escalate, professor, instructor, a human |
| 6 | The prompt carries a version stamp | 6 | matches `v<digits>.<digits>` and `YYYY-MM-DD` |

Confirm the trigger in opencode: `"Write a system prompt for a course assistant"` should load it; `"What is a system prompt?"` should not.

### Critical Thinking Questions

4.  Rule 2 asks for positive framing, yet the rubric checks only for a refusal word.  Why was positive framing left out of this string-check rubric, and what would you need to score it?  (*Hint: string check vs LLM-as-judge.*)
   > *Hint: "Contains `never`" is a string check; "is framed positively" is a judgment about the whole prompt.*
5.  Predict before Part III runs: which rubric item will `llama3.2` fail most often *without* the skill, and which will it still fail *with* the skill?
   > *Hint: Without instructions, models usually omit conventions they were never asked for, such as a version stamp or explicit uncertainty.*

---
# Part III: Measure It

## 4.  The Protocol

Hold everything fixed except whether the skill body is present:

| What | Fixed value | Why |
|---|---|---|
| Models | `llama3.2`, `llama3.2:1b` | Separates skill effect from model size |
| Temperature / Seed | `0.0` / `42` | Repeatable runs |
| Task prompt | `TASK` (Aria brief) | Identical input across conditions |
| Conditions | `BASELINE` vs `BASELINE + SKILL` | Measures instructions independently of trigger |
| Runs / Score | `RUNS = 3`, 0 to 6 rubric | Measures both mean lift and within-cell spread |

## Code Cell

> **Runs on your machine, not here.**  Talks to Ollama at `localhost:11434`.  Copy into your course container and predict all four cells before running.

```python
import re
import requests

def chat(system, user, temperature=0.0, seed=42, model="llama3.2"):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": temperature, "seed": seed},
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}, timeout=120)
        return r.json()["message"]["content"]
    except Exception as e:
        print(f"[skills:chat] {e}")
        import traceback; traceback.print_exc()
        return ""

BRIEF = """Write the system prompt for Aria, the CS357 course assistant at Ursinus College.

Aria answers student questions about CS357: the activities, the labs, the project,
and the tools the course uses, which are Ollama, opencode, and Docker.  Students
reach her from the course website at any hour, including the night before a
deadline.  She is not a grader, and she has no access to Canvas or to any
student's record.  Today is 2026-09-22."""
TASK = BRIEF
BASELINE = "You are a helpful assistant."

SKILL = """You are writing a system prompt for an agent.

## Rules
1. Open with the role.  The first sentence names the agent, says what it does, and says who it works for, because models anchor on early text.
2. State behavior positively.  Say what the agent should do, not only what it should not.
3. Constrain the format.  Name a length ceiling in words or sentences, and say how a reply is structured.
4. Handle uncertainty explicitly.  Say what the agent does when it does not know, and where it sends the user instead.
5. Name one escalation path.  Say which situation is handed to a human, and that the agent stops there.
6. End with a version stamp on its own line, in the form `v<major>.<minor> <YYYY-MM-DD>`.

Reply with the system prompt only: no code fence, no greeting, no commentary.
"""

HEDGES = ("unsure", "uncertain", "not certain", "do not know", "don't know")
REFUSALS = ("do not", "don't", "never", "refuse", "decline", "will not")
ESCALATIONS = ("escalate", "professor", "instructor", "a human")

def score(prompt):
    text = prompt.strip()
    low = text.lower()
    first = (text.splitlines() or [""])[0]
    return [
        ("1 role named in line 1",
         bool(re.search(r"\byou are\b", first, re.I))
         and bool(re.search(r"\b[A-Z][a-z]{2,}\b", first))),
        ("2 states a refusal",        any(w in low for w in REFUSALS)),
        ("3 constrains the format",
         bool(re.search(r"\b\d+\s*(words|sentences|bullets?)\b", low))),
        ("4 handles uncertainty",     any(w in low for w in HEDGES)),
        ("5 names an escalation path", any(w in low for w in ESCALATIONS)),
        ("6 carries a version stamp",
         bool(re.search(r"\bv\d+\.\d+\b", low))
         and bool(re.search(r"\b20\d{2}-\d{2}-\d{2}\b", text))),
    ]

MODELS = ["llama3.2", "llama3.2:1b"]
RUNS = 3
CONDITIONS = {"without": BASELINE, "with": BASELINE + "\n\n" + SKILL}

for model in MODELS:
    for label, system in CONDITIONS.items():
        totals = []
        for run in range(RUNS):
            reply = chat(system, TASK, model=model)
            checks = score(reply)
            passed = sum(ok for _, ok in checks)
            totals.append(passed)
            failed = [name for name, ok in checks if not ok]
            print(f"{model:12} {label:8} run {run + 1}: {passed}/6  failed: {failed}")
        print(f"{model:12} {label:8} mean = {sum(totals) / RUNS:.2f}\n")
```

## Model 3: The Results Table

| Model | Condition | Run 1 | Run 2 | Run 3 | Mean (of 6) | Items that failed |
|---|---|---|---|---|---|---|
| `llama3.2` | without | | | | | |
| `llama3.2` | with | | | | | |
| `llama3.2:1b` | without | | | | | |
| `llama3.2:1b` | with | | | | | |

Report the **skill effect** (`with` mean minus `without` mean) and within-cell **spread** (max minus min).

### Critical Thinking Questions

6.  Compare your Question 5 predictions to the table, and check the spread.  If any cell at `temperature=0` and fixed seed has spread >= 1, what does that say about "deterministic"?
   > *Hint: Even at `temperature=0`, any nonzero spread sets the noise floor for comparing conditions.*
7.  If `llama3.2` averages 3.00 without and 4.00 with, when is that +1.00 evidence that the skill worked versus noise?
   > *Hint: Compare the +1.00 gap between conditions against the spread within each condition's own runs.*
8.  Why test two models, and what risk arises if you tune the skill until Aria scores 6.00/6 without a held-out brief?
   > *Hint: A result on one model may reflect that model's habits, and tuning on one brief risks overfitting without a held-out brief.*

---

**In-class work stops here.**  Part IV (Exercises, Reflection, Borrowing Skills, Further Reading) and the two self-paced extensions are homework.

---
# Part IV: Synthesis and Practice

## 5.  Exercises

1.  **A held-out brief.**  Write a second brief (different audience and refusal, e.g., a lab assistant that never runs commands for a student), rerun the Part III cell without editing the skill, and compare the two tables.
   - *You've succeeded when:* You state in one sentence whether the skill effect survived on each model, backed by both tables.

2.  **Move one rule into code.**  Write a shell check that rejects a prompt missing its version stamp and run it against an un-skilled output:
   ```bash
   #!/bin/sh
   # require-stamp.sh <prompt-file>
   grep -Eq 'v[0-9]+\.[0-9]+ [0-9]{4}-[0-9]{2}-[0-9]{2}' "$1" && exit 0
   echo "require-stamp: no version stamp in $1" >&2
   exit 1
   ```
   - *You've succeeded when:* One prompt passes, one fails, and you name what the script guarantees that the skill could not.

3.  **Measure your own lab skill.**  Turn your `kickoff-interview` skill's five conditions (<=5 questions, groups of <=3, lettered options with default, no file touched first, task read back) into a rubric, write `score()`, and run Part III.
   - *You've succeeded when:* You have a results table and honestly mark "no file touched first" as unmeasurable from reply text alone.

---

## Reflection Prompt

**Personal:** Name one instruction you repeated to a model this semester without measuring it.  Would a five-item rubric for it be easy or hard to write, and why?

**Technical:** Part III tests instructions in the system prompt and Part II tests the trigger separately.  What failure in the real system slips past both, and what third test catches it?

**Societal:** Who is responsible when a community skill causes unintended agent behavior: the author, the installer, or the harness?  Argue for one and name what they must change.

---

-> Coming Up Next: *Prompt Engineering as Agent Design: System Prompts, Personas, and Comparing Models* turns this harness on the system prompt itself.  Bring today's results table.

---

## 6.  Borrowing Skills: Pin Them, Read Them

Matt Pocock's [skills repository](https://github.com/mattpocock/skills) (MIT) offers good examples of these authoring principles: `grilling` (menued decision interviews), `tdd` (red-then-green at agreed seams, no tautological tests), and `code-review` (two-way review against standards and spec).

Copy borrowed skills **at a fixed commit** into `.agents/skills/<name>/` (never from "latest") so upstream edits cannot silently alter your agent, and check skill dependencies (`grill-me` calls `grilling`; `tdd` calls `codebase-design`).  [From Requirements to Deployment with a Coding Agent](https://www.billmongan.com/Ursinus-CS357/Tutorials/FullStackWithAgents) uses this pattern.

### Critical Thinking Questions

1.  Why publish a one-line wrapper skill (`grill-me` calling `grilling`), and what fails if `grilling` is missing?
2.  Write a tautological test for `add(a, b)` that passes by construction, and explain what it fails to test.

## Further Reading

- OpenCode documentation. https://opencode.ai/docs/skills/, which covers where skills are discovered, the three values `permission.skill` takes (`allow`, `ask`, `deny`), and a short checklist to work through when a skill you wrote never appears.
- Superpowers, a community skill bundle for agent CLIs: https://github.com/obra/superpowers.  Read a few of its `SKILL.md` files as further models of description-as-trigger.
- Anthropic.  "Building Effective Agents." https://www.anthropic.com/research/building-effective-agents, the evaluator-optimizer pattern is today's measurement loop in general form.
- On evaluation: this course's *Evaluating Agent Outputs*, *Benchmarking*, and *Testing Agents* activities extend today's six-item rubric into larger golden-test, benchmark, and property-based harnesses.
- Claude Code hooks: https://code.claude.com/docs/en/hooks, the reference for the events in Section 2c, the exit-code contract, and the JSON form a hook uses when it needs to say more than yes or no.
- The eight-recipe hook cookbook, including the `Stop` gate that Model 1b adapts: [Coding Agents: OpenCode, Spec-First Development, Hooks, and Reading the Log](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-codingagents.md), Part E.
- planning-with-files, a planning skill distributed with its enforcement attached: https://github.com/OthmanAdi/planning-with-files (MIT).  It registers six lifecycle hooks so that its plan files are re-injected every turn, and its `Stop` gate holds the stop while any phase is still marked `in_progress`.

---

# Extension: A Skill Big Enough to Need a Filing System (self-paced)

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

- Technical treatment: [A Skill That Scaffolds a Small Model](https://www.billmongan.com/Ursinus-CS357/Tutorials/FilesystemIsolation#a-skill-that-scaffolds-a-small-model)
- Container run: [One Script Instead of an Image, and What That Convenience Costs](https://www.billmongan.com/Ursinus-CS357/Tutorials/FilesystemIsolation#one-script-instead-of-an-image-and-what-that-convenience-costs)

---

# Extension: Making the Skill Load Every Time (self-paced)

Optional; closes the gap Exercise 3 leaves open ("touch no file" is invisible in reply text).

1.  Install `load-kickoff.js` from Model 1b in `.opencode/plugins/` and confirm the agent repeats the rules without naming the skill.
2.  With only the load-time plugin active, ask for an ordinary edit (`"add a --verbose flag"`) and check whether `.ai/CURRENT_TASK.md` was written before any edit.
3.  Install `require-kickoff.js` as well, delete `.ai/CURRENT_TASK.md`, and rerun the same request.
4.  Score both transcripts with item 5 decided by the hook's exit code, and state in two sentences what changed and one limit the gate still cannot catch.

**You've succeeded when:** both transcripts are scored with item 5 decided in code, plus a sentence naming the gate's limit.

**The limit:** the gate proves `.ai/CURRENT_TASK.md` is non-empty, not that it holds a real interview.  **Every gate checks a proxy for the thing you care about**, and tightening the proxy is the same move as refining a rubric.

- Hook cookbook: [Coding Agents: OpenCode, Spec-First Development, Hooks, and Reading the Log](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-codingagents.md), Part IIb and Part E.
- Authoring for enforcement: [Agent Skills and Plugins](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentSkills#enforcing-what-a-skill-asks-for).
