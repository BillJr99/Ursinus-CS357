---
layout: assignment
permalink: /Participation/RAG
title: "CS357: Foundations of Artificial Intelligence - Retrieval-Augmented Generation Discussion Board"

info:
  coursenum: CS357
  points: 10
  purpose: "To come to the RAG session with one claim about what retrieval adds over a model's own memory, and one chunking or retrieval choice you would test on a corpus of your own."
  submission: "Post a first response of 150 to 250 words before class on the RAG day, and one reply to a classmate by 11:59 PM the same day."
  goals:
    - To read the original RAG paper actively and take a position on what retrieval buys
    - To connect the reading to the chunk, embed, retrieve and ground pipeline built in the lab
    - To practice grounding a claim in a named part of a source
  rubric:
    - weight: 30
      description: "Claim and evidence"
      preemerging: "No claim, or the post only summarizes the paper."
      beginning: "A claim is present but vague, or the place in the source it rests on is missing."
      progressing: "A clear claim with the section it rests on, but the link between them is thin."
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
  - rag
---

## The Source

Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal et al. (2020), "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks," NeurIPS 2020, arXiv:2005.11401. Read Sections 1 and 2, the introduction and the methods. https://arxiv.org/abs/2005.11401

## The Prompt

Write one post that does both parts below.

**Part 1: A claim in your own words.** Make one claim about what retrieval adds that a model's parametric memory cannot supply, and point to the place in the paper it rests on: a section, a table or one of their comparisons. Say why that part supports your claim.

**Part 2: Connect RAG to a corpus of your own.** Use the claim from Part 1 to pick one chunking or retrieval choice for that corpus, and say how you would tell whether retrieval or generation caused a wrong answer.

## Posting and Replying

Your first post is 150 to 250 words and is due before class on the day we meet about the RAG knowledge base. Then reply to one classmate by 11:59 PM the same day, after class. A good reply adds evidence, a counter-example or a better question. "I agree" is not a reply.

Plan 20 to 40 minutes of work after the reading. Share only what you are comfortable sharing with classmates.

## How It Is Graded

Worth 10 points, scored on a 100-point scale: claim and evidence 30, connection to the course 25, question or test 20, reply to a classmate 20, submitted on time 5. The full rubric is on the course page for this board.
