---
layout: assignment
permalink: /Assignments/LocalAgentCode
title: "CS357: Foundations of Artificial Intelligence - Lab: Local Agent, Code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The code route through the Local Agent lab: stand up Ollama, then write the perceive-plan-act loop in Python with a config file, an action parser, two tools, and a five-task evaluation. Part 1 is the loop (due September 29); the draft and Part 2 are the persona, the evaluation, and the writeup (due October 6 and October 15)."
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
    - weight: 10
      description: "First Draft (all or nothing)"
      preemerging: No draft is submitted
      beginning: A partial draft is submitted
      progressing: A complete draft is submitted after the due date
      proficient: A complete draft of the persona, the evaluation, and the writeup is submitted on time; a complete attempt earns the 10 points, an incomplete or late draft earns zero
    - weight: 15
      description: "Instruction Design: System Prompt and Persona"
      preemerging: The system prompt is absent or does not constrain behavior
      beginning: The system prompt establishes a role but omits tools, format, or guardrails
      progressing: The system prompt addresses role, goal, tools, format, and guardrails with minor gaps, or the writeup does not cite transcript evidence for each tool
      proficient: The system prompt fully specifies role, goal, tools, format, and guardrails; the writeup quotes each of the five elements, cites the transcript line where the model used each tool correctly, and explains what each guardrail prevents
    - weight: 15
      description: Evaluation and Failure Analysis
      preemerging: No evaluation is provided
      beginning: A few informal trials are described without a protocol
      progressing: A small task set with a defined metric is evaluated, with limited failure analysis
      proficient: A task set of at least five goals is evaluated at fixed temperature and seed; accuracy is reported as a fraction; at least one failure mode is shown with a full transcript excerpt (from terminal logs or exported chat transcripts); a mitigation is implemented (in code or in configuration) for it, and the accuracy delta is reported with a sentence explaining the mechanism
    - weight: 12
      description: Code Quality and Documentation
      preemerging: Code or configuration documentation and structure are absent, or the work departs significantly from accepted practice
      beginning: Code or configuration documentation is limited in ways that reduce the readability and reproducibility of the work
      progressing: Documentation is present but only restates the explicit code or configuration definitions
      proficient: Every non-trivial function has a docstring; all network and parsing operations are wrapped in exception handlers that print a located message (e.g., [lab1:run_agent]) followed by a traceback; model name, temperature, seed, and step budget are read from a JSON config file rather than hardcoded; on the no-code path this row is earned by configuration quality, exported model JSON, documented tool schemas and settings, and setup notes sufficient for another student to reproduce the agent exactly
    - weight: 8
      description: Writeup, Reflection, and Submission
      preemerging: An incomplete submission is provided
      beginning: The program is submitted, but not according to the directions in one or more ways
      progressing: The program is submitted according to the directions with a minor omission, with at least superficial responses to the reflection prompts
      proficient: The program is submitted according to the directions, including a readme writeup describing the solution, a pair programming log with at least two timestamped role swaps and names recorded (if you worked in a pair), and reflection answers that each cite a specific observation from the lab transcript rather than restating the prompt
    - weight: 5
      description: "Using the Draft Feedback"
      preemerging: The final submission does not mention the draft feedback
      beginning: The feedback is named, but the final work does not show the changes it prompted
      progressing: The final work shows some of the feedback applied, with a note naming the changes
      proficient: The final submission names the draft feedback that changed the work and shows the change in the code, configuration, evaluation, or writeup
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

This is the **code route** through the [Local Agent lab]({{ site.baseurl }}/Assignments/LocalAgent}); the setup, self-check, and deliverables are on the main page.  **Part 1** (Part 0 and Part 1) is due September 29, the **first draft** October 6, and **Part 2** (Parts 2 and 3, revised) October 15.

---

## Before You Start

*Code path.*  Python 3 and `requests`.  The course container has it; otherwise use a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install requests
python3 -c "import requests; print('requests ok')"
```

> **If `pip` says `externally-managed-environment`.**  The virtual environment above is the fix; do not use `--break-system-packages`.
> **If `venv` says `ensurepip is not available`.**  Run `sudo apt install python3-venv`, delete the partial folder with `rm -rf .venv`, and start again.

---

## Part 1: The Loop (due September 29)

### Part 0: Five Small Steps

The *Running Your Own AI* activity's *Part IIb: Build It in Five Small Steps* gives you five short programs.  Type each one in, run it, and check it.

> **Do this.**  Create `cs357-work/localagent/part0/`.  Complete each step, run its check, and commit before you move on.  Five steps, five commits.

| Step | File | Run this | You've succeeded when |
|---|---|---|---|
| 1. Prompt | `step1_prompt.py` | `python step1_prompt.py` | One sentence prints, with no `[step1:chat]` error |
| 2. Remember | `step2_remember.py` | Run it with `"My name is Sam."`, then `"What is my name?"`, then delete `history.json` and ask again | The second run answers "Sam"; the run after the delete does not know |
| 3. Iterate | `step3_iterate.py` | Tell it a fact, ask for it back, type `/forget`, ask again | It recalls the fact before `/forget` and not after |
| 4. Skill | `step4_skill.py` plus `.agents/skills/terse-helper/SKILL.md` | Ask any question; then rename the skill folder and ask again | `[skill loaded: True]` and a `Next step:` line appear, then both disappear |
| 5. Command | `step5_command.py` | Ask it to use a command; approve one with `YES`, decline another | The approved command's output appears as `[observation]`; the declined one never runs |

Or have opencode do each step, one at a time:

```text
In localagent/part0/, create stepN_<name>.py exactly as shown in Section 4<letter>
(4a through 4e, in Part IIb) of the Running Your Own AI activity.  Do not add features.  Then tell me the one
command to run it and what output means it worked.  Create nothing else.
```

Read what opencode wrote before you run it, especially Step 5, which runs commands.  Part 0 is not scored; include `part0/` in your ZIP.

### Part 1: The Loop

Implement an agent loop against your local Ollama server.  The loop must:

1. Accept a goal string and a configurable step budget (budget, model name, and temperature live in a JSON config file, not the source).
2. Keep a message history across steps.
3. Prompt the model to respond in Thought/Action/Final Answer format.
4. Parse actions, execute them, and append observations to the history.
5. Stop on a final answer or when the budget runs out, and report which one happened.

Wrap every network and parsing operation in an exception handler that prints a located message (for example, `[lab1:run_agent] {e}`) followed by a traceback.  Never silently swallow an error.

#### Step 1.1: Create the configuration file

Model name, temperature, seed, and step budget live in a config file so the evaluation is reproducible.

> **Do this.**
> 1. Create `cs357-work/localagent/` inside your `cs357-work` repository.
> 2. Create `config.json` there with the contents below.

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

`provider_url` is the model's endpoint; `api_key` is `null` for local Ollama.

> **If your computer cannot run a local model.**  Point `config.json` at a hosted provider; only three lines change:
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
Keep `config.json` out of a public repository and never paste the key into a writeup.  Some providers ignore `seed`; say so if you switch.

Or have opencode do it:

```text
Create localagent/config.json in this repository with keys for model, temperature,
seed, step_budget, provider_url, and api_key, matching the values in the lab handout.
If I am using a hosted provider, use the placeholders PASTE-PROVIDER-URL and
PASTE-YOUR-KEY instead of real values, and do not ask me for the key.  Create
nothing else, and tell me the full path of the file.
```

If you are on a hosted provider, replace the placeholders yourself; never type the key into the prompt.  Check that the seed and step budget are there.

#### Step 1.2: Write the model call function

`call_model` sends the whole message history and returns the reply string.  It is the only place in the loop that touches the network.

> **Do this.**  Create `agent.py` and write the two functions below at the top:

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

POST the history to `config["provider_url"]` with temperature and seed.  If `api_key` is set, send it as a Bearer token.  Match the URL's shape ([RESTful LLM Access]({{ site.baseurl }}/Tutorials/RESTLLMAPI)).  Set `"stream": False` and a 60-second timeout, and wrap the call so a failure prints a located message and the traceback.

Or have opencode do it:

```text
In localagent/agent.py, write load_config() to read config.json, and call_model()
to POST the full message history to config["provider_url"] and return the model's
reply as a string.  Pass temperature and seed from the config.  If config["api_key"]
is set, send it as a Bearer token.  If the URL ends in /chat/completions, use the
OpenAI request and reply shape; otherwise use Ollama's.  Use requests.  Write no
other functions.
```

Read the result for where the network call can fail.

#### Step 1.3: Write the action parser

The parser reads the reply and decides what it means: one of two shapes.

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

Feed the parser a reply with a missing closing parenthesis, a differently capitalized tool name, and both an `Action` and a `Final Answer` line.  Part 3 asks you to classify a `PARSE_FAIL` you have seen.

#### Step 1.4: Write the main agent loop

Each pass asks the model what to do, parses the reply, runs any tool requested, and records the result in the history.

> **Do this.**  Add `run_agent` to `agent.py`.  `build_system_prompt` does not exist yet; you write it in Part 2.  Implement the five behaviors at the top of Part 1 and print each step, reply, and observation.  An unknown tool, a tool that raises, and an unrecognized reply go back to the model as a message saying what happened.  The termination reason is `final_answer` or `budget_exhausted`.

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

Check what the function returns when the budget runs out: a loop that returns nothing reads as `HALLUCINATION` in Part 3 when it was `BUDGET_EXHAUSTED`.

#### Step 1.5: Run a smoke test

> **Do this.**
> 1. Add a temporary `build_system_prompt` that tells the model to answer with `Final Answer: ...` (you replace it in Part 2).
> 2. Add the block below to the bottom of `agent.py` and run it:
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
> - `ConnectionRefusedError: [Errno 111]`: run `ollama serve` in a second terminal.
> - `KeyError: 'message'`: print `response.json()`; make sure `"stream": False` is in the payload.
> - No `Action:` or `Final Answer:`: write `build_system_prompt` in Part 2, then re-run.

Or have opencode do it:

```text
Add a temporary build_system_prompt to localagent/agent.py that tells the model to
answer with "Final Answer: ..." and nothing else.  Add a __main__ block that runs
one goal through run_agent.  Then run python3 agent.py from the localagent folder
and show me the full output.
```

If it scrolls until the budget stops it, the parser is not recognizing the final answer: a Step 1.3 problem.

**Part 1 is due September 29.**  Hand in `part0/`, `agent.py`, and `config.json`.

---

## Part 2: Persona, Tools, and Evaluation (draft October 6, final October 15)

### Part 2: A Persona and Two Tools

Design an agent with a clear job (a study-skills coach, a recipe assistant, a workout planner, or your own).  Write a system prompt with ROLE, GOAL, TOOLS, FORMAT, GUARDRAILS.

Give the agent **two tools** of your design.  At least one must take an argument the model constructs.

#### Step 2.1: Implement your two tool functions

A tool is an ordinary Python function: the loop calls it with the model's argument and sends the return value back as an observation.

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

The tools are yours to design: an agent asked for "two tools" hands you a calculator and a string reverser every time.

#### Step 2.2: Write the system prompt with all five elements

The TOOLS section is built from each function's docstring, so the model reads the description you wrote for a human.  Fill in ROLE and GUARDRAILS yourself.

> **Do this.**  Replace the temporary `build_system_prompt` with one that emits all five elements for your persona.  Build TOOLS from the docstrings, and teach the Thought/Action/Final Answer shapes from Step 1.3.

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

#### Step 2.3: Wire everything together and run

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
> - Wrong tool name: the prompt must list the exact name from `TOOLS`.
> - An Action and a Final Answer together, or a ignored guardrail: make FORMAT and the refusal explicit.

Or have opencode do it:

```text
Replace the __main__ block in localagent/agent.py so that it passes TOOLS and a
goal that requires both tools, then run python3 agent.py and show me the full
step-by-step output.
```

Read the printed steps, not just the final answer: a goal that needs both tools but gets the right answer from one is invisible.

#### Step 2.4: Apply one developer skill

Apply one focused skill from [Matt Pocock's skills](https://github.com/mattpocock/skills) or [Poteto's Noodle skills](https://github.com/poteto/noodle/tree/main/skills) to a small change in your agent.  Record the skill, the change, and how you checked it.

### Part 3: Evaluate It

Build a task set of five goals, run it at fixed temperature and seed, and report accuracy as a fraction.  Then document one failure, mitigate it, re-run, and report the before and after accuracy.

#### Step 3.1: Build your task set

Each task has an ID, a goal, a check function that decides correctness, and a note on the expected tool.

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

Read the check functions closely: a substring check passes an answer with the right number inside a wrong sentence, and your accuracy then measures the check rather than the agent.

#### Step 3.2: Run the evaluation loop

> **Do this.**  Create `evaluate.py` with an `evaluate` function and a `__main__` block.  It imports `run_agent`, `load_config`, and `TOOLS` from `agent.py` and `TASKS` from `task_set.py`, runs every task, writes one CSV row per task, and prints the accuracy fraction.

```python
import csv

def evaluate(tasks, config, tools, output_csv="results.csv"):
    """Run every task, write one CSV row per task, and return (accuracy, results)."""
    ...
```

> **You should see.**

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

Confirm the seed reaches the model call: an evaluation you cannot re-run is a single observation, not a measurement.

#### Step 3.3: Capture and annotate a failure transcript

> **Do this.**  For each task that `passed == False`, copy the full step-by-step output into your readme and label it `PARSE_FAIL`, `TOOL_MISUSE`, `HALLUCINATION`, or `BUDGET_EXHAUSTED`.  If all pass, add a harder task until one fails.

Or have opencode do it, for the copying:

```text
Read results.csv and list every task where passed is False, with its id and goal.
For each, quote the step-by-step output from the run.  Do not classify the failures.
```

The classification is yours: `TOOL_MISUSE` vs `HALLUCINATION` means deciding what the model was trying to do.

#### Step 3.4: Implement and re-run one mitigation

Change one thing: a prompt edit, a parser hardening, a budget adjustment.  For `PARSE_FAIL`, a structured-output technique (Ollama's `format`, [Instructor](https://python.useinstructor.com/integrations/ollama/), [Outlines](https://github.com/dottxt-ai/outlines)) is one valid mitigation.  Say whether it *enforces* or merely *encourages* valid output.

> **Do this.**  Re-run the full evaluation and record both numbers:
>
> | Condition | Correct | Total | Accuracy |
> |-----------|---------|-------|----------|
> | Baseline | 4 | 5 | 80% |
> | After mitigation (describe change) | ? | 5 | ?% |

> **If it fails.**
> - All five pass but the agent hallucinated a matching answer: the check is too loose.  Parse the number and compare with `abs(parsed - expected) < 0.01`.
> - `budget_exhausted` often: raise `step_budget` to see the transcript, then diagnose whether the loop gets no observation, ignores it, or re-calls the same tool.

Or have opencode do it:

```text
I am mitigating [name the failure type] by [name the single change].  Make only
that change in localagent/, then re-run evaluate.py and show me the before and
after accuracy.
```

Keep it to one change: an agent asked to fix a failure will improve the prompt, harden the parser, and raise the budget at once.

**The first draft is due October 6.**  Hand in a complete attempt at the whole lab (`part0/`, `agent.py`, `config.json`, `task_set.py`, `evaluate.py`, `results.csv`, the failure transcript, the readme).  A complete attempt earns 10 points; an incomplete or late draft earns zero.  I return written feedback.

**Part 2 is due October 15.**  Revise the persona, evaluation, and writeup using the draft feedback, and add a note naming the feedback that changed the work.  Then go to the [Self-Check Before You Submit]({{ site.baseurl }}/Assignments/LocalAgent#self-check-before-you-submit) on the main page.
