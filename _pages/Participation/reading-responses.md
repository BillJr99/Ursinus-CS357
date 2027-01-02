---
layout: assignment
permalink: /Participation/ReadingResponses
title: "CS357: Foundations of Artificial Intelligence - Reading Responses and Discussion Prompts"

info:
  purpose: "Connect the reading to a system you have tried and bring a question to the class discussion."
  coursenum: CS357
  goals:
    - To engage each reading or result actively before class, connecting it to systems you run yourself
    - To arrive at discussion days and student-led Reading Group sessions ready to contribute
    - To give presenters an engaged audience and earn participation as a member of it
tags:
  - resource
  - exercises

---

You cannot debug an agent you have only read about, and you cannot discuss a paper you have only skimmed.  A reading response is a short note that follows three moves, which you write *before* a discussion day or a classmate's Reading Group session.  It means you arrive with something to say, and the conversation starts from real engagement instead of a cold open.  The three moves are the skeleton, not the length: a graded board post written from them runs 150 to 250 words.  This page explains how to write one and gives a bank of reading-linked prompts for each unit.

> **Time budget.** About two to three hours across the term: fifteen to twenty minutes for each of the eight marked responses.

## Purpose

Reading responses do two things.  They make you an active reader (turning a passive skim into a takeaway, a question, and a connection) and they make you a good audience, which is half of what a seminar-style discussion needs.  When a classmate leads a Reading Group session, their session is only as good as the room; your response is how you hold up your end, and it is part of your participation grade.

## Before You Start

Keep the three moves in that order; they are the skeleton, not the length.  A graded board post written from them runs 150 to 250 words, enough to carry the example and the evidence.  A response is not an essay, but it is also not three bare sentences: it is evidence that you arrived with something to say.

**When they are due:** the syllabus schedule marks eight sessions with a graded discussion board and its due date, and the timing is load-bearing: several sessions start from the positions people staked out beforehand, so a post made afterwards cannot do its job.

**Where they are graded:** eight sessions carry a graded discussion board worth 10 points, marked on the schedule.  Your first post on that board is the response described below; the reply to a classmate is due by 11:59 PM the same day, and it also earns participation.

**What earns credit:** engagement rather than agreement, and specificity rather than length.  A response that says "I did not follow the argument on page 40, and here is where I lost it" is worth more than one that summarizes the whole chapter competently.

> **The most useful thing you can bring is a stuck point.**  Something you tried on your own machine that did not behave, or a claim in the reading you do not believe.  Both are better class discussions than a well-organized summary, and both are easier to write.

---

## How to Write a Reading Response

Keep the three moves in order. They are the skeleton of a longer post, posted to the discussion board before the marked session.  A strong response has three moves:

1.  **One takeaway.**  The single most important claim or result, in your own words, not a summary of the whole thing.
2.  **One question.**  A real question the reading raised for you: something you doubt, something unresolved, or something you would test.
3.  **One connection to your own system.**  The priority in this course is to tie the reading to something you run or could run yourself.  Does this change how you would configure your local model, chunk your retrieval-augmented generation (RAG) corpus, scope a Model Context Protocol (MCP) server's permissions, or evaluate an agent's output?  The goal of the course is fluency operating your own AI stack, and reading responses are where reading becomes that fluency.

> **Example (constructed for this page).**  "The key claim is that a chunk split mid-thought can retrieve well and still answer poorly.  Does that hold when each chunk also carries its section heading?  My RAG corpus splits on paragraphs, so I would add the heading to each chunk and rerun my golden questions to see whether the pass rate moves."

## Reading Responses for Student-Led Reading Group Sessions

When a classmate leads a [Reading Group]({{ site.baseurl }}/Assignments/ReadingGroup) discussion, the audience has a defined job, and doing it earns participation.  Post on the leader's thread in the board of that week when there is one; otherwise post a brief response to the presenter's source (or, if it is circulated same-day, come with one real question ready).  During the session, engage: build on the presenter's framing, offer a counter-view, or connect their source to something we have built.  Leading a session is graded separately, with a 10-point base grade plus an early-slot extra-credit bonus; being a strong audience member is ordinary, expected participation, and it is what makes the student-led sessions worth holding.

## Reading-Linked Prompts, by Unit

Use these when a discussion board post is due, or any time you want to prepare a unit actively.  Each ties the reading to a system you operate.

### The Agent Loop and Local Models

- After setting up a local model, write what changed in your mental model of "using AI" once the model was running on your own machine, with no network.  What became possible, and what became your responsibility?
- Name one task you would trust a local 7B model with and one you would not, and say what the difference is.

### Prompting, Sampling, and Generation

- Change one sampling parameter (temperature or top-p) on a prompt you care about and report what shifted.  What does the change tell you about why the model is not a database?
- Write a system prompt that makes a local model refuse a task it should refuse.  What did you have to say, and how brittle is it?

### Tokens, Embeddings, and RAG

- Chunk a small corpus two different ways and describe how retrieval quality changed.  Which failure did each chunking cause?
- Find one query where your RAG pipeline retrieved the right passage but the model still answered wrongly.  Whose fault was it (retrieval or generation) and how do you know?

### Memory, Tools, and MCP

- For a tool or MCP server you wired up, write the smallest set of permissions it actually needs.  What is the blast radius if its token leaks?
- Describe one thing your agent got wrong because its context window was full of the wrong things.  What would you evict?

### Multi-Agent Orchestration and Evaluation

- Run the same task through a single agent and through a critique-and-refine pair.  Where did the second design help, and where did it just cost tokens?
- Write one rubric criterion precise enough that an LLM-as-judge and a human would grade it the same way.  Why is that hard?

### Responsibility, Bias, Privacy, and Environmental Impact

- For a reading on bias, governance, or environmental cost, name one design choice *you* would make differently in a system you deploy, and what it would cost you.
- Take a claim from the reading and steelman the strongest objection to it, anchored in something concrete: a dataset, a benchmark, or a deployment you know.

## See also

- [Reading Group Discussion Leader]({{ site.baseurl }}/Assignments/ReadingGroup): leading a session, and the audience's role.

---

## Self-Check

- [ ] Posted **before** the session, not after.
- [ ] It engages one specific thing: a claim, a passage, a result, rather than the reading as a whole.
- [ ] It says what I think, including where I disagree or did not follow.
- [ ] It gives the class something to start from: a question, a position, or a stuck point.
- [ ] It is short.  Fifteen to twenty minutes of work, not an essay.
