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
| **Code** | A Python perceive-plan-act loop against the Ollama API: a config file, a model call, an action parser, two tool functions, and an evaluation script (Parts 1-3) | Python 3, the `requests` library, and Ollama with `llama3.2` | You want to own every line of the loop and watch the parser fail before you fix it |
| **No-code** | The same persona agent as an OpenWebUI custom Model with two configured Tools, a second JSON-forcing Model, and a five-query evaluation audited from exported chat transcripts (the [No-code Path](#no-code-path) section) | Ollama with `llama3.2`, plus OpenWebUI; the install steps are in the [Overview assignment]({{ site.baseurl }}/Assignments/Overview) | You would rather configure and audit than write Python; you still design the prompt, force structured output, and analyze failures |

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

*Code path.*  Python 3 and the `requests` library.  Inside the course container, `requests` is already installed; otherwise use a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install requests
python3 -c "import requests; print('requests ok')"
```

You should see `requests ok` (run the `source` line again in each new terminal).

> **If `pip` says `externally-managed-environment`.**  Your OS manages its own Python and refuses direct installs.  Nothing is wrong: the virtual environment above is the fix.  Do not use `--break-system-packages`.
> **If `venv` says `ensurepip is not available`.**  Run `sudo apt install python3-venv` (or the version-specific name the error gives, such as `python3.14-venv`), delete the partial folder with `rm -rf .venv`, and start again from the `venv` line.

*No-code path.*  OpenWebUI, the chat interface over Ollama.  The install (Docker or pip), the first login, and the API key are all in the optional OpenWebUI section of the [Overview assignment]({{ site.baseurl }}/Assignments/Overview).  Do that first if you skipped it.  The No-code Path section below starts by confirming it reaches your model.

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

## Part 0: Five Small Steps (code path)

Before you build the full loop, build its pieces one at a time.  *Part IIb: Build It in Five Small Steps* of the *Running Your Own AI* activity (Sections 4a through 4e) gives you five short programs.  Type each one in, run it, and check it before you open the next.

> **Do this.**  Create `cs357-work/localagent/part0/` and work there.  Complete each step, run its check, and commit before you move on.  Five steps, five commits.

| Step | File | Run this | You've succeeded when |
|---|---|---|---|
| 1. Prompt | `step1_prompt.py` | `python step1_prompt.py` | One sentence prints, with no `[step1:chat]` error |
| 2. Remember | `step2_remember.py` | Run it with `"My name is Sam."`, then with `"What is my name?"`, then delete `history.json` and ask again | The second run answers "Sam"; the run after the delete does not know |
| 3. Iterate | `step3_iterate.py` | Tell it a fact, ask for it back, type `/forget`, ask again | It recalls the fact before `/forget` and not after |
| 4. Skill | `step4_skill.py` plus `.agents/skills/terse-helper/SKILL.md` | Ask any question; then rename the skill folder and ask again | `[skill loaded: True]` and a `Next step:` line appear, then both disappear |
| 5. Command | `step5_command.py` | Ask it to use a command; approve one with `YES`, decline another | The approved command's output appears as `[observation]`; the declined one never runs |

Or have opencode do each step, one at a time:

```text
In localagent/part0/, create stepN_<name>.py exactly as shown in Section 4<letter>
(4a through 4e, in Part IIb) of the Running Your Own AI activity.  Do not add features.  Then tell me the one
command to run it and what output means it worked.  Create nothing else.
```

Read what opencode wrote before you run it, especially in Step 5, where the program runs commands.

> **Why this part exists.**  Part 1 asks for a config file, a message history, a protocol, and an action runner all at once.  Part 0 gives you each alone first: Step 1 is `call_model`, Steps 2 and 3 are the history, Step 5 is a protocol with an action runner.  When Part 1 goes wrong, you will know which piece to suspect.

Part 0 is not scored separately.  Include the `part0/` folder in your ZIP.

---

## Part 1: The Loop

Implement an agent loop against your local Ollama server.  The loop must:

1. Accept a goal string and a configurable step budget (budget, model name, and temperature live in a JSON config file, not the source).
2. Keep a message history across steps.
3. Prompt the model to respond in Thought/Action/Final Answer format.
4. Parse actions, execute them, and append observations to the history.
5. Stop on a final answer or when the budget runs out, and report which one happened.

Wrap every network and parsing operation in an exception handler that prints a located message (for example, `[lab1:run_agent] {e}`) followed by a traceback.  Never silently swallow an error.

### Step 1.1: Create the configuration file

Model name, temperature, seed, and step budget live in a config file, not in the source; that is what makes an evaluation reproducible.

> **Do this.**
> 1. Create a folder for this lab inside your `cs357-work` repository (for example `cs357-work/localagent/`).
> 2. Create `config.json` in that folder with the contents below.

```json
{
  "model": "llama3.2",
  "temperature": 0.2,
  "seed": 42,
  "step_budget": 8,
  "provider_url": "http://localhost:11434/api/chat",
  "api_key": null
}
```

`provider_url` is where the model lives, and `api_key` is the key that provider needs.  For local Ollama the key is `null`, because a server on your own machine asks for none.

> **If your computer cannot run a local model.**  Point `config.json` at a hosted provider instead; the code needs no changes.  Talk with me and we will find one that fits your machine and budget.  Only three lines change (example values):
>
> ```json
> {
>   "model": "the-provider's-model-name",
>   "temperature": 0.2,
>   "seed": 42,
>   "step_budget": 8,
>   "provider_url": "https://your-provider.example/v1/chat/completions",
>   "api_key": "sk-your-key-here"
> }
> ```
>
> - `model` is the provider's name for the model.  On an OpenWebUI server, copy it from the model dropdown as described under [Adding a provider to opencode](#before-you-start).
> - `provider_url` is the provider's chat endpoint (`/chat/completions` for OpenAI-format services, `/api/chat` for hosted Ollama); `call_model` recognizes the ending.
> - `api_key` is sent as a Bearer token.  Keep `config.json` out of any public repository (add it to `.gitignore`), and never paste the key into a writeup.
>
> Some hosted providers ignore `seed`, so runs may vary more than locally; say so in your writeup if you switch.


Or have opencode do it:

```text
Create localagent/config.json in this repository with keys for model, temperature,
seed, step_budget, provider_url, and api_key, matching the values in the lab handout.
If I am using a hosted provider, use the placeholders PASTE-PROVIDER-URL and
PASTE-YOUR-KEY instead of real values, and do not ask me for the key.  Create
nothing else, and tell me the full path of the file.
```

If you are on a hosted provider, open the file yourself at that path and replace the two placeholders with the real URL and key.  Never type the key into the prompt: it would go to the model provider and stay in the session history.

Open the file afterward and make sure the seed and the step budget are really there: a run you cannot reproduce is a number you cannot report.

### Step 1.2: Write the model call function

This function sends the whole message history to the model provider and returns the reply as a string.  It is the only place in the loop that touches the network.

> **Do this.**
> 1. Create `agent.py` in the same folder.
> 2. Write the two functions below at the top.  `load_config` reads `config.json`; `call_model` owns every network call in the loop, so its contract is strict:

```python
import requests
import json
import traceback

def load_config(path="config.json"):
    with open(path) as f:
        return json.load(f)

def call_model(messages, config):
    """Send message history to the model provider and return the assistant reply string."""
    ...
```

POST the full message history to `config["provider_url"]` with temperature and seed from the config.  If `config["api_key"]` is set, send it as a Bearer token.  If the URL ends in `/chat/completions`, use the OpenAI request and reply shape; otherwise use Ollama's.  [RESTful LLM Access]({{ site.baseurl }}/Tutorials/RESTLLMAPI) shows the request and the reply for each.  Set `"stream": False` and a 60-second timeout.  Wrap the call in a handler that prints a located message and the traceback, then re-raises.

> **You should see.**  Calling `call_model([{"role": "user", "content": "Say hello."}], config)` from a Python prompt returns a one-line greeting such as `Hello! How can I help you today?`.


Or have opencode do it:

```text
In localagent/agent.py, write load_config() to read config.json, and call_model()
to POST the full message history to config["provider_url"] and return the model's
reply as a string.  Pass temperature and seed from the config.  If config["api_key"]
is set, send it as a Bearer token.  If the URL ends in /chat/completions, use the
OpenAI request and reply shape; otherwise use Ollama's.  Use requests.  Write no
other functions.
```

Read the result for one thing in particular: where the network call can fail, and what happens when it does.

### Step 1.3: Write the action parser

The parser reads the model's reply and decides what it means: one of two shapes.

```text
Thought: I should use the calculator tool.
Action: calculator(2 + 2)
```

```text
Final Answer: The result is 4.
```

> **Do this.**  Add `parse_response` to `agent.py`.  It returns a three-tuple so the loop can branch on the first element.

```python
import re

def parse_response(text):
    """
    Returns ("action", tool_name, argument) or ("final", None, answer_text).
    Returns ("unknown", None, text) if neither pattern is found.
    """
    ...
```


Or have opencode do it:

```text
In localagent/agent.py, write parse_response(text) that returns the three-tuple
("action", tool_name, argument) when the reply contains an Action line,
("final", None, answer_text) when it contains a Final Answer line, and
("unknown", None, text) when it contains neither.
Change nothing else in the file.
```

Then do the part the agent cannot do for you.  Feed the parser a reply with a missing closing parenthesis, one with the tool name capitalized differently, and one with both an `Action` and a `Final Answer` line, and watch what it does.  Part 3 asks you to classify a `PARSE_FAIL` you have actually seen rather than one you imagined.

### Step 1.4: Write the main agent loop

Each pass asks the model what to do, parses the reply, runs any tool requested, and records the result in the message history.

> **Do this.**  Add `run_agent` to `agent.py`.  `build_system_prompt` does not exist yet; you write it in Part 2.  Implement the five behaviors the top of Part 1 lists: bounded steps, history, the Thought/Action/Final Answer protocol, tool execution with observations appended, and a reported stopping reason.  Print each step, the reply, and each observation, in the shape the smoke test below shows.
>
> The loop must keep going when something goes wrong.  An unknown tool name, a tool that raises an error, and a reply the parser does not recognize each go back to the model as a message that says what happened.  The termination reason is `final_answer` or `budget_exhausted`; Part 3 uses both names.

```python
def run_agent(goal, config, tools):
    """
    Perceive-plan-act loop.
    tools: dict mapping tool_name (str) -> callable
    Returns (final_answer, steps_used, termination_reason)
    """
    ...
```


Or have opencode do it:

```text
In localagent/agent.py, write run_agent(goal, config, tools) as a perceive, plan,
act loop: call the model, parse the reply, run the requested tool, append the
observation to the message history, and repeat until a final answer arrives or
config["step_budget"] is reached.  Assume build_system_prompt exists; do not write it.  Print
each step so the run is readable.
```

Check one thing before you move on: what the function returns when the step budget runs out.  A loop that returns nothing on exhaustion reads as `HALLUCINATION` in Part 3 when it was really `BUDGET_EXHAUSTED`.

### Step 1.5: Run a smoke test

Before you add tools, confirm that the loop terminates.

> **Do this.**
> 1. Add a temporary `build_system_prompt` that returns a short string telling the model to answer with `Final Answer: ...` (you replace it in Part 2).
> 2. Add the block below to the bottom of `agent.py` and run it from the lab folder:
>
> ```bash
> python3 agent.py
> ```

```python
if __name__ == "__main__":
    config = load_config()
    tools = {}  # empty for now
    answer, steps, reason = run_agent("What is the capital of France?", config, tools)
    print(f"\nResult: {answer}")
    print(f"Steps used: {steps} | Reason: {reason}")
```

> **You should see.**

```text
--- Step 1 ---
Model: Thought: I know this from general knowledge.
Final Answer: The capital of France is Paris.

Result: The capital of France is Paris.
Steps used: 1 | Reason: final_answer
```

> **If it fails.**
> - `ConnectionRefusedError: [Errno 111]`: Ollama is not running; run `ollama serve` in a second terminal, then retry.
> - `KeyError: 'message'` in `call_model`: the response shape differs from what the code reads.  Print `response.json()` to inspect it, and make sure `"stream": False` is in your payload.
> - `401 Unauthorized` or `403 Forbidden`: the hosted provider did not accept your key.  Check `api_key` in `config.json`.
> - The model never emits `Action:` or `Final Answer:`: your system prompt does not yet describe the format.  Write `build_system_prompt` in Part 2, then re-run.

Or have opencode do it:

```text
Add a temporary build_system_prompt to localagent/agent.py that tells the model to
answer with "Final Answer: ..." and nothing else.  Add a __main__ block that runs
one goal through run_agent.  Then run python3 agent.py from the localagent folder
and show me the full output.
```

If the output scrolls until the budget stops it, the parser is not recognizing the final answer: a Step 1.3 problem, not a prompt problem.

> **Checkpoint.**  Before moving to Part 2, make sure you can answer:
> 1. What are the four phases of the perceive-plan-act-remember cycle, and which line(s) in your code implement each one?
> 2. What happens in your loop when the model exhausts the step budget; what does the caller receive?
> 3. After a tool runs, the loop appends `{"role": "user", "content": "Observation: ..."}` even though no human typed it.  Why the user role, and what would break if you used `"role": "assistant"` instead?

---

## Part 2: A Persona and Two Tools

Design an agent with a clear job: a campus study-skills coach, a recipe assistant, a workout planner, or a concept of your own (clear it with me first if it touches a sensitive domain).  Write a system prompt with the five elements from class: ROLE, GOAL, TOOLS, FORMAT, GUARDRAILS.

Give the agent **two tools** of your design.  At least one tool must take an argument that the model constructs.  In your writeup, explain how your system prompt advertises each tool to the model, and show one transcript where the model uses each tool correctly.

### Step 2.1: Implement your two tool functions

A tool is an ordinary Python function: the loop calls it with the argument the model wrote and sends the return value back as an observation.

> **Do this.**  Add your two tools and the `TOOLS` registry to `agent.py`.  The pair below is a starting point; replace either one with a tool of your own design.

```python
import math
from datetime import date

def calculator(expression):
    """
    Safely evaluate a math expression and return the result.
    Example: calculator("2 + 2") -> "4"
    """
    # TODO: Replace eval with a safe parser if desired.
    # For now, restrict to digits, basic operators, and the name sqrt.
    allowed = set("0123456789+-*/().% ")
    if not all(c in allowed for c in expression.replace("sqrt", "")):
        return "Error: unsafe characters in expression"
    try:
        result = eval(expression, {"__builtins__": {}}, {"sqrt": math.sqrt})
        return str(result)
    except Exception as e:
        return f"Calculator error: {e}"

def days_until(date_string):
    """
    Return the number of days from today until date_string (YYYY-MM-DD).
    Example: days_until(<the date 30 days from today>) -> "30 days"
    """
    # TODO: Add error handling for malformed date strings
    target = date.fromisoformat(date_string.strip())
    delta = (target - date.today()).days
    return f"{delta} days"

TOOLS = {
    "calculator": calculator,
    "days_until": days_until,
}
```


Or have opencode do it:

```text
In localagent/agent.py, add two tool functions and a TOOLS registry mapping each
name to its function.  Give each a one-line docstring written for a reader, because
the system prompt is built from those docstrings.  Ask me what the two tools should
do before you write them.
```

That last sentence is deliberate: the tools are yours to design, and an agent asked for "two tools" hands you a calculator and a string reverser every time.

### Step 2.2: Write the system prompt with all five elements

The TOOLS section is built from each function's docstring, so the model reads the same description you wrote for a human.  Fill in the placeholders yourself: the persona and the guardrails are what Part 3 measures, so a generated ROLE is a variable you did not set in your own experiment.

> **Do this.**  Replace the temporary `build_system_prompt` from Step 1.5 with one that emits all five elements for your own persona: ROLE, GOAL, TOOLS, FORMAT, GUARDRAILS.  Build the TOOLS section from each function's docstring rather than hard-coding it, and teach the model the Thought/Action/Final Answer shapes from Step 1.3.  ROLE, GOAL, and GUARDRAILS are yours to write.

```python
def build_system_prompt(tools):
    """Return the system prompt string for this agent's tools."""
    ...
```


Or have opencode do it:

```text
Replace build_system_prompt in localagent/agent.py with one that emits all five
elements: ROLE, GOAL, TOOLS, FORMAT, GUARDRAILS.  Build the TOOLS section from the
docstrings in the TOOLS registry rather than hard-coding it.  Leave ROLE and
GUARDRAILS as placeholders for me to fill in.
```

### Step 2.3: Wire everything together and run

> **Do this.**  Replace the `__main__` block with one that passes `TOOLS` and a goal that needs both tools, then run `python3 agent.py`.

```python
if __name__ == "__main__":
    from datetime import date, timedelta
    config = load_config()
    exam = (date.today() + timedelta(days=70)).isoformat()   # always 70 days out, so the counts never go stale
    goal = f"How many days until my final exam on {exam}? Also, if I study 3 hours per day starting today, how many total hours will I have studied by then?"
    answer, steps, reason = run_agent(goal, config, TOOLS)
    print(f"\n=== FINAL ANSWER ===\n{answer}")
    print(f"Steps: {steps} | Termination: {reason}")
```

> **You should see.**  Three steps, two tool calls, and a final answer.  The exam date is computed from today, so the counts are always 70 days and 210 hours; only the date in the transcript changes.

```text
--- Step 1 ---
Model:
Thought: I need to find how many days until the exam date first.
Action: days_until(<exam date>)
Observation: 70 days

--- Step 2 ---
Model:
Thought: Now I calculate total study hours: 70 days * 3 hours/day.
Action: calculator(70 * 3)
Observation: 210

--- Step 3 ---
Model:
Thought: I have both answers now.
Final Answer: Your final exam is in 70 days. Studying 3 hours per day, you will accumulate 210 total study hours by then.

=== FINAL ANSWER ===
Your final exam is in 70 days. Studying 3 hours per day, you will accumulate 210 total study hours by then.
Steps: 3 | Termination: final_answer
```

> **If it fails.**
> - The model calls a tool by the wrong name: the prompt must list the exact name from your `TOOLS` dict.
> - The model emits an Action and a Final Answer together: make FORMAT say "Only one action per response.  Wait for the Observation before continuing."
> - The model ignores the GUARDRAILS: make the guardrail explicit ("If asked about [X], respond only with: 'I can only help with study planning.'"), or add a post-processing filter in Python.

Or have opencode do it:

```text
Replace the __main__ block in localagent/agent.py so that it passes TOOLS and a
goal that requires both tools, then run python3 agent.py and show me the full
step-by-step output.
```

Read the printed steps rather than the final answer: a goal that needs both tools but gets the right answer from one of them is invisible if you only read the last line.

> **Checkpoint.**  Before moving to Part 3, make sure you can answer:
> 1. What are the five elements of a well-formed system prompt?  Where does each appear in your prompt?
> 2. Run your agent on a goal that requires both tools and paste the full transcript into your notes.  Which step used each tool?
> 3. What happens if the model calls a tool that is not in your `TOOLS` dict?  Trace the code path and confirm your loop handles it gracefully.

---

## Part 3: Evaluate It

Build a task set of five goals with known correct outcomes, and run it at fixed temperature and seed.  Report accuracy as a fraction.  Then document one failure mode with a transcript, implement a mitigation, re-run, and **report the accuracy before and after with a sentence explaining why the mitigation worked or did not.**

### Step 3.1: Build your task set

Each task has an ID, a goal, a check function that decides whether an answer is correct, and a note on which tool you expect the agent to use.

> **Do this.**  Create `task_set.py` next to `agent.py` and fill in five tasks.

```python
# task_set.py
import re
from datetime import date, timedelta

TASKS = [
    {
        "id": "T01",
        "goal": f"How many days until {(date.today() + timedelta(days=30)).isoformat()}?",
        # parse the integers; a bare "days" in ans would pass a negative count
        "correct_answer_check": lambda ans: "30" in re.findall(r"-?\d+", ans),
        "notes": "Should use days_until tool"
    },
    {
        "id": "T02",
        "goal": "What is 17 multiplied by 23?",
        # parse the integers, as in T01; a bare substring check passes "3910"
        "correct_answer_check": lambda ans: "391" in re.findall(r"-?\d+", ans),
        "notes": "Should use calculator tool"
    },
    # TODO: Add 3 more tasks:
    # - A task that requires chaining both tools
    # - A task the agent should refuse (off-topic guardrail)
    # - A task where the model might hallucinate without a tool
]
```


Or have opencode do it:

```text
Create localagent/task_set.py with a TASKS list of five entries, each with an id,
a goal, a check function that decides correctness, and the tool you expect to be
used.  Base the goals on the two tools in agent.py.  Show me the checks before you
write the file.
```

Read the check functions closely: a check that merely looks for a substring passes an answer with the right number inside a wrong sentence, and your accuracy then measures the check rather than the agent.

### Step 3.2: Run the evaluation loop

> **Do this.**  Create `evaluate.py` with an `evaluate` function and a `__main__` block that runs it with `python3 evaluate.py`.  It imports `run_agent`, `load_config`, and `TOOLS` from `agent.py` and `TASKS` from `task_set.py`; runs every task through the loop; writes one CSV row per task with the id, goal, answer, steps, reason, and pass/fail; and prints the per-task line and the accuracy fraction the expected output shows.

```python
import csv

def evaluate(tasks, config, tools, output_csv="results.csv"):
    """Run every task, write one CSV row per task, and return (accuracy, results)."""
    ...
```

> **You should see.**  One block per task and an accuracy line, plus a `results.csv` file in the folder.

```text
=== Running T01 ===
  Passed: True | Steps: 2 | Reason: final_answer
=== Running T02 ===
  Passed: True | Steps: 2 | Reason: final_answer

Accuracy: 4/5 = 80.0%
```


Or have opencode do it:

```text
Create localagent/evaluate.py that imports run_agent, load_config, and TOOLS from
agent.py and TASKS from task_set.py, runs every task, and writes id, goal, answer,
passed, and steps to results.csv.  Then run it and show me the file.
```

Confirm the seed from Step 1.1 actually reaches the model call: an evaluation you cannot re-run is a single observation, not a measurement, and Step 3.4 asks you to compare two of them.

### Step 3.3: Capture and annotate a failure transcript

> **Do this.**  For each task that `passed == False`, copy the full printed step-by-step output into your readme and label the failure type.  You need at least one:
> - `PARSE_FAIL`: the model output a malformed Action line
> - `TOOL_MISUSE`: the model called the wrong tool or passed a bad argument
> - `HALLUCINATION`: the model gave a Final Answer that contradicts the Observation
> - `BUDGET_EXHAUSTED`: the loop hit the step limit without converging

If every task passes, add a harder task (a larger number, an ambiguous date, or a two-tool chain) until one fails.  An evaluation that finds nothing has not looked hard enough.


Or have opencode do it, for the copying rather than the judgment:

```text
Read results.csv and list every task where passed is False, with its id and goal.
For each, quote the step-by-step output from the run.  Do not classify the failures.
```

The classification is yours: telling `TOOL_MISUSE` from `HALLUCINATION` means deciding what the model was trying to do, which is the reasoning this part is about.

### Step 3.4: Implement and re-run one mitigation

Change one thing: a prompt edit, a parser hardening, a budget adjustment.  For `PARSE_FAIL`, one valid mitigation is a structured-output technique: Ollama's schema-constrained `format` parameter, [Instructor with Pydantic](https://python.useinstructor.com/integrations/ollama/), or [Outlines](https://github.com/dottxt-ai/outlines).  In your writeup, say whether your technique *enforces* valid output or only *encourages* it.

> **Do this.**  Re-run the full evaluation after the change and record both numbers in your readme:
>
> | Condition | Correct | Total | Accuracy |
> |-----------|---------|-------|----------|
> | Baseline | 4 | 5 | 80% |
> | After mitigation (describe change) | ? | 5 | ?% |

> **If it fails.**
> - All five pass but the agent hallucinated a matching answer: the check is too loose.  For arithmetic, parse the number and compare with `abs(parsed - expected) < 0.01`.
> - Passes at the same seed but fails on new runs: confirm `"seed"` reaches Ollama by printing `config["seed"]` before the loop.
> - `budget_exhausted` appears often: raise `step_budget` temporarily to see the transcript, then diagnose whether the loop gets no Observation, ignores it, or re-calls the same tool.

Or have opencode do it:

```text
I am mitigating [name the failure type] by [name the single change].  Make only
that change in localagent/, then re-run evaluate.py and show me the before and
after accuracy.
```

Keep it to one change: an agent asked to fix a failure will often improve the prompt, harden the parser, and raise the budget in one turn, giving you a better number and no idea which one earned it.

> **Checkpoint.**  Before writing your deliverables, make sure you can answer:
> 1. What is your agent's accuracy on the five-task set, and what kind of failure did you see?
> 2. Describe your mitigation in one sentence.  Did it fix the root cause or just the symptom?
> 3. If you ran the evaluation at a higher temperature, what would you expect to happen to accuracy, and why?

---

## No-code Path

This section is the whole lab for the no-code path.  Its four parts mirror Parts 1, 2, and 3 above; read the matching code Part for the reasoning behind a step.  OpenWebUI runs the loop for you.  Your job is to configure it, force structured output, and audit exported transcripts.

### No-code Part 1: Confirm OpenWebUI reaches your model

> **Do this.**
> 1. If OpenWebUI is not installed yet, follow the optional OpenWebUI section of the [Overview assignment]({{ site.baseurl }}/Assignments/Overview) (Docker or pip), then come back.
> 2. Log in and confirm `llama3.2:latest` appears in the **model selector at the top left** of the chat pane.
> 3. Send a test message ("Say hello in one sentence.") and save the exchange.  It is your Part 1 evidence.
> 4. Confirm you have an **API key**: click your initials (bottom left), then **Settings**, **Account**, **API Keys**.  Create one if you do not, and record it in your notes file.  It authenticates requests to your own server and never leaves your machine.

> **If it fails.**  The model dropdown is empty: OpenWebUI cannot reach Ollama.  On the Docker route, open **Admin Panel**, **Settings**, **Connections** and set the Ollama URL to `http://host.docker.internal:11434` (not `localhost`, which inside the container means the container).  On the pip route, the URL is `http://localhost:11434`, and `ollama serve` must be running.  The Overview's OpenWebUI section has the rest of the troubleshooting.

> **Checkpoint.**  You can (1) log in, (2) see `llama3.2` in the model dropdown, (3) get a chat reply, and (4) state, in one sentence for your writeup, which port is OpenWebUI and which is Ollama, and why a request to each behaves differently.

### No-code Part 2: The persona as a custom Model with two tools

Here the system prompt becomes a **custom Model** and the tools become **Tools** entries that OpenWebUI runs on the server when the model calls them.

**Design the persona first.**  Draft the system prompt in your notes file before you touch the UI.  It must specify ROLE, GOAL, and GUARDRAILS (at least three concrete limits: topics it declines, how it declines them, and an instruction not to reveal the system prompt).  TOOLS and FORMAT live elsewhere here: tool descriptions come from each tool's schema, and Part 3a's JSON Model enforces the format.  Say in your writeup where each of the five elements lives.

> **Do this.**
> 1. **Create the custom Model.**  **Workspace**, **Models**, **+ Create a model**.  Name it after your persona (for example `study-coach`), set the base model to `llama3.2:latest`, and paste your prompt into **System Prompt**.  Under **Advanced Params**, set **temperature** to `0.2` and, if the field exists, a fixed **seed** (for example `42`).  Record every parameter in your config notes.  Save.
> 2. **Probe the guardrails before adding tools.**  In a new chat with your model, try an off-topic question and a request for the system prompt.  Save both exchanges; the rubric asks what each guardrail prevents, with evidence.
> 3. **Attach two tools**, at least one of which takes an argument the model must construct.  The recommended pair:
>    - **A calculator.**  **Workspace**, **Tools**, then import one from OpenWebUI's community library (**Discover a tool**) or use the built-in one if your version ships it.
>    - **Web search.**  This is an admin setting: **Admin Panel**, **Settings**, **Web Search**; enable it and choose a keyless engine such as `duckduckgo`.  The search toggle then appears in the chat input's **+** controls.
>
>    Any two tools of comparable substance are acceptable (a date/time tool, a unit converter, a Wikipedia lookup).
> 4. **Wire the tools to your model.**  Edit your custom model; in its **Tools** section, check the calculator; save.  In a new chat, confirm the tools icon near the chat input shows it (web search has its own toggle).
> 5. **Document each tool's schema** in `tool-config-notes.md`: the name and description exactly as displayed; each parameter's name, type, and description (quote the method signature and docstring); every valve you set and the search engine; and one sentence per tool on what the model sees versus what executes.
> 6. **Test each tool and capture evidence.**  Save three chats: a calculation the model would plausibly get wrong unaided ("What is 847 × 362, and how confident are you?"), with the invocation indicator visible and the constructed argument recorded; a question needing fresh information with web search on, with citations visible; and a control run of the calculation with the tool disabled.

> **Watch out.**  Read a community tool's source in the import preview before you install it: tools run as Python on your server.  Note in your writeup that you did.

> **If it fails.**
> - The tool never fires.  Check, in order: the tool is enabled *for your custom model*; you are chatting with the custom model, not raw `llama3.2`; the description tells the model when to use it (vague descriptions are the top cause; edit, retest, and document the edit); small models call tools intermittently, so retry once and report intermittency honestly in Part 3b.
> - Web search returns nothing.  Confirm the engine is set in admin settings and the toggle is on *in the chat input*.  Keyless engines are rate-limited; wait a minute and retry.

> **Checkpoint.**  You can show one transcript where each tool fired, name the exact argument the model constructed for the calculator, and point to the line in `tool-config-notes.md` that told the model the tool existed.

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

> **Paste into your submission.**  A five-row annotation table, then two or three sentences: what fraction of runs parsed, what the failure looked like verbatim, which technique from the readings (schema-constrained serving, validation-with-retry, grammar-constrained decoding) *guarantees* validity rather than encouraging it, and where your prompt-only approach sits on that spectrum.
>
> | Run | Query | Parsed? | If not, what broke |
> |-----|-------|---------|--------------------|
> | 1 | ... | yes/no | e.g., code fences around the JSON, trailing prose, single quotes |

OpenWebUI's Chat Controls and model Advanced Params also include a **response format** option that requests JSON output from Ollama.  The prompt-only version *encourages* valid JSON; the format parameter *constrains* it.  If you try both, a sentence of comparison belongs in your writeup.

### No-code Part 3b: Five queries through the interface

This is Part 3 run through the UI: a fixed task set, a defined metric, an accuracy fraction, one documented failure, and one mitigation with before and after numbers.

> **Do this.**
> 1. **Build the task set** in `task_set.md`: five queries.  For each, record an ID, the query, the expected correct outcome, and which tool (if any) should fire.  Cover the same cases as the code path: one task needing both tools, one the agent should *refuse*, and one the model would plausibly hallucinate without a tool.
> 2. **Run the protocol.**  Use your tool-enabled persona model at the fixed temperature (and seed, if available) you recorded.  Run each query in a **fresh chat**; memory across tasks would contaminate the evaluation, and your writeup should say why.  Mark each task pass/fail, and record whether the expected tool actually fired (visible in the tool-invocation block of each response).
> 3. **Export all five chats** as JSON into a `transcripts/` folder and complete the table below.  Report **accuracy as a fraction** (for example 4/5).  Classify each failure as `TOOL_MISUSE`, `HALLUCINATION`, `REFUSAL_FAIL` (a guardrail did not hold), or `FORMAT_FAIL`, and paste the full transcript excerpt for at least **one** failure.
> 4. **Mitigate that failure through configuration**: a sharper guardrail, a better tool description, a temperature change, or the JSON response format.  Re-run all five tasks and report before and after accuracy in a two-row table, with a sentence explaining *why* the mitigation worked or did not.  The lever is configuration instead of code, which is the point.
>
> | ID | Query | Expected | Tool expected | Tool fired? | Pass? | Failure type |
> |----|-------|----------|---------------|-------------|-------|--------------|
> | T01 | ... | ... | calculator | yes | yes | - |

> **If it fails.**  Responses are extremely slow: the model and hardware are the same as on the code path, and the UI adds little overhead.  If chats hang, check whether Ollama is swapping (`ollama ps`) and close other memory-heavy applications.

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
