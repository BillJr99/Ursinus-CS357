---
layout: textbook
permalink: /Tutorials/AgentCaseStudies
title: 'CS357: Foundations of Artificial Intelligence - Agent Governance: Three Cases and a Safety Review'
info:
  coursenum: CS357
  purpose: "Review three agent projects, design a handoff and test whether a person can stop a harmful action."
  eyebrow: "Tutorial"
tags:
- agents
- case-studies
- security
- prompt-injection
redirect_from:
  - /Tutorials/AgentGovernance
---

## Review an agent’s work

A website migration looks complete.  Files have moved and the agent says it is ready to merge.  What would convince you?  Run this practice check in Python.

<!-- run: id=cs357-tut-agentcasestudies-practice-viz viz=env -->
```python
tests = {"schema migration": True, "old data still loads": False}
claim = "ready to merge"
ready = all(tests.values())
print(claim, "supported:", ready)
print("Inspect:", [name for name, passed in tests.items() if not passed])
```

[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-agentcasestudies-practice-viz) <!-- code-viz link -->

The schema check passed, but the old data failed to load.  Read the failing test before accepting the claim.  Ask these five questions in order whenever you review an agent’s work.

| Question | Record in your review |
|---|---|
| Goal | What result did the person need, including constraints they may have left implicit? |
| Architecture | Which agents, tools and people can read, change or approve something? |
| Perception | What evidence could the agent see? What was missing or stale? |
| Failure or friction | Where did the observed result first diverge from the goal? |
| Repair | What change to the workflow would prevent a repeat? How would you verify it? |

## Case A. Move a course website

The agent could read directories, edit files and run shell commands.  It could infer naming conventions from examples, but an example could be an exception.  The site also had to preserve meaning, rendering and internal links.  When context ran out, a fresh session had to reconstruct what earlier work had established.

Write the naming rules down before moving files.  Keep progress outside the conversation.  Compare the rendered result with the intended page and check links with a repeatable tool.  Ask a person to review changes that affect meaning.  Pick a page and name a defect a file count would miss.

### Give a new session a reliable starting point

A **charter** records the mission, ranked priorities, prohibitions, milestones and conditions for stopping.  A kickoff prompt tells an agent where to find that authority.  If the agent remembers a different rule, check the written rule.  If the work disagrees with the documentation, report the discrepancy before continuing.

Compare the four rules often attributed to Karpathy with the charter. For each rule, find something the next person can check.

| Rule | How the charter puts it into practice |
|---|---|
| Think before coding. | Read the task, state assumptions and document a plan before editing. |
| Simplicity first. | Make the smallest useful change. Put speculative work in `FUTURE_WORK.md`. |
| Surgical changes. | Keep each commit to one logical change. Leave unrelated files alone. |
| Goal-driven execution. | Record completion criteria in `CURRENT_TASK.md` and run the regression tests. |

Run this small routing example.  Which file tells the agent how to review?

<!-- run: id=cs357-tut-agentgovernance-practice-viz viz=env -->
```python
files = {"AGENTS.md": {"review": "review-guide.md"}, "review-guide.md": "Read the diff first."}
task = "review"
guide = files["AGENTS.md"][task]
print("Read", guide)
print(files[guide])
```

[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-agentgovernance-practice-viz) <!-- code-viz link -->

You should see `review-guide.md` and an instruction to read the diff first.  A pointer is useful only if the reader follows it.  Trace the longer route below and stop at the first question you cannot answer.

1. Read `START_HERE.md` for the ground rules and reading order.
2. Read `CHARTER.md` for the mission and constraints.  List assumptions and clarify competing interpretations.
3. Check `docs/ROADMAP.md` for the active milestone.  A milestone gate requires a stop for review.  If the first phase permits only an inventory, documentation and scaffolding, leave features for later.
4. Read `.ai/CURRENT_TASK.md` for the active change, completion test and safe stopping point.
5. Read `.ai/SESSION.md` for the last verified result and next safe action.
6. Compare those claims with the commit history and working tree.  Choose the smallest change that meets the goal.  Limit edits to that change and test the result.

### Practice a handoff

Keep stable rules separate from frequent updates.  The case project uses six files in `.ai/`.

| File | When to update it |
|---|---|
| `CONTEXT.md` | The project description or reading order changes. |
| `CURRENT_TASK.md` | The active task, scope or completion criteria change. |
| `SESSION.md` | You complete a step, verify a result or identify the next safe action. |
| `KNOWN_ISSUES.md` | You confirm or resolve a defect or constraint. |
| `FUTURE_WORK.md` | You defer an idea outside the current milestone. |
| `AGENT_HANDOFF_KICKOFF.md` | A new session needs different startup instructions. |

Before stopping for any reason, update the task and session records.  Put a proposed change in a request for comments and preserve the reason for the final choice in a decision record.  Version the kickoff prompt with the project.  State the role, goal, authoritative files, required checks, prohibited actions and stopping condition.

Trade records with someone who has no chat history.  Ask them to name what they would verify first.  If they must guess, repair the record.

### Try a mid-session swap

An agent has spent 40 minutes refactoring a parser. Its quota runs out in about 10 minutes. Two of 14 tests fail. The handoff steps below are scrambled.

- **A.** Commit the passing subset as one logical change with its documentation.
- **B.** Append the scope, completed work, test output, remaining work and names of both failing cases to `SESSION.md`. Include the Next Safe Action.
- **C.** Stop taking on new work as soon as you see the limit approaching.
- **D.** Update the reality check in `CURRENT_TASK.md` with the command and the 12 passing tests out of 14. Name the first failing case as the immediate next task.
- **E.** Start a different agent with `AGENT_HANDOFF_KICKOFF.md`. Have it follow the reading order and state the mission, active task and Next Safe Action before it works.

Put A through E in order. Which omission would most likely lead the next agent to repeat or destroy work? Defend your choice. How could you tell whether the last two tests failed or never ran? Why ask the next agent to state the mission before continuing?

## Case B. Find a campsite

A browsing agent needed a site that matched the requested dates and constraints.  A browser can display availability in a visual control that the agent cannot reliably read.  Availability can change while the agent works.  Check the current view before committing.

Separate actions by consequence.  Reading a listing changes nothing.  Adding a site to a cart can be reversible.  Confirming a reservation or paying commits the user.  Show the actual selection and cost to a person before that step.  If the agent cannot verify a date, have it stop and say which field is uncertain.

Sketch the confirmation screen.  Which fields would let someone catch a changed reservation?  Identify where a person can cancel.

## Case C. Paginate conference proceedings

Adding a paper can move every later page.  The table of contents must agree with the entire document.  This is a **global invariant**.  A local edit can break it even when the edited entry is correct.

Use the agent to handle varied title-page formats.  Freeze the content, compute all page numbers in one deterministic pass and generate the contents from those results.  If content changes again, repeat the computation.  Name the check that proves the final contents match the document.

## Protect the work when the input is untrusted

Draw the path from a user request through retrieved content, memory and tools to the final action.  Mark where information crosses a trust boundary.  Model Context Protocol (MCP) connects agents to tools.  Each tool still needs to check authorization.

A direct prompt injection arrives in a user message.  An indirect one arrives inside material the agent reads, such as a webpage or document.  Text that sounds like an instruction can share the same context as the user’s request.  Treat retrieved content as data.  Recheck permissions outside the model, including when one tool’s output becomes another tool’s input.  Check what persists in memory across sessions.

Use the OWASP categories from the course’s 2023 list to review your diagram.

| Risk | Control to inspect |
|---|---|
| Prompt injection | Separate untrusted material from authority. Require confirmation for consequential actions. |
| Insecure output handling | Validate output before another system displays or executes it. |
| Training data poisoning | Record and review data provenance. |
| Model denial of service | Bound context, tool calls and resource use. |
| Supply chain vulnerabilities | Check the source and version of models, plugins and dependencies. |
| Sensitive information disclosure | Limit access to private data and check outgoing content. |
| Insecure plugin design | Enforce authorization inside each tool. |
| Excessive agency | Grant only the permissions the task needs. |
| Overreliance | Test claims against independent evidence. |
| Model theft | Restrict access and monitor unusual use. |

For the campsite agent, name what must stay confidential, which values must keep their integrity and which service must remain available.  Try a harmless test using synthetic data in an isolated system you control.  Check that an unexpected instruction in retrieved text cannot authorize a new action.  A canary is a planted marker.  If it reaches an outbound check, block the action, log the incident and alert the reviewer.  Never use a real key or private data for this test.

### Bound the damage

Never enable automatic approval on an unrestricted host.  The case project used a disposable, privilege-restricted container with only the project mounted.  Agents shared the environment and used local inference for routine work.  Repeated low-value prompts risk approval fatigue.  Reserve human decisions for actions that carry real consequences.

The mounted repository survives the container.  A destructive command can still damage it.  Use version history, narrow permissions and charter prohibitions.  Keep secrets outside the workspace.  Before allowing a write, ask whether a read would suffice and whether you could undo the change.

Use **privilege separation**. Give the agent that summarizes incoming email permission to read messages. Keep permission to send mail separate. If a message tricks the summarizer into trying to forward private information, which permission would it need to finish the action?

### Respond to an incident

A fictional support agent can answer questions, look up orders and issue refunds up to $50.  A customer reports that it requested card details through an unfamiliar address.

1. Contain the problem first.  Stop unsafe responses and preserve logs before they expire.
2. Identify the first and most recent affected sessions.  Check retrieved passages, tool calls and knowledge-base changes.
3. Remove the unsafe content and address the missing controls.  Check outbound destinations against the approved list.
4. Reproduce the incident with synthetic data in isolation.  Verify that the action is blocked and monitor after recovery.

Return to your five questions.  For each case choose the repair that belongs in a written rule, a deterministic check or a human decision.  State what evidence a new reviewer would need.

## Reflection Prompt

The practice exercises and reflections here are optional.  You do not submit them for a grade.

### Case reviews

**Personal level:** In each case, the human's judgment moved up a level: from doing the task directly to specifying, gating, and verifying work done by an agent.  Which of these three higher-level roles (specifier, gatekeeper, verifier) comes most naturally to you, and which would require the most deliberate practice to develop?

**Technical level:** The autopsy protocol asks five questions in a fixed order.  Design a sixth question that you believe is missing: one that would have surfaced an additional important lesson from at least one of the three cases.  Justify your addition.

**Societal level:** In each case, the human retained meaningful control: reviewing changes, confirming reservations, restructuring the pagination workflow.  As agentic systems become faster and more capable, the economic incentive will be to remove those human gates.  For each case, state the minimum level of human oversight you would require if the stakes were higher (the migration is for a medical records system, the booking is for a charter flight, the document is a legal brief).  Does your answer change based on the stakes, and if so, what principle underlies that change?

### Untrusted content

**Personal level:** Before today, had you considered that the text on a webpage you ask an AI to read could be used to attack you?  How does learning about indirect prompt injection change the way you think about using AI agents to browse the web, summarize documents, or read your email on your behalf?

**Technical level:** Prompt injection works because the model cannot reliably distinguish "instructions I should follow" from "data I should process."  This is not a bug that will be patched in the next model release; it reflects something deep about how LLMs work (they are trained to follow instructions in text, and they receive all text through the same context window).  Given that this limitation may persist for years, what does responsible deployment of an agentic system look like today?  List three concrete requirements you would impose before deploying an agent that can send email on a user's behalf.

**Societal level:** Prompt injection is a class of attack with no complete technical fix.  The defense requires a combination of architectural choices (minimal permissions, sandboxing, output validation) and human oversight (approving outbound actions, monitoring for canary triggers).  As AI agents become more autonomous and handle more sensitive tasks, what does this mean for the organizations deploying them?  Who bears responsibility when an injection attack causes real harm: the developer, the deploying organization, or the user who authorized the agent?


### Agent rules

*Personal:* Which document in this system would you *actually* keep updated under deadline pressure, and which would silently rot first?  What does your answer tell you about where automation (a commit hook, a session-end checklist) should enforce what discipline will not?

*Technical:* In your notebook: the charter, the `.ai/` directory, and the kickoff prompt all redundantly encode some of the same rules.  Is that redundancy a defect (violating "one canonical page per topic") or a feature?  Under what specific failure conditions does the redundancy pay for itself?

*Societal:* This tutorial's system lets one person supervise a rotating cast of autonomous agents doing months of engineering.  If this pattern generalizes, what happens to the apprenticeship pipeline: the junior roles where human engineers traditionally learned judgment by doing the small tasks agents now do?  Who writes the charters in twenty years, and where did they learn how?

## Further Reading

- Anthropic engineering blog.  "How we built our multi-agent research system" (2025, online), on verification and state in long-running agents.
- Yao et al. "WebShop" and successors on web agents (2022 onward), for the perception problems of Case B.
- The judge you build in the Judge Pipeline Workshop, and the judge-and-refine loop in the Measuring Multi-Agent Patterns tutorial that reuses it, which industrialize the verification mindset of all three cases.
- The course template set for this tutorial: [Agent Operating System Templates](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/README.md).
- Andrej Karpathy.  "Software 2.0."  *Medium* (2017).  The framing that motivates treating specs and docs as the durable program.
- The Menon Lab.  "The Karpathy CLAUDE.md: Four Rules That Fix AI Coding Agents." https://themenonlab.blog/blog/karpathy-claude-md-four-rules-ai-coding-agents: the community distillation compared with the charter in Case A.
- AI Builder Club.  "Karpathy's agents.md: What It Is and Why It Matters." https://www.aibuilderclub.com/blog/karpathy-agents-md-framework: on instruction files as the control layer for coding agents.
- This course: [The Karpathy Coding Approach]({{ site.baseurl }}/Tutorials/AgentSkills#the-spectrum-of-agent-instruction) (the workflow this tutorial governs), [Skills: Design One, Then Measure It](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-skills.md) (the `AGENTS.md` layer beneath the charter), and [Terminal and Filesystem Isolation for Agent Safety]({{ site.baseurl }}/Tutorials/Shell) (the sandbox layer beneath the devbox).
