---
layout: assignment
permalink: /Assignments/LocalAgent
title: "CS357: Foundations of Artificial Intelligence - Lab: Local Agent"

info:
  coursenum: CS357
  purpose: "To give you a working, private local agent that you control completely, as the foundation for everything that follows in the course."
  tilt:
    task: "Stand up a local model with Ollama and drive a perceive-plan-act loop from your own machine, with a persona, two tools, and structured action parsing."
    criteria: "I assess a correct, step-budgeted agent loop, a fully specified system prompt and persona, and an honest evaluation with one mitigated failure.  The rubric below spells out each row."
  points: 100
  goals:
    - To stand up and verify a private local model stack (Ollama, plus OpenWebUI on the no-code path) that you control
    - To implement the perceive, plan, act loop against a locally hosted language model
    - To design a system prompt that establishes a persona, tools, output format, and guardrails
    - To add two tools to an agent and parse structured actions without crashing on malformed output
    - To force parseable output with a structured-output technique, and to distinguish techniques that enforce validity from those that only encourage it
    - To evaluate the agent on five fixed tasks at fixed temperature and seed, report accuracy as a fraction, and mitigate one observed failure mode
    - To keep the model name, temperature, seed, and step budget in a configuration file, with located exception handlers around every network and parsing call
    - To practice pair programming with logged driver and navigator swaps, if you work with a partner
  rubric:
    - weight: 35
      description: Agent Loop Implementation
      preemerging: The agent (Python loop or configured OpenWebUI agent) fails to run because of major issues, or the program or agent configuration does not run at all
      beginning: The agent runs but fails on the test goals because of one or more minor issues
      progressing: The agent runs correctly on the test goals but would fail in a general case because of a minor issue, such as fragile action parsing, a missing step budget, or (on the no-code path) undocumented tool invocations
      proficient: A correct agent loop runs the test goals, enforces a step budget, parses actions without crashing on malformed output, and can reasonably be expected to handle the general case; a screenshot or terminal log shows successful completion of at least three distinct goals with the step count and final answer printed; on the no-code path this row is earned on equal terms by a correctly configured agent that completes at least three distinct goals with each tool invocation documented from the exported chat transcripts
    - weight: 20
      description: "Instruction Design: System Prompt and Persona"
      preemerging: The system prompt is absent or does not constrain behavior
      beginning: The system prompt establishes a role but omits tools, format, or guardrails
      progressing: The system prompt addresses role, goal, tools, format, and guardrails with minor gaps, or the writeup does not cite transcript evidence for each tool
      proficient: The system prompt fully specifies role, goal, tools, format, and guardrails; the writeup quotes each of the five elements, cites the transcript line where the model used each tool correctly, and explains what each guardrail prevents
    - weight: 20
      description: Evaluation and Failure Analysis
      preemerging: No evaluation is provided
      beginning: A few informal trials are described without a protocol
      progressing: A small task set with a defined metric is evaluated, with limited failure analysis
      proficient: A task set of at least five goals is evaluated at fixed temperature and seed; accuracy is reported as a fraction; at least one failure mode is shown with a full transcript excerpt (from terminal logs or exported chat transcripts); a mitigation is implemented (in code or in configuration) for it, and the accuracy delta is reported with a sentence explaining the mechanism
    - weight: 15
      description: Code Quality and Documentation
      preemerging: Code or configuration documentation and structure are absent, or the work departs significantly from accepted practice
      beginning: Code or configuration documentation is limited in ways that reduce the readability and reproducibility of the work
      progressing: Documentation is present but only restates the explicit code or configuration definitions
      proficient: Every non-trivial function has a docstring; all network and parsing operations are wrapped in exception handlers that print a located message (e.g., [lab1:run_agent]) followed by a traceback; model name, temperature, seed, and step budget are read from a JSON config file rather than hardcoded; on the no-code path this row is earned by configuration quality, exported model JSON, documented tool schemas and settings, and setup notes sufficient for another student to reproduce the agent exactly
    - weight: 10
      description: Writeup, Reflection, and Submission
      preemerging: An incomplete submission is provided
      beginning: The program is submitted, but not according to the directions in one or more ways
      progressing: The program is submitted according to the directions with a minor omission, with at least superficial responses to the reflection prompts
      proficient: The program is submitted according to the directions, including a readme writeup describing the solution, a pair programming log with at least two timestamped role swaps and names recorded (if you worked in a pair), and reflection answers that each cite a specific observation from the lab transcript rather than restating the prompt
  readings:
    - rtitle: "Running Your Own AI: Ollama, OpenWebUI, and Private Local Models (the class session that stands up your stack)"
      rlink: "Activities/liascript-localai.md"
      liapage: true
    - rtitle: "OpenCode Studio, the prerequisite lab: the configured project, the charter, and the agent contract this lab builds on"
      rlink: "OpenCodeStudio"
    - rtitle: "Agent Loop Activity"
      rlink: "Activities/liascript-agentloop.md"
      liapage: true
    - rtitle: "Prompt Engineering as Agent Design: System Prompts, Personas, and Comparing Models"
      rlink: "Activities/liascript-promptengineering.md"
      liapage: true
    - rtitle: "RESTful LLM Access, and the api/v1 endpoints"
      rlink: "../Tutorials/RESTLLMAPI"
    - rtitle: "Ollama API Documentation"
      rlink: "https://github.com/ollama/ollama/blob/main/docs/api.md"
    - rtitle: "Ollama Structured Outputs (required structured-output segment)"
      rlink: "https://docs.ollama.com/capabilities/structured-outputs"
    - rtitle: "Agent Debugging"
      rlink: "../Tutorials/AgentDebugging"

tags:
  - agents
  - prompting
  - local-ai
  - debugging
  - testing
  - ai

---
In this lab, you build a working agent yourself, individually or with a partner: a loop, a prompt, two tools, and a small evaluation.  You leave with a private agent on your own machine, a system prompt you can defend line by line, and an honest measurement of where it fails.  In a pair, use **driver and navigator roles**: the driver types, the navigator reviews and consults documentation.  Swap at least every 30 minutes and log each swap with names and times.

**Pair policy.**  You may do this lab in pairs.  You each submit the same files, name each other in them, and earn the same grade.  You may also work alone; if you do, skip the pair log and say so in your readme.

---

## Choose Your Path

Both paths reach the same learning objectives and earn the same rubric.  Pick one before you start, and name it at the top of your writeup.

| Path | What you build | What you need | Pick this if |
|------|----------------|---------------|--------------|
| [**Code**]({{ site.baseurl }}/Assignments/LocalAgentCode) | A Python perceive-plan-act loop against the Ollama API: a config file, a model call, an action parser, two tool functions, and an evaluation script (Parts 1-3) | Python 3, the `requests` library, and Ollama with `llama3.2` | You want to own every line of the loop and watch the parser fail before you fix it |
| [**No-code**]({{ site.baseurl }}/Assignments/LocalAgentNocode) | The same persona agent as an OpenWebUI custom Model with two configured Tools, a second JSON-forcing Model, and a five-query evaluation audited from exported chat transcripts (the [No-code Path]({{ site.baseurl }}/Assignments/LocalAgentNocode) page) | Ollama with `llama3.2`, plus OpenWebUI; the install steps are in the [Overview assignment]({{ site.baseurl }}/Assignments/Overview) | You would rather configure and audit than write Python; you still design the prompt, force structured output, and analyze failures |

On the no-code path, read "log" as "exported chat transcript" and "code" as "configuration" wherever the rubric uses those words.

**Driving the code path with opencode.**  Every code-path step carries an *Or have opencode do it* block: the prompt that asks the agent to write that piece.  The rubric is identical either way.  Read what comes back against the step before you run it: the code path is graded on your account of why the loop behaves as it does, and an agent cannot supply that for you.

---

## Before You Start

> **Bring to class.**  For the *Hallucinations and Evaluating Agent Outputs* session, bring three prompts where a model gave you a confidently wrong answer.  We triage real examples in class, and yours are better than invented ones.

**Prerequisites.**

- **The OpenCode Studio lab**, due the day this one was handed out.  Keep working in the same `cs357-work` repository; the charter and `AGENTS.md` contract you wrote there carry forward into Part 2's system prompt.
- [Running Your Own AI]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-localai.md): Ollama, OpenWebUI, and the REST API.
- [Agent Loop Activity]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-agentloop.md): the perceive, plan, act, remember cycle.
- [Prompt Engineering as Agent Design]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-promptengineering.md): ROLE, GOAL, TOOLS, FORMAT, GUARDRAILS.
- [Python Essentials]({{ site.baseurl }}/Tutorials/PythonEssentials): dictionaries, JSON, `try`, and `requests`, if you want a refresher.
- [RESTful LLM Access]({{ site.baseurl }}/Tutorials/RESTLLMAPI): the HTTP call behind every step of Part 1.

**Tools to install.**

*Both paths.*  Ollama is a local server that runs open models on your machine; `llama3.2` (~2 GB) fits on most laptops.  If you finished the Overview assignment, you already have both.  If your computer cannot run a local model well, Step 1.1 shows the three lines to change for a hosted provider.

```bash
# Install Ollama (macOS/Linux).  On Windows, download the installer from https://ollama.com/download
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model (llama3.2 is a good starting point; ~2 GB)
ollama pull llama3.2
```

> **For the tool-calling parts.**  `qwen2.5:3b` calls tools far more reliably than `llama3.2`.  Either model is accepted; if your tools do not fire reliably, set `"model": "qwen2.5:3b"` in `config.json` and name the model in your writeup.

**Using a model other than your local Ollama?**  Follow [Adding a provider]({{ site.baseurl }}/Tutorials/OpenCodeSetup#adding-a-provider), and never type or paste a key into an opencode prompt.

**Health check.**  Run this before you do anything else.  It asks the Ollama server which models it has on disk:

```bash
ollama list
```

```text
NAME               ID              SIZE    MODIFIED
llama3.2:latest    a80c4f17acd5    2.0 GB  2 minutes ago
```

> **If it fails.**
> - `ollama list` hangs or errors: run `ollama serve` in a separate terminal and leave it open.
> - The model is missing: run `ollama pull llama3.2` again.
> - To confirm the HTTP API itself: `curl http://localhost:11434/api/tags` should return JSON beginning `{"models":[{"name":"llama3.2:latest"`.

> **Time budget.**  Across its window (see the course schedule for dates), plan for:
>
> | Component | Estimated total time |
> |-----------|----------------------|
> | Part 0, the five small steps (code path) | 45-60 minutes |
> | Parts 1-3 on either path | 3-4 hours |
> | Writeup, learning log, and packaging | 1 hour |
> | **Total** | **about 4-5 hours** |
>
> Do Part 0 first, in one sitting.  Finish Part 1 in the first week; the Part 3 evaluation runs take wall-clock time, so start them early.

---

## Self-Check Before You Submit

Check each item against the rubric's `proficient` column.  On the no-code path, read "log" as "exported chat transcript" and "code" as "configuration".

- [ ] The path I took (code or no-code) is named at the top of the writeup.
- [ ] The agent completes **at least three distinct goals**, with the step count and final answer visible in a log, or each tool invocation visible in an exported transcript.
- [ ] A step budget is enforced, and I have seen it fire (code path).
- [ ] Action parsing survives a malformed response rather than crashing (code path).
- [ ] The system prompt specifies all five elements: **role, goal, tools, format, guardrails**, and on the no-code path the writeup says where each element lives.
- [ ] The writeup quotes each of the five, and cites the transcript line where the model used each tool correctly.
- [ ] Each guardrail is explained in terms of what it prevents.
- [ ] The task set has **five** goals, run at fixed temperature and seed.
- [ ] Accuracy is reported as a fraction.
- [ ] **One** failure mode, with a full transcript excerpt.
- [ ] A mitigation is implemented for it, with the accuracy delta and a sentence on the mechanism.
- [ ] Model name, temperature, seed, and step budget live in a **config file**, not in the source; on the no-code path, **both** custom Models are exported as JSON and every non-default setting is documented.
- [ ] Network and parsing operations have located exception handlers, e.g. `[lab1:run_agent]`, printing a traceback (code path).
- [ ] No-code path: `tool-config-notes.md` records each tool's name, description, parameter schema, valve settings, and search-engine choice; `structured-output-runs.json` holds five annotated runs; `transcripts/` holds all five evaluation chats.
- [ ] No-code path: setup notes name the install route, every non-default setting, and the OpenWebUI (Settings, About), Ollama, and model versions, in enough detail for a classmate to reproduce the agent exactly.
- [ ] If I worked in a pair: pair log with at least two timestamped role swaps and names.
- [ ] Every reflection answer cites a specific observation from my own transcript.

---

## Deliverables

Submit one ZIP containing your work and a readme writeup (about two pages) describing your design, your evaluation, and your findings.  Fix random seeds and list software versions so a reader can reproduce your runs.

| File or artifact | What it shows | Rubric row |
|------------------|---------------|------------|
| `part0/step1_prompt.py` through `part0/step5_command.py` and the `terse-helper` skill (code path) | The five pieces, each run and checked on its own before Part 1 | Not scored separately |
| `agent.py`, `task_set.py`, `evaluate.py` (code path) | The loop, the tools, the system prompt, and the evaluation script | Agent Loop; Code Quality |
| `config.json` (code path) | Model, temperature, seed, and step budget outside the source | Code Quality |
| Exported model JSON for both custom Models (no-code path) | The persona model and the JSON-format model, with every parameter you set | Agent Loop; Code Quality |
| `tool-config-notes.md` and setup notes (no-code path) | Tool names, descriptions, schemas, valves, search engine; install route, versions, non-default settings | Code Quality |
| Terminal log or exported transcripts of three completed goals | Step count and final answer, or each tool invocation | Agent Loop |
| Task set and results (`results.csv` or a markdown table; `transcripts/` on the no-code path) | Five goals at fixed settings, accuracy as a fraction | Evaluation |
| Failure transcript and the before/after mitigation table | One failure mode with its excerpt; one mitigation and its delta | Evaluation |
| `structured-output-runs.json` and the five-row annotation table (no-code path) | Whether prompt-only JSON held, and why not when it did not | Evaluation |
| Pair programming log (if you worked in a pair) | At least two timestamped role swaps with names | Writeup |
| Readme writeup with the Learning Log | Design, evaluation, findings, and reflection answers that cite transcript lines | Writeup; Instruction Design |

---

## Learning Log

Keep a metacognitive learning log for this lab in your readme.  In the spirit of multiple means of action and expression, you may respond to each prompt in prose, in bullet points, or with an annotated diagram, whichever best conveys your thinking.  (Prompt 4 adapts the AI-Assisted Learning Template by Marc Watkins.)

1. **What I built.**  One paragraph, in plain language that a friend outside of computer science could follow (this is deliberate practice in writing for multiple audiences).
2. **What surprised me.**
3. **What I verified and how.**  Evidence, not vibes.
4. **How I used AI during this lab**, and what I learned from that use.
5. **What I'd tell the next student** before they start.
6. **One open question I still have.**

### Lab-specific prompts

- Where in your code does the agent perceive, plan, act, and remember?  Point to line numbers.
- Your agent's "thoughts" shaped its actions.  Describe one transcript where the stated reasoning and the chosen action did not match, if you observed one, and what that implies about trusting narrated reasoning.
- How did the driver/navigator structure change the code you wrote compared with working alone?  If you worked alone, what did you do in place of a navigator to catch your own mistakes?

> **No-code path.**  Answer the first prompt in terms of the OpenWebUI architecture: which tier holds the system prompt, which executes the tool, where chat memory lives, and what your exported JSON shows about each.  Then answer one extra question: **what did the UI hide from you** that a code-path student had to build by hand, and name one concrete debugging situation where that hiding would hurt.

---

## Looking Ahead

This lab stops at a working agent loop with reliable structured output.  Connecting an agent to tools over **MCP** is the subject of the [Tools and MCP Lab]({{ site.baseurl }}/Assignments/ToolsMCP), handed out after the tool use and MCP sessions.  Putting a tool server in a hardened container and sizing its blast radius is the subject of the [Agent Containers and Isolation]({{ site.baseurl }}/Tutorials/ContainerIsolation) tutorial.  Nothing in this lab requires either.
