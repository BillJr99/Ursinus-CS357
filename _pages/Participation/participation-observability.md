---
layout: assignment
permalink: /Participation/Observability
title: "CS357: Foundations of Artificial Intelligence - Observability and Handoff Discussion Board"

info:
  coursenum: CS357
  points: 10
  purpose: "To come to the observability session with one claim about why novel failures need more than a dashboard, and one thing you would log in a long-running agent of your own."
  submission: "Post a first response of 150 to 250 words before class on the observability day, and one reply to a classmate by the start of the next class meeting."
  goals:
    - To read an observability account actively and take a position on monitoring versus understanding
    - To connect the reading to the traces, handoff protocols and durable session files of the session
    - To practice grounding a claim in a named part of a source
  rubric:
    - weight: 30
      description: "Claim and evidence"
      preemerging: "No claim, or the post only summarizes the post."
      beginning: "A claim is present but vague, or the place in the source it rests on is missing."
      progressing: "A clear claim with the part of the post it rests on, but the link between them is thin."
      proficient: "One precise claim in the student's own words, resting on a named part of the post, with a sentence that says why that part supports it."
    - weight: 25
      description: "Connection to the course"
      preemerging: "No connection to a trace, log, span or handoff file."
      beginning: "A gesture at logging with no specific field, identifier or handoff artifact named."
      progressing: "Names a trace or handoff element and ties it to the claim, but the consequence is unclear."
      proficient: "Names the exact field or artifact, states what it would change in the student's own agent, and says what it would cost or risk."
    - weight: 20
      description: "Question or test"
      preemerging: "No question, or a recall question the post answers directly."
      beginning: "An open question, but generic enough to ask of any observability essay."
      progressing: "A real question or proposed test tied to the reading, without a way to resolve it."
      proficient: "A sharp question or a runnable test that names what would settle it, tied to a trace or handoff we built in the session."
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
  - observability
---

## The Source

Charity Majors (2020), "Observability is a Many-Splendored Thing." Read the whole post. https://charity.wtf/2020/03/03/observability-is-a-many-splendored-thing/

## The Prompt

Write one post that does both parts below.

**Part 1: A claim in your own words.** Make one claim about why dashboards and known alerts fail on a novel failure, and point to the place in Majors's account it rests on: her argument about high-cardinality exploration, a sentence or an example. Say why that part supports your claim.

**Part 2: A question or test tied to this course.** Connect the claim to the traces and handoff protocols of our session. Ask a real question or propose a small test: for example, what would you log in a long-running agent so that, after a run loses the thread, you can find the exact step where it went wrong?

## Posting and Replying

Your first post is 150 to 250 words and is due before class on the day we meet about observability, traceability and handoff protocols. Then reply to one classmate by the start of the next class meeting. A good reply adds evidence, a counter-example or a better question. "I agree" is not a reply.

Plan 20 to 40 minutes of work after the reading. Share only what you are comfortable sharing with classmates.

## How It Is Graded

Worth 10 points, scored on a 100-point scale: claim and evidence 30, connection to the course 25, question or test 20, reply to a classmate 20, submitted on time 5. The full four-level rubric is on this page in the course site.
