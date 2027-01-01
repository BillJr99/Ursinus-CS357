---
layout: assignment
permalink: /Projects/FinalProjectA
title: "CS357: Foundations of Artificial Intelligence - Final Project, Direction A: Custom Agent Team"

info:
  coursenum: CS357
  points: 45
  purpose: "Direction A of the Final Project: design, build, evaluate, and present a custom agent team of at least three cooperating, specialized agents that accomplishes a real goal-oriented task end to end on your local stack, benchmarked against a monolithic baseline and governed by a document you can defend."
  goals:
    - To carry one substantial project from proposal through sprints to Demo Day, choosing the direction (build, audit, or publish) that best serves the team's stakeholder problem
    - To justify every major methodological and design decision (architectural choices, framework selection, or scoping) by naming the course pattern, principle, or evidence that motivated it
    - To produce direction-appropriate evidence of rigor, whether that is a baseline-compared evaluation with documented failure modes (Direction A), a systematic framework application with mechanistic failure modes and adoptable governance (Direction B), or a verified ecosystem gap with property tests, publication, and community engagement, or a verified issue in an existing project carried to a submitted, reviewed contribution (Direction C)
    - To practice visible, professional team process (meeting agendas and notes, a decision log, role rotation, all-member signatures, intra-team check-ins, and charter adherence) throughout the project
    - "To engage an outside partner: grounding the proposal in the partner's needs, exchanging feedback at each sprint boundary, holding the December 1 final review, and delivering a partner-facing artifact at Demo Day"
    - "To take and report concrete responsible AI actions on your own work: tracking token use and estimating its energy, carbon, and cost; tracing agent actions and handoffs; auditing outcomes for correctness; and probing for bias (Goals 5, 6, 9)"
    - To communicate the result to a multi-audience of technical peers and community stakeholders, and to disclose honestly how and why AI tools were used at the proposal and at the final submission
    - To ground the project in the team's Stakeholder Brief and Literature Review and use the Open Questions to assess growth (Goals 11, 12, 13, 14, 15)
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
# Final Project, Direction A

This is **Direction A** of the [Final Project]({{ site.baseurl }}/Projects/FinalProject): a custom agent team built, evaluated, and presented on your local stack.  The shared arc (proposal, sprints, gallery walk, Demo Day), the community-partner touchpoints, the Responsible AI Report, the publish gate, the self-check, and the rubric are on the main page.  This page holds what is specific to Direction A.

> **Time budget.** The sprints are the largest single commitment of the term, about two to three hours per person each week while a milestone is open, as the [Project Thread]({{ site.baseurl }}/Projects/PBLThread) says.  The proposal work before Sprint 1 is budgeted separately on the [proposal page]({{ site.baseurl }}/Projects/FinalProjectProposal).

---

## Direction A: Custom Agent Team

> **What this direction requires.** Your local AI stack, a public repository with CI on every push, a task that needs at least three meaningfully distinct agent roles, at least one retrieval or tool capability, and at least one evaluation or critique stage.  Tasks touching sensitive data require instructor approval, must run fully locally with de-identification, and your governance document must say so explicitly.

Design, build, evaluate, and present a **custom agent team**: cooperating, specialized agents accomplishing a real goal-oriented task end to end on your local AI stack.  The agent loop, prompting, retrieval, memory, tools, orchestration, critique, judging, explainability, and governance all have a place here, and your report must show that each architectural choice was a *decision*, not a default.  Choose a task that matters to your outside partner's community.

### Direction A sprints

- **Sprint 1 (November 5 to 12).**  Build the monolith baseline first: by the sprint check it answers one evaluation task end to end, with the evaluation set drafted.  By the end of the sprint, finalize and freeze the 10-task evaluation set, draft the agent design table, and set up the repository with a CI placeholder.  *You are done when* the baseline has a result for all 10 tasks.
- **Sprint 2 (November 12 to 24).**  Implement all the agents, and commit a first draft of GOVERNANCE.md.  *You are done when* each agent passes a test on its own, and at least 5 evaluation tasks have run.
- **Sprint 3 (November 24 to December 1).**  Run the full evaluation against the baseline, document at least 3 failure modes with transcripts, and re-measure one mitigation.  *You are done when* the baseline and multi-agent numbers sit side by side, and the mitigation has a before and an after.

### Direction A build requirements

- Build the monolith baseline *first* and evaluate against it; freeze the 10-task evaluation set at Sprint 1
- Document at least three failure modes with agent transcripts; implement and re-measure at least one mitigation with before-and-after numbers
- Surface evidence to the user following the evidence hierarchy (direct retrieval citation over generated summary), with a **human confirmation gate** on every consequential action and a demonstrated **abstention behavior** (the system declines rather than hallucinating when evidence is absent)
- Commit a **GOVERNANCE.md** that matches the deployed system's behavior (data handling, human gates, incident response), updated at each sprint boundary, not written at the end

### Direction A final deliverables

- [ ] **The system:** a repository that runs from a fresh start following the README in under 3 minutes on a machine the team has not configured; configuration externalized to `config.json`, model versions and seeds pinned, exceptions handled with located messages, a test suite with at least one end-to-end test, CI on every push, and a publish step (triggered by the `submission` tag) pushing the artifact to GitHub Container Registry (GHCR), Docker Hub, or npm
- [ ] **The report** (6-8 pages): design rationale tied to named course patterns; evaluation results with the baseline comparison table, failure analysis with transcripts, and re-measurement after mitigation; explainability design; limitations (your "disclose" bucket from the gallery walk, verbatim); a governance summary referencing the committed GOVERNANCE.md; the Responsible AI Report; and individual contribution statements documenting the role rotation
- [ ] **The presentation** (12 minutes, leaving 3 minutes of questions in your 15-minute window), meeting the shared Demo Day requirements, plus: the evaluation table (baseline vs. multi-agent, side by side) and the 90-second explainability story (what does a user see when the system makes a decision?)
- [ ] **The artifacts folder:** final agent design table, final pre-mortem with binding governance clauses noted, all sprint notes, gallery-walk cards received with your triage, and a release-readiness checklist signed by the Evaluator confirming CI passes on the submission SHA (the commit hash of the version you submit), the artifact is live at its published URL, and the README was tested by a stranger

### How the Report Relates to Your Direction

- **Direction A.**  Run all four areas on the frozen 10-task evaluation set, for both the monolith baseline and the multi-agent system, so the token and cost comparison sits beside the accuracy comparison.  Your evaluation already covers much of Area 3.  Reuse it, and add the judge-to-human agreement.  Anything the report finds that changes how the system should be run belongs in GOVERNANCE.md as well.

Then go back to the [main Final Project page]({{ site.baseurl }}/Projects/FinalProject) for the shared deliverables, the [publish gate]({{ site.baseurl }}/Projects/FinalProject#publish-gate), the self-check, and the rubric.
