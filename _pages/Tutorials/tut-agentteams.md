---
layout: textbook
permalink: /Tutorials/AgentTeams
redirect_from:
  - /Tutorials/GroupCharter
  - /Tutorials/AgentProjectDesign
  - /Tutorials/ProjectCoordination
title: 'CS357: Foundations of Artificial Intelligence - Agent Teams, Project Design, and Team Coordination'
info:
  coursenum: CS357
  purpose: "To design specialist agent teams around inspectable shared state, set up an agent-ready repository with safe permission boundaries, and coordinate a human project team with a charter, timeline, decision log, and retrospectives."
  eyebrow: "Tutorial"
tags:
- agents
- teams
- project
- orchestration
- permissions
---

## About This Tutorial

Both human teams and multi-agent systems fail for the same reasons: unclear ownership, hidden state, and decisions that get lost between sessions.  This tutorial brings together three references used across the Final Project: specialist agent team topologies, designing a repository for agents (including permission boundaries and `--auto`), and the short coordination artifacts every human team uses each sprint.  For role rotation and grading procedures, see [Working as a Team]({{ site.baseurl }}/Projects/Teams).
{: .tb-lede}

---

## Part I: Agent Teams and the Blackboard

A single monolithic prompt degrades as a task accumulates conflicting roles (researcher, writer, critic, verifier).  Splitting work into **specialist agents** keeps each prompt short, focused, and independently testable.

- **Pipeline:** Fixed sequence (`A -> B -> C`); predictable and easy to debug.
- **Hub-and-spoke (supervisor):** One coordinator routes tasks to specialists and aggregates results; enforces a turn budget so loops always terminate.
- **Blackboard (shared state):** Agents read and write named fields on a shared board (or files in a git repo) rather than passing giant chat transcripts.  Every intermediate artifact is inspectable and reproducible.

<!-- run: id=cs357-tut-agentteams-practice-viz viz=env -->
```python
board = {}
board["draft"] = "Accept empty input."
board["review"] = "Define the output for empty input."
print(board["draft"])
print(board["review"])
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-agentteams-practice-viz) <!-- code-viz link -->

---

## Part II: Designing a Project for Agents

Treat the repository as durable memory: context dies when a tab closes, so decisions, rules, and handoffs belong in tracked files.

- **Four places an instruction can live:** `CHARTER.md` (mission, ranked values, non-goals), `AGENTS.md` (repo conventions and boundaries every agent reads), `SKILL.md` (reusable procedure for one recurring job), and `opencode.json` (code-enforced `permission` rules).
- **Three safety properties:** **Observability** (you see what ran), **Isolation** (a container limits what the agent can reach), and **Reversibility** (a clean git tree lets `git checkout --` undo bad edits).
- **Traceability and handoffs:** Link each commit or change back to a requirement or decision, and end every work session with a short handoff note naming what finished, what is verified, and the next concrete step.

## Yolo mode, and the one place it belongs

**Yolo mode** means running an agent with its permission gates switched off, approving its own actions without asking.  `opencode` spells it two ways:

1. The one-command flag `--auto`, which auto-approves every permission that is not explicitly denied for that single run:

```bash
opencode run --auto "clean up the build"
```

2. A permissive `permission` block in `opencode.json`, which stays active across every session until you revert it:

<!-- run: id=cs357-tut-agentprojectdesign-1 viz=show -->
```json
{
  "permission": {
    "*": "allow"
  }
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentprojectdesign-1) <!-- code-viz link -->

> **Safety rule:** Neither belongs on work you care about.  Yolo mode is legitimate in **one** situation: inside a scoped container, on a clean git tree, when you are deliberately measuring what an ungated agent does.  Remove any of those three conditions and observability, isolation, and reversibility fail together.  Note that explicit `deny` rules still hold under `--auto`; put operations you never want attempted under `deny`, not `ask`.
{: .tb-warning data-title="Watch out"}

**Remote runs (`serve` and `--attach`):** You can run `opencode serve --hostname 0.0.0.0 --port 4096` (or `opencode web`) on the machine holding the repo and attach from another device with `opencode run --attach`.  Always set `OPENCODE_SERVER_PASSWORD` first: an unauthenticated agent server is an open shell on its working directory, and an unattended remote run relies entirely on your `permission` block and container.

---

## Part III: Team Charter and Project Coordination

### Writing and Revisiting a Team Charter

Teams move through predictable stages (forming, storming, norming, performing) and do their best work with **psychological safety** (everyone can flag a risk or ask a question without embarrassment).  Write a short team charter in Week 2 covering:

1. **Goals and standards:** What quality bar the team commits to.
2. **Communication and response norms:** Primary channel, expected response window, and meeting schedule.
3. **Decision-making and conflict rules:** How disagreements are resolved (e.g., timeboxed discussion, then majority vote or instructor escalation).
4. **Workload and AI disclosure norms:** How roles rotate and how every member discloses and verifies AI-assisted contributions.

Revisit the charter at the midpoint (Week 11) to adjust any norm that stopped working.

## A GANTT-Style Timeline

A **GANTT chart** lays tasks out against time so you see what overlaps and what must finish first.  A plain table with one row per task and one column per sprint is enough:

```text
Task                      Owner    Needs     Sprint 1   Sprint 2   Sprint 3
Draft evaluation set      Ana      -         XXXX
Baseline pipeline         Ben      -         XXXX
Add retrieval tool        Chris    baseline             XXXX
Run evaluation            Ana      tool                 XX
Fix top two failures      Ben      eval                    XXXX
Final write-up            everyone fixes                           XXXX
```

Keep tasks to one or two days of work, give every task **one named owner**, list its dependencies, add slack, and update the chart at each sprint boundary.

<!-- run: id=cs357-tut-projectcoordination-practice-viz viz=env -->
```python
done = {"draft"}
tasks = {"review": {"draft"}, "publish": {"review"}}
for task, needs in tasks.items():
    print(task, "ready:", needs <= done)
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-projectcoordination-practice-viz) <!-- code-viz link -->

### Pre-Mortem, Standup, and Decision Log

- **Pre-mortem:** Before Sprint 1, imagine the project failed and list top risks with likelihood, impact, and one concrete action you will take *now* (e.g., agree on a backup stakeholder, time 10 local model runs early, rotate pipeline ownership).
- **Standup:** Short check-in answering three questions: *what did I finish, what is next, what is blocking me?*  Keep the notes as your team record.
- **Decision log:** Record `Date | Decision | Rejected | Why | Who` whenever the team makes a choice someone could revisit later (e.g., Chroma local vs. hosted vector DB).

## A Retrospective

At the end of each sprint, take fifteen minutes to answer three questions: *what worked, what did not, and what will we change?*

```text
Worked:      Pairing on the evaluation found two bugs quickly.
Did not:     We merged on the last night, and the demo broke.
Will change: Merge by the day before.  Ana owns the check.
```

Give the last line a single named owner, and open the next retrospective by checking whether the team kept that change.

---

## Exercises

1. **Map your project's blackboard.**  Sketch the named state keys (or repo files) your Final Project agents pass between steps.  *You've succeeded when* every step has one clear input, one output, and a deterministic check.
2. **Draft your Sprint 1 pre-mortem and decision log.**  Record three risks with immediate mitigations and two architectural decisions with rejected alternatives.  *You've succeeded when* every team member signs off on the same table.

## Reflection

- **Personal:** When has rotating roles taught you more than specializing, and when did specializing make the team faster?
- **Technical:** How does a blackboard or git-backed handoff make debugging a multi-agent system easier than reading a monolithic chat log?
- **Societal:** If one specialist agent in a pipeline is biased (e.g., a scorer), does decomposing the system make that bias easier or harder to detect?

## Further Reading

- Anthropic engineering blog.  "Building Effective Agents" (2024) and "How we built our multi-agent research system" (2025, online).
- Wu et al. "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation."  (2023).
- Hong et al. "MetaGPT: Meta Programming for Multi-Agent Collaborative Frameworks."  *ICLR* (2024).
