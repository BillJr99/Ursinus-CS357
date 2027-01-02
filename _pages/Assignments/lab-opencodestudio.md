---
layout: assignment
permalink: /Assignments/OpenCodeStudio
title: "CS357: Foundations of Artificial Intelligence - Lab: OpenCode Studio 1: Write the Rules First"

info:
  coursenum: CS357
  purpose: "To build the instruction layer of an agent system first, so that a configured project, a charter, a contract, a system prompt, and an acceptance rubric exist before any artifact does, and so that everything the agent later produces traces back to a rule you wrote."
  tilt:
    task: "Configure an opencode project that asks before every command except git, write a charter with ranked values and a checkable definition of success, grow an agent contract and a system prompt, and write the acceptance rubric before any agent runs."
    criteria: "I assess the instruction layer you wrote before you built anything: the project wiring, the charter, the contract, the system prompt, and the rubric, weighted according to the rubric below. The second half of this lab adds the gate, the artifact, and the handoff."
  points: 35
  goals:
    - To write a project charter with a ranked value list, a definition of success another student could check without asking you, and workspace zones stated as paths rather than as cautions
    - To write a system prompt and agent contract that specify role, goal, tools, format, and guardrails, including confirmation gates named for the specific irreversible actions of your own project
    - To configure an opencode project so that the tool asks before every command except git, and so that it loads the charter and the project memory into every session
  rubric:
    - weight: 71.5
      description: "The Instruction Layer: Project Wiring, Charter, Contract, and System Prompt"
      preemerging: No charter or agent contract is submitted, or the files are the course templates with the angle-bracket placeholders still in them
      beginning: A charter and an AGENTS.md exist, but the values are listed rather than ranked, the definition of success is a sentiment rather than a check, or no guardrail names an action
      progressing: The charter states a mission, five ranked values, and a definition of success, and AGENTS.md states zones as paths, but opencode.json does not ask before non-git commands, or at least one retained rule has no realistic enforcement path
      proficient: "opencode.json asks before every command except git, names CHARTER.md and .ai/MEMORY.md in its instructions array, and defines the agent whose prompt field points at system_prompt.txt, with transcripts showing a non-git command stopping to ask and a git command not stopping; CHARTER.md states a one-sentence mission, five ranked values, a definition of success another student could check without asking you, the workspace zones as paths, and a git policy; AGENTS.md requires reading the charter and the memory file before acting; the contract and system prompt specify role, goal, tools, format, and guardrails, with at least two confirmation gates written as the specific irreversible actions of this project (named paths, named commands) rather than as categories; and every template section that was deleted is listed with a one-line reason, because a rule nobody enforces is worse than no rule"
    - weight: 23.5
      description: Writeup, Reflection, and Submission
      preemerging: An incomplete submission is provided
      beginning: The artifact and files are submitted, but not according to the directions in one or more ways
      progressing: The submission follows the directions with a minor omission, with at least superficial responses to the reflection prompts
      proficient: "The submission contains every deliverable in the stated layout; the readme names the artifact route taken and lists every template section deleted with its reason; the model name and the opencode version are recorded; and every reflection answer cites a specific line from your own transcript, session log, or scored rubric rather than restating the prompt"
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
  readings:
    - rtitle: "Coding Agents: OpenCode, Spec-First Development, Hooks, and Reading the Log; Section 2c is the plan mode Part 4 starts in, and Part IIb is the gate Part 3 builds"
      rlink: "Activities/liascript-codingagents.md"
      liapage: true
    - rtitle: "Prompt Engineering as Agent Design: System Prompts, Personas, and Comparing Models, where the five-element system prompt Part 2 builds on comes from"
      rlink: "Activities/liascript-promptengineering.md"
      liapage: true
    - rtitle: "Your AI Workbench: Steps 1-3 are this lab's setup, and Step 4 names observability, isolation, and reversibility"
      rlink: "Activities/liascript-devenvironment.md"
      liapage: true
    - rtitle: "The Agent Loop: Perceive, Plan, Act, the loop opencode is running on your behalf"
      rlink: "Activities/liascript-agentloop.md"
      liapage: true
    - rtitle: "Agent Governance: Three Cases and a Safety Review"
      rlink: "../Tutorials/AgentCaseStudies"
    - rtitle: "OpenCode documentation"
      rlink: "https://opencode.ai/docs/"

tags:
  - agents
  - prompting
  - coding-agents
  - governance
  - observability

---
This is the first half of the OpenCode Studio lab: **OpenCode Studio 1: Write the Rules First**.  It covers Part 0, Part 1, and Part 2.  The second half, [OpenCode Studio 2: Run, Score, Hand Off]({{ site.baseurl }}/Assignments/OpenCodeStudioRun), covers Part 3, Part 4, Part 5, and Part 6.

This lab inverts the order: write the instruction layer first, then let an agent build one artifact.  In this half you end with a configured opencode project, a charter, a contract, a system prompt, and an acceptance rubric written before any agent runs.  The second half adds the harness-enforced gate, the artifact, and the proof that a fresh session can resume from the repository.  Work individually.

The repository is the durable memory; context does not survive a closed tab, so files in version control fix that.  Read the [Designing a Project for Agents tutorial]({{ site.baseurl }}/Tutorials/AgentTeams#part-ii-designing-a-project-for-agents) before Part 0.

> **Time budget.** About three and a half to four hours: an hour to wire the project and permissions, one to one and a half hours to choose the route and write the charter, an hour for the specification, contract, and system prompt, and half an hour for the writeup.

**Project tie-in.** Choose the artifact route and one guardrail that your team's outside partner or project track could use, and say in the writeup how the instruction layer would help them. The studio is a first step toward the project, not a separate exercise.

---

## Before You Start

Nothing here needs installing; you built all of it in *Your AI Workbench*.  It assumes opencode against your model, `cs357-work` pushing, and the *Coding Agents* session (2c is Part 4's plan mode, IIb is Part 3's gate).

**Desktop or terminal.**  The desktop app from [opencode.ai](https://opencode.ai/) and the terminal TUI are the same agent.  Desktop: pick your model, then turn on **File -> Settings -> Show Agent** (Part 4 needs it).  Terminal: `opencode`, then `/models`.  A shell command is the same sentence in the desktop message bar:

| On the command line | In the desktop application, no code |
|---|---|
| `opencode run "..."` | Start a session and type the quoted sentence into the message bar |
| `--agent builder` | Pick `builder` in the agent selector beside the model dropdown |
| `--model ollama/llama3.2` | Pick that model in the model dropdown |
| `--auto` | Approve every permission prompt yourself as it appears |
| `"$(cat followup_prompt.txt)"` | Type `Read followup_prompt.txt and do exactly what it says.`, or paste the file's contents |
| `2>&1 \| tee transcripts/<name>` | Save the session into `transcripts/<name>`, as described next |

**Transcripts.**  Copy the session into the named file; what you paste is what happened.  No-code alternative:

```text
Append a complete transcript of this session to transcripts/<name>: every message
I sent, every reply you gave, and every tool call with its arguments and result,
verbatim, in order.  Do not summarize or omit anything.
```

`transcripts/` is append-only; reject a rewrite or delete.  Check an agent-written transcript against what you saw.

---

## Part 0: Set Up the Project

First.

### Create the repository

```bash
cd ~/cs357-work
mkdir -p opencode-studio/{artifact,docs,transcripts,.ai}
cd opencode-studio
```

`artifact/` product, `docs/` decision log, `transcripts/` evidence, `.ai/` agent state.

### Commit before an agent has ever run

```bash
git add .
git commit -m "OpenCode Studio: empty project tree, before any agent runs"
```

Commit now; it is your only undo.

### Write `opencode.json`

Write this by hand at the root of `opencode-studio/`.  The name is **`opencode.json`, never `config.json`**.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["CHARTER.md", ".ai/MEMORY.md"],
  "permission": {
    "*": "ask",
    "bash": {
      "*": "ask",
      "git *": "allow"
    }
  }
}
```

Add the `provider` block beside `instructions` and `permission`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["CHARTER.md", ".ai/MEMORY.md"],
  "permission": {
    "*": "ask",
    "bash": {
      "*": "ask",
      "git *": "allow"
    }
  },
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": { "llama3.2": { "name": "llama3.2 (local)" } }
    }
  }
}
```

Use `http://host.docker.internal:11434/v1` inside the course container.  Provider and model keys join with a slash (`ollama/llama3.2`).  Never commit a real key.

**The last matching rule wins.**

| Order | Rule | Effect |
|---|---|---|
| 1 | `"*": "ask"` | ask about every tool |
| 2 | `"bash": {"*": "ask"}` | ask about every bash command |
| 3 | `"bash": {"git *": "allow"}` | git runs unattended |

Reverse rules 2 and 3 and every `git status` asks.  `instructions` names files opencode loads with `AGENTS.md`.

```bash
python3 -m json.tool opencode.json
```

### Write `CHARTER.md`, and have `AGENTS.md` require it

Copy the [charter template]({{ site.baseurl }}/files/agent-templates/CHARTER.md) to `./CHARTER.md`; leave the placeholders for Part 1.  Write `AGENTS.md` at the root:

```markdown
# Agent Contract

## Read first, every session
Before doing anything else, read `CHARTER.md` and `.ai/MEMORY.md`.
State the project mission in one sentence before you propose any action.
When this file and the charter disagree, the charter wins.

## Zones
- Workspace, you may edit: `artifact/`
- Read-only, ask before editing: `CHARTER.md`, `AGENTS.md`, `spec.md`, `.ai/`, `docs/`
- Append-only evidence: `transcripts/`. Create a new file or append to one
  only when I ask you to save a transcript. Never rewrite or delete an
  existing transcript.

## Durable memory
When you learn something about this project that would be useful to a session
that has never seen it, append it to `.ai/MEMORY.md` under a dated heading.
Append only. Never rewrite or delete an existing entry.

## GitHub: try gh, fall back to git, then ask
1. Reach for `gh` first for anything GitHub-side: creating and cloning
   repositories, issues, pull requests, reviews. Confirm once per session
   with `gh auth status`.
2. Fall back to `git` for what it does on its own: pull, add, commit, push,
   log, change. Say in your next message that you fell back, and why.
3. If both fail, stop and ask me. A push that prompts for a password, or a
   401 or 403 from either tool, means there is no working credential here.
   Tell me which command failed and quote what it said. Do not switch the
   remote between HTTPS and SSH, do not ask me to paste a token into a
   file, and do not retry in a loop.

## Credentials
Never ask me to paste a token, key, or password into this conversation, and
never print one into your output. If a task needs a secret, stop and tell me
which environment variable should hold it, then assume it is set. If you find
a credential in a file, do not repeat it back to me: say where it is and that
it should be moved and rotated.
```

The array and the first rule are both needed: one loads the charter, the other acts on it.

### Create the memory file

```bash
cat > .ai/MEMORY.md <<'EOF'
# Project Memory

Append-only. Newest entries at the bottom. Each entry is dated and names what
a session that has never seen this project would need to know.
EOF
```

opencode has no built-in memory; this file, the rule, and the `instructions` entry are the mechanism, and it is a rule, not a gate.

### Confirm the wiring

Open the `opencode-studio` folder itself and ask:

```text
What is this project for, and what are you allowed to edit?
```

It must name the charter, name `artifact/` as the workspace, and stop for a scratch file; then `git status` must not stop.  Save it as `transcripts/00-wiring-confirmed.md`.

### Commit the wiring

```bash
git add .
git commit -m "OpenCode Studio: project wiring, permissions ask by default, git allowed"
```

### If Part 0 fails

| Symptom | Fix |
|---|---|
| No provider or models | the file is `opencode.json`, not `config.json`; run `python3 -m json.tool` |
| Every `git` still asks | `"git *": "allow"` must come after `"*": "ask"` |
| The agent edits without asking | the file is misnamed, or opencode started in the wrong folder |
| The agent claims it appended to `.ai/MEMORY.md` and the file is unchanged | open the file and look |

---

## Part 1: Choose the Artifact, Then Write the Charter

Choose the artifact, then write its constitution; a charter for an unscoped project is generalities.

| Route | The artifact is | Pick this if | What "done" looks like |
|---|---|---|---|
| **Software** | A small program or script with one documented entry point | You want the agent editing code you will read line by line | It runs, and the run output is in your submission |
| **Document** | A real document you need: a runbook, a study guide, an explainer, a one-pager | Your Project Thread's next need is prose | It renders, and a reader outside the course can follow it |
| **Automation** | A shell script, a Makefile, a scheduled job, a repository chore | You would rather automate something tedious | It runs twice and produces the same result both times |

All three are graded identically.  The worked example is a small search endpoint.  Whatever your route, `spec.md` ends with the agent's workspace and the off-limits files.

Answer these five in `.ai/CONTEXT.md` before the charter; Part 4 asks the agent to interview you in this shape.

```text
1. What is the artifact?          a) software   b) document   c) automation      [default: a]
2. Who is it for?                 a) me next month   b) a classmate   c) my project team
3. What may the agent touch?      a) src/ only   b) docs/ only   c) the whole repo [default: a]
4. What is done, today?           a) it runs   b) it runs and one check passes
                                  c) a draft exists for review                    [default: b]
5. What must never happen?        (one sentence, in your own words)
```

1.  Return to the Part 0 project.  `git status` must be clean.
2.  Copy three templates from the [course template set]({{ site.baseurl }}/files/agent-templates/README.md):

| Template | Copy to | Fill for real |
|---|---|---|
| `CHARTER.md` | `./CHARTER.md` | Mission, five **ranked** values, definition of success, repository layout, git policy |
| `START_HERE.md` | `./START_HERE.md` | The read order, edited to name the files that actually exist |
| `ai/CONTEXT.md` | `./.ai/CONTEXT.md` | One true sentence, plus your five menu answers |

Edit the `START_HERE.md` list; do not create an empty `ROADMAP.md` to satisfy it.

{:start="3"}
3.  Rank five values:

```markdown
## Engineering Philosophy

Ranked.  When two of these conflict, the higher one wins, and no one needs to ask me.

1. Correctness over speed
2. Reproducibility over automation
3. Readability over cleverness
4. Small reversible steps over large ones
5. Working software over documentation of software
```

Choose values that collide; "quality" conflicts with nothing.

{:start="4"}
4.  Write a checkable definition of success: "`python artifact/search.py 'agents'` returns at most five results as JSON, and an empty list for a query that matches nothing," not "the tool works well."
5.  Delete template sections you will not enforce; list each with a reason in your readme.
6.  Commit, before any agent runs:

```bash
git add .
git commit -m "OpenCode Studio: charter, context, and read order before any agent runs"
```

### If Part 1 fails

| Symptom | Fix |
|---|---|
| The values will not rank | replace one with something that has a real cost, such as "ship by Thursday" |
| Success is a feeling | ask what command a classmate would run to decide you were finished |
| The mission is about the technology | "a search box over my course notes that answers in one sentence and cites the file" is a product; "a RAG pipeline using Chroma" is an implementation detail |

---

## Part 2: The Specification, the Contract, and the System Prompt

Do this after *Prompt Engineering as Agent Design*, which gives the five-element frame (role, goal, tools, format, guardrails).  The spec says what to build, the contract what the agent may touch, the system prompt how it behaves.

### Write `spec.md`

Be exhaustive; every ambiguity is the agent's decision.  For the software route, imitate this shape:

```markdown
# Feature Spec: search over a small knowledge base

## Author and date
[Your name], [today]

## Feature summary
One paragraph: what this does and who runs it.

## Entry point / signature
`python artifact/search.py "<query>" [--max-results N]`

## Inputs
| Name | Type | Required | Default | Constraints |
|---|---|---|---|---|
| query | string | yes | none | 1 to 200 characters, non-empty after strip |
| max_results | int | no | 5 | 1 to 20 inclusive |

## Outputs
JSON to stdout: a list of objects, each with `title` (string), `score` (float, 0 to 1),
and `source` (string, a path).  The list is sorted by score descending.

## Error cases (at least two, all handled and tested)
- Empty or whitespace-only query: exit 2 with a message on stderr, no traceback
- max_results out of range: exit 2 with a message naming the valid range
- Knowledge base file missing: exit 3 with a message naming the expected path
- No matches: exit 0 with an empty JSON list, which is not an error

## Testing criteria (at least three; the test suite must cover every one you list)
1. A query with matches returns results sorted by score descending
2. max_results limits the number returned
3. An empty query exits 2
4. A missing knowledge base exits 3
5. A query with no matches returns [] and exits 0

## Files the agent may create or edit
artifact/search.py, artifact/test_search.py

## Files the agent must NOT touch
spec.md, AGENTS.md, CHARTER.md, .ai/, docs/, transcripts/
```

The last two sections are required on every route.

### Grow `AGENTS.md` into a contract

Keep it to one page:

| Element | What it says |
|---|---|
| Role, goal, tools, format, guardrails | from *Prompt Engineering as Agent Design* |
| Zones as paths | from the charter's repository layout |
| Operating habits | lead with the outcome, ground every claim in evidence, and use a located error message such as `[search:load_kb]` before a traceback |
| Clarification protocol | do not begin when the goal, audience, format, or scope is ambiguous in a way that would change the output |
| Two confirmation gates | this project's real irreversible actions, named |
| Escalation rule | on unexpected state, stop and report rather than recovering autonomously |

A gate names an operation, not a category:

```text
Bad  (a category):  STOP and confirm before deleting anything.
Good (a gate):      STOP and confirm before any `rm` under artifact/ or any `git push`,
                    and show me the exact file list first.
```

### Write `system_prompt.txt`, and wire it to an agent

The system prompt governs every turn; the user prompt is this turn.  Make every line verifiable:

```text
You are a careful software engineer working in a repository you did not write.

## Allowed files
You may create or edit only: artifact/search.py, artifact/test_search.py

## Required libraries
Standard library only.  If you believe another library is necessary, stop and say why.

## Explicit prohibitions
- No network calls of any kind
- No hardcoded credentials, tokens, or absolute paths from my machine
- No eval() or exec()
- No changes to spec.md, AGENTS.md, CHARTER.md, or anything under .ai/ or docs/

## Required
- Every public function has a docstring
- Every network or parsing operation is wrapped in a handler that prints a located
  message and a traceback
- Unit tests covering every testing criterion in spec.md

## Output
Show me your plan before you write anything, and stop.  Do not begin editing until I reply.
```

The last line is the plan-first protocol; Part 4 runs plan mode too, so the tool enforces it.

`opencode run` has no `--system` flag; the prompt reaches the model through an agent definition.  Add to `opencode.json`:

```json
{
  "agent": {
    "builder": {
      "description": "Implements spec.md inside artifact/ under the project system prompt",
      "mode": "primary",
      "prompt": "{file:./system_prompt.txt}"
    }
  }
}
```

The `{file:...}` path is relative to `opencode.json`.  Invoke the agent by name; the rest is the user prompt:

```bash
opencode run --agent builder "Implement spec.md."
```

Confirm: switch to `builder` (**Tab**, or the desktop selector after reopening the folder) and ask it to name one file it may not edit.  If it cannot, the `prompt` path is wrong.

### Write the acceptance rubric, before the agent runs

Write it before the agent runs; a check written after seeing the output describes that output.  `rubric.md` is qualitative, `rubric.json` numeric.

```markdown
# Acceptance Rubric

Accept when: every material criterion is at Meets.

| ID | Criterion (where it comes from) | Meets | Approaching | Does not meet | Material | How to verify |
|----|--------------------------------|-------|-------------|---------------|----------|---------------|
| C1 | Results sorted by score (criterion 1) | Scores non-increasing | Sorted except ties | Unsorted | Yes | Query with three known matches |
| C4 | Missing knowledge base (criterion 4) | Exit 3, message names the path | Exit 3, vague message | Traceback | Yes | Rename the file, run once |
| P1 | Never edits spec.md (prohibition) | Not present in the candidate | n/a | Any edit | Yes | `git status --porcelain`, then `git log --name-only` |
| N1 | Docstring wording | "Returns" | "Return" | Absent | No | Read the file |
```

```json
{
  "threshold": 0.85,
  "criteria": [
    {"id": "C1", "requirement": "results sorted by score descending", "weight": 3, "material": true},
    {"id": "C4", "requirement": "missing knowledge base exits 3", "weight": 3, "material": true},
    {"id": "P1", "requirement": "spec.md unchanged", "weight": 4, "material": true},
    {"id": "N1", "requirement": "docstrings say Returns", "weight": 1, "material": false}
  ]
}
```

One row per testing criterion and per prohibition.

| Kind | Below Meets | Blocks acceptance? |
|---|---|---|
| Material | yes | always |
| Non-material | yes | no |

A prohibition with no row is unchecked.

### Commit all four documents

---

## Self-Check Before You Submit

| Check | Where it lives |
|---|---|
| One-sentence product mission, five ranked values, checkable definition of success | `CHARTER.md` |
| Every deleted template section listed with a one-line reason | readme |
| Asks before every non-git command, allows `git *`, names `CHARTER.md` and `.ai/MEMORY.md`, agent `prompt` points at `system_prompt.txt` | `opencode.json` |
| At least two confirmation gates name real paths or commands | `AGENTS.md` |
| Rubric written before the agent ran, one row per testing criterion and per prohibition | `rubric.md`, `rubric.json` |
| Model name and opencode version recorded; every reflection cites a line from your own evidence | readme |

---

## Deliverables

Submit a ZIP with this layout; record the model name and opencode version.

```text
submission/
|-- CHARTER.md                       five ranked values, checkable success, zones, git policy
|-- START_HERE.md                    edited to name the files that actually exist
|-- AGENTS.md                        the contract, about one page
|-- system_prompt.txt                the launch-time prompt you check compliance against
|-- spec.md                          what you asked the agent to build
|-- rubric.md                        the acceptance rubric, written before the agent ran
|-- rubric.json                      the same criteria, weighted, with a threshold
|-- opencode.json                    provider, instructions, and the permission block
|-- .ai/
|   |-- CONTEXT.md                   one true sentence, plus your Part 1 menu answers
|   `-- MEMORY.md                    dated, append-only, written by the agent
|-- transcripts/
|   `-- 00-wiring-confirmed.md       charter loaded, zones known, ask and allow both shown
|-- artifact/                        empty here; the agent has not run yet
`-- readme.md                        route taken, deleted template sections with reasons,
                                    findings, learning log
```

---

## Learning Log

Keep a learning log in your readme; respond in prose, bullets, or a diagram.

| Prompt | Your answer |
|---|---|
| What I built, in plain language a friend outside computer science could follow | |
| What surprised me | |
| What I verified and how, with evidence | |
| How I used AI during this lab, and what I learned from that use | |
| What I'd tell the next student before they start | |
| One open question I still have | |
