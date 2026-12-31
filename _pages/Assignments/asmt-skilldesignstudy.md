---
layout: assignment
permalink: /Assignments/SkillDesignStudy
title: "CS357: Skill Design Study"
info:
  coursenum: CS357
  purpose: "Find out whether changing one instruction makes a study plan more useful."
  tilt:
    task: "Run the starter, change one line and test the result on examples you invent."
    criteria: "Show what stayed the same, what changed and which outputs support your conclusion."
  points: 90
  goals:
    - To trace a reusable set of instructions on a specific input
    - To isolate one change and test it on new inputs
    - To explain a limitation using the recorded results
  rubric:
    - weight: 35
      description: "One change and a prediction"
      preemerging: "No change is shown."
      beginning: "Several instructions change at once."
      progressing: "One change is clear but the prediction is too general to test."
      proficient: "Show the original and revised line and predict an observable difference."
    - weight: 20
      description: "Baseline and comparison"
      preemerging: "No run is recorded."
      beginning: "Only one version has a recorded output."
      progressing: "Both runs are present but the input changes between them."
      proficient: "Record both outputs for the supplied input using the same method each time."
    - weight: 30
      description: "Tests you designed"
      preemerging: "No new input is tested."
      beginning: "Only one new input is tested."
      progressing: "Two inputs are tested but a prediction or result is missing."
      proficient: "Test both versions on two new inputs, including one that challenges your change. Compare each prediction with what happened."
    - weight: 15
      description: "Evidence and revision"
      preemerging: "No conclusion is supplied."
      beginning: "The conclusion states a preference without evidence."
      progressing: "The conclusion cites a result but omits a limitation or the revision note."
      proficient: "Use a result to explain where the change helps or fails. Identify a limitation and explain your response to feedback."
tags:
  - skills
  - prompting
---

## August 25 to September 1 | Individual draft, 10 points

A skill is a set of instructions you can reuse. In this exercise you will act as the agent. Use paper or a text editor. You can complete every step without installing software or completing OpenCode Studio.

### Run the starter

Copy the following instructions. Keep this original version for comparison.

```text
Study planner
Use this skill when someone asks for a study plan.
Ask which two tasks they need to finish, how many minutes each takes
and how many minutes they have available.
1. Start with the first task listed.
2. Give it as many minutes as it needs, up to the time available.
3. Give the second task any remaining time, up to the time it needs.
4. Report minutes scheduled and minutes still needed for each task.
```

Try a short example. A student lists reading (10 minutes) and practice problems (20 minutes), with 25 minutes available. Reading gets 10 minutes. That leaves 15 for practice problems. Report 0 minutes left to read and 5 minutes of practice still needed.

Now make your **baseline run**. Plan 30 minutes for outlining an essay (25 minutes) and reviewing vocabulary (15 minutes), in that order. Follow the numbered steps. Record the minutes scheduled and still needed for each task. Check that the time you scheduled adds up to 30.

### Change one line

Change just rule 1. For example, try the shorter task first, keeping the original order for ties. Predict which task will be finished. Run the same 30-minute example again and record what happened.

Submit your baseline, the old and new line, your prediction and the second result. A [complete attempt]({{ site.baseurl }}/Assignments/Draft) earns 10 points. Missing or incomplete drafts earn zero. A prediction can be wrong and still earn full credit.

## September 1 to 8 | Individual revision, 90 points

Invent two new requests with different tasks and time limits. Choose one where you expect your change to help and one that might expose a weakness. For example, what happens if the shorter task is also the less urgent one?

For each request, predict the effect, run both versions and record your results. Copy this row for each test.

| Request and time limit | Prediction | Original plan | Revised plan | What changed? |
|---|---|---|---|---|
| | | | | |

Submit your draft and both new tests in one document. Cite a result that helps you decide which rule to keep. Explain one limitation. I will give written feedback on your draft. Include a short note explaining what you revised and why. The usual ten-day late window does not move the September 8 deadline.
