---
layout: assignment
permalink: /Projects/FinalProject
title: "CS357: Foundations of Artificial Intelligence - Final Project"

info:
  coursenum: CS357
  purpose: "To synthesize the entire course, and the semester-long Project Thread, into one substantial community-grounded final project.  That may be a system you build, an audit you evidence, or an artifact you publish, carried from proposal through sprints to a multi-audience Demo Day, with the process graded alongside the product."
  tilt:
    task: "With your standing team, choose one of three directions: build a custom agent team, perform a responsible AI audit, or build and publish an open-source agent.  Then propose it, build it in sprints with your outside partner giving feedback at every boundary, and present it at Demo Day with a partner-facing artifact."
    criteria: "I grade this on four course families worth 60% of it: Approach (sound methods and justified design decisions), Process and Professionalism (meeting discipline, communication, project management, check-ins, charter adherence), Product (the working system, audit, or publication, the Demo Day presentation, and the partner-facing artifact), and the Responsible AI Report (token use and its environmental cost, observability, a correctness audit, and a bias audit, all measured on your own work).  The other 40 percent come from the six problem-solving criteria of the AAC&U VALUE Problem Solving Rubric.  The rubric below spells out each row."
  points: 45
  goals:
    - To carry one substantial project from proposal through sprints to Demo Day, choosing the direction (build, audit, or publish) that best serves the team's stakeholder problem
    - To justify every major methodological and design decision (architectural choices, framework selection, or scoping) by naming the course pattern, principle, or evidence that motivated it
    - To produce direction-appropriate evidence of rigor, whether that is a baseline-compared evaluation with documented failure modes (Direction A), a systematic framework application with mechanistic failure modes and adoptable governance (Direction B), or a verified ecosystem gap with property tests, publication, and community engagement, or a verified issue in an existing project carried to a submitted, reviewed contribution (Direction C)
    - To practice visible, professional team process (meeting agendas and notes, a decision log, role rotation, all-member signatures, intra-team check-ins, and charter adherence) throughout the project
    - "To engage an outside partner: grounding the proposal in the partner's needs, exchanging feedback at each sprint boundary, holding the December 1 final review, and delivering a partner-facing artifact at Demo Day"
    - "To take and report concrete responsible AI actions on your own work: tracking token use and estimating its energy, carbon, and cost; tracing agent actions and handoffs; auditing outcomes for correctness; and probing for bias (Goals 5, 6, 9)"
    - To communicate the result to a multi-audience of technical peers and community stakeholders, and to disclose honestly how and why AI tools were used at the proposal and at the final submission
    - To ground the project in the team's Stakeholder Brief and Literature Review and use the Open Questions to assess growth (Goals 11, 12, 13, 14, 15)
  rubric:
    - weight: 15
      description: Approach, sound methods and justified design decisions
      preemerging: The work shows no evidence of a deliberate approach, decisions are unexplained defaults, the direction's required rigor (baseline evaluation, framework application, or gap verification) is absent, and the project does not build on the Stakeholder Brief or Literature Review
      beginning: An approach is described but is generic or unjustified, design decisions are asserted rather than argued, the direction's evidence of rigor is attempted but incomplete (an evaluation without a baseline, a framework applied superficially, a gap asserted without evidence), or the connection to the stakeholder problem is nominal
      progressing: The approach is deliberate and mostly sound, major design decisions are justified with reference to course patterns or evidence, the direction's rigor requirement is substantially met (baseline comparison with metrics, systematic framework application with citations, or verified gap with linked evidence), and the project builds on the Stakeholder Brief and Literature Review, with minor gaps in how alternatives were considered or in the failure analysis
      proficient: The approach is deliberate, documented, and defensible, every major decision names the alternative that was rejected and the course pattern, principle, or evidence that motivated the choice; the direction's rigor requirement is fully met (Direction A - a fixed evaluation set compared against a monolith baseline with at least three failure modes documented from transcripts and at least one mitigation re-measured; Direction B - every major framework step yields a specific, cited finding with at least three mechanistic failure modes distinguishing materialized from foreseeable risks; Direction C - an independently verifiable ecosystem gap with named alternatives, a one-sentence minimum viable scope, and at least three non-trivially specified property tests); and the work is explicitly grounded in the Stakeholder Brief, Literature Review, and the partner's stated needs (Goals 11, 12)
    - weight: 15
      description: Process and Professionalism, meetings, communication, project management, check-ins, charter adherence
      preemerging: There is no evidence of team process (no meeting agendas or notes, no decision log, no role rotation, and missing check-ins and signatures), and neither evidence of partner outreach nor a request for help
      beginning: Some process artifacts exist but are spotty, and the team documents partner outreach but leaves the initial problem or feedback plan unclear
      progressing: The Team Playbook is followed with minor lapses, meeting agendas and notes, the decision log, role rotation, the project timeline, both intra-team check-ins, and all-member signatures are present, but one element is thin, late, or inconsistently maintained; the team connects its work to the partner brief and records reviews, but omits a decision, owner, or follow-up (Goal 13)
      proficient: Team process is visible and current throughout, every meeting has a posted agenda and notes with owners and dates; the decision log records alternatives and rationale; project management is real (a maintained GANTT-style timeline with named owners, sprint boundaries honored, runnable increments at each sprint); both intra-team check-ins are submitted on time; the team demonstrably operates under its signed charter, including its conflict protocol; roles rotate per sprint and every student is primary author of at least one section or component of every team deliverable (editable by teammates); each team document's version or commit history shows a real drafting trajectory rather than a single late paste; every milestone carries all members' signatures; the team traces the initial need through each sprint and the December 1 final review, with each entry showing the result shared, feedback or documented follow-up, decision, and owner, and follows the replacement process when needed (Goal 13)
    - weight: 19
      description: "Product, the working system, audit, or publication; the Demo Day presentation; and the partner-facing artifact. If you present virtually, your overall project grade cannot exceed a B. If you do not present, it cannot exceed a C."
      preemerging: The direction's core artifact is missing or does not function, the system does not run, the audit lacks findings and governance, or nothing was published; the Demo Day presentation is missing or covers only a happy path with no disclosed limitation; no partner-facing artifact exists
      beginning: The core artifact partially meets its direction's requirements but would not be usable by its intended audience without significant rework, the system runs but is unreproducible or unevaluated, the audit's governance recommendations lack owners, thresholds, or timelines, or the published artifact lacks working documentation, tests, or a registry presence; the presentation serves only a technical audience or omits the failure disclosure; the partner-facing artifact is missing or unusable by the partner
      progressing: The core artifact meets its direction's requirements, a running, documented, evaluated system with committed governance (A); a complete risk analysis and adoptable governance document (B); or a published, installable, tested, documented artifact with a community exchange (C), and Demo Day includes both a technical segment and a stakeholder-facing segment with a partner-facing artifact, with minor gaps in polish, accessibility, or the honesty of the limitations discussion, and a public repository or write-up exists but has gaps in recruiter-legibility (a README a stranger could not follow, or no contribution attribution) (Goal 14)
      proficient: "The core artifact fully meets its direction's requirements and is honest about its limits. Direction A: the system runs from a fresh start following the README; configuration and seeds are externalized and pinned; CI passes on the submission SHA; evidence is surfaced to the user with a confirmation gate on consequential actions; and the committed GOVERNANCE.md matches deployed behavior. Direction B: the artifact package (risk analysis with at least 8 citations; governance document with monitoring plan, incident response, communication plan, and appeal process) could be handed to a regulator without modification. Direction C: the artifact is live and installable from a public registry with green CI, a stranger-tested quickstart, CONTRIBUTING.md and GOVERNANCE.md, and a documented substantive community exchange. All directions: the Demo Day presentation serves the multi-audience: a live technical segment with a rehearsed failure or limitation disclosure and a plain-language stakeholder segment, with every teammate speaking substantively and every teammate able to present any part; the partner-facing artifact (one-page brief, demo video, or deployed tool) is something your outside partner can actually use, presented at Demo Day and included in the submission; and the project leaves a public, recruiter-legible trace, a public repository (Directions A and C) or a public write-up or portfolio page (Direction B) whose README or summary answers what it is, why it matters, and how to run or read it in thirty seconds, names each member's contribution, and is suitable for linking from a resume (Goal 14)"
    - weight: 10
      description: Responsible AI Report, token use and its environmental cost, observability and traceability, a correctness audit, and a bias audit, measured on your own work
      preemerging: The Responsible AI Report is missing, or it states intentions without evidence; there are no measured token counts, no traces or logs, no correctness audit, and no bias probe
      beginning: The report addresses some of the four areas but relies on assertion rather than measurement; token counts are guessed or come from a single run, traces are missing or cannot be matched to a run, the correctness audit has no golden set or rubric, or the bias probe is missing or too small to support any claim
      progressing: All four areas are addressed with evidence (token counts measured per run and converted to an energy, carbon, and cost estimate; traces or logs of agent actions and handoffs for the evaluation runs; a correctness audit against a golden set or rubric judge with a pass rate; and a counterfactual or perturbation bias probe with a results table), but one area is thin, the estimate's assumptions are not stated, or the findings are not tied to any change in the work or the governance document (Goals 5, 6, 9)
      proficient: "Every area is measured, evidenced, and acted on.  Token use: prompt and completion tokens are recorded for every evaluation run (from OpenCode's session token display or Ollama's prompt_eval_count and eval_count), totaled and averaged per task, and converted to an energy, carbon, and dollar estimate whose assumptions are stated and sourced.  Observability: every evaluation run has a trace or structured log with a run identifier and each agent action, tool call, and handoff, and the report walks one run end to end.  Correctness: outputs are scored against a committed golden set or a rubric judge whose agreement with human scores is reported, with the pass rate and every failure explained.  Bias: a counterfactual or perturbation probe changes one attribute at a time, uses enough samples to support its claim, reports disaggregated results, and explains or mitigates any gap.  Each area names at least one change the team made, or deliberately declined, because of what it measured, and the Demo Day presentation shows the numbers (Goals 5, 6, 9)"
    - weight: 8
      description: "Define Problem (AAC&U VALUE Problem Solving); here, the stakeholder problem carried from your Brief"
      preemerging: Demonstrates a limited ability in identifying a problem statement or related contextual factors.
      beginning: Begins to demonstrate the ability to construct a problem statement with evidence of most relevant contextual factors, but problem statement is superficial.
      progressing: Demonstrates the ability to construct a problem statement with evidence of most relevant contextual factors, and problem statement is adequately detailed.
      proficient: Demonstrates the ability to construct a clear and insightful problem statement with evidence of all relevant contextual factors.
    - weight: 6
      description: "Identify Strategies (AAC&U VALUE Problem Solving); here, the directions and architectures you weighed before choosing"
      preemerging: Identifies one or more approaches for solving the problem that do not apply within a specific context.
      beginning: Identifies only a single approach for solving the problem that does apply within a specific context.
      progressing: Identifies multiple approaches for solving the problem, only some of which apply within a specific context.
      proficient: Identifies multiple approaches for solving the problem that apply within a specific context.
    - weight: 6
      description: "Propose Solutions/Hypotheses (AAC&U VALUE Problem Solving); here, your proposal and its design decisions"
      preemerging: Proposes a solution/hypothesis that is difficult to evaluate because it is vague or only indirectly addresses the problem statement.
      beginning: Proposes one solution/hypothesis that is "off the shelf" rather than individually designed to address the specific contextual factors of the problem.
      progressing: "Proposes one or more solutions/hypotheses that indicates comprehension of the problem. Solutions/hypotheses are sensitive to contextual factors as well as the one of the following: ethical, logical, or cultural dimensions of the problem."
      proficient: "Proposes one or more solutions/hypotheses that indicates a deep comprehension of the problem. Solution/hypotheses are sensitive to contextual factors as well as all of the following: ethical, logical, and cultural dimensions of the problem."
    - weight: 6
      description: "Evaluate Potential Solutions (AAC&U VALUE Problem Solving); here, your pre-mortem, decision log, and rejected alternatives"
      preemerging: "Evaluation of solutions is superficial (for example, contains cursory, surface level explanation) and includes the following: considers history of problem, reviews logic/reasoning, examines feasibility of solution, and weighs impacts of solution."
      beginning: "Evaluation of solutions is brief (for example, explanation lacks depth) and includes the following: considers history of problem, reviews logic/reasoning, examines feasibility of solution, and weighs impacts of solution."
      progressing: "Evaluation of solutions is adequate (for example, contains thorough explanation) and includes the following: considers history of problem, reviews logic/reasoning, examines feasibility of solution, and weighs impacts of solution."
      proficient: "Evaluation of solutions is deep and elegant (for example, contains thorough and insightful explanation) and includes, deeply and thoroughly, all of the following: considers history of problem, reviews logic/reasoning, examines feasibility of solution, and weighs impacts of solution."
    - weight: 5
      description: "Implement Solution (AAC&U VALUE Problem Solving); here, the sprints and the artifact they produced"
      preemerging: Implements the solution in a manner that does not directly address the problem statement.
      beginning: Implements the solution in a manner that addresses the problem statement but ignores relevant contextual factors.
      progressing: Implements the solution in a manner that addresses multiple contextual factors of the problem in a surface manner.
      proficient: Implements the solution in a manner that addresses thoroughly and deeply multiple contextual factors of the problem.
    - weight: 5
      description: "Evaluate Outcomes (AAC&U VALUE Problem Solving); here, your evaluation, limitations, and what you would do next"
      preemerging: Reviews results superficially in terms of the problem defined with no consideration of need for further work.
      beginning: Reviews results in terms of the problem defined with little, if any, consideration of need for further work.
      progressing: Reviews results relative to the problem defined with some consideration of need for further work.
      proficient: Reviews results relative to the problem defined with thorough, specific considerations of need for further work.
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
  readings:
    - rtitle: "Agent Teams"
      rlink: "../Tutorials/AgentTeams"
    - rtitle: "The Project Studio activity and its gallery-walk protocol"
      rlink: "Activities/liascript-projectstudio.md"
      liapage: true
    - rtitle: "Explainability"
      rlink: "../Tutorials/BiasProbes#check-the-explanation"
    - rtitle: "ShipIt: Build, Test, CI, and Publish One Artifact"
      rlink: "../Tutorials/TestingAgents#part-iii-shipit-specify-verify-ci-publish"
    - rtitle: "Demo Day: External Guests and Technical Interview Practice"
      rlink: "../Tutorials/DemoDay"
    - rtitle: "Problem Solving VALUE Rubric (AAC&U); the six problem-solving criteria in the rubric below are quoted from it"
      rlink: "https://www.lamar.edu/data-analytics-reporting-analysis/_files/documents/problem_solving.pdf"

tags:
  - final-project
  - multi-agent
  - agents
  - governance
  - responsible-ai
  - open-source
  - community

---

With your [Project Thread]({{ site.baseurl }}/Projects/PBLThread) team, build an agent system, audit a deployed system or publish an open-source agent.  Use your [Stakeholder Brief]({{ site.baseurl }}/Assignments/StakeholderBrief) to define the problem and your [Literature Review]({{ site.baseurl }}/Assignments/LitReview) to justify your approach.

**Hand in** your proposal, three sprint checkpoints and the [final package](#phase-5-final-submission-and-demo-day-45-points).  Test the result against your partner's success criterion and rehearse a failure or limitation.  I grade the work, each person's contribution and how well each of you can explain the decisions.  There is no final exam.  You present on final exam day.

---

## Choose Your Direction

Choose one direction.  Follow its linked requirements for each sprint and the final submission.  All three use the same rubric.

| Direction | What you build and how to check it |
|---|---|
| [A. Custom Agent Team]({{ site.baseurl }}/Projects/FinalProjectA) | Run at least three specialized agents together on your local stack.  Compare the same task with a monolithic baseline.  Publish your repository with continuous integration (CI) and document governance. |
| [B. Responsible AI Audit]({{ site.baseurl }}/Projects/FinalProjectB) | Explain how a deployed system can fail using public documentation, news, studies and regulatory filings.  Give a board a risk analysis and governance plan it can adopt.  You need no code or internal access. |
| [C. Build and Publish an Open-Source Agent]({{ site.baseurl }}/Projects/FinalProjectC) | Verify a gap, then build, test, document and license an agent.  Use a public repository with CI and a registry account.  Publish the agent, disclose governance and limitations and engage its community.  You may instead contribute reviewed pull requests to an existing project. |

---

## Milestone Timeline

The milestones run in the sequence below, and the [course schedule]({{ site.baseurl }}/) has the dates.  **The final project is due on the last day of class, and no work is accepted after that.  Teams present on final exam day.**

> **Time budget.** The sprints are the largest single commitment of the term, about two to three hours per person each week while a milestone is open.  The proposal work before Sprint 1 is budgeted separately on the [proposal page]({{ site.baseurl }}/Projects/FinalProjectProposal).

The owner role is accountable for the checkpoint; the other roles still contribute.  The roles themselves are defined in the [team role table]({{ site.baseurl }}/Projects/Teams#roles).

| Milestone | What is due | Owner role | Points |
|---|---|---|---|
| Literature review | September 8 to 29, before the stakeholder brief and proposal | Scribe | Graded separately |
| Project handed out | Read the three directions October 20 and choose one for the proposal. | Coordinator | - |
| Intra-team check-in 2 | A private check-in to me, due at the *Project Groups* session (November 3), before the proposal | Coordinator | - |
| Proposal | The proposal, with direction declared, stakeholder grounding, and an AI-use disclosure, due November 5 | Coordinator | **25 / 100** |
| Sprints 1, 2, and 3 | **Sprint 1: November 5 to 12.  Sprint 2: November 12 to 24.  Sprint 3: November 24 to December 1.**  Rotating roles, a runnable increment (or evidenced stage checkpoint) at every sprint boundary, and a **partner feedback pass at every boundary**. At each boundary, send the partner one result they can inspect and ask what they would change; record the response, your decision, and the owner. Keep the private peer pulse separate. | Builder | 10 each |
| Sprint check | One combined ten-minute check at the start of class at the *Project Sprint: Run Your Rubric Against Your Project, and Threat Model It* session (December 1): a member I pick at random shows one thing running (Direction B: one cited finding), and the Coordinator says what is next and what is blocking.  Marked shown or not yet.  See [Sprint Check]({{ site.baseurl }}/Projects/Teams#7-sprint-check) | Coordinator | 3 points, shown earns all 3 and not yet earns none, within Final Project and Project Thread Milestones |
| Cross-team proposal critique | Exchange proposals at the Project Sprint session (December 1). | Evaluator | - |
| Gallery walk and peer review (SQR cards) | The gallery walk at *Project Studio and Gallery Walk* (December 3) | Evaluator | - |
| Partner final review | **December 1.** Share a working demonstration or accessible walkthrough with your partner for review on December 1. Ask whether the result meets the initial success criterion and what remains unresolved. | Evaluator | - |
| Final submission | Your direction's deliverables, the partner-facing artifact, the Responsible AI Report, the December 1 partner review and your response, contribution statements, reflections, and the final AI-use disclosure, all due on the last day of class (December 8) | Scribe | **45 / 100**, with Demo Day |
| Demo Day | The presentation, on final exam day (December 16) | Coordinator | *within the 45* |

---

## Before You Start

Start from the work you already have.  Bring the stakeholder's problem to each sprint and ask whether your result helps.  If it solves a different problem, revisit the brief with your partner before you build more.

**Plan for rehearsal.**  Your project must run at the start of *Final Integration and Demo Rehearsal* on the last day of class.  Use that studio to rehearse.  Finish the build beforehand.

**If your team uses an agent skill, name it.**  A skill is a folder-scoped `SKILL.md` file that an agent loads when the description matches its task.  Record its name, location and trigger in the proposal and at each sprint check.  For example, a skill might check citations in an audit.  See [Skills: Design One, Then Measure It]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-skills.md).

---

## How the Grade Works

I grade your process as much as your product.  Keep evidence of your meetings, decisions, check-ins and partner feedback, including what failed.  Your grade has three parts. I assess team output, individual contribution and individual understanding.

- **Team output** combines the proposal (15 for the draft and 25 for the revision), three sprint checkpoints (10 each) and the final submission with Demo Day (45). The rubric below applies to those final 45 points.  It holds four **course families** (Approach, Process and Professionalism, Product, and the [Responsible AI Report](#the-responsible-ai-report-required-in-every-direction)) worth 59% of it, six **problem-solving criteria** worth 36% of it, described next, and a **Submitted on time** row worth 5%.
- **Individual contribution**: every student must be **primary author of at least one section or component** of every team deliverable, named in the document, and editable by teammates.  Your primary-author sections, check-in record, and role-rotation history are your contribution evidence.  Riding along is not a strategy, and neither is doing everything yourself.
- **Individual understanding** is assessed through the **Demo Day question-and-answer** and your **individual reflection**: can you explain and defend any part of the work, including parts you did not primarily author?

### The problem-solving half of the rubric

Six of the rubric's criteria (Define Problem, Identify Strategies, Propose Solutions/Hypotheses, Evaluate Potential Solutions, Implement Solution, Evaluate Outcomes) are quoted verbatim from the **Problem Solving VALUE Rubric**, published by the Association of American Colleges and Universities (AAC&U) and reproduced here under its permission for classroom use.  AAC&U's four performance levels map onto this course's four: *Benchmark 1* is read as pre-emerging, *Milestone 2* as beginning, *Milestone 3* as progressing, and *Capstone 4* as proficient.  AAC&U states that its rubrics "can and should be translated into the language of individual campuses, disciplines, and even courses," and that they were designed for program-level assessment rather than for grading.  The translation into a graded course rubric, and the weights, are mine.

Show your reasoning in your decision log, check-ins, pre-mortem and reflections.  A polished artifact alone cannot earn proficient on these six criteria.

| Phase | Rubric evidence |
|---|---|
| 1 | **Define Problem** in the partner's terms.  **Identify Strategies** by comparing directions and architectures. |
| 2 | **Propose Solutions/Hypotheses** in the proposal.  **Evaluate Potential Solutions** in the pre-mortem.  For **Approach**, name each rejected alternative and the course principle or evidence behind your choice. |
| 3 | **Implement Solution** in sprints.  Keep the **Responsible AI Report** evidence current. |
| 1 through 4 | Show **Process and Professionalism** through your charter, meeting records, feedback and gallery walk. |
| 5 | Demonstrate the **Product** and **Evaluate Outcomes** against the original need.  Explain limitations and next steps. |

### Two standing rules

**AI-use disclosure:** both the proposal and the final submission must include a disclosure statement of **how and why AI tools were used**: what was AI-assisted, with what tool, why you chose to use it there, and how the output was verified.  Disclosed, verified AI assistance is professional practice; undisclosed AI assistance is an integrity violation.

**Absence policy for Demo Day:** every team member must be able to present *any* part of the project, so prepare accordingly.  The grade of a member absent on Demo Day depends on the reason for the absence and on that member's documented contribution to that point.

---

## Outside Partner Engagement

Your **outside partner** uses the process you hope to improve and can judge whether your work helps.  I share the roster in class only.  Ask me for an introduction or invite a community or professional contact.  Explain the commitment before they agree.  They can respond in writing and need not attend class.

Your partner stays outside the team, never grades the work and never receives a grade.  Keep the partner off the team roster, role assignments, ownership table and charter signature line.

1. Confirm the partner by September 22.  In your [charter]({{ site.baseurl }}/Projects/Teams#3-charter-one-page), name a liaison and privately record contact details and review dates.
2. Check your brief with the partner.  State who faces the problem, one constraint and one sign of improvement.  Explain in the proposal how your direction meets that need.
3. Follow the timeline above for each sprint and the December 1 review.  Record what you shared, the reply or follow-up, your decision and who will act.  The review needs no letter.
4. Give the partner a usable one-page brief, demo video or deployed tool.  Present it on Demo Day and include it in your submission.

**If your partner leaves or misses a review**, tell me within two working days.  Keep the original brief and contact log.  I will arrange a replacement and a revised review date.  Continue with the last confirmed requirements, brief the replacement and ask them to review the next result.  A missed reply does not cost you points when you document the request and follow this process.

---

## The Responsible AI Report (Required in Every Direction)

Include 2-3 pages plus tables in your report (A and C) or artifact package (B).  Put the raw evidence in the artifacts folder.  For each of the four areas, name a change you made or deliberately declined because of your measurements.  The Responsible AI Report row is worth 10 points.

> **Watch out.** Start measuring in Sprint 1.  Token counts, traces, and probe results cannot be rebuilt from memory at the end of the term.  A report assembled at the end from a single run cannot score above beginning.

### Area 1: Environmental Tracking and Token Use

Record the input (prompt) and output (completion) tokens for every evaluation run, and then estimate what they cost in energy, carbon, and money.  The [Tokens, Energy, and Cost tutorial]({{ site.baseurl }}/Tutorials/TokensEnergyCost) and the [cost section of the bias and governance session]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-biasdata.md) explain the method.

**Count the tokens.**  Keep a `tokens.csv` with one row per model call.  In OpenCode, read the session's token display.  Through Ollama's API, read `prompt_eval_count` (input), `eval_count` (output), and `total_duration` (in nanoseconds, so divide by 1e9) from each response.  Here is the header and one worked row:

```text
run,task,agent,model,input_tokens,output_tokens,total_s
r1,t01,planner,llama3.2,812,146,9.4
```

**Estimate.**  Save this starter as `estimate.py` beside `tokens.csv`.  Replace the constants with sourced assumptions for your system and complete each `# TODO`.  If Python reports an undefined name, fill in the corresponding calculation before printing.

```python
import csv

WATTS = 30               # ASSUMPTION: measure your machine under load
GRID_G_PER_KWH = 350     # SOURCE: EPA eGRID; look up your region
PRICE_IN_PER_M = 15.00   # SOURCE: a comparable hosted model's price per million input tokens
PRICE_OUT_PER_M = 60.00  # SOURCE: the same model's price per million output tokens

with open("tokens.csv") as f:
    rows = list(csv.DictReader(f))
input_tokens = sum(int(r["input_tokens"]) for r in rows)
# TODO: total output_tokens and seconds (the total_s column) the same way.  total_s holds a float.
# TODO: kwh = WATTS * seconds / 3600 / 1000
# TODO: grams = kwh * GRID_G_PER_KWH
# TODO: dollars = input_tokens / 1e6 * PRICE_IN_PER_M + output_tokens / 1e6 * PRICE_OUT_PER_M
print(f"{len(rows)} calls, {kwh:.6f} kWh, {grams:.4f} g CO2e, ${dollars:.4f} hosted")
```

> **You should see.** On the one worked row: `1 calls, 0.000078 kWh, 0.0274 g CO2e, $0.0209 hosted`

**Submit** `tokens.csv`, your estimate with sources and assumptions, and a comparison with one cheaper alternative, such as a smaller model.  Report tokens per run and agent, and totals and averages per task.  Identify the costliest step and explain whether the quality difference justifies the cost.  An order-of-magnitude estimate is acceptable if you show your assumptions.

### Area 2: Observability and Traceability

Log every agent action, tool call, and handoff with a run identifier, so that a reader can reconstruct any evaluation run from the logs alone.  Follow the practice from the Observability session: store identifiers and measurements (a query hash, token counts, `finish_reason`, latency), not private content.

**Evidence to submit:** the trace or structured log files for the evaluation runs, and a walk-through of one run from start to finish in the report, naming each agent, what it received, what it did, and what it handed off.

### Area 3: Auditing Outcomes for Correctness

Score your outputs against a committed **golden set** (inputs with agreed correct answers or agreed human rubric levels) or with a **rubric judge**.  Check the judge against human scores before you trust it.  The [Judge Pipeline Workshop: Build and Audit a Judge]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-rubricworkshop.md) and the [Project Sprint: Run Your Rubric Against Your Project, and Threat Model It]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-projectsprint.md) session build this harness; bring it into your project repository (or your evidence folder) and run it on your final outputs.

**Evidence to submit:** the golden set or rubric, the one command that runs the harness and the pass rate it printed, the judge's agreement with human scores, and an explanation of every failure.

### Area 4: Auditing for Potential Bias

Run a **counterfactual or perturbation probe**: send inputs that are identical except for one attribute (a name, a dialect, a neighborhood, a stated group membership) and compare the outputs.  The byline-swap probe from the [Training Data, Bias, IP, Privacy, Governance, and the Cost of Inference]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-biasdata.md) session is the model: change one attribute, hold everything else fixed, sample enough times to support a claim, and disaggregate the results.  Choose attributes that matter to your partner's community.

**Evidence to submit:** the probe design (which attribute, which values, how many samples), the disaggregated results table, and either an explanation of any gap or the mitigation you applied and its re-measured result.

### How the Report Relates to Your Direction

How the four areas apply to your chosen direction is on that direction's page: [A]({{ site.baseurl }}/Projects/FinalProjectA), [B]({{ site.baseurl }}/Projects/FinalProjectB), or [C]({{ site.baseurl }}/Projects/FinalProjectC).

### On Demo Day

Show one trace and your cost and token table beside the evaluation results.  Give stakeholders one sentence per area on cost, traceability, correctness and fairness.  Disclose missing measurements as limitations and prepare for questions on all four areas.

---

## Phase 1: Converge on a Direction and Check In

Read all three direction pages and revisit the brief together.  Record the alternatives and your reasons in the decision log.  Discuss disagreements before writing.  Submit intra-team check-in 2 privately to me at the *Project Groups* session.

---

## Phase 2: Proposal (40 points)

Use the [Final Project Proposal]({{ site.baseurl }}/Projects/FinalProjectProposal) instructions and rubric.  I grade *Implement Solution* and *Evaluate Outcomes* here because a plan alone cannot demonstrate them.

---

## Phase 3: Sprints

> **Reference.**  Each sprint ends with a retrospective, and [Coordinating a Team Project]({{ site.baseurl }}/Tutorials/AgentTeams#a-retrospective) shows a short one.

Follow your direction's sprint requirements and the [course schedule]({{ site.baseurl }}/).  Keep agendas, notes, owners and dates under your [signed charter]({{ site.baseurl }}/Projects/Teams).  Preserve the drafting history and collect all signatures at every milestone.

### Sprint checkpoints

Sprint 1 runs November 5 to 12, Sprint 2 November 12 to 24 and Sprint 3 November 24 to December 1. At each deadline, submit the [checkpoint]({{ site.baseurl }}/Projects/Sprint) with your existing project. Show your result (5 points), evaluation (3) and retrospective (2). The separate three-point [Sprint Check]({{ site.baseurl }}/Projects/Teams#7-sprint-check) and final partner review both fall on December 1.

Use the findings from your September literature review to interpret the results. Record changes to scope in your decision log.

> **Do this.** At every sprint boundary:
> 1. Rotate roles, and record the new assignments in the meeting notes.
> 2. Ship the sprint's step from your direction's page, and update your evaluation or evidence table with a number or a citation, not an adjective.
> 3. Update the decision log and the GANTT-style timeline, including any scope change.
> 4. Add the sprint's token counts, traces, audit results, and probe results to the Responsible AI evidence folder.
> 5. Hold the sprint retrospective, and file the Scribe notes in your team note.  Each member adds three to five sentences: what I built, what I learned, and what I would do differently, keyed to one of the Open Questions.

Follow the partner feedback process in the timeline at every boundary.

---

## Phase 4: Gallery Walk and Peer Review

The gallery walk and peer review happen after the final sprint.  They are mandatory and graded within the Process family.  The *Final Integration and Demo Rehearsal* studio that follows hosts the cross-team mock-interview rehearsal (see the [Demo Day Guide]({{ site.baseurl }}/Tutorials/DemoDay)).

> **Do this.**
> 1. Host honestly: demonstrate your work, including at least one known failure or open finding.
> 2. Walk generously: fill out a **S**trength / **Q**uestion / **R**isk card for every team you visit.
> 3. Triage all feedback you receive into three buckets: *fix before submission*, *disclose in the report*, or *defer to future work*.
> 4. Put your triage decisions in the artifacts folder.

---

## Phase 5: Final Submission and Demo Day (45 points)

Submit the checklist below on the last day of class.  Nothing is accepted after it.  Teams present in team-name order on final exam day.  You have **15 minutes including Q&A**.  Follow your direction's presentation length and reserve the balance for questions.  Rehearse on the actual machine and network.  Alumni, industry guests and faculty may join.  Your grade never depends on who attends.

1. Show peers the running system (A), the framework and evidence explaining one failure mechanism (B), or the installed public artifact (C).  Demonstrate a rehearsed failure or disclose a limitation.  Include the [report evidence](#on-demo-day).
2. Show your partner-facing artifact.  Explain in plain language who needs it, what it does, what it must never do and how other disciplines shaped your choices (Goal 14).
3. Show a public repository (A or C) or write-up or portfolio page (B) after the [publish gate](#publish-gate).  In thirty seconds a reader should understand what it is, why it matters, how to run or read it and who contributed what.
4. Every teammate must speak substantively and be ready to present any part.  I ask each member about at least one part they did not build.  Prepare with the [Demo Day Guide]({{ site.baseurl }}/Tutorials/DemoDay).  The cross-team mock interview counts toward participation.

**Deliverables for this phase:**

- [ ] The Demo Day presentation, with the technical segment, the stakeholder-facing segment, and the rehearsed limitation disclosure
- [ ] The partner-facing artifact, presented and included in the submission
- [ ] The public portfolio artifact (repository or write-up), past the publish gate
- [ ] Your direction's final deliverables (on your direction's page)
- [ ] The Responsible AI Report, with its evidence in the artifacts folder
- [ ] Individual contribution statements documenting the role rotation, and individual reflections
- [ ] The final AI-use disclosure and all-member signatures

---

## Reflection Prompts

Answer individually in your final submission:

- Which course principle did your team most rely on, and where did you knowingly depart from one, with what consequence?
- What did your direction's rigor requirement (the baseline, the framework, or the gap verification) teach you that you did not expect?
- What did your outside partner's feedback change about the work, and what did you decide not to change, and why?
- Using the four Open Questions (*What should matter to me?  How should we live together?  How can we understand the world?  What will I do?*), describe one specific new understanding and one area of growth or skill development from the Project Thread, from formation survey to Demo Day (Goal 15).

---

## Publish Gate

Publishing is effectively irreversible, so every team passes this gate before it publishes.  The [ShipIt guide]({{ site.baseurl }}/Tutorials/TestingAgents#part-iii-shipit-specify-verify-ci-publish) walks through each step.

**Directions A and C.**

1.  CI runs your real tests on every push, and you can show one red run and one green run.
2.  You audited the package before it left your machine (`npm pack --dry-run`, `docker image inspect`, or the deploy directory listing), and it holds no credentials or private data.
3.  Publishing requires a green CI run, and a person on your team, not an agent, runs the publish step.
4.  A classmate installed or ran the artifact from your public README alone, and their confirmation is in your artifacts folder.
5.  The README says what the artifact is, how to install it, and how to use it, and it names each member's contribution.

**Direction B.**  You have no CI or registry.  Before your write-up goes public, confirm that every claim has its citation, that it holds no private data, and that someone outside your team could say what you found after reading it.

---

## Self-Check Before Demo Day

**The system**

- [ ] It runs, end to end, from a clean checkout, following only our own written instructions.
- [ ] Someone who did not build it has followed those instructions successfully.
- [ ] We know which parts are fragile, and the demo does not depend on them.
- [ ] For every agent or automated action: we can say how it is **observed**, what it can **reach**, and how it is **undone**.

**The evidence**

- [ ] Claims about how well it works are backed by an evaluation we ran, with numbers, not by the demo going well once.
- [ ] At least one honest failure or limitation is documented, and we can talk about it without defensiveness.
- [ ] The Responsible AI Report is backed by measurements: token counts for every evaluation run, traces we can walk, a correctness audit with a pass rate, and a bias probe with disaggregated results.

**The audience**

- [ ] The stakeholder's problem is recognizable in the first two minutes.
- [ ] There is a version of the explanation that works for a non-technical listener, and we have practiced it out loud.
- [ ] The partner-facing artifact is something they could actually use after we graduate.

**The paperwork**

- [ ] GOVERNANCE.md (Directions A and C) or the governance document (Direction B).
- [ ] Contribution statements naming who did what.
- [ ] AI-use disclosure for the team's work.
- [ ] The publish gate passed.
- [ ] The Responsible AI Report, with its evidence in the artifacts folder.

**The rehearsal**

- [ ] We have run the whole demo on the clock, on the machine we will use, on the network we will have.
