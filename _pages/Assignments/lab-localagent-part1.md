---
layout: assignment
permalink: /Assignments/LocalAgentPart1
title: "CS357: Foundations of Artificial Intelligence - Lab: Local Agent, Part 1: The Loop"

info:
  coursenum: CS357
  purpose: "To get a working perceive-plan-act loop running against a model on your own machine, before you add a persona, tools, or an evaluation."
  tilt:
    task: "Run the five small steps of Part 0, then build the perceive-plan-act loop with a config file and a step budget, and show it completing three distinct goals."
    criteria: "I assess a correct, step-budgeted agent loop. The rubric below spells out the row."
  points: 35
  goals:
    - To run a perceive-plan-act loop with a step budget against a model on your own machine, and to show it completing three distinct goals
  rubric:
    - weight: 95
      description: Agent Loop Implementation
      preemerging: The agent (Python loop or configured OpenWebUI agent) fails to run because of major issues, or the program or agent configuration does not run at all
      beginning: The agent runs but fails on the test goals because of one or more minor issues
      progressing: The agent runs correctly on the test goals but would fail in a general case because of a minor issue, such as fragile action parsing, a missing step budget, or (on the no-code path) undocumented tool invocations
      proficient: A correct agent loop runs the test goals, enforces a step budget, parses actions without crashing on malformed output, and can reasonably be expected to handle the general case; a screenshot or terminal log shows successful completion of at least three distinct goals with the step count and final answer printed; on the no-code path this row is earned on equal terms by a correctly configured agent that completes at least three distinct goals with each tool invocation documented from the exported chat transcripts

    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
tags:
  - agents
  - local-ai

---
This is the first hand-in of the [Local Agent lab]({{ site.baseurl }}/Assignments/LocalAgent). The steps, the setup, and the choice between the code and no-code paths are on that page; this page only says what to hand in and how to check it. The first draft and the final are separate hand-ins, and the [course schedule]({{ site.baseurl }}/) lists the date of each one.

## What to Hand In

Submit one ZIP with the files for your path.

| File or artifact | What it shows |
|------------------|---------------|
| `part0/step1_prompt.py` through `part0/step5_command.py` and the `terse-helper` skill (code path) | The five pieces, each run and checked on its own |
| `agent.py` with `run_agent` and `config.json` (code path) | The loop with a step budget and a located error handler |
| Exported model JSON for your minimal custom Model (no-code path) | The configured agent |
| Terminal log or exported transcripts of three completed goals | Step count and final answer (code), or the three exported chats (no-code; tool invocations appear from Part 2) |

## Self-Check Before You Submit

On the no-code path, read "log" as "exported chat transcript" and "code" as "configuration".

- [ ] The path I took (code or no-code) is named at the top of my submission.
- [ ] The agent completes **at least three distinct goals**, with the step count and final answer visible in a log, or the three chats visible in exported transcripts.
- [ ] A step budget is enforced, and I have seen it fire (code path).
- [ ] Action parsing survives a malformed response rather than crashing (code path).
- [ ] Model name, temperature, seed, and step budget live in a **config file**, not in the source; on the no-code path, the model is exported as JSON and every non-default setting is documented.
- [ ] Network and parsing operations have located exception handlers, e.g. `[lab1:run_agent]`, printing a traceback (code path).
