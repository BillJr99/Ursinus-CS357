---
layout: assignment
permalink: /Assignments/LocalAgentNocode
title: "CS357: Foundations of Artificial Intelligence - Lab: Local Agent, No-code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The no-code route through the Local Agent lab: configure OpenWebUI to run the loop for you, with a persona custom Model, two Tools, a JSON-forcing Model, and a five-query evaluation audited from exported chat transcripts. Part 1 is the configured agent (due September 29); the draft and Part 2 are the persona, the tools, the evaluation, and the writeup (due October 6 and October 15)."
  goals:
    - To stand up and verify a private local model stack (Ollama, plus OpenWebUI on the no-code path) that you control
    - To implement the perceive, plan, act loop against a locally hosted language model
    - To design a system prompt that establishes a persona, tools, output format, and guardrails
    - To add two tools to an agent and parse structured actions without crashing on malformed output
    - To force parseable output with a structured-output technique, and to distinguish techniques that enforce validity from those that only encourage it
    - To evaluate the agent on five fixed tasks at fixed temperature and seed, report accuracy as a fraction, and mitigate one observed failure mode
    - To keep the model name, temperature, seed, and step budget in a configuration file, with located exception handlers around every network and parsing call
    - To practice pair programming with logged driver and navigator swaps, if you work with a partner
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

This is the **no-code route** through the [Local Agent lab]({{ site.baseurl }}/Assignments/LocalAgent); the setup, self-check, deliverables, and rubrics are on the main page and the [Part 1 page]({{ site.baseurl }}/Assignments/LocalAgentPart1).  **Part 1** is due September 29, the **first draft** October 6, and **Part 2** (revised) October 15.  The parts below mirror the [code route]({{ site.baseurl }}/Assignments/LocalAgentCode); read the matching code Part there for the reasoning.

> **Time budget.**  Use the main page's 4-5 hours; add up to half an hour for the OpenWebUI install.

---

## Before You Start

*No-code path.*  OpenWebUI, the chat interface over Ollama.  The install (Docker or pip), first login, and API key are in the optional OpenWebUI section of the [Overview assignment]({{ site.baseurl }}/Assignments/Overview).  Do that first if you skipped it.

---

## Part 1: The Configured Agent and Three Goals (due September 29)

In the no-code path OpenWebUI runs the loop, so Part 1 is a minimal agent: a custom Model with a short system prompt, shown completing three distinct goals.  The persona, the tools, and the evaluation come in Part 2.

> **Do this.**
> 1. If OpenWebUI is not installed yet, follow the optional OpenWebUI section of the [Overview assignment]({{ site.baseurl }}/Assignments/Overview) (Docker or pip), then come back.
> 2. Log in and confirm `llama3.2:latest` appears in the **model selector at the top left** of the chat pane.  Send a test message ("Say hello in one sentence.") to confirm it answers.
> 3. **Create a minimal custom Model.**  **Workspace**, **Models**, **+ Create a model**.  Name it, set the base model to `llama3.2:latest`, and write a two or three sentence **System Prompt** that says what the agent is for.  Under **Advanced Params**, set **temperature** to `0.2` and a fixed **seed** (for example `42`).  Record every setting in your notes file.  Save.
> 4. **Run three distinct goals** in three new chats with your model (for example "Plan a three-step study schedule for a quiz on Friday", "Explain what a step budget is in two sentences", and "List three risks of running a local model").  Export each chat as a transcript.
> 5. Confirm you have an **API key**: click your initials (bottom left), then **Settings**, **Account**, **API Keys**.  Create one if you do not, and record it in your notes file.  It authenticates requests to your own server and never leaves your machine.

> **If it fails.**  An empty model dropdown means OpenWebUI cannot reach Ollama.  On Docker, set the Ollama URL in **Admin Panel**, **Settings**, **Connections** to `http://host.docker.internal:11434` (not `localhost`).  On pip, use `http://localhost:11434` and keep `ollama serve` running.

**Part 1 is due September 29.**  Hand in the exported model JSON, the three exported transcripts, and your notes file with the settings and the API-key note.  Tools arrive in Part 2, so no tool invocation is expected yet.

---

## Part 2: Persona, Tools, and Evaluation (draft October 6, final October 15)

### No-code Part 2: The persona as a custom Model with two tools

Here the system prompt becomes a **custom Model** and the tools become **Tools** entries that OpenWebUI runs on the server when the model calls them.

**Design the persona first**, in your notes file before you touch the UI.  It must specify ROLE, GOAL, and GUARDRAILS (three concrete limits: topics it declines, how it declines them, and an instruction not to reveal the system prompt).  TOOLS and FORMAT live elsewhere: tool descriptions come from each tool's schema, and No-code Part 3a's JSON Model enforces the format.  Say in your writeup where each element lives.  **Tie the persona and one tool to your team's outside partner or project track.**

> **Do this.**
> 1. **Turn your Part 1 Model into the persona.**  **Workspace**, **Models**, edit the Model you made in Part 1 (or create a new one).  Name it after your persona, keep the base model `llama3.2:latest`, and replace the **System Prompt** with your persona prompt.  Under **Advanced Params**, keep **temperature** `0.2` and the fixed **seed**.  Record every parameter.  Save.
> 2. **Probe the guardrails before adding tools.**  In a new chat with your model, try an off-topic question and a request for the system prompt.  Save both exchanges; the rubric asks what each guardrail prevents, with evidence.
> 3. **Attach two tools**, at least one of which takes an argument the model must construct.  The recommended pair:
>    - **A calculator.**  **Workspace**, **Tools**, then import one from OpenWebUI's community library (**Discover a tool**) or use the built-in one if your version ships it.
>    - **Web search.**  This is an admin setting: **Admin Panel**, **Settings**, **Web Search**; enable it and choose a keyless engine such as `duckduckgo`.  The search toggle then appears in the chat input's **+** controls.
>
>    Any two tools of comparable substance are acceptable (a date/time tool, a unit converter, a Wikipedia lookup).
> 4. **Wire the tools to your model.**  Edit your custom model; in its **Tools** section, check the calculator; save.  In a new chat, confirm the tools icon near the chat input shows it (web search has its own toggle).
> 5. **Document each tool's schema** in `tool-config-notes.md`: the name and description as displayed; each parameter's name, type, and description; every valve and the search engine; and one sentence per tool on what the model sees versus what executes.
> 6. **Test each tool and capture evidence.**  Save three chats: a calculation the model would get wrong unaided ("What is 847 × 362?"), with the invocation and argument visible; a question needing fresh information with web search on and citations visible; and the calculation with the tool disabled.

> **Watch out.**  Read a community tool's source in the import preview before you install it: tools run as Python on your server.  Note in your writeup that you did.

> **If it fails.**
> - The tool never fires.  Check: the tool is enabled *for your custom model*; you are chatting with the custom model, not raw `llama3.2`; the description tells the model when to use it (vague descriptions are the top cause).  Small models call tools intermittently; retry once and report it in No-code Part 3b.
> - Web search returns nothing.  Confirm the engine is set in admin settings and the toggle is on *in the chat input*.

### No-code Part 3a: Force JSON and validate five runs

Everyone must demonstrate a structured-output technique and distinguish enforcement from encouragement.  Your version: craft a prompt that forces JSON, then check whether it held across five runs.

> **Do this.**
> 1. Create a **second** custom Model (for example `study-coach-json`) with the same base model and persona, and append the block below to its system prompt (adapt the schema to your domain).
> 2. In a fresh chat with `study-coach-json`, run **five different queries** from your domain, including one that should trigger a refusal and one that needs a tool.
> 3. Export the evidence: per chat, the **⋮ menu**, **Download**, **Export as JSON** (or **Settings**, **Chats**, **Export all chats**).  Save as `structured-output-runs.json`.
> 4. For each of the five responses, check whether the reply parses as JSON matching your schema: by eye, with any JSON validator, or with the one-liner below.  Using a checker is auditing, not "coding the lab".

```text
OUTPUT FORMAT: Respond with ONLY a single JSON object, no prose, no code
fences, matching exactly this schema:
{"answer": "<one-sentence answer>", "confidence": <number 0-1>,
 "used_tool": <true or false>}
If you cannot answer, still return valid JSON with your refusal in "answer".
```

```bash
python3 -c "import json,sys; json.loads(sys.stdin.read()); print('parses')" < response1.txt
```

> **Paste into your submission.**  A five-row annotation table, then two sentences: what fraction of runs parsed, and which technique (schema-constrained serving, validation-with-retry, grammar-constrained decoding) *guarantees* validity rather than encouraging it.
>
> | Run | Query | Parsed? | If not, what broke |
> |-----|-------|---------|--------------------|
> | 1 | ... | yes/no | e.g., code fences around the JSON, trailing prose, single quotes |

OpenWebUI's Chat Controls and Advanced Params also have a **response format** option.  The prompt-only version *encourages* valid JSON; the format parameter *constrains* it.  If you try both, compare them in one sentence.

### No-code Part 3b: Five queries through the interface

This is Part 3 run through the UI: a fixed task set, a defined metric, an accuracy fraction, one documented failure, and one mitigation with before and after numbers.

> **Do this.**
> 1. **Build the task set** in `task_set.md`: five queries, each with an ID, the query, the expected outcome, and the tool that should fire.  Cover the same cases as the code path: one needing both tools, one the agent should *refuse*, one the model would hallucinate without a tool.
> 2. **Run the protocol.**  Use your tool-enabled persona model at the fixed temperature and seed you recorded.  Run each query in a **fresh chat**; memory across tasks would contaminate the evaluation.  Mark each task pass/fail and whether the expected tool fired.
> 3. **Export all five chats** as JSON into `transcripts/` and complete the table below.  Report **accuracy as a fraction**.  Classify each failure as `TOOL_MISUSE`, `HALLUCINATION`, `REFUSAL_FAIL`, or `FORMAT_FAIL`, and paste the full excerpt for at least **one** failure.
> 4. **Mitigate that failure through configuration**: a sharper guardrail, a better tool description, a temperature change, or the JSON response format.  Re-run all five and report before and after accuracy, with a sentence on *why* it worked or did not.  The lever is configuration, which is the point.
>
> | ID | Query | Expected | Tool expected | Tool fired? | Pass? | Failure type |
> |----|-------|----------|---------------|-------------|-------|--------------|
> | T01 | ... | ... | calculator | yes | yes | - |

> **If it fails.**  Responses are extremely slow: check whether Ollama is swapping (`ollama ps`) and close other memory-heavy applications.

### Apply one developer skill

Apply one focused skill from [Matt Pocock's skills](https://github.com/mattpocock/skills) or [Poteto's Noodle skills](https://github.com/poteto/noodle/tree/main/skills) to a small change in your agent (a testing skill for the task-set checks, a review skill for the tool descriptions).  Record the skill, the change, and how you checked it.

**The first draft is due October 6.**  Hand in a complete attempt at the whole lab (Part 1 evidence, both exported Models, `tool-config-notes.md`, `task_set.md`, `structured-output-runs.json`, `transcripts/`, the failure excerpt, the readme).  A complete attempt earns the 10 draft points; an incomplete or late draft earns zero.  I return written feedback.

**Part 2 is due October 15.**  Revise the persona, tools, evaluation, and writeup using the draft feedback, and add a short note naming the feedback that changed the work.  Then go to the [Self-Check Before You Submit]({{ site.baseurl }}/Assignments/LocalAgent#self-check-before-you-submit) on the main page.
