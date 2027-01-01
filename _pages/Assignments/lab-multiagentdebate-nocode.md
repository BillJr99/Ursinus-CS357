---
layout: assignment
permalink: /Assignments/MultiAgentDebateNocode
title: "CS357: Foundations of Artificial Intelligence - Lab: Multi-Agent Patterns, No-code Route"

info:
  coursenum: CS357
  points: 90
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
      rlink: "../Tutorials/AgentDebugging"

tags:
  - multi-agent
  - agents
  - evaluation

---

This is the **no-code route** of the [Multi-Agent Patterns lab]({{ site.baseurl }}/Assignments/MultiAgentDebate).  The hand-ins, the workbench, the patterns, the practice inputs, the settings to change, the Try It tasks, the troubleshooting table, the deliverables, and the rubric are on the main page.  Here you run the same three patterns as Open WebUI presets, move text between chats, and keep the record in a spreadsheet.  You write every prompt yourself.

**Plan first.**  Before you start, put a short plan in your readme: the presets you will make, the columns each tab needs, and how you will tell when a loop has finished.

---

## Setup

Open Open WebUI, confirm `llama3.2` is in the model list, and send it one message.  Start a spreadsheet with one tab per Part.

You are the loop.  Every reply you paste is one model call, and every call gets a row in your spreadsheet.  To make a preset, choose **Workspace**, **Models**, **+ Create a model**.  Use `llama3.2` as the base model, put the prompt (if there is one) in **System Prompt**, and set temperature and seed under **Advanced Params**.  If your version has no seed field, say so in your readme.

---

## Part A: Critique and Refine

Make three presets.  You write the Critic's system prompt from the `rubric.json` criteria on the main page, and it must return only JSON with a `verdict` of `accept` or `revise` and a list of `issues`.  The Generator and Reviser have no system prompt, so their instructions travel in the messages you write.

| Preset | System prompt | Temperature | Seed |
|---|---|---|---|
| Generator | none | 0.8 | none |
| Reviser | none | 0.3 | none |
| Critic | yours | 0 | 42 |

Run the loop on the Part A practice task from the main page, with a fresh chat for every call.  A Reviser message carries the task, the previous draft, and the critic's JSON.  Stop at "accept" or after five rounds.  A Critic reply that is not valid JSON counts as "revise": write it down.  Log one row per round:

| Column | Holds |
|---|---|
| `round` | the round number |
| `verdict` | accept or revise |
| `issues` | the critic's issues |
| `valid JSON?` | yes or no |
| `calls so far` | your running count of model calls |

---

## Part B: Debate

Make Debater R1 (temperature 0.7) and Debater R2 (temperature 0.4), each with no system prompt and **no seed**, so three chats on one preset can differ.  Make Debate Judge at temperature 0 with seed 42.

| Preset | Temperature | Seed |
|---|---|---|
| Debater R1 | 0.7 | none |
| Debater R2 | 0.4 | none |
| Debate Judge | 0 | 42 |

Write three messages: the round-1 question, the round-2 message that shows an agent the *other* agents' full round-1 responses, and the judge message.  Every reply must end with an `ANSWER:` line, and the judge must weigh the reasoning and not count votes.  Run three agents for two rounds on the Part B practice question, take the majority vote by hand, and then run the judge.  Log one row per response:

| Column | Holds |
|---|---|
| `agent` | 0, 1, or 2 |
| `round` | 1 or 2 |
| `ANSWER` | the answer, or "no answer" if the line is missing |
| `changed from round 1?` | yes or no |

A response with no `ANSWER:` line gets "no answer", never your best guess.

---

## Part C: Consensus

Make two presets: Sampler (temperature 0.8, no system prompt, **no seed**) and Synthesizer (temperature 0.1, seed 100).  You write the Synthesizer's system prompt.  It must follow the majority position and disclose a close disagreement, under 60% support for the largest group, in one sentence.

Send the Part C practice question to six fresh Sampler chats.  Log one row per sample:

| Column | Holds |
|---|---|
| `sample` | 1 to 6 |
| `first sentence` | the draft's first sentence |
| `cluster` | a letter, shared by drafts that take the same position |
| `why` | the position, in a few words |

Choose a representative draft for each cluster by a rule you can state in one sentence, and state it in your readme.  Then send the Synthesizer the question and one block per cluster, largest first, each labeled with its support count, such as `[Cluster A, support=3/6 (50%)]`.  Add a line asking for the disclosure when the largest cluster has under 60% of the samples.

---

## Common Errors

- A Critic that writes prose around its JSON: its system prompt, and the words "ONLY valid JSON". Add them, and restart the chat.
- Identical debaters: a seed left on a Debater preset. Clear the seed field and start fresh chats.
- A Synthesizer that lists the clusters one after another: its system prompt, and what you ask it to produce. Ask for one answer that names where the clusters agree and differ.

Stuck?  Reread the matching deck on the main page, then come to office hours.

Then go on to the [Self-Check Before You Submit]({{ site.baseurl }}/Assignments/MultiAgentDebate#self-check-before-you-submit) on the main page.
