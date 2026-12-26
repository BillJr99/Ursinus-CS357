---
layout: textbook
permalink: /Projects/Teams
title: 'CS357: Foundations of Artificial Intelligence - Working as a Team'
info:
  coursenum: CS357
  purpose: "To form teams, write a one-page charter, give every task one owner, run the two check-ins and the sprint check, and repair problems early."
  eyebrow: "Project Thread"
  numbering: false
tags:
- teams
- project-thread
---

## Why This Page

Everything your team does together runs through this page. Read it once when your team forms, then use it each milestone.

Your project roles are **Coordinator**, **Builder**, **Evaluator**, and **Scribe**. They rotate at every sprint boundary, so everyone practices every job. The rotation belongs to the charter.

Tuckman (1965) found that teams pass through forming, storming, norming, and performing. Storming is a stage, not a malfunction. Edmondson (1999) found that psychological safety, the belief that you can speak up without punishment, is what lets a team surface problems early.

> **Time budget.** About two hours for the formation block: thirty minutes for the first meeting, an hour to complete and sign the one-page charter, and half an hour to set up the ownership table.  After that, budget about an hour at each of the two check-ins and ten minutes for the sprint check.

## 1. Formation

Fill in the [Team Formation Survey]({{ site.baseurl }}/Assignments/TeamSurvey), which holds all ten questions, the free-times grid, and the six project domains. Ten minutes, confidential to me.

I assign teams of four from it. Order matters:

1. Shared free times first, because a team that cannot meet will not work.
2. Mixed skills second, so the team has the range the project needs.
3. Interests third, as a tiebreaker.

## 2. First Meeting, 30 Minutes, Outside Class

Book it in your overlapping survey windows. One step at a time:

| Minutes | Step |
|---|---|
| 6 | Swap the survey answers you want to share. One person speaks at a time; listeners ask one clarifying question and do not fix anything. |
| 6 | Find two weekly meeting slots that all four of you ticked. Write them in the charter. |
| 8 | Each person tells one worst past team story, and the rule that would have prevented it. Those rules become charter lines. |
| 8 | Fill in the rest of the charter blanks below. |
| 2 | Sign the charter. |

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

The signature line holds all four typed names. See the [course schedule]({{ site.baseurl }}/) for the *Signed Team Charter (Forming) Due* date, and for when you revisit it. You re-read the charter at each check-in below, and file a signed revision at the midpoint.

## 4. Ownership Table

Kept in your team repository, as `OWNERS.md` or as issues. A sprint starts with it and ends with it.

| Task | Owner | Reviewer (not the owner) | Due | Link to result | State |
|---|---|---|---|---|---|
| | | | | | |

No task without one name. "Everyone" is no owner.

## 5. Check-Ins

There are two check-ins. Each carries **3 points**, assessed within Final Project and Project Thread Milestones. Two things are due at each.

**A team progress report, half a page, signed by all members.** Signing a report you know is rosy is the small version of every engineering-ethics case study you will ever read.

```text
Check-In N, team name
Shipped since the last milestone:
Next:
Current risks:
Prompt (a):
Prompt (b):
Prompt (c):
Signed by:
```

The prompts change with the stage your team is in:

- **Check-In 1:** (a) Name one place where two members' working styles or standards differed, and what ground rule you set or reset. (b) Which charter norm has been hardest to keep, and what will you change? (c) Name one thing a teammate did that made it safer to speak up.
- **Check-In 2:** (a) List who has held each role so far, and where the team has quietly specialized. (b) Where is effort unbalanced, and what is the rebalancing plan for the sprints? (c) What shorthand or rhythm should be codified in the charter revision?

**Your private part, five minutes, individual, in Canvas.** Write what you finished, with a link, and one thing each teammate did, with evidence.

At Check-In 2 and at the Sprint Check, also rate yourself and each teammate from 1 to 5 on five points, adapted from CATME: contributing to the team's work, interacting with teammates, keeping the team on track, expecting quality, and having relevant knowledge and skills. Any 1 or 2 needs one sentence of evidence.

Three promises govern how I use the private part. Only I read it. I never quote it back. It is never averaged into anyone's grade; it informs the individual-contribution component of your project grade. You earn points for handing it in, never for the numbers.

## 6. When Something Is Wrong

Work the ladder in order. Nobody is adjusted on ratings alone.

1. Raise it inside the team, using the charter's own line.
2. Short talk with me, both sides heard.
3. A written repair plan: what, by when, at least one week.
4. If it is not met, I adjust that person's own project grade. This step needs step 3 first.

Bands, as a percent of that person's team-project grade:

| Did their agreed part | Grade |
|---|---|
| Fully | 100 |
| Mostly | 90 |
| Little | 75 |
| Almost none | 50 or less |

Illness and accommodations are handled separately and privately. Teammates' grades do not suffer for work a silent member owed, if they raised it early.

## 7. Sprint Check

One combined check, **ten minutes at the start of class**, for all teams, after the Thanksgiving break. No slides.

1. I pick one member of your team at random, and that person has **90 seconds** to show one thing running. Direction B teams show one cited finding instead. Every member should be ready to show it, whoever built it, and I may ask about a piece that person did not build.
2. Your **Coordinator** says what is next and what is blocking you. Write those same two lines into that week's team note.

Before the check, every member's latest standup in the team note includes an **evidence line**: the "Since last time I" line, with a link to the commit, issue, or document that shows the work. The check also carries the private part described under the check-ins above, submitted by each member in Canvas.

I mark each team **shown** or **not yet**, based on the running piece alone. The evidence lines and the private part are expected of every member, but they do not change the mark. The check carries **3 points**, all or nothing: shown earns all 3, not yet earns none. A not yet can be shown at the next class meeting, and then earns the points. What you show can be small; one piece that runs end to end is enough, but a slide about what you plan to build is not. For example:

- **Direction A.** The monolith baseline answers one evaluation task end to end and prints a score on your drafted evaluation set.
- **Direction B.** One cited finding from your evidence folder and one failure-mode candidate, with its source and the framework step it belongs to.
- **Direction C.** The core feature runs on one real input and one test passes in CI on that feature.

## 8. Close

Each person names what they did and one thing to do differently, with links. Put it in the final submission.

## Where the Detail Lives

- [Project Thread]({{ site.baseurl }}/Projects/PBLThread): the semester map, the playbook, and the sprint boundaries.
- [Structured Peer Review]({{ site.baseurl }}/Tutorials/PeerReview): SQR cards for reviewing other teams' artifacts, and the protocol for receiving one.
- [Coordinating a Team Project]({{ site.baseurl }}/Tutorials/ProjectCoordination): GANTT-style timeline, pre-mortem, standup, decision log, retrospective.
