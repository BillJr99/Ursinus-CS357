---
layout: assignment
permalink: /Assignments/LocalAgentOpencode
title: "CS357: Foundations of Artificial Intelligence - Lab: Local Agent, Code Route with OpenCode"

info:
  coursenum: CS357
  purpose: "The optional OpenCode prompts for the code route of the Local Agent lab: one prompt per step, for a student who wants the agent to write the piece and then read what it wrote."
  points: 0
tags:
  - agents
  - prompting
  - local-ai
  - opencode
---

This page holds the optional *Or have opencode do it* prompts from the [code route]({{ site.baseurl }}/Assignments/LocalAgentCode), word for word.  The rubric is identical either way.  Read what opencode wrote against the step before you run it: the code path is graded on your account of why the loop behaves as it does, and an agent cannot supply that for you.

## Part 0: Five Small Steps

Or have opencode do each step, one at a time:

```text
In localagent/part0/, create stepN_<name>.py exactly as shown in Section 4<letter>
(4a through 4e, in Part IIb) of the Running Your Own AI activity.  Do not add features.  Then tell me the one
command to run it and what output means it worked.  Create nothing else.
```

## Part 1: The Loop

### Step 1.1: Create the configuration file

```text
Create localagent/config.json in this repository with keys for model, temperature,
seed, step_budget, provider_url, and api_key, matching the values in the lab handout.
If I am using a hosted provider, use the placeholders PASTE-PROVIDER-URL and
PASTE-YOUR-KEY instead of real values, and do not ask me for the key.  Create
nothing else, and tell me the full path of the file.
```

### Step 1.2: Write the model call function

```text
In localagent/agent.py, write load_config() to read config.json, and call_model()
to POST the full message history to config["provider_url"] and return the model's
reply as a string.  Pass temperature and seed from the config.  If config["api_key"]
is set, send it as a Bearer token.  If the URL ends in /chat/completions, use the
OpenAI request and reply shape; otherwise use Ollama's.  Use requests.  Write no
other functions.
```

### Step 1.3: Write the action parser

```text
In localagent/agent.py, write parse_response(text) that returns the three-tuple
("action", tool_name, argument) when the reply contains an Action line,
("final", None, answer_text) when it contains a Final Answer line, and
("unknown", None, text) when it contains neither.
Change nothing else in the file.
```

### Step 1.4: Write the main agent loop

```text
In localagent/agent.py, write run_agent(goal, config, tools) as a perceive, plan,
act loop: call the model, parse the reply, run the requested tool, append the
observation to the message history, and repeat until a final answer arrives or
config["step_budget"] is reached.  Assume build_system_prompt exists; do not write it.  Print
each step so the run is readable.
```

### Step 1.5: Run a smoke test

```text
Add a temporary build_system_prompt to localagent/agent.py that tells the model to
answer with "Final Answer: ..." and nothing else.  Add a __main__ block that runs
one goal through run_agent.  Then run python3 agent.py from the localagent folder
and show me the full output.
```

## Part 2: Persona, Tools, and Evaluation

### Step 2.1: Implement your two tool functions

```text
In localagent/agent.py, add two tool functions and a TOOLS registry mapping each
name to its function.  Give each a one-line docstring written for a reader, because
the system prompt is built from those docstrings.  Ask me what the two tools should
do before you write them.
```

### Step 2.2: Write the system prompt with all five elements

```text
Replace build_system_prompt in localagent/agent.py with one that emits all five
elements: ROLE, GOAL, TOOLS, FORMAT, GUARDRAILS.  Build the TOOLS section from the
docstrings in the TOOLS registry rather than hard-coding it.  Leave ROLE and
GUARDRAILS as placeholders for me to fill in.
```

### Step 2.3: Wire everything together and run

```text
Replace the __main__ block in localagent/agent.py so that it passes TOOLS and a
goal that requires both tools, then run python3 agent.py and show me the full
step-by-step output.
```

### Step 3.1: Build your task set

```text
Create localagent/task_set.py with a TASKS list of five entries, each with an id,
a goal, a check function that decides correctness, and the tool you expect to be
used.  Base the goals on the two tools in agent.py.  Show me the checks before you
write the file.
```

### Step 3.2: Run the evaluation loop

```text
Create localagent/evaluate.py that imports run_agent, load_config, and TOOLS from
agent.py and TASKS from task_set.py, runs every task, and writes id, goal, answer,
passed, and steps to results.csv.  Then run it and show me the file.
```

### Step 3.3: Capture and annotate a failure transcript

```text
Read results.csv and list every task where passed is False, with its id and goal.
For each, quote the step-by-step output from the run.  Do not classify the failures.
```

### Step 3.4: Implement and re-run one mitigation

```text
I am mitigating [name the failure type] by [name the single change].  Make only
that change in localagent/, then re-run evaluate.py and show me the before and
after accuracy.
```
