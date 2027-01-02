---
layout: textbook
permalink: /Tutorials/OrchestrationPatterns
redirect_from:
  - /Tutorials/HandoffProtocols
  - /Tutorials/ProductionAssistant
title: 'CS357: Foundations of Artificial Intelligence - Orchestration Patterns, Handoff, and Production Operations'
info:
  coursenum: CS357
  purpose: "To practice a fixed pipeline, a router, and a supervisor loop on one task, to count what each costs, to coordinate two agents through a durable medium with claims, and to see the gates and routines that make an agent safe to run unattended."
  eyebrow: "Tutorial"
  numbering: false
tags:
- orchestration
- agents
- multi-agent
- handoff
- production
---

## About This Tutorial

Three ways to connect small agents: a fixed pipeline, a router, and a supervisor loop in which a model picks the next move. This tutorial practices each on one small task, counts what each costs in model calls, then adds the two things a real system needs: a handoff protocol so two agents can share work without seeing each other's context, and the gates and routines that let an agent run unattended.
{: .tb-lede}

Part I runs the three patterns on the same club digest. Part II states the four rules of a claim protocol and separates the rules the medium enforces from the ones that are only advisory. Part III is the production layer: a three-file contract, confirmation gates, governed autonomy, no-agent routines, and a robustness harness. Part IV is your own task. Nothing here is collected or graded.

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|---|---|---|
| **Fixed pipeline** | A sequence of model calls whose order you wrote before the run; each stage sees only the previous stage's output | extract, draft, polish |
| **Check in code** | A test at a seam for a property a program can verify without a model | `check_times` |
| **Router** | One classification into a closed set of labels, then a dispatch; anything outside fails closed to a person | event, change, question, or `needs_human` |
| **Supervisor loop** | A loop in which a model chooses the next sub-agent each turn, or stops | `supervise` |
| **Roster** | The fixed menu of sub-agents; an unknown name is refused | `ROSTER` |
| **Budget** | A hard ceiling on turns, set in configuration rather than in the prompt | `CONFIG["spawn_budget"]` |
| **Fail closed** | When output cannot be parsed or trusted, stop or hand it to a person | the malformed-decision stop |
| **Durable medium** | Something outside both agents that survives either crashing | `handoff/` with `inbox/`, `claimed/`, `done/` |
| **Claim** | A mark, visible through the medium alone, that says "this item is mine" | a rename into `claimed/` plus a `.claim` file |
| **Stale claim** | A claim whose holder has stopped writing longer than the protocol allows | `claimed_at` older than `STALE_AFTER` |
| **Enforced vs advisory** | Enforced rules hold no matter what the agents do; advisory rules hold only because both follow them | a rename is atomic; a staleness timeout is not |
| **Confirmation gate** | A rule that an irreversible action needs fresh, explicit approval at the moment of execution | "drafting is permitted; sending is not" |
| **Governed autonomy** | An unattended agent may propose anything but execute only what its policy classifies as safe | Autorun, Queue, Forbidden |
| **No-agent routine** | A scheduled job implemented as a deterministic script with no LLM in the call | the morning brief |
{: .tb-full}

---

# Part I: The Three Patterns on One Task

The task is the nightly club digest: five raw messages go in, one short digest comes out with every day and time intact. `CONFIG` holds the settings you own, outside any prompt. A scripted stand-in plays the model, and it makes two mistakes on purpose: the polish stage changes "Thursday" to "Friday", and the classifier returns a label outside the closed set.

<!-- run: id=cs357-tut-orchestrationpatterns-1 viz=env -->
```python
# Section 1: the task, the settings you own, and a scripted stand-in for the model.
import json
import re

MESSAGES = [
    "Chess club meets Thursday at 7pm in Olin 107.",
    "Hawk Hacks is Saturday at 10am in IDDC. Bring laptops!",
    "Ultimate frisbee pickup moved to Sunday at 2pm on the quad.",
    "Does anyone know if the library is open late during finals?",
    "Free pizza in the lobby, first come first served.",
]

CONFIG = {"spawn_budget": 6, "temperature": 0.0, "seed": 42}   # yours, not the model's

EXTRACT = "Extract every event as 'name | day | time | place', one per line. Output only the lines."
DRAFT   = "Write a friendly digest of these events for students, one sentence per event."
POLISH  = "Edit the digest for concision and warmth. Keep every day and time."
CLASSIFY = "Classify the message as exactly one word: event, change, or question. Output only that word."

EVENT = re.compile(r"^(?P<name>.+?) (?:meets|is|moved to) (?P<day>\w+day) at (?P<time>\d+(?:am|pm)) "
                   r"(?:in|on) (?P<place>[^.!]+)")
CALLS = []   # every model call, so each pattern's cost can be counted

def stand_in(system, user):
    """Not a language model: fixed rules per role, so every intermediate output is
    visible and repeatable.  Part III replaces this function with a real model call."""
    if system == EXTRACT:
        rows = []
        for line in user.splitlines():
            m = EVENT.match(line.strip())
            if m:
                rows.append(" | ".join(m.group("name", "day", "time", "place")))
        return "\n".join(rows)
    if system == DRAFT:
        out = []
        for row in user.splitlines():
            name, day, time, place = [x.strip() for x in row.split("|")]
            out.append(f"{name} is on {day} at {time} ({place}).")
        return " ".join(out)
    if system == POLISH:   # the scripted mistake: a fact changes during editing
        return user.replace(" is on ", ": ").replace("Thursday", "Friday")
    if system == CLASSIFY:
        if "moved" in user or "cancel" in user:
            return "change"
        if user.rstrip().endswith("?"):
            return "question"
        return "event" if EVENT.match(user) else "announcement"   # outside the closed set
    return ""

def llm(system, user):
    """The one function every pattern calls.  Here it is the stand-in."""
    CALLS.append(system[:24])
    return stand_in(system, user)

print(f"{len(MESSAGES)} messages; settings {CONFIG}")
print(repr(llm(CLASSIFY, MESSAGES[0])), repr(llm(EXTRACT, MESSAGES[0])))
CALLS.clear()
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-orchestrationpatterns-1) <!-- code-viz link -->

**A fixed pipeline.** You wrote the order: extract, draft, polish. After the last stage, a check in code runs. The check is not a fourth model call: a program can verify exactly whether "Thursday at 7pm" appears in the digest, so a program does the verifying. When the check fails, the pipeline stops for a stated reason and returns the last version that passed, with the problem attached.

```python
def check_times(facts, text):
    """A check in code, not a model: every extracted day and time must survive into the text."""
    missing = []
    for row in facts.splitlines():
        fields = [x.strip() for x in row.split("|")]
        if len(fields) != 4:
            if row.strip():
                missing.append(f"unreadable fact line: {row.strip()}")
            continue
        name, day, time, _ = fields
        if f"{day} at {time}" not in text:
            missing.append(f"{name}: {day} at {time}")
    return missing

def digest_pipeline(messages):
    facts = llm(EXTRACT, "\n".join(messages))
    draft = llm(DRAFT, facts)
    final = llm(POLISH, draft)
    missing = check_times(facts, final)
    if missing:                        # stop condition: never ship a digest that lost a fact
        return draft, missing
    return final, []
```

The polish stage breaks the fact on purpose, and the check catches it. The pipeline costs exactly three calls, and you can say so before it runs, because you wrote the order.

**A router.** A router classifies each message once, into one label from a closed set, then dispatches it. Events and changes go on to the digest, questions go to a FAQ queue, and anything outside the set goes to a person. The closed-set guard is one line: `if label not in ROUTES: return label, "needs_human"`. A router that maps an unknown label to a default is the silent fallback this pattern refuses. Routing the five messages costs five calls.

**A supervisor loop.** Now a model decides each turn which sub-agent runs next or whether to stop. Everything that keeps the loop safe lives in your code, not in the supervisor: the roster (only `extractor`, `writer`, `polisher` exist), the budget (`CONFIG["spawn_budget"]`, six turns), a refused stop (the answer must pass `check_times` first), and four stop conditions, each a `return` with a named status: the check passed, the decision was not valid JSON, the same sub-agent was asked for the same input twice, or the budget ran out. Every early stop returns the newest text that passed the check, never just the newest text.

```python
ROSTER = {"extractor": EXTRACT, "writer": DRAFT, "polisher": POLISH}

def supervise(task, decide, budget=CONFIG["spawn_budget"]):
    transcript, seen, facts = [], set(), None
    def best():                                        # the newest text that passed the check
        ok = [t["result"] for t in transcript if t.get("check") == "ok"]
        return ok[-1] if ok else None
    for turn in range(1, budget + 1):
        CALLS.append("SUPERVISOR")                     # the supervisor's own decision is a model call
        raw = decide(task, transcript)
        try:
            step = json.loads(raw)
        except json.JSONDecodeError:                   # stop condition: fail closed
            return {"status": "stopped: malformed decision", "answer": best(), "turns": turn}
        if step.get("action") == "stop":
            missing = check_times(facts, step.get("answer", "")) if facts else ["no facts yet"]
            if not missing:
                return {"status": "done", "answer": step["answer"], "turns": turn}
            transcript.append({"agent": "supervisor", "error": f"stop refused, missing {missing}"})
            continue
        agent, text = step.get("agent"), step.get("input", "")
        if agent not in ROSTER:                        # closed roster, like the router's labels
            transcript.append({"agent": agent, "error": "unknown sub-agent"})
            continue
        if (agent, text) in seen:                      # stop condition: the same call twice is a loop
            return {"status": f"stopped: repeated call to {agent}", "answer": best(), "turns": turn}
        seen.add((agent, text))
        result = llm(ROSTER[agent], text)
        entry = {"agent": agent, "result": result}
        if agent == "extractor":
            facts = result
        elif facts:
            entry["check"] = check_times(facts, result) or "ok"
        transcript.append(entry)
    return {"status": f"stopped: budget of {budget} turns reached", "answer": best(), "turns": budget}
```

**The cost table.** The supervisor spent three times the pipeline's calls to reach the same checked draft, and it reached that draft only because your code refused its stop and capped its turns. The lesson is the deck's heuristic: **choose the least dynamic pattern that solves the problem.** A cost table without the "stopped because" column is misleading: a chatty supervisor that costs one call and answers in prose is the worse result.

---

# Part II: Handoff Through a Durable Medium

Two agents are pointed at the same task list. Neither can see the other's context window. Agent A starts a task; an hour later Agent B looks at the same list. How does B know the task is taken, what if A crashed halfway, and how does B know a file in `done/` was finished rather than abandoned? A claim protocol answers this on a durable medium: a repository, an issue thread, or a folder on disk.

The folder has three zones: `inbox/` for unclaimed tasks, `claimed/` for the task plus a `.claim` file and an append-only `.notes` file, and `done/` for the task plus a `.result.md`. The four rules are: how to claim (move the task, then write `claimed_by` and `claimed_at`); what a second agent does on seeing a claim (skip, wait, or take); when a claim is stale and who may break it (a number and a name); and what done looks like (a `.result.md` beside the task). Write each rule as a path and a condition; "agents should coordinate" is not a rule anyone can check.

<!-- run: id=cs357-tut-handoffprotocols-1 viz=env -->
```python
import os, json, time, shutil

ROOT = "handoff-demo"
shutil.rmtree(ROOT, ignore_errors=True)
INBOX, CLAIMED, DONE = (os.path.join(ROOT, "handoff", d) for d in ("inbox", "claimed", "done"))
TRACE = os.path.join(ROOT, ".ai", "trace.jsonl")
for d in (INBOX, CLAIMED, DONE, os.path.dirname(TRACE)):
    os.makedirs(d, exist_ok=True)

STALE_AFTER = 300
TRACE_ID = "t-task7"

def log_action(agent, action, task, rule, **fields):
    record = {"ts": round(time.time(), 3), "trace_id": TRACE_ID, "agent": agent,
              "action": action, "task": task, "rule": rule}
    record.update(fields)
    with open(TRACE, "a") as f:
        f.write(json.dumps(record) + "\n")

def claim(agent, name):
    src, dst = os.path.join(INBOX, name), os.path.join(CLAIMED, name)
    try:
        os.rename(src, dst)              # atomic on one disk: one caller wins
    except FileNotFoundError:
        log_action(agent, "skip", name, "handoff-protocol#9")
        return False
    with open(dst + ".claim", "w") as f:
        json.dump({"claimed_by": agent, "claimed_at": time.time()}, f)
    log_action(agent, "claim", name, "handoff-protocol#8")
    return True

def take_if_stale(agent, name):
    with open(os.path.join(CLAIMED, name + ".claim")) as f:
        c = json.load(f)
    notes = os.path.join(CLAIMED, name + ".notes")
    newest = c["claimed_at"]
    if os.path.exists(notes):
        newest = max(newest, os.path.getmtime(notes))
    idle = time.time() - newest
    if c["claimed_by"] == agent or idle < STALE_AFTER:
        log_action(agent, "wait", name, "handoff-protocol#10", idle_s=int(idle))
        return False
    with open(os.path.join(CLAIMED, name + ".claim"), "w") as f:
        json.dump({"claimed_by": agent, "claimed_at": time.time(), "taken_from": c["claimed_by"]}, f)
    log_action(agent, "break-claim", name, "handoff-protocol#10", idle_s=int(idle), taken_from=c["claimed_by"])
    return True
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-handoffprotocols-1) <!-- code-viz link -->

The whole claim rule rests on one fact: a rename cannot half-happen. A check-then-act claim (look, then copy) can double-win, which the second cell demonstrates over a hundred rounds.

<!-- run: id=cs357-tut-handoffprotocols-2 viz=env -->
```python
import os, shutil, tempfile, threading, time

def rename_claim(src, dst):
    try:
        os.rename(src, dst)              # one step: it happens or it does not
        return True
    except FileNotFoundError:
        return False

def check_then_act_claim(src, dst):
    if not os.path.exists(src):          # step 1: check
        return False
    text = open(src).read()
    time.sleep(0.01)                     # anything can happen between the steps
    open(dst, "w").write(text)           # step 2: act
    try:
        os.remove(src)
    except FileNotFoundError:
        pass
    return True

def race(claim_fn, rounds=100):
    double = 0
    for _ in range(rounds):
        root = tempfile.mkdtemp()
        src = os.path.join(root, "task-7.md")
        open(src, "w").write("one task")
        start = threading.Barrier(2)
        winners = []
        def agent(who):
            start.wait()
            if claim_fn(src, os.path.join(root, f"claimed-by-{who}.md")):
                winners.append(who)
        threads = [threading.Thread(target=agent, args=(w,)) for w in "AB"]
        for t in threads: t.start()
        for t in threads: t.join()
        if len(winners) > 1:
            double += 1
        shutil.rmtree(root)
    return double

print("rename:         rounds with two winners =", race(rename_claim))
print("check then act: rounds with two winners =", race(check_then_act_claim))
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-handoffprotocols-2) <!-- code-viz link -->

**Enforced versus advisory.** Some rules hold no matter what the agents do; others hold only because both agreed. On one disk, only one agent wins a claim, because `os.rename()` is atomic. Across a synced folder, each machine's rename succeeds on its own disk and the sync service later leaves a conflicted copy, so the same rule is advisory. GitHub enforces the merge (a pull request merges once) but not the claim (several assignees are allowed). Put your most important rule where the medium enforces it, and say what an agent does when an advisory rule is clearly broken; for a conflicted copy, stop and ask. Every clause in a `SKILL.md` is a request to the model, not a rule the harness enforces; the medium enforces the rename and the merge.

**One trace line per action.** Every claim, skip, wait, takeover, and finish writes one JSON line to `.ai/trace.jsonl`, each with a `rule` field naming the rule that allowed it. Store identifiers and measurements, never prompt text or task text. A trace without the rule tells you what happened; a trace with it tells you what to change.

---

# Part III: Production Operations

A production assistant is governed by documents the same way a coding agent is. At the vault or repository root live three files with distinct jobs: `AGENTS.md` (the environment contract: zones, read order, write discipline), `SYSTEMPROMPT.md` (the standing prompt: habits, clarification protocol, escalation), and `LLMMEMORIES.md` (the self-updating memory, appended with dated entries, never silently rewritten). Where they overlap, the stricter requirement applies.

**Confirmation gates.** The standing prompt defines gate categories: file system, external communications, version control, web or cloud publishing, financial or credentialed actions, and a batch threshold. One umbrella rule: a general "go ahead and handle everything" does not constitute confirmation for actions in those categories; each gate needs its own confirmation at the moment of execution. Drafting is permitted without confirmation; sending is not.

**Governed autonomy.** An unattended agent may propose any action but execute only what its policy classifies as safe. The policy has three lanes: **Autorun** (execute and write an audit row: update a task, send a digest to the owner, open a draft pull request), **Queue** (store as a proposal and wait for approval: send email to a third party, merge, deploy, any financial transaction), and **Forbidden** (refuse outright: write a secret to the vault, exfiltrate a credential, send regulated personal data to a cloud service). The classification does the scaling: routine actions move into Autorun with an audit row, so the queue stays short enough that each item gets real attention. The failure to fear is not too many gates but gates so noisy that approval becomes a reflex.

**No-agent routines.** The scheduled layer is mostly deterministic scripts with no LLM in the loop: a morning brief, a deadline radar, a weekly digest, and watchdogs that are silent on success and alert only on actionable failure. A script that finds nothing prints nothing. After a restart, a catch-up policy collapses the downtime into one missed-execution event and runs the job exactly once, rather than replaying every missed interval.

**The robustness harness.** Against pools of weak, load-balanced models, the system makes weak intelligence produce trustworthy work. Role routing keeps the verifier distinct from the executor. A two-gate protocol restates the goal as intent-level success criteria, then presents a plan with a concrete check for each criterion; after approval the criteria are frozen. A coverage matrix on disk tracks requirement to criterion to plan step to check to status. A fresh sub-agent, given only the frozen criteria and the artifact, blind cross-checks the work. The assistant may canonize a new skill or memory only from runs that passed the final reconciliation gate, stamped with provenance, so the system never learns from its own unverified work.

**The living runbook.** The assistant's own infrastructure becomes pages in the vault: an environment-topology table, a service-ownership table so two instances do not silently duplicate a capability, a known-issues ledger with stable IDs, a skills inventory with a reconstruction manifest that never copies secrets, and a names-never-values rule for credentials. Intelligence is cheap and replaceable; the written operating system around it is what persists across model swaps.

<!-- run: id=cs357-tut-productionassistant-practice-viz viz=env -->
```python
sources = {"approval rule": "charter", "known fact": "memory", "proposed task": "plan"}
for question in ("approval rule", "known fact", "proposed task"):
    print(question, "belongs in", sources[question])
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-productionassistant-practice-viz) <!-- code-viz link -->

---

## Unattended Loops {#unattended-loops}

A loop that removes you from the gate entirely: the agent finishes, a script restarts it, and it keeps going while you sleep.  Each iteration begins with a fresh context window, and the memory lives on disk.  The *Karpathy Loop and the Gauntlet Loop* deck introduces the habit; this is the reference.

| Pattern | What it is | How it stops | Safety model |
|---|---|---|---|
| **Ralph loop** (Geoffrey Huntley) | A brute-force `while` loop that re-runs the same prompt file | A human stops it, or a "task complete" check trips | The test suite plus `git revert` |
| **autoresearch** (Karpathy's variant) | The same loop pointed at ML research instead of code | A target validation metric is reached | The metric is the guardrail; a worse score is discarded |
| **gnhf** ("good night, have fun") | An overnight orchestrator that splits a goal into small steps | A step budget, or the goal's acceptance check | Success commits; failure runs `git reset --hard`; worktrees isolate parallel agents |
| **firstmate** (a "crew") | An agent distro that turns one general agent into a coordinated crew | You end the primary session | One primary session delegates to sub-agents |

The controls that must exist before you let a loop run itself:

1.  A step budget, so a stuck loop cannot run up a bill.
2.  An acceptance check the loop cannot edit: held-out tests, a metric, or a rubric kept outside the files the agent may touch.
3.  Per-step rollback on a dedicated branch, so a failed iteration leaves nothing behind.
4.  Fresh context each iteration, with the state in `.ai/` and `git` rather than in a conversation.
5.  A human gate before merge.  The loop may commit to its branch all night; it does not merge to `main`.

---
# Part IV: Try One Pattern on Your Own Task

Choose a small task with an output you can check. Write it in one sentence as input and output. Ask the deciding question: can you list the steps and their order before the run starts? If yes, start with a pipeline. If each input is one of a few kinds and each kind has one handler, put a router in front. Use a supervisor only if the next step depends on what an earlier step finds. Write one check a program can do; if you cannot write any check without a model, write that down, because it is the problem the critique-and-judge session takes up. Predict the number of model calls, run it, and record what actually happened.

## Where This Goes Next

The [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate) grades the budget, the fail-closed parse, and the call counts. [Measuring Multi-Agent Patterns]({{ site.baseurl }}/Tutorials/MultiAgentMeasurement) asks whether the loop earns its calls, and [Agent Teams]({{ site.baseurl }}/Tutorials/AgentTeams) composes these patterns into a project team.

## Further Reading

- [Orchestration and Multi-Agent Patterns](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-orchestrationworkshop.md), the in-class build-along
- [Agents That Talk, Observability, and Handoff Protocols](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-observability.md), Parts II and IV
- [Agent Skills and Plugins]({{ site.baseurl }}/Tutorials/AgentSkills), for where skills live and why every clause is a request
- [Governing Coding Agents]({{ site.baseurl }}/Tutorials/AgentCaseStudies), for the read-order funnel and the `.ai/` directory
- The [agent templates](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/README.md), including `AGENT_HANDOFF_KICKOFF.md` and `SESSION.md`
- Anthropic engineering blog, "Building Effective Agents" (2024)
