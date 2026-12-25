---
layout: textbook
permalink: /Projects/Teams
title: 'CS357: Foundations of Artificial Intelligence - Working as a Team'
info:
  coursenum: CS357
  purpose: "To form teams, write a one-page charter, give every task one owner, check in privately at each sprint, and repair problems early."
  eyebrow: "Project Thread"
  numbering: false
tags:
- teams
- project-thread
---

## Why This Page

Everything your team does together runs through this page. Read it once when your team forms, then use it each sprint. It replaces the separate charter, coordination, and check-in pages, which now link here.

Your project roles are **Coordinator**, **Builder**, **Evaluator**, and **Scribe**. They rotate at every sprint boundary, so everyone practices every job. The rotation belongs to the charter.

Tuckman (1965) found that teams pass through forming, storming, norming, and performing. Storming is a stage, not a malfunction. Edmondson (1999) found that psychological safety, the belief that you can speak up without punishment, is what lets a team surface problems early. Two or three sentences of theory, one source each, and then the work.

## 1. Formation

Fill in the [Team Formation Survey]({{ site.baseurl }}/Assignments/TeamSurvey). Ten questions, ten minutes, confidential to the instructor. The free-times grid is a set of windows to tick, not prose.

I assign teams of four from it. Order matters:

1. Shared free times first, because a team that cannot meet will not work.
2. Mixed skills second, so the team has the range the project needs.
3. Interests third, as a tiebreaker.

## 2. First Meeting, 30 Minutes, Outside Class

Book it in your overlapping survey windows. One step at a time:

| Minutes | Step |
|---|---|
| 10 | Swap the survey answers you want to share. One person speaks at a time; listeners ask one clarifying question and do not fix anything. |
| 8 | Find two weekly meeting slots that all four of you ticked. Write them in the charter. |
| 8 | Each person tells one worst past team story, and the rule that would have prevented it. Those rules become charter lines. |
| 4 | Sign the charter. |

## 3. Charter, One Page

Fill in the blanks. Every line must be checkable, so a stranger could tell whether you are keeping it.

| Line | Your answer |
|---|---|
| Two weekly meeting slots | |
| Reply time on the team channel | |
| How work is handed over | |
| What counts as done, and who checks it | |
| What a teammate does when late (tells the team 24 hours before, names the new date) | |
| What the team does when somebody goes silent (steps with days) | |
| How a tie is broken | |

Two examples of the standard. Write "if you will miss a deadline, say so in the channel at least 24 hours out", not "communicate well". Write "meetings have twenty minutes of open discussion, then twenty minutes of solo work", not "be respectful".

The signature line holds all four typed names. The charter is due with the proposal, and your team revisits it at the midpoint.

## 4. Ownership Table

Kept in your team repository, as `OWNERS.md` or as issues. A sprint starts with it and ends with it.

| Task | Owner | Reviewer (not the owner) | Due | Link to result | State |
|---|---|---|---|---|---|
| | | | | | |

No task without one name. "Everyone" is no owner.

## 5. Private Check-In, End of Each Sprint

Five minutes, individual, in Canvas. Three parts:

1. What you finished, with a link.
2. One thing each teammate did, with evidence.
3. A rating from 1 to 5 for yourself and each teammate on: did what they owned, kept the team informed, checked others' work, is on time.

Any rating of 1 or 2 needs one sentence of evidence. Confidential to the instructor. You earn points for handing it in, never for the numbers.

## 6. When Something Is Wrong

Work the ladder in order. Nobody is adjusted on ratings alone.

1. Raise it inside the team, using the charter's own line.
2. Short talk with the instructor, both sides heard.
3. A written repair plan: what, by when, at least one week.
4. If it is not met, the instructor adjusts that person's own project grade.

Bands for the individual adjustment: met 100 percent, partly 90, little 75, almost none 50 or less. Repository evidence and a talk come first, and a person can show missing work that was not their fault. Illness and accommodations are handled apart. Teammates' grades do not suffer for work a silent member owed, if they raised it early.

## 7. Sprint Check, Five Minutes Per Team

The instructor picks who explains a piece, and also picks one that the person did not build. Marked shown or not yet. A not yet can be shown at the next class meeting.

Before the check, your latest standup in the team note carries an evidence line: what you shipped since last time, with a link to the commit, issue, or document.

## 8. Close

Each person names what they did and one thing to do differently, with links. Put it in the final submission.

## Where the Detail Lives

- [Project Thread]({{ site.baseurl }}/Projects/PBLThread): the semester map, the playbook, and the sprint boundaries.
- [Structured Peer Review]({{ site.baseurl }}/Tutorials/PeerReview): SQR cards for reviewing other teams' artifacts, and the protocol for receiving one.
- [Coordinating a Team Project]({{ site.baseurl }}/Tutorials/ProjectCoordination): GANTT-style timeline, pre-mortem, standup, decision log, retrospective.
