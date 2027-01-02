---
layout: assignment
permalink: /Participation/EvaluatingOutputs
title: "CS357: Foundations of Artificial Intelligence - Evaluating Agent Outputs Discussion Board"

info:
  coursenum: CS357
  points: 10
  purpose: "To come to the evaluation session with one claim about why an automatic score can still miss what a human would catch, and one test you could run on an output of your own."
  submission: "Post a first response of 150 to 250 words before class on the evaluating-outputs day, and one reply to a classmate by 11:59 PM the same day."
  goals:
    - To read an evaluation method actively and take a position on its limits
    - To connect the reading to the hallucination and judge work of the session
    - To practice naming the place in a source that supports a claim
  rubric:
    - weight: 30
      description: "Claim and evidence"
      preemerging: "No claim, or the post only summarizes the paper."
      beginning: "A claim is present but vague, or the place in the source it rests on is missing."
      progressing: "A clear claim with the part of the paper it rests on, but the link between them is thin."
      proficient: "One precise claim in the student's own words, resting on a named part of the paper, with a sentence that says why that part supports it."
    - weight: 25
      description: "Connection to the course"
      preemerging: "No connection to the course beyond naming a topic."
      beginning: "Names a course topic, but not a specific mechanism, artifact or decision."
      progressing: "Names the mechanism and connects it to the claim, but not to the student's own setup."
      proficient: "Names the exact mechanism, states what it changes in the student's own setup, and gives the cost or risk."
    - weight: 20
      description: "Question or test"
      preemerging: "The board question is not answered, or the answer is a one-line generality."
      beginning: "An answer is present but lacks a concrete example, prompt, corpus, trace or number."
      progressing: "A concrete answer with a specific example, and some tie to the reading or the course."
      proficient: "A specific, well-evidenced answer that sharpens the claim from Part 1 and could be acted on."
    - weight: 20
      description: "Reply to a classmate"
      preemerging: "No reply, or only agreement."
      beginning: "A reply that responds, but adds no evidence, counter-example or better question."
      progressing: "A reply that adds evidence, a counter-example or a better question, but does not engage the classmate's claim directly."
      proficient: "A reply that takes up the classmate's claim by name, adds a specific piece of evidence, a counter-example or a better question, and stays civil."
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "First post before class on the board day and reply by 11:59 PM that day."
tags:
  - discussion
  - participation
  - evaluation
---

## The Source

Yang Liu, Dan Iter, Yichong Xu, Shuohang Wang, Ruochen Xu and Chenguang Zhu (2023), "G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment," arXiv:2303.16634. Read the abstract, the introduction, and the section that turns a rubric into evaluation criteria and scores. https://arxiv.org/abs/2303.16634

## The Prompt

Write one post that does both parts below.

**Part 1: A claim in your own words.** Make one claim about why a strong LLM judge can still disagree with a human reader, and point to the place in G-Eval it rests on: a section, a formula or one of their findings. Say why that part supports your claim.

**Part 2: Bring three prompts where a model gave you a confidently wrong answer.** Read them against the claim from Part 1: for each, say which evaluation cue in G-Eval would have flagged it, and which one a human still has to confirm.

## Posting and Replying

Your first post is 150 to 250 words and is due before class on the day we meet about hallucinations and evaluating outputs. Then reply to one classmate by 11:59 PM the same day, after class. A good reply adds evidence, a counter-example or a better question. "I agree" is not a reply.

Plan 20 to 40 minutes of work after the reading. Share only what you are comfortable sharing with classmates.

## How It Is Graded

Worth 10 points, scored on a 100-point scale: claim and evidence 30, connection to the course 25, question or test 20, reply to a classmate 20, submitted on time 5. The full rubric is on the course page for this board.
