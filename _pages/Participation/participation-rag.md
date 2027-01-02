---
layout: assignment
permalink: /Participation/RAG
title: "CS357: Foundations of Artificial Intelligence - Retrieval-Augmented Generation Discussion Board"

info:
  coursenum: CS357
  points: 10
  purpose: "To come to the RAG session with one claim about what retrieval adds over a model's own memory, and one chunking or retrieval choice you would test on a corpus of your own."
  submission: "Post a first response of 150 to 250 words before class on the RAG day, and one reply to a classmate by the start of the next class meeting."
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
      preemerging: "No connection to chunking, embeddings, retrieval or grounding."
      beginning: "A gesture at retrieval with no specific corpus, chunk or query named."
      progressing: "Names a chunking or retrieval choice and ties it to the claim, but the consequence is unclear."
      proficient: "Names the exact choice, states what it would change in the student's own RAG corpus, and says what it would cost or risk."
    - weight: 20
      description: "Question or test"
      preemerging: "No question, or a recall question the paper answers directly."
      beginning: "An open question, but generic enough to ask of any RAG paper."
      progressing: "A real question or proposed test tied to the reading, without a way to resolve it."
      proficient: "A sharp question or a runnable test that names what would settle it, tied to a retrieval result we built in the lab."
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
      proficient: "First post before class on the board day and reply by the start of the next class meeting."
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

**Part 2: A question or test tied to this course.** Connect the claim to our chunk, embed, retrieve and ground pipeline. Ask a real question or propose a small test: for example, choose one corpus of your own, name the chunking rule you would try first, and say how you would tell whether retrieval or generation caused a wrong answer.

## Posting and Replying

Your first post is 150 to 250 words and is due before class on the day we meet about the RAG knowledge base. Then reply to one classmate by the start of the next class meeting. A good reply adds evidence, a counter-example or a better question. "I agree" is not a reply.

Plan 20 to 40 minutes of work after the reading. Share only what you are comfortable sharing with classmates.

## How It Is Graded

Worth 10 points, scored on a 100-point scale: claim and evidence 30, connection to the course 25, question or test 20, reply to a classmate 20, submitted on time 5. The full four-level rubric is on this page in the course site.
