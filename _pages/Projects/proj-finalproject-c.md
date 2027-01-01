---
layout: assignment
permalink: /Projects/FinalProjectC
title: "CS357: Foundations of Artificial Intelligence - Final Project, Direction C: Build and Publish an Open-Source Agent"

info:
  coursenum: CS357
  points: 45
  purpose: "Direction C of the Final Project: build, test, document, and publish an open-source agent to a public registry, with a real community engaged and its governance and limitations disclosed, or carry a reviewed contribution to an existing project."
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
# Final Project, Direction C

This is **Direction C** of the [Final Project]({{ site.baseurl }}/Projects/FinalProject): a published, documented, reusable agent or agent component with a community presence.  The shared arc (proposal, sprints, gallery walk, Demo Day), the community-partner touchpoints, the Responsible AI Report, the publish gate, the self-check, and the rubric are on the main page.  This page holds what is specific to Direction C.

> **Time budget.** The sprints are the largest single commitment of the term, about two to three hours per person each week while a milestone is open, as the [Project Thread]({{ site.baseurl }}/Projects/PBLThread) says.  The proposal work before Sprint 1 is budgeted separately on the [proposal page]({{ site.baseurl }}/Projects/FinalProjectProposal).

---

## Direction C: Build and Publish an Open-Source Agent

> **What this direction requires.** A public GitHub repository with GitHub Actions CI, an account on at least one public registry (npm, PyPI, Docker Hub, or the MCP marketplace), a real community to post in, and a gap that serves the community your outside partner belongs to.  Artifacts touching sensitive data or making outbound API calls on behalf of users require instructor approval and a governance statement addressing those risks.

Build something that outlasts the semester: a published, documented, reusable agent or agent component that real users can discover, install, and run.  The deliverable is a **software artifact with a community presence**: a package on a public registry, a README a stranger can follow, a CI badge, a governance statement, and at least one authentic exchange with a real community member.

### Direction C variant: Contribute to an Existing Open-Source Project

Instead of publishing a new artifact, your team may make substantive, reviewed contributions to an existing project in the agent ecosystem.  An MCP server, the Ollama or OpenWebUI ecosystem, promptfoo, or Inspect AI are strong candidates.  The same rubric applies with these equivalences:

- *Gap verification* becomes issue selection: a triaged open issue or feature request, with linked evidence that a maintainer or real user wants it.
- *Publication* becomes one or more submitted pull requests with tests and documentation, carried through maintainer review.  A merge is ideal but not required; a substantive review exchange is required, because maintainer response times are outside your control.
- *Community engagement* is intrinsic to the PR thread and documented from it.
- The CONTRIBUTING.md and GOVERNANCE.md requirements are met by following the upstream project's own documents and stating in your report what they required of you.
- Scope must be approved in the proposal, whose "what the artifact does / who would use it / how they would install it" elements describe the upstream feature you are adding.

A contribution reviewed by the maintainers of a real project is a strong portfolio line, and one that many graduates do not have.

### Direction C sprints

- **Sprint 1 (November 5 to 12).**  Build a running minimum viable product (MVP) with the core feature only, and add at least 3 tests (1 unit and 2 property).  *You are done when* CI is green on the MVP.
- **Sprint 2 (November 12 to 24).**  Implement a non-trivial feature, add a third property test, and draft the README quickstart.  *You are done when* a classmate has cold-tested the quickstart and you have written down what they hit.
- **Sprint 3 (November 24 to December 1).**  Publish to a registry, tag v1.0.0, make your community post, and complete CONTRIBUTING.md and GOVERNANCE.md.  *You are done when* the package installs from the registry on a clean machine.

### Direction C build requirements

- Core functionality works on a clean machine by following the README, with at least one **non-trivial feature** fully implemented (streaming responses, token-level authentication, persistent memory across sessions, or multiple integrated tools with error recovery)
- **Unit tests** for all deterministic components with meaningful assertions, and at least **three property tests** for LLM-dependent components, each naming a clearly stated behavioral contract (e.g., "every response includes a source citation," "the output is valid JSON matching the named schema"), no trivially passing properties
- **GitHub Actions CI** running the full suite on every push, green on the submission SHA; configuration externalized with documented defaults; no credentials anywhere in the git history; model versions and seeds pinned
- **Documentation:** a README whose quickstart works in 5 commands or fewer on a clean machine (verified by a classmate cold-following it, result documented), with a configuration reference, two worked examples, the registry link, and the CI badge; a **CONTRIBUTING.md** covering bug reporting, PR submission, local test execution, and a code of conduct; a **GOVERNANCE.md** covering scope, prohibited uses with reasons, responsibility and contact, harm reporting, and known limitations that could cause harm; and a **LICENSE** (MIT, Apache 2.0, or AGPL) justified in one paragraph naming what the choice means for users
- **Publication:** installable from at least one public registry (npm, PyPI, Docker Hub, or the MCP marketplace); submission commit tagged `v1.0.0` and matching the published version
- **Community engagement:** a post in a relevant community (r/LocalLLaMA, r/MachineLearning, a relevant Discord, or Show HN); respond substantively to feedback (acknowledge its substance and incorporate it, explain why not, or file an issue) and document the exchange with a screenshot or link.  If no response arrives within a week, post to a second community and document the attempt

### Direction C final deliverables

- [ ] **The repository and the published package**: public GitHub repo running from a fresh start, CI green on the submission SHA, and a live registry URL where the artifact is installable
- [ ] **The report** (3-5 pages): the gap and how it was verified; key design decisions and tradeoffs; property-test results; documentation strategy and the classmate quickstart-test result; license justification; governance rationale; the community engagement summary with evidence; the Responsible AI Report; and individual contribution statements
- [ ] **The presentation** (8 minutes, leaving 7 minutes of questions in your 15-minute window), meeting the shared Demo Day requirements, plus: property-test results and a 60-second governance statement addressed to the audience as potential users; the partner-facing artifact may be a well-crafted public project page presenting the stakeholder context, what the artifact does, its limits, and how to get it

### How the Report Relates to Your Direction

- **Direction C.**  Run all four areas on the published artifact, using its worked examples and property-test inputs.  Publish the token-use figures and the bias probe result in the README or in GOVERNANCE.md's known limitations, so that users see them before they install.  In the contribution variant, measure the feature you contributed.

Then go back to the [main Final Project page]({{ site.baseurl }}/Projects/FinalProject) for the shared deliverables, the [publish gate]({{ site.baseurl }}/Projects/FinalProject#publish-gate), the self-check, and the rubric.
