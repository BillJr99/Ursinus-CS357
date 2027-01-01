---
layout: assignment
permalink: /Projects/FinalProjectB
title: "CS357: Foundations of Artificial Intelligence - Final Project, Direction B: Responsible AI Audit"

info:
  coursenum: CS357
  points: 45
  purpose: "Direction B of the Final Project: perform a structured, evidenced responsible-AI audit of a specific deployed system, with a risk analysis, mechanistic failure modes, and a governance document a real organization could adopt."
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
# Final Project, Direction B

This is **Direction B** of the [Final Project]({{ site.baseurl }}/Projects/FinalProject): a responsible AI audit of a specific deployed system, written for people who will make decisions from it.  The shared arc (proposal, sprints, gallery walk, Demo Day), the community-partner touchpoints, the Responsible AI Report, the publish gate, the self-check, and the rubric are on the main page.  This page holds what is specific to Direction B.

> **Time budget.** The sprints are the largest single commitment of the term, about two to three hours per person each week while a milestone is open, as the [Project Thread]({{ site.baseurl }}/Projects/PBLThread) says.  The proposal work before Sprint 1 is budgeted separately on the [proposal page]({{ site.baseurl }}/Projects/FinalProjectProposal).

---

## Direction B: Responsible AI Audit

> **What this direction requires.** A **specific** system: a named, deployed product with a defined purpose and identifiable affected populations, in the domain your outside partner cares about.  Not "AI in hiring," but a named tool as deployed by a named operator.  You are not expected to have access to the system's internals.  Base the analysis on public documentation, news coverage, academic studies, and regulatory filings, and cite every claim.  Documented absence of information is itself a finding.

Perform a structured **responsible AI audit** of a publicly available, deployed AI system.  This is the kind of analysis that regulatory frameworks such as the EU AI Act and the NIST AI RMF call for, and that the communities a system touches have reason to ask for.  The deliverable is not an opinion piece.  It is evidenced, structured, and written for people who will make decisions based on it.  Strong candidates: a hiring screening tool, a medical imaging AI, a content moderation system, a predictive risk tool in criminal justice or benefits eligibility, or an educational AI that grades or places students.  Avoid general-purpose chatbots unless scoped to a specific deployment context.

### Direction B sprints

- **Sprint 1 (November 5 to 12).**  Build an evidence folder with at least 5 sources, begin the framework mapping, and identify your first failure-mode candidates.  *You are done when* each candidate cites at least one source in the folder.
- **Sprint 2 (November 12 to 24).**  Draft the risk analysis (4-6 pages, at least 8 citations, 3 mechanistic failure modes), and outline the governance document.  *You are done when* every major framework step has a specific finding with a citation.
- **Sprint 3 (November 24 to December 1).**  Complete the governance document (monitoring plan, incident response, communication plan, appeal process), and rehearse the board presentation.  *You are done when* every recommendation traces to a specific risk finding.

### Direction B build requirements (the audit)

- **Systematic risk analysis** (4-6 pages, at least 8 citations): apply the chosen framework in full: all four NIST functions (GOVERN, MAP, MEASURE, MANAGE), an argued EU AI Act risk-tier classification with applicable obligations, or all ten Montreal Declaration principles each with an evidentiary basis.  Every major framework step produces a specific, evidenced finding
- At least **three failure modes with named mechanisms**: each naming the affected group or input type, the specific erroneous output, and the mechanism, distinguishing risks that have materialized from risks that are foreseeable, and naming accountability gaps specifically (what role is absent, and what decision cannot be made without it)
- **Adversarial probing** of the system or a comparable one you can reach: the [Red-Teaming LLMs]({{ site.baseurl }}/Tutorials/LLMJudges#part-iv-red-teaming) tutorial gives you the method, including how to write a scoped brief and how to report a failure so someone else can reproduce it.  Where the audited system is not reachable, probe the nearest model you can run and say plainly what that substitution does and does not license you to claim
- **Governance document** (3-5 pages) a real organization could adopt, passing the third-party test (could an outside auditor verify compliance from evidence?): a **monitoring plan** (each metric with data source, frequency, review threshold, and named owner), an **incident response procedure** (specific incident definition, notification order and timeframes, suspension authority), a **stakeholder communication table** (general public, affected individuals, regulators), and an **appeal process** a person can follow without a lawyer (initiation, reviewer, evidence, remedies, timeline).  Every recommendation must trace to a specific risk finding

### Direction B final deliverables

- [ ] **The artifact package**, organized so it could be handed to a regulator without modification: the approved proposal, the risk analysis report, the governance document, the presentation materials, and the Responsible AI Report on your team's own AI use and probing
- [ ] **The board presentation** (your full 15-minute window, questions included, timing graded): the class role-plays the operator's board: intelligent, busy, skeptical, and mixed technical/non-technical.  Required arc: what the system does and who uses it (2 min, plain English); who is at risk and how (3 min, including at least one concrete individual harm example); what you found, by severity (5 min, most serious first, sources on request); what you recommend, in priority order (3 min, each with estimated effort and timeline); questions (remaining).  Prepare evidence-based responses to the three standard board objections: "these risks are theoretical," "the vendor tested it for fairness," and "we lack the resources"
- [ ] **Demo Day additions:** the shared requirements above; the technically grounded evidence walkthrough serves as this direction's technical segment, and the partner-facing artifact presents the stakeholder context, the top findings by severity, and the priority recommendations
- [ ] Individual contribution statements and reflections

### How the Report Relates to Your Direction

- **Direction B.**  The audit and the report look at different systems, so they do not conflict.  The audit examines someone else's deployed system from public evidence.  The report examines your team's own AI use: the model you probed during adversarial probing, and any AI tools you used in the research (for example, an agent that summarized sources or extracted claims).  Count the tokens those sessions used.  Log every probe (prompt, model and version, response, and timestamp) so someone else could reproduce your findings, as the Red-Teaming tutorial's reporting standard already asks.  Check every AI-assisted summary or extracted claim against its cited source before it reaches the risk analysis; that set of verified claims is your golden set.  Your counterfactual probes on the reachable model may serve as evidence for both the audit and Area 4.  Present them once, and say which claims they support about the audited system and which about your own tooling.

Then go back to the [main Final Project page]({{ site.baseurl }}/Projects/FinalProject) for the shared deliverables, the [publish gate]({{ site.baseurl }}/Projects/FinalProject#publish-gate), the self-check, and the rubric.
