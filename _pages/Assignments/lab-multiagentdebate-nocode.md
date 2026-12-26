---
layout: assignment
permalink: /Assignments/MultiAgentDebateNocode
title: "CS357: Foundations of Artificial Intelligence - Lab: Multi-Agent Patterns, No-code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The no-code route through the Multi-Agent Patterns lab: run the critique-and-refine loop, the debate, and the consensus pipeline as Open WebUI presets, moving text between chats and keeping the record in a spreadsheet, then change one setting in each pattern and record what changed."
  goals:
    - To run a critique-and-refine loop, a multi-agent debate, and a sample, cluster, and synthesize consensus pipeline, and read what each one does round by round
    - To change one setting in each pattern and say what changed in its output
    - To try each pattern once on a task of your own and decide whether it beat a single call for what it cost in model calls
  readings:
    - rtitle: "Critique, Consensus, and the LLM Judge: One Loop, Three Uses"
      rlink: "Activities/liascript-critiqueconsensusjudge.md"
      liapage: true
    - rtitle: "Orchestration and Multi-Agent Patterns"
      rlink: "Activities/liascript-orchestrationworkshop.md"
      liapage: true
    - rtitle: "Measuring Multi-Agent Patterns (optional: calibration, reward hacking, the judge loop, the shootout, and the threshold sweep)"
      rlink: "../Tutorials/MultiAgentMeasurement"
    - rtitle: "The Local Agent Stack"
      rlink: "../Tutorials/AgentStack"

tags:
  - multi-agent
  - agents
  - evaluation

---

# Lab: Multi-Agent Patterns, No-code Route

This is the **no-code route** through the [Multi-Agent Patterns lab]({{ site.baseurl }}/Assignments/MultiAgentDebate): you run the same three patterns as Open WebUI presets, move text between chats, and keep the record in a spreadsheet.  The purpose, the route choice, the shared [Before You Start]({{ site.baseurl }}/Assignments/MultiAgentDebate#before-you-start) and its `config.json`, the troubleshooting table, the deliverables, the self-check, and the rubric are on the main page.  The code behind each pattern is on the [code route page]({{ site.baseurl }}/Assignments/MultiAgentDebateCode).  Work through the Parts below in order.

> **Time budget.** Plan on roughly an hour and a half for each Part plus an hour for the readme, from the main page.  Add up to half an hour for the Open WebUI install and your first presets.

---

## Before You Start

**No-code path.**  Open Open WebUI, confirm `llama3.2` is in the model list, and send it one message.  Start a spreadsheet with one tab per Part.

On the no-code path you are the loop.  Every reply you paste is one model call, and every call gets a row in your spreadsheet.  To make a preset in Open WebUI, choose **Workspace**, **Models**, **+ Create a model**.  Use `llama3.2` as the base model, and put the prompt (if there is one) in **System Prompt**.  Set temperature and seed under **Advanced Params**.  If your version has no seed field, say so in your readme.

---

## Part A: Critique and Refine (30 points)

One call writes, a second call checks the draft against a written rubric, and a loop hands the second call's complaints back to the first.  Three rules keep the loop honest.  The critic runs at temperature 0 with a fixed seed, so the same draft gets the same verdict every time.  A critic reply that is not valid JSON **fails closed**: the loop treats it as "revise" and logs it, so it never accepts something it could not read.  When the round budget runs out, the loop returns the last draft with the outstanding critique attached, so whoever called it knows it did not finish.

`generate_draft` and `critique_draft` below are complete, so read them first.  You write the loop that connects them.  Here is what it does:

```text
loop(task):
    draft = nothing, critique = nothing
    for each round, up to the round budget:
        draft = generate(task, draft, critique)    # the first round writes; later rounds revise
        critique = critic(draft)
        if the verdict is accept:
            return the draft, marked accepted
    return the last draft with its outstanding critique, marked budget exhausted
```

The budget is what guarantees the loop ends.  A critic can keep finding issues forever, and every round costs two model calls.

The `generate_draft` and `critique_draft` functions and the loop code are on the [code route page]({{ site.baseurl }}/Assignments/MultiAgentDebateCode); on this route you run the same loop by hand below.

### Practice

**No-code path.**  Make three presets.  The Generator and Reviser have no system prompt.  Their instructions travel in the message you paste, exactly as in the code.

| Preset | System Prompt | Temperature | Seed |
|---|---|---|---|
| Generator | (none) | 0.8 | (none) |
| Reviser | (none) | 0.3 | (none) |
| Critic | the text below | 0 | 42 |

The Critic's system prompt is the one `critique_draft` builds from `rubric.json`:

```text
You are a strict quality critic. Evaluate the draft against every criterion below. Return ONLY valid JSON in this exact format, with no additional text:
{"verdict": "accept" or "revise", "issues": ["issue 1", "issue 2", ...]}

Use 'accept' only if ALL criteria are fully met. Use 'revise' if ANY criterion is not met. List every unmet criterion as a separate issue string.

CRITERIA:
- C1 (Purpose): The docstring contains a one-sentence summary of what the function does, not how it does it.
- C2 (Parameters): Every parameter is listed with its name, type, and a brief description.
- C3 (Return value): The return value's type and meaning are explicitly described. If the function returns None, this is stated.
- C4 (Example): At least one usage example is provided in a doctest-compatible format (>>> function_call()).

ACCEPT THRESHOLD: All four criteria must be met for a verdict of 'accept'.
```

> **Do this.**
> 1. In a Generator chat, send: `Generate a draft for the following task:` followed by a blank line and the `merge_sorted_lists` task: write a Python docstring for a function called `merge_sorted_lists` that takes two sorted lists of integers and returns a single sorted list.
> 2. In a fresh Critic chat, send `DRAFT TO EVALUATE:`, a blank line, and the draft.
> 3. If the verdict is "revise", open a fresh Reviser chat and send the message below, with a blank line between its parts, then take the new draft back to step 2:
>
>    ```text
>    Here is the task:
>    <task>
>    Here is your previous draft:
>    <draft>
>    Here is the critique you must address:
>    <the critic's JSON>
>    Please revise the draft to address every issue listed. Return only the revised draft, no commentary.
>    ```
>
> 4. Stop at "accept" or after five rounds, whichever comes first.  A Critic reply that is not valid JSON counts as "revise".  Write it down.
> 5. Log one row per round in the spreadsheet: `round`, `verdict`, `issues`, `valid JSON?`, `calls so far`.

### Try It

Pick one task of your own with criteria a reader can check by looking at the result: an email to a professor, a lab report abstract, a commit message, a set of instructions for a club event, or a piece of your team's project.

> **Do this.**
> 1. Copy `rubric.json` to `rubric_mytask.json` and rewrite the four descriptors for your task.  Keep the ids C1 to C4 and the `accept_threshold` line.  (No-code: make a second Critic preset with your criteria.)
> 2. Code path: in `run_a.py`, set `TASK` to your task and `RUBRIC_FILE` to `"rubric_mytask.json"`, then run `python3 run_a.py | tee tryit_a.txt`.   No-code: send your task to a Generator chat once and keep that draft as the single call, then run the Practice loop on the same task.
> 3. Read the two drafts against your own rubric and write one sentence in your readme: did the loop help, and what did it cost in model calls?  The single call is one model call; the loop is two per round.

---

## Part B: Debate (25 points)

Ask three copies of the same model "A backpack costs 10 dollars more than a water bottle.  Together they cost 30 dollars.  What does the water bottle cost?" and you may get two that say 15 and one that says 10.  (The answer is 10, since 10 + 20 = 30.)  Now show each one what the other two wrote and ask again.  Does the odd one out fix its arithmetic, does it talk the others into its answer, or does nobody move?

Round one is independent: each agent answers alone.  Later rounds are peer-informed: each agent reads the *other* agents' previous responses and may revise or hold its position.  Every response must end with an `ANSWER:` line, and the code reads the answer from that line only.  When the line is missing, the code prints a located warning and records no answer instead of guessing.  The final round is combined two ways: **majority vote**, which counts the answers, and a **judge agent**, which is one more model call that reads every agent's reasoning and picks the best-supported answer, even if only one agent gave it.

### Practice

**No-code path.**  Make two presets, Debater R1 (temperature 0.7) and Debater R2 (temperature 0.4), with no system prompt and **no seed**, so three chats on the same preset can give different answers.  Make a third, Debate Judge, with temperature 0 and seed 42.

> **Do this.**
> 1. Round 1: open three Debater R1 chats (agents 0, 1, and 2) and send each the same message:
>
>    ```text
>    Question: A backpack costs 10 dollars more than a water bottle. Together they cost 30 dollars. What does the water bottle cost?
>
>    Think through this carefully and provide your answer. End your response with a line in exactly this format:
>    ANSWER: <your answer here>
>    ```
>
> 2. Round 2: open three Debater R2 chats.  Send each agent the message below, filled in with the *other two* agents' numbers and their full round-1 responses (agent 0 sees agents 1 and 2, agent 1 sees 0 and 2, and so on):
>
>    ```text
>    Question: A backpack costs 10 dollars more than a water bottle. Together they cost 30 dollars. What does the water bottle cost?
>
>    Here are the answers from the other agents in the previous round:
>
>    Agent <id> said:
>    <that agent's full response>
>    Agent <id> said:
>    <that agent's full response>
>
>    Review their reasoning. You may revise your answer if you find their arguments convincing, or maintain your position with a rebuttal. End your response with a line in exactly this format:
>    ANSWER: <your answer here>
>    ```
>
> 3. Take the majority vote of the round-2 answers by hand.  Then open a Debate Judge chat and send this, with each agent's full round-2 response filled in:
>
>    ```text
>    Question: A backpack costs 10 dollars more than a water bottle. Together they cost 30 dollars. What does the water bottle cost?
>
>    Several agents debated this question. Here is each agent's final response:
>
>    Agent 0 (ANSWER: <its answer>):
>    <its full response>
>    (and the same for agents 1 and 2)
>
>    You are the judge. Do not count votes. Choose the answer that is best supported by correct reasoning, even if only one agent gave it. Explain your choice in one or two sentences, then end with a line in exactly this format:
>    ANSWER: <the answer you choose>
>    ```
>
> 4. Log one row per response in the spreadsheet: `agent`, `round`, `ANSWER`, `changed from round 1?`.  A response with no `ANSWER:` line gets "no answer", not your best guess.

### Try It

Pick one question of your own with a short answer you can check: a calculation from another course, a scheduling puzzle, a factual question you can look up, or a decision your team has to make between named options.

> **Do this.**
> 1. Code path: set `QUESTION` in `run_b.py` to your question and run `python3 run_b.py | tee tryit_b.txt`.  No-code: send your question to one Debater R1 chat as the single call, then run the Practice debate on it.
> 2. Check the answers yourself and write one sentence in your readme: did the debate help, and what did it cost in model calls?

**Predict:** in a debate where two agents answer `15` and one answers `10` with correct working, which answer will `majority_vote` return, and which do you expect `judge_aggregate` to return?

---

## Part C: Consensus (25 points)

Ask the model "What makes a great study group, and what are the biggest pitfalls to avoid?" six times and you get six different paragraphs.  No two match word for word, so the vote from Part B has nothing to count.  Yet several of them clearly say the same thing in different words.

**Stochastic consensus** handles this.  At a temperature above zero, the model is a sampler: each call draws one answer from many plausible ones.  An **embedding** model turns each draft into a list of numbers, so that drafts with similar meaning get nearby lists.  We normalize those vectors to length 1 and group them by **cosine distance** (1 minus the cosine similarity).  Two drafts whose distance is under `distance_threshold` can share a group.  The size of each group is its **support count**.  A low-temperature **synthesizer** then gets one representative draft per group with its support count, never all six drafts.  It writes one answer that follows the majority, and when the split is close, it says so in one line.  That is six sampling calls and one synthesis call, seven in all.

> **Watch out.** Sampling helps only when the drafts' mistakes scatter.  If every draft shares the same bias, they land in one big group and look exactly like a strong consensus.

### Practice

**No-code path.**  Make two presets: Sampler (temperature 0.8, no system prompt, **no seed**) and Synthesizer (temperature 0.1, seed 100).  The Synthesizer's system prompt is the one `synthesize` builds:

```text
You are a synthesizer. You receive several response clusters from independent samples. Each cluster is labeled with its support count. Your job:
1. Follow the majority position on any factual conflicts.
2. If there is a close disagreement (majority < 60% of samples), disclose it in one sentence at the end.
3. Produce a single coherent, well-written response. Do not just concatenate the clusters.
```

> **Do this.**
> 1. Send the study-group question to six fresh Sampler chats.  Paste each answer into the spreadsheet: `sample`, `first sentence`, `cluster`, `why`.
> 2. Read all six and give each one a cluster letter: drafts that take the same position share a letter.  In `why`, write the position in a few words.
> 3. For each cluster, pick the draft that best represents it, and count its support.
> 4. Open a Synthesizer chat and send `Question:` with the question, then `Clusters:` and one block per cluster, largest first.  Use the code's format: `[Cluster A, support=3/6 (50%)]` followed by the representative draft, with a line holding only `---` between blocks.  If the largest cluster has under 60% of the samples, add the line `NOTE: There is a close disagreement among the samples. Disclose it.` to the end of your message.

### Try It

Pick one open-ended question of your own, one with several reasonable answers: how to structure a project timeline, what to include in a lab safety briefing, which features a club website needs, or a design question your team is weighing.

> **Do this.**
> 1. Code path: set `QUESTION` in `run_c.py` to your question and run `python3 run_c.py | tee tryit_c.txt`.  No-code: one Sampler chat is the single call.  Then run the Practice pipeline on your question.
> 2. Read the single answer and the synthesis side by side, and write one sentence in your readme: did consensus help, and what did it cost in model calls?

Then go on to the [Self-Check Before You Submit]({{ site.baseurl }}/Assignments/MultiAgentDebate#self-check-before-you-submit) on the main page.
