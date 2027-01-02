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
  points: 100
  goals:
    - To save a reusable skill and compare two versions in the course workbench
    - To isolate one change and test it on new inputs
    - To explain a limitation using the recorded results
  rubric:
    - weight: 30
      description: "One change and a prediction"
      preemerging: "No change is shown."
      beginning: "Several instructions change at once."
      progressing: "One change is clear but the prediction is too general to test."
      proficient: "Show the original and revised line and predict an observable difference."
    - weight: 17
      description: "Baseline and comparison"
      preemerging: "No runs or documented fallback are submitted."
      beginning: "Only one version has saved results."
      progressing: "Both versions have results, but a run is missing or the model or input differs between versions."
      proficient: "Save both SKILL.md files and four outputs from the same workbench model on two matched inputs. If the tool fails, document the failure and supply the corresponding paper traces."
    - weight: 25.5
      description: "Tests you designed"
      preemerging: "No new input is tested."
      beginning: "Only one new input is tested."
      progressing: "Two inputs are tested but a prediction or result is missing."
      proficient: "Test both versions on two new inputs, including one that challenges your change. Compare each prediction with what happened."
    - weight: 12.5
      description: "Evidence and revision"
      preemerging: "No conclusion is supplied."
      beginning: "The conclusion states a preference without evidence."
      progressing: "The conclusion cites a result but omits a limitation or the revision note."
      proficient: "Use a result to explain where the change helps or fails. Identify a limitation and explain your response to feedback."
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
  first_draft:
    description: "A complete paper attempt at the study planner change, scored 1 to 3 in each category. I return written feedback; use it in the revision."
    rubric:
      - description: "Baseline run"
        one: "No baseline is recorded."
        two: "A baseline is recorded but the minutes do not add up or a task is missing."
        three: "The baseline records both tasks with minutes scheduled and still needed, and they add up to the time available."
      - description: "One change"
        one: "No change is shown, or several lines differ."
        two: "One line differs, but the old and the new version are not both shown."
        three: "The original and revised rule 1 are both shown, and only one line differs."
      - description: "Prediction"
        one: "No prediction is recorded."
        two: "A prediction is recorded after the second run, or it is too general to test."
        three: "A prediction about which task finishes is recorded before the second run."
      - description: "Second result"
        one: "No second run is recorded."
        two: "A second run is recorded but the result is incomplete or not compared with the prediction."
        three: "The second run is recorded and compared with the prediction, whether the prediction was right or wrong."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
tags:
  - skills
  - prompting
---

## August 25 to September 1 | Individual draft, 15 points

A skill is a set of instructions you can reuse. For the draft, act as the agent using paper or a text editor. For the revision, use the workbench from September 1. You need no programming or OpenCode Studio lab experience.

**Time budget.** Allow 20 minutes for the paper draft. After the workbench lesson, allow 15 minutes to save and check the files, 30 minutes for four runs and 15 minutes to compare the results.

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

Submit your baseline, the old and new line, your prediction and the second result. The first draft rubric below scores each part 1 to 3, for 15 points. A prediction can be wrong and still earn full credit.

## September 1 to 8 | Individual revision, 100 points

### Save both versions

1. Open your `cs357-work` folder in the editor you used in **Your AI Workbench**, Step 8. In the container this folder is `/workspace`. Create a folder named `study` and two folders inside it named `original` and `revised`.
2. In `original`, create a plain text file called `SKILL.md`. Copy the four header lines below, then paste the entire starter from “Study planner” through rule 4 beneath them. Save the file.

```text
---
name: study-planner
description: Make a study plan for two tasks with a time limit.
---
```

3. Copy the file to `revised/SKILL.md`. Change only rule 1 as you did for the draft. Save it. Open both files side by side and check that only one line differs.

### Run four tests in OpenCode

Invent two new requests, A and B. Give each request two task names, the minutes each needs and the total minutes available. Choose one case where you expect the change to help and one that might expose a weakness. Record your predictions before running either version.

1. Open OpenCode in `cs357-work` as you did in Step 8.3. Pick the same model you used in class and record its name. Select **Plan** so you can read the response without asking the agent to change files.
2. Start a fresh conversation. Copy this request, replacing the bracketed text with your input A.

   > Read `study/original/SKILL.md`. Quote rule 1 so I can check which version you read. Follow the file’s instructions for this request. [Paste input A here.] Show minutes scheduled and minutes still needed for each task. Do not change any files.

3. Check the quoted rule against the file. If the agent cannot read it, paste the file contents into a fresh conversation with the same request. Save the request and complete response in `study/A-original.txt`, including any arithmetic mistakes.
4. In another fresh conversation, use the identical input A and change only the path to `study/revised/SKILL.md`. Save the request and response in `study/A-revised.txt`.
5. Repeat both runs with input B. Save `study/B-original.txt` and `study/B-revised.txt`. Keep the same model and start a new conversation for each run.

**If the workbench fails**, record the step, the error and what you tried. Keep any successful runs. Trace only the missing runs on paper with the same files and inputs, label them as paper traces and include them for the same credit. An unexpected answer is a result to analyze, not a tool failure.

### Submit your evidence

Submit both versions of `SKILL.md` in their labeled folders, the four saved results and your comparison. You can put the files in one archive or copy them into a single document with the filenames as headings. Include the model name or your failure note. For each input, compare the time allocations with your prediction. Cite one output that helped you decide which rule to keep and identify one limitation.

I will give written feedback on your draft. Include a short note explaining what you revised and why. The usual ten-day late window does not move the September 8 deadline.
