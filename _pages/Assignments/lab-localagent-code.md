---
layout: assignment
permalink: /Assignments/LocalAgentCode
title: "CS357: Foundations of Artificial Intelligence - Lab: Local Agent, Code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The code route through the Local Agent lab: stand up Ollama, then write the perceive-plan-act loop in Python with a config file, an action parser, two tools, and a five-task evaluation."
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

# Lab: Local Agent, Code Route

This is the **code route** through the [Local Agent lab]({{ site.baseurl }}/Assignments/LocalAgent): you write a Python perceive-plan-act loop against Ollama, with a config file, an action parser, two tools, and a five-task evaluation.  The purpose, the route choice, the shared setup and health check, the self-check, the deliverables, and the rubric are on the main page.  Do Part 0 first, then work through Parts 1 to 3 below.

> **Time budget.** Plan on the 45-60 minutes for Part 0 plus the 3-4 hours for Parts 1-3, and the 1 hour for the writeup, learning log, and packaging, from the main page.  Add up to half an hour for the virtual environment and the `requests` install.  That install is the step that can eat time: if `pip` refuses with `externally-managed-environment`, the virtual environment below is the fix.

---

## Before You Start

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

Then go on to the [Self-Check Before You Submit]({{ site.baseurl }}/Assignments/LocalAgent#self-check-before-you-submit) on the main page.
