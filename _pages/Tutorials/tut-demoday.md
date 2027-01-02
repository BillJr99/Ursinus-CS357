---
layout: textbook
permalink: /Tutorials/DemoDay
redirect_from:
  - /Tutorials/PeerReview
title: 'CS357: Foundations of Artificial Intelligence - Structured Peer Review and Demo Day'
info:
  coursenum: CS357
  purpose: "To run structured SQR peer reviews and private team check-ins across the Project Thread, and to present your finished system at Demo Day and in mock technical interviews."
  eyebrow: "Tutorial"
  numbering: false
tags:
- demo-day
- peer-review
- final-project
- communication
---

## About This Tutorial

Review happens *before* the grade, and presenting happens *beyond* the course.  This guide combines the two communication rituals that anchor the [Project Thread]({{ site.baseurl }}/Projects/PBLThread): **SQR peer review and private check-ins** (used at the Stakeholder Brief exchange, Proposal critique, and Gallery Walk) and **Demo Day and mock technical interviews** (assessed within the Final Project's Product dimension and class participation).
{: .tb-lede}

---

## Part I: Structured Peer Review (SQR Cards and Check-Ins)

### The 15-Minute In-Class SQR Protocol

1. **Silent read (2 min):** Read the other team's artifact without discussing it first.
2. **Write one SQR card (5 min):**
   - **Strength (S):** One concrete thing that works, *with evidence* (point to the sentence, section, or choice and say what it accomplishes; never generic praise).
   - **Question (Q):** One *genuine* question you actually do not know the answer to (not criticism disguised as a question).
   - **Risk (R):** One specific way the work could fail or mislead, *paired with a suggested mitigation* (no risk without an exit).
3. **Exchange and discuss (5 min):** Restate the other team's feedback before responding to it.
4. **Log changes (3 min):** Record *who, what, and by when*, triaging each card into **fix before submission**, **disclose in the report**, or **defer to future work**.

### Private Intra-Group Check-Ins

At Check-In 1, Check-In 2, and the Sprint Check (see [Working as a Team]({{ site.baseurl }}/Projects/Teams#5-check-ins)), each member submits a private, CATME-informed check-in to the instructor only covering five behavioral dimensions: **Contribution**, **Reliability**, **Communication**, **One appreciation**, and **One request** (always behaviors and artifacts, never personality traits).  Private check-ins inform the individual-contribution grade, but they never replace talking to your team directly.

### Receiving Feedback Well (Repair Moves)

When feedback stings, use four moves: **Name it** (*"That stings a little; give me a second. It's also fair"*), **Own your part**, **Restate the other side** before rebutting (separating a real risk from an infeasible mitigation), and **Propose a next step** with an owner.  Thank the reviewer before triaging, and critique the artifact while receiving as one team.

<!-- run: id=cs357-tut-peerreview-practice-viz viz=env -->
```python
review = {"observation": "The draft omits an empty-input test.", "question": "What should empty input return?", "request": "Add a test for that result."}
for part in ("observation", "question", "request"):
    print(review[part])
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-peerreview-practice-viz) <!-- code-viz link -->

---

## Part II: Demo Day and Mock Technical Interviews

Guests (community partners, alumni, faculty, and industry visitors) are invited as available; your grade never depends on who attends.

### Five Moves to Rehearse Before Demo Day

1. **The 90-second opener:** State the stakeholder problem in plain language, what your system does, what *working* means, and one sentence on what *you* personally built (no jargon).
2. **The three-sentence architecture:** Walk one request end to end in plain words (or, for audit teams, state the failure modes, evidence trail, and proposed rules), then name where your piece lives.
3. **Volunteer one limitation:** Disclose one known failure mode or finding with its transcript or citation evidence before anyone has to pull it out of you.
4. **The honest redirect:** For questions you cannot answer, say *"I don't know, but here's how I'd find out."*  Speak to your own work in the first person, and answer for the team on parts teammates built.
5. **Two questions back:** Treat Demo Day as a two-way conversation; ask guests about their work and how their teams use or refuse AI tools.

### Mock Technical Interview (Cross-Team Rehearsal)

In the *Final Integration and Demo Rehearsal* studio, pair **across teams** for 10-minute rounds (no slides; whiteboard/paper allowed, repo closed), then swap roles and give one SQR card:

- Walk one request through your architecture, naming each agent and handoff.
- Why this topology over a monolith, and what did the baseline comparison show?
- Tell one real failure story: how you caught it, what the transcript showed, and what changed.
- Where does your system say *"I don't know,"* and how do you test that it actually does?
- *(Audit teams)* Which finding would the operator dispute most, and what is your evidence?
- *(Open-source teams)* A stranger files an issue saying your quickstart fails.  What do you do?


### Final Integration and Demo Rehearsal

The Final Integration and Demo Rehearsal session is a rehearsal, not a work session.  The rehearsal rule: if your system does not run end to end at the start of class, that is the thing to fix, before anything else on the backlog.  Skip the gallery walk in this second session and run the stand-up, triage, and release readiness checklist from the [Project Studio deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-projectstudio.md) in order, then repeat Exercise 3, the 90-second explainability story, until every teammate can deliver it solo.

---

### Release Readiness Checklist

Before demo day, every team verifies each item and the Evaluator signs off on it. The project roles (Coordinator, Builder, Evaluator, Scribe) are defined in the [Project Studio deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-projectstudio.md).  "Yes" requires evidence (a number, a transcript, a test run), not belief alone.

| Item | Check | Evidence Required |
|------|-------|-------------------|
| 1. The end-to-end happy path runs from a fresh start in under 3 minutes | Yes / No | Time it, with a teammate watching the clock |
| 2. The evaluation table (harness, metrics, monolith baseline comparison) is current and in the repository | Yes / No | Link to the file in the repository; confirm the date on the most recent run |
| 3. The governance document's sections 3 through 7 match what the system actually does today | Yes / No | Read sections 3-7 aloud and check each claim against the current system |
| 4. One failure case is rehearsed and its disclosure is worded | Yes / No | The Scribe can read the disclosure wording from the triage table |
| 5. Every teammate can deliver the 90-second explainability story solo | Yes / No | Each teammate delivers it once to the rest of the team before leaving today |
| 6. Reproducibility: seeds fixed, model versions pinned and listed, setup steps tested by the teammate who did not write them | Yes / No | The teammate who did not write the README has successfully set up the system from scratch |

The Evaluator signs off only when all six items are Yes with evidence.  A partial checklist is not done.

### Examples of Acceptable Evidence

| Item | Acceptable evidence | Not acceptable |
|------|---------------------|----------------|
| 1. Happy path in under 3 minutes | "Fresh clone to answer: 2 min 41 s, timed by Sam on the Scribe's laptop." | "It runs pretty fast." |
| 2. Evaluation table current | A link to `eval_results.md` in the repository, with the date of the last run (and the commit that produced it). | A table that lives only in a slide, or one last run in October. |
| 3. Governance document matches the system | "Read sections 3 to 7 aloud; section 5 said the system logs prompts, so we checked the log file and it does." | "We wrote it carefully." |
| 4. One failure rehearsed, disclosure worded | The disclosure sentence in the triage table, and the input that triggers the failure, which the team showed once. | A failure the team can describe but cannot reproduce. |
| 5. Everyone can give the 90-second story | Each teammate delivered it once to the rest of the team, with a time (for example 1:22) and the Evaluator's note. | "We all know how it works." |
| 6. Reproducible | "Priya, who did not write the README, set it up from scratch on her own laptop; the seed is 42, the model is llama3.2, and the dependencies are pinned in `requirements.txt`." | "It works on my machine." |

Evaluator sign-off and notes:

### Taking It Further

- Present a student poster at regional venues such as [CCSC-Eastern](https://ccscne.org/) or campus research showcases.
- Reuse your 200-word project story and pinned repo from [Testing, SDLC, and Shipping Agents]({{ site.baseurl }}/Tutorials/TestingAgents) on your resume and profile.

<!-- run: id=cs357-tut-demoday-practice-viz viz=env -->
```python
brief = {"claim": "The app handles empty input.", "evidence": "A passing empty-input test.", "limit": "Only text input was tested."}
for item in ("claim", "evidence", "limit"):
    print(item + ":", brief[item])
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-demoday-practice-viz) <!-- code-viz link -->

---

## Exercises

1. **Practice one SQR card.**  Take any draft brief or proposal section and write one evidence-backed Strength, one genuine Question, and one Risk with a feasible mitigation.  *You've succeeded when* a teammate can act on your Risk without asking what you meant.
2. **Rehearse your 90-second opener aloud.**  Time yourself explaining your project to someone outside CS without slides.  *You've succeeded when* you stay under 90 seconds, volunteer one limitation, and use zero unexplained jargon.

## Reflection

- **Personal:** Which is harder for you: writing a candid Risk, or hearing one?  Name one repair move you will use at the next exchange.
- **Technical:** Which mock-interview question revealed a gap in how you explain your architecture, and how did you close it before Demo Day?
- **Societal:** Candid review and honest AI disclosure both depend on a social contract between candor and generosity.  How does practicing both here shape what you will claim about your work after this course?

## Further Reading

- [Project Studio Protocol]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-projectstudio.md) and [Final Project]({{ site.baseurl }}/Projects/FinalProject)
- [CATME Smarter Teamwork](https://www.catme.org/) and [TILT Higher Ed](https://tilthighered.com/)
- Edmondson, A. (1999).  "Psychological Safety and Learning Behavior in Work Teams."  *Administrative Science Quarterly*, 44(2), 350-383.
- [AAC&U VALUE Rubrics](https://www.aacu.org/initiatives/value) (Teamwork; Written Communication)
- WPI SWEET Center Team Contract Exercise, Worcester Polytechnic Institute
