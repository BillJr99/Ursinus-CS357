<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-orchestrationworkshop.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Orchestration and Multi-Agent Patterns

Instead of making one agent smarter, we have several narrow agents work together.  A model with one focused job and a short prompt outperforms the same model juggling five jobs in one long context.  Across these two meetings you compare **pipeline → router → planner/supervisor** on one task (a nightly club digest: five raw messages in, one short digest out, every day and time intact), measuring the two things the [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate) grades: whether the loop stopped for a stated reason, and how many model calls it spent.

**Learning Goals:**
- Choose the least dynamic orchestration pattern that solves a task.
- Build and inspect fixed seams in a pipeline and a closed-set router.
- Bound loops with explicit safety controls (budget, idempotency, token check, escalation gate, checkpointing).
- Compare fixed orchestration against a dynamic supervisor on one task and measure the call cost.

---

## Directions and Group Roles

Work in your POGIL team (**Manager**, **Recorder**, **Presenter**, **Reflector**).  The **Manager** calls for a prediction before every cell runs; the **Recorder** keeps the Cost Table (Checkpoint 4); the **Presenter** reports which stop condition fired; the **Reflector** flags any decision handed to a model that plain code could make.

## Key Concepts

| Term | Plain-English Definition | Where You See It |
|---|---|---|
| **Orchestrator** | Code or an agent that coordinates sub-agents and combines their outputs | Extract → Draft → Polish |
| **Subagent** | A narrow specialist that finishes one task and returns its result | `PolishAgent` |
| **Fixed pipeline** | A sequence of model calls whose order you wrote before the run | Part II and Step 1 |
| **Seam** | The boundary where one agent's output becomes the next agent's input | A missing JSON field or changed date |
| **Check in code** | A deterministic test at a seam, without calling a model | `check_times` |
| **Router** | One classification into a closed label set, then dispatch to one specialist | Part II `route()` and Step 2 |
| **Planner / Supervisor** | A model that chooses the next sub-agent (or stops) each turn at runtime | Part IV and Step 3 `supervise` |
| **Roster / Budget** | Fixed menu of allowed sub-agents and hard ceiling on turns in config | `ROSTER`, `SPAWN_BUDGET` |
| **Fail closed** | Stop or hand off to a person when output cannot be parsed or trusted | Malformed JSON stop, `needs_human` |

## Today's Plan

1. Day 1: Part I, decomposition and the three foundational patterns; Part II, a pipeline and a router in code.
2. Day 2: Part III, loops that recover; Part IV, the supervisor loop; Part V, one task through all three patterns.
3. Part VI (self-paced): the same code on a real model.
4. Part VII (self-paced): exercises and reflection.

**Before you start:** Day 1 covers Parts I and II, and Day 2 covers Parts III to V. Part V's cells run in this page (run them in order). Parts II and IV run on your machine with local Ollama (`llama3.2`) and `requests`, or by hand in Open WebUI / Langflow on the no-code route.

---

# Part I: Decomposition

## 1.  Three Foundational Patterns

- **Pipeline (fixed sequence):** each stage's output is the next stage's input (`extract → draft → polish`).  Each stage gets a short prompt and sees only what it needs.  Use when you know the workflow in advance.  You built your first one in `persona_pipeline.py` ([starter](https://www.billmongan.com/Ursinus-CS357/files/persona-pipeline-starter.zip), [tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch#part-iv-the-persona-pipeline-code-enforced-visibility)).
- **Router (one decision, then dispatch):** a classifier picks one label from a closed set and dispatches to that specialist.
- **Planner (runtime decomposition):** when steps depend on what happens during the run, a planner writes and revises the step list under a hard step budget.

**Design rule:** **choose the least dynamic pattern that solves the problem.**  Pipelines before routers, routers before planners, planners before free-roaming autonomy.

## Model 1: Match the Pattern

| Task | Best Pattern? |
|---|---|
| Every night, summarize the day's club announcements into one digest email draft. | ? |
| Triage incoming help-desk tickets to hardware, software, or accounts queues. | ? |
| "Plan my study schedule for finals, adapting if I fall behind on a topic." | ? |

### Critical Thinking Questions

1. Assign a pattern (pipeline, router, or planner) to each row above and justify each in one sentence using the design rule.
   > *Hint: Ask whether the steps are known ahead of time (pipeline), a single classification (router), or must adapt at runtime (planner).*
2. In the triage task, the router sometimes invents a fourth category.  Give one prompt-only fix and one Python-only fix; which is more reliable?
   > *Hint: A prompt fix names the closed set explicitly; a Python fix rejects or routes any unknown label in code before dispatch.*
3. In the digest pipeline, how does inspecting the Extract → Draft seam make debugging faster than one large prompt?
   > *Hint: Checking the extracted facts separates an Extract mistake from a Draft mistake without guessing inside one big prompt.*

---

# Part II: A Pipeline and a Router in Code

## 2.  Small Agents, Explicit Seams

Each agent below has a one-sentence system prompt and returns intermediates so you can inspect every seam.  To run locally: start `ollama run llama3.2`, then run `python orchestration.py`.

> **Runs on your machine, not here.**  This cell talks to `localhost:11434`.

<!-- run: id=cs357-liascript-orchestrationworkshop-2 viz=agent record -->
```python
import requests

def llm(system, user, temperature=0.0):
    """
    Call a locally running LLM via Ollama.
    system: the agent's role and constraints (kept short on purpose)
    user:   the actual input this agent should process
    temperature=0.0: deterministic output for predictable pipelines
    """
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": "llama3.2", "stream": False,
            "options": {"temperature": temperature, "seed": 42},
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}, timeout=120)
        return r.json()["message"]["content"].strip()
    except Exception as e:
        print(f"[orchestration:llm] {e}")
        import traceback; traceback.print_exc()
        return ""

# --- Pipeline: extract -> draft -> polish ---
# Each stage sees only what it needs; intermediate outputs are inspectable.

def digest_pipeline(raw_announcements):
    # Stage 1: Extract structured facts from raw text
    # Output: one line per event, in a predictable format
    facts = llm(
        "Extract every event as 'name | date | location', one per line. Output only the lines.",
        raw_announcements
    )
    # Stage 2: Draft a human-readable summary from the structured facts
    # Note: the draft stage never sees the raw announcements, only the extracted facts
    draft = llm(
        "Write a friendly 3-sentence digest of these events for students.",
        facts
    )
    # Stage 3: Polish for length and tone
    final = llm(
        "Edit for concision and warmth. Keep under 60 words.",
        draft
    )
    return facts, draft, final  # return all intermediates for inspection and debugging

raw = (
    "The chess club meets Thursday at 7 in Olin 107. "
    "Hawk Hacks is Saturday 10am in IDDC. Bring laptops! "
    "Ultimate frisbee pickup moved to Sunday 2pm on the quad."
)
facts, draft, final = digest_pipeline(raw)
print("EXTRACTED FACTS:\n", facts)
print("\nDRAFT:\n", draft)
print("\nFINAL DIGEST:\n", final)

# --- Router: classify input, then dispatch to the right specialist ---
# The router makes ONE decision; the specialist does the actual work.

SPECIALISTS = {
    "hardware": "You fix physical computer problems. Give exactly 2 concrete troubleshooting steps.",
    "software": "You fix application and software problems. Give exactly 2 concrete steps.",
    "accounts": "You handle login, password, and account access issues. Give exactly 2 concrete steps.",
}

def route(ticket):
    # Router: classify into exactly one of the allowed labels
    # The closed-set guard below handles cases where the model invents a new category
    label = llm(
        "Classify the ticket as exactly one word: hardware, software, or accounts. Output only that word.",
        ticket
    ).lower()
    # Guard: if the model returns something unexpected, default to "software"
    # This is a code-level fix; a prompt-level fix would say "output ONLY one of these three words"
    label = label if label in SPECIALISTS else "software"
    # Dispatch to the appropriate specialist
    response = llm(SPECIALISTS[label], ticket)
    return label, response

for ticket in [
    "My laptop screen flickers and goes completely black after five minutes.",
    "I cannot log into the campus portal after the password reset last night."
]:
    label, response = route(ticket)
    print(f"\n[Category: {label}]\nTicket: {ticket}\nResponse: {response}")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-orchestrationworkshop-2) <!-- code-viz link -->

## Model 2: Reading the Seams

### Critical Thinking Questions

4. Connect the one-sentence system prompt per stage to the "lost in the middle" problem in long contexts.
   > *Hint: Shorter prompts keep the task instruction at the edges of context instead of burying it in the middle of a long prompt.*
5. `route()` quietly falls back to `"software"` on an unknown label.  When is a silent default harmful, and what does a loud fail-closed guard look like?
   > *Hint: A silent default hides misclassifications by sending accounts tickets to software; a loud failure logs or routes to a human.*
6. If `polish` changes `"Thursday at 7"` to `"Friday at 7"`, where would you add a check, and should that check be a model or plain code?
   > *Hint: Compare a deterministic check after polish against the extracted facts versus asking another model to verify.*

> **Common Misconception:** More agents do not automatically mean more reliability.  Errors at seams compound silently unless you return and inspect every intermediate.

By the design rule in this deck, a team should reach for a planner agent only when:

[( )] The task involves more than two steps
[( )] Maximum autonomy is a project goal
[(X)] The sequence of steps cannot be determined before runtime
[( )] The budget allows a larger model

---

# Part III: Loops That Recover

## Four Loop Architectures

The **inner loop** generates tokens for one completion; the **outer loop** chooses actions, calls tools, and updates context.  Most failures happen in the outer loop.

| Pattern | Core Idea | When to Use It | Primary Failure Mode |
|---|---|---|---|
| **Simple Loop** | Act, observe, repeat until done or step cap | Short, well-defined tasks | Infinite loop if done signal never fires |
| **ReAct** (Yao et al., 2022) | Write `Thought:`, then `Action:`, then `Observation:` | Auditable multi-step tool use | Context fills and truncates earlier steps |
| **Reflexion** (Shinn et al., 2023) | After a failed attempt, store a short "lesson" in episodic memory for the next attempt | Repeated tasks with a clear pass/fail signal | Bad self-critique stores bad lessons that degrade future runs |
| **Tree-of-Thought** (Yao et al., 2023) | Branch into `k` candidates per step, score each with an LLM, expand the best | High-stakes, hard-to-undo choices | Costs `k`x calls per step (`2k` with generation + scoring) |

## A ReAct Trace: Five Steps in Detail

Task: *"Find the three most-cited papers on transformer self-attention published before 2020 and list their citation counts."*

| Step | Thought | Action | Observation |
|---|---|---|---|
| 1 | Search Semantic Scholar for pre-2020 transformer papers. | `search_papers("transformer self-attention", year_max=2019, limit=10)` | 10 IDs returned, no citation counts. |
| 2 | Fetch "Attention Is All You Need" (Vaswani et al., 2017). | `get_paper_citations("204e30...")` | 97,432 citations. |
| 3 | Fetch BERT (Devlin et al., 2018). | `get_paper_citations("df2b0e...")` | 51,618 citations. |
| 4 | ULMFiT (Howard & Ruder, 2018) is in the top 10; fetch it. | `get_paper_citations("1e0774...")` | 4,441 citations. |
| 5 | All three counts verified; return final answer. | *(final answer)* | Task complete. |

Step 4 is flawed: ULMFiT is an LSTM, not a transformer.  A `Thought:` is generated text, not verified inner reasoning; always check claims against observations.

## Loop Safety Controls and Termination

| Control | Implementation | What It Prevents |
|---|---|---|
| **Max iterations** | `if step >= MAX_STEPS: return partial_result` | Infinite loops and runaway API spend |
| **Token budget check** | Check `tokens_used + est_next < limit`; compress if needed | Silent front-truncation of the task mid-thought |
| **Idempotency check** | Track `(action, args_hash)`; flag repeats | Oscillation between two unproductive actions |
| **Confidence threshold** | `if confidence < THRESHOLD: escalate_to_human()` | Acting on low-confidence guesses |
| **Human escalation gate** | Pause before irreversible actions under uncertainty | Unintended writes, deletes, sends, or purchases |
| **Checkpointing** | Save state after each action; resume on crash | Lost progress on long tasks |

**Three ways a loop ends:** (1) **explicit stop condition** a program can verify, (2) **self-assessed completion** (risks quitting early or a perfectionism spiral), and (3) **budget exhaustion** (hard fallback).  **"Done" belongs in the task specification, not the agent's mood.**

### Critical Thinking Questions

7. A ReAct agent adds ~800 tokens/step in a 32,000-token window.  At what step does it risk overflow, and what should it summarize first?
   > *Hint: Divide 32,000 by 800 to find the step limit, and summarize older observations while keeping the task and recent steps.*
8. In the trace above, what changes if Step 4 returns HTTP 408?  Write a `Thought:` that recovers without repeating the failed call blindly.
   > *Hint: Acknowledge the HTTP 408 timeout, avoid blindly repeating the same call, and pick a retry limit or fallback source.*
9. How would you rewrite *"Write a complete test suite for this module"* to give a machine-checkable stop condition?
   > *Hint: Name a machine-checkable target such as one test per public function, an edge case each, or a coverage threshold.*

A ReAct agent is on step 18 with 28,000 of 32,000 tokens used, about to call a tool returning ~6,000 tokens.  What should it do first?

[( )] Make the tool call and let the API truncate automatically
[( )] Terminate immediately and return partial results
[(X)] Summarize or compress earlier context to free token budget before calling the tool
[( )] Switch to Tree-of-Thought

---

# Part IV: The Supervisor Loop

## Model 3: Fixed vs. Dynamic Orchestration

In **fixed orchestration** (pipeline, router, fan-out, critique-refine, debate), *you* wire the graph before runtime.  In **dynamic orchestration** (a **supervisor**), an LLM chooses the next sub-agent on each turn from a fixed **roster** until it stops or hits a **spawn budget**.

| | Fixed orchestration | Dynamic / supervisor orchestration |
|---|---|---|
| Who authors control flow | Developer, before runtime | Orchestrator LLM, each turn |
| Path | Same every run (up to bounded loops) | Chosen at runtime; varies per input |
| Debugging | Inspect each fixed seam | Read supervisor decisions in a trace |
| Cost | Countable before running | Open-ended until capped by a budget |

> **Runs on your machine, not here.**  This cell talks to `localhost:11434`.

<!-- run: id=cs357-liascript-orchestrationworkshop-3 viz=agent record -->
```python
import json, requests

def chat(messages, temperature=0.0):
    """One turn against a local OpenAI-compatible chat endpoint.
    messages: the running list of {"role": ..., "content": ...} dicts.
    Returns the assistant's text. Illustrative; run locally only."""
    r = requests.post("http://localhost:11434/v1/chat/completions", json={
        "model": "llama3.2", "temperature": temperature, "messages": messages,
    }, timeout=120)
    return r.json()["choices"][0]["message"]["content"].strip()

# The ROSTER is YOURS: the fixed menu of sub-agents the supervisor may call.
# Each value is a one-sentence system prompt: the same small-context
# discipline as the pipeline stages in Part II.
ROSTER = {
    "researcher": "You gather facts for a narrow question. Return exactly 3 bullet points.",
    "writer":     "You turn bullet points into one tight paragraph. Output only the paragraph.",
    "critic":     "You list concrete problems with a paragraph, or reply exactly 'OK' if none.",
}

SPAWN_BUDGET = 6   # YOURS: a hard cap on sub-agent calls, the stop condition of last resort.

def supervise(task):
    """The supervisor LLM decides, each turn, which sub-agent to run next, or to STOP."""
    transcript = []
    for _ in range(SPAWN_BUDGET):          # the budget caps runaway spawning
        decision = chat([
            {"role": "system", "content":
                "You are an orchestrator. Choose the next step and reply with ONLY JSON. "
                f"Available sub-agents: {list(ROSTER)}. "
                'Reply {"action":"call","agent":"<name>","input":"<text>"} '
                'to delegate, or {"action":"stop","answer":"<final text>"} when done.'},
            {"role": "user", "content":
                f"TASK: {task}\n\nTRANSCRIPT SO FAR:\n{json.dumps(transcript, indent=2)}"},
        ])
        try:
            step = json.loads(decision)
        except json.JSONDecodeError:
            break                          # malformed decision -> stop safely (YOUR guard)
        if not isinstance(step, dict):
            break                          # valid JSON that is not an object: stop safely too

        if step.get("action") == "stop":
            return step.get("answer", "")  # the supervisor decided the work is done

        agent = step.get("agent")
        if agent not in ROSTER:            # closed-set guard, exactly like the Part II router
            transcript.append({"agent": agent, "error": "unknown sub-agent"})
            continue

        # Dispatch: the sub-agent runs in its OWN tiny context, isolation by construction,
        # so one sub-agent's scratch work never leaks into another's prompt.
        result = chat([
            {"role": "system", "content": ROSTER[agent]},
            {"role": "user",   "content": step.get("input", "")},
        ])
        transcript.append({"agent": agent, "input": step.get("input"), "result": result})

    # Budget exhausted without a STOP: return what we have, and FLAG that we were cut off.
    return f"[stopped: spawn budget of {SPAWN_BUDGET} reached]\n{json.dumps(transcript, indent=2)}"

print(supervise("Write one tight paragraph on why local models matter, then have it reviewed."))
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-orchestrationworkshop-3) <!-- code-viz link -->

**What you still own:** even in a dynamic system, *your code* owns the **roster**, the **spawn budget**, and the **stop condition** (including flagging early stops instead of presenting a cut-off transcript as finished).

## 3b.  A Supervisor You Can Watch: herdr and HerdrDroid

I run this exact pattern with real coding agents on an always-on server using [herdr](https://herdr.dev/) (one labelled tab per agent, reporting **working**, **done**, **idle**, or **blocked**) and [HerdrDroid](https://www.billmongan.com/software/herdrdroid/) on Android to approve blocked tabs over SSH.  A wrapper refuses to type into a busy or blocked tab, so the orchestrator can never answer an approval meant for a person.

!?[A 44-second screen recording of HerdrDroid: an orchestrating Claude agent splits a task and sends parts to Codex, Muse and Grok; their cards turn to Working; Grok stops at Needs you, and its approval is answered from the phone; all three finish and Claude collects the results](https://www.billmongan.com/Ursinus-CS357/files/media/herdrdroid-orchestration.mp4)

*Mock-up tasks and figures; real HerdrDroid app.  [Poster frame](https://www.billmongan.com/Ursinus-CS357/files/media/herdrdroid-orchestration-poster.png).  Write-up: [Herding Agents](https://www.billmongan.com/posts/2026/10/herdr-multiagent-mcpproxy/).*

| In `supervise()` | In the herdr setup |
|---|---|
| `ROSTER` | Labelled herdr tabs the orchestrator may message |
| `SPAWN_BUDGET` | Each agent's usage quota |
| Fail closed (`[stopped: ...]`) | A **blocked** tab waits for human approval on the phone |

## Model 4: All Six Patterns, One Table

| Pattern | Who decides control flow | Reach for it when | Main risk |
|---|---|---|---|
| **Sequential pipeline** | You, before runtime | Steps are known; each refines the last | Seam errors propagate silently |
| **Router / dispatch** | You (classifier picks one label) | One input, one matching specialist | Mis-classification hits wrong specialist |
| **Parallel fan-out / gather** | You (independent branches) | N independent subtasks merged at end | Aggregator drops or hides disagreement |
| **Critique-refine** | You (bounded generator ↔ critic) | Checkable quality bar missed in one pass | Burns revision budget without converging |
| **Debate / consensus** | You (fixed vote or clustering) | Uncertain or subjective tasks | Correlated agents agree on wrong answer |
| **Supervisor (dynamic)** | Orchestrator LLM, each turn | Workflow cannot be enumerated ahead | Runaway spawning and hard-to-audit paths |

### Critical Thinking Questions

10. Why is a fixed pipeline easier to certify for hospital discharge summaries than a supervisor loop?
   > *Hint: A regulator asks for every path in advance and reproducible runs; a fixed pipeline has one auditable graph.*
11. In the herdr setup, why must the orchestrator never answer a sub-agent's approval prompt, even when the answer looks obvious?
   > *Hint: An approval prompt means a human must decide; letting the orchestrator answer removes the human escalation gate.*
12. What single question about a new task decides between a fixed shape and a dynamic supervisor?
   > *Hint: Ask whether you can list the sequence of sub-agents before the run starts; if yes, prefer a fixed shape.*

Which single property most distinguishes a supervisor (dynamic) orchestrator from a router (fixed)?

[( )] A supervisor uses a larger model than a router
[( )] A router can call tools but a supervisor cannot
[(X)] A router makes one classification decision and then hands off, while a supervisor makes a new control-flow decision on every turn and may spawn additional sub-agents

---

# Part V: Worked Example: One Task Through Three Patterns

## Setup: The Task, Settings You Own, and Stand-In

Five messages arrive today: three events, one question, and one uncategorized pizza announcement.  `stand_in()` follows fixed rules and scripts two deliberate mistakes: `POLISH` changes `"Thursday"` to `"Friday"`, and `CLASSIFY` invents `"announcement"`.  Run the five cells in order.

<!-- run: id=cs357-liascript-orchestrationworkshop-1 viz=env -->
```python
# Setup: the task, the settings you own, and a scripted stand-in for the model.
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
    visible and repeatable.  Part VI replaces this function with a real model call."""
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
    if system == POLISH:   # the mistake Question 6 warned about
        return user.replace(" is on ", ": ").replace("Thursday", "Friday")
    if system == CLASSIFY:
        if "moved" in user or "cancel" in user:
            return "change"
        if user.rstrip().endswith("?"):
            return "question"
        return "event" if EVENT.match(user) else "announcement"   # outside the closed set
    return ""

def llm(system, user):
    """The one function every pattern calls.  In this page it is the stand-in."""
    CALLS.append(system[:24])
    return stand_in(system, user)

print(f"{len(MESSAGES)} messages; settings {CONFIG}")
print(repr(llm(CLASSIFY, MESSAGES[0])), repr(llm(EXTRACT, MESSAGES[0])))
CALLS.clear()
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-orchestrationworkshop-1) <!-- code-viz link -->

**You should see:**

```text
5 messages; settings {'spawn_budget': 6, 'temperature': 0.0, 'seed': 42}
'event' 'Chess club | Thursday | 7pm | Olin 107'
```

## Step 1: A Fixed Pipeline With a Check at the Seam

`check_times` verifies every day and time in plain code (zero extra model calls).  If `POLISH` breaks a fact, the pipeline returns the draft with the problem attached.

<!-- run: id=cs357-liascript-orchestrationworkshop-4 viz=env setup=cs357-liascript-orchestrationworkshop-1 -->
```python
# Step 1: a fixed pipeline.  You wrote the order; the code checks the seam the model cannot.
def check_times(facts, text):
    """A check in code, not a model: every extracted day and time must survive into the text."""
    missing = []
    for row in facts.splitlines():
        name, day, time, _ = [x.strip() for x in row.split("|")]
        if f"{day} at {time}" not in text:
            missing.append(f"{name}: {day} at {time}")
    return missing

def digest_pipeline(messages):
    facts = llm(EXTRACT, "\n".join(messages))
    print("1. EXTRACT ->\n" + facts)
    draft = llm(DRAFT, facts)
    print("2. DRAFT ->\n" + draft)
    final = llm(POLISH, draft)
    print("3. POLISH ->\n" + final)
    missing = check_times(facts, final)
    print("4. CHECK ->", missing or "every day and time present")
    if missing:                        # stop condition: never ship a digest that lost a fact
        print("   polish broke a fact; returning the draft, with the problem attached")
        return draft, missing
    return final, []

CALLS.clear()
digest, problems = digest_pipeline(MESSAGES)
print(f"\nRESULT: {digest}\nmodel calls: {len(CALLS)}")
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-orchestrationworkshop-4) <!-- code-viz link -->

**You should see:**

```text
1. EXTRACT ->
Chess club | Thursday | 7pm | Olin 107
Hawk Hacks | Saturday | 10am | IDDC
Ultimate frisbee pickup | Sunday | 2pm | the quad
2. DRAFT ->
Chess club is on Thursday at 7pm (Olin 107). Hawk Hacks is on Saturday at 10am (IDDC). Ultimate frisbee pickup is on Sunday at 2pm (the quad).
3. POLISH ->
Chess club: Friday at 7pm (Olin 107). Hawk Hacks: Saturday at 10am (IDDC). Ultimate frisbee pickup: Sunday at 2pm (the quad).
4. CHECK -> ['Chess club: Thursday at 7pm']
   polish broke a fact; returning the draft, with the problem attached

RESULT: Chess club is on Thursday at 7pm (Olin 107). ...
model calls: 3
```

> **Checkpoint 1.**  The extract stage silently dropped the pizza message.  Is that right for a digest, and could you predict the exact model-call count (3) before running?

## Step 2: A Router in Front of the Pipeline

This router fails closed (`needs_human`) instead of silently picking a default.

<!-- run: id=cs357-liascript-orchestrationworkshop-5 viz=env setup=cs357-liascript-orchestrationworkshop-1 -->
```python
# Step 2: a router.  One classification per message, a closed set, and a loud failure.
ROUTES = {"event": "digest", "change": "digest (marked UPDATED)", "question": "FAQ queue"}

def route(message):
    label = llm(CLASSIFY, message).strip().lower()
    if label not in ROUTES:            # closed-set guard: fail closed, and say so
        return label, "needs_human"
    return label, ROUTES[label]

CALLS.clear()
for_digest = []
for message in MESSAGES:
    label, destination = route(message)
    print(f"{label:<13} -> {destination:<24} {message[:44]}")
    if destination.startswith("digest"):
        for_digest.append(message)
print(f"\nmodel calls: {len(CALLS)}; {len(for_digest)} of {len(MESSAGES)} messages go on to the pipeline")
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-orchestrationworkshop-5) <!-- code-viz link -->

**You should see:**

```text
event         -> digest                   Chess club meets Thursday at 7pm in Olin 107
event         -> digest                   Hawk Hacks is Saturday at 10am in IDDC. Brin
change        -> digest (marked UPDATED)  Ultimate frisbee pickup moved to Sunday at 2
question      -> FAQ queue                Does anyone know if the library is open late
announcement  -> needs_human              Free pizza in the lobby, first come first se

model calls: 5; 3 of 5 messages go on to the pipeline
```

> **Checkpoint 2.**  Which line kept `"announcement"` out of the digest?  Routing added 5 calls before the pipeline's 3; when is that cost worth paying?

## Step 3: A Supervisor Loop With Budget and Stop Conditions

`supervise()` enforces four stop conditions in code: passed `check_times` (`done`), malformed JSON (fail closed), repeated `(agent, text)` call (idempotency), or `CONFIG["spawn_budget"]` reached.  Every early stop returns the newest *checked* text and flags it.

<!-- run: id=cs357-liascript-orchestrationworkshop-6 viz=env setup=cs357-liascript-orchestrationworkshop-1,cs357-liascript-orchestrationworkshop-4,cs357-liascript-orchestrationworkshop-5 -->
```python
# Step 3: a supervisor loop.  A model picks the next move each turn; you own the roster,
# the budget, and every stop condition.
ROSTER = {"extractor": EXTRACT, "writer": DRAFT, "polisher": POLISH}

def naive_supervisor(task, transcript):
    """A scripted stand-in for the supervisor model.  It replies with the same JSON a real
    supervisor must produce, and it makes a plausible mistake: it always stops with the
    newest text, whether or not that text passed the check."""
    results = [t for t in transcript if "result" in t]
    done = [t["agent"] for t in results]
    if "extractor" not in done:
        return json.dumps({"action": "call", "agent": "extractor", "input": task})
    if "writer" not in done:
        return json.dumps({"action": "call", "agent": "writer", "input": results[0]["result"]})
    if "polisher" not in done:
        return json.dumps({"action": "call", "agent": "polisher", "input": results[-1]["result"]})
    return json.dumps({"action": "stop", "answer": results[-1]["result"]})

def supervise(task, decide, budget=CONFIG["spawn_budget"]):
    transcript, seen, facts = [], set(), None
    def best():                                        # the newest text that passed the check
        ok = [t["result"] for t in transcript if t.get("check") == "ok"]
        return ok[-1] if ok else None
    for turn in range(1, budget + 1):
        CALLS.append("SUPERVISOR")                     # the supervisor's own decision is a model call
        raw = decide(task, transcript)
        print(f"turn {turn}: {raw[:84]}")
        try:
            step = json.loads(raw)
        except json.JSONDecodeError:                   # stop condition: fail closed
            return {"status": "stopped: malformed decision", "answer": best(), "turns": turn}
        if step.get("action") == "stop":
            missing = check_times(facts, step.get("answer", "")) if facts else ["no facts yet"]
            if not missing:                            # stop condition: the check passed
                return {"status": "done", "answer": step["answer"], "turns": turn}
            transcript.append({"agent": "supervisor", "error": f"stop refused, missing {missing}"})
            print(f"   stop refused: missing {missing}")
            continue
        agent, text = step.get("agent"), step.get("input", "")
        if agent not in ROSTER:                        # closed roster, like the router's labels
            transcript.append({"agent": agent, "error": "unknown sub-agent"})
            print(f"   refused: {agent!r} is not on the roster")
            continue
        if (agent, text) in seen:                      # stop condition: the same call twice is a loop
            return {"status": f"stopped: repeated call to {agent}", "answer": best(), "turns": turn}
        seen.add((agent, text))
        result = llm(ROSTER[agent], text)              # the sub-agent sees only its own input
        entry = {"agent": agent, "result": result}
        if agent == "extractor":
            facts = result
        elif facts:
            entry["check"] = check_times(facts, result) or "ok"
        transcript.append(entry)
        print(f"   {agent} -> {result[:58].replace(chr(10), ' / ')}...  check={entry.get('check', '-')}")
    return {"status": f"stopped: budget of {budget} turns reached", "answer": best(), "turns": budget}

CALLS.clear()
outcome = supervise("\n".join(for_digest), naive_supervisor)
print(f"\nSTATUS: {outcome['status']} (turns: {outcome['turns']}, model calls: {len(CALLS)})")
print(f"ANSWER (newest text that passed the check): {outcome['answer']}")
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-orchestrationworkshop-6) <!-- code-viz link -->

**You should see:**

```text
turn 1: {"action": "call", "agent": "extractor", "input": "Chess club meets Thursday at 7pm 
   extractor -> Chess club | Thursday | 7pm | Olin 107 / Hawk Hacks | Saturd...  check=-
turn 2: {"action": "call", "agent": "writer", "input": "Chess club | Thursday | 7pm | Olin 1
   writer -> Chess club is on Thursday at 7pm (Olin 107). Hawk Hacks is...  check=ok
turn 3: {"action": "call", "agent": "polisher", "input": "Chess club is on Thursday at 7pm (
   polisher -> Chess club: Friday at 7pm (Olin 107). Hawk Hacks: Saturday...  check=['Chess club: Thursday at 7pm']
turn 4: {"action": "stop", "answer": "Chess club: Friday at 7pm (Olin 107). Hawk Hacks: Satu
   stop refused: missing ['Chess club: Thursday at 7pm']
turn 5: ...
turn 6: ...
   stop refused: missing ['Chess club: Thursday at 7pm']

STATUS: stopped: budget of 6 turns reached (turns: 6, model calls: 9)
ANSWER (newest text that passed the check): Chess club is on Thursday at 7pm (Olin 107). ...
```

Now fire the repeated-call and malformed-JSON stops on purpose:

<!-- run: id=cs357-liascript-orchestrationworkshop-7 viz=env setup=cs357-liascript-orchestrationworkshop-1,cs357-liascript-orchestrationworkshop-4,cs357-liascript-orchestrationworkshop-5,cs357-liascript-orchestrationworkshop-6 -->
```python
# The other two stop conditions, each fired on purpose by a misbehaving stand-in supervisor.
def stubborn(task, transcript):        # asks for the same extraction forever
    return json.dumps({"action": "call", "agent": "extractor", "input": task})

def chatty(task, transcript):          # answers in prose instead of the required JSON
    return "Sure! First I will extract the events, then write the digest."

for name, decide in [("stubborn", stubborn), ("chatty", chatty)]:
    CALLS.clear()
    result = supervise("\n".join(for_digest), decide)
    print(f"-> {name}: {result['status']} (turns: {result['turns']}, model calls: {len(CALLS)})\n")
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-orchestrationworkshop-7) <!-- code-viz link -->

**You should see:**

```text
turn 1: {"action": "call", "agent": "extractor", "input": "Chess club meets Thursday at 7pm 
   extractor -> Chess club | Thursday | 7pm | Olin 107 / Hawk Hacks | Saturd...  check=-
turn 2: {"action": "call", "agent": "extractor", "input": "Chess club meets Thursday at 7pm 
-> stubborn: stopped: repeated call to extractor (turns: 2, model calls: 3)

turn 1: Sure! First I will extract the events, then write the digest.
-> chatty: stopped: malformed decision (turns: 1, model calls: 1)
```

> **Checkpoint 3.**  For each of the three runs (`naive_supervisor`, `stubborn`, `chatty`), name the stop condition and line in `supervise()` that fired it.

## The Cost Table (Checkpoint 4)

| Pattern | Model calls | Who decided the order | Passed check? | Stopped because |
|---|---:|---|---|---|
| Fixed pipeline (Step 1) | 3 | You, before the run | | |
| Router + pipeline (Steps 2 + 1) | 5 + 3 | You; model picks 1 label/msg | | |
| Supervisor (Step 3) | 9 | Model, each turn | | |

The supervisor spent 3x the pipeline's calls for the same checked draft, and only delivered it because your code refused its broken stop and capped its turns.

### Common Mistakes

- **Putting the budget in the prompt:** `"Stop after 6 steps"` is a suggestion; `range(budget)` in config is a guarantee.
- **Trusting self-assessed `"stop"`:** verify with code before accepting.
- **Returning the newest text on early stop:** return the newest *checked* text and flag the early stop.
- **Ignoring supervisor calls:** 6 decisions + 3 sub-agents = 9 model calls, not 3.
- **Silent fallbacks or empty checks:** fail closed on unknown labels, and treat empty extraction as a failure before running `check_times`.

---

> **In-class stopping point.**  Everything above ends Day 2. Complete Part VI (on your own machine or no-code route), the Exercises, and the Reflection before the next meeting.

---

# Part VI: The Same Code on a Real Model (Self-Paced)

## Code Route: Swap in Ollama

> **Runs on your machine, not here.**  Copy Part V's five cells into `orchestrate.py`, paste this block right after Setup, and pass `model_supervisor` instead of `naive_supervisor` in Step 3.

```python
import requests
import traceback

CONFIG.update({"model": "llama3.2", "provider_url": "http://localhost:11434/api/chat"})


def chat_once(system, user, json_only=False):
    """One request to Ollama.  Returns the text, or "" after printing a located error."""
    body = {"model": CONFIG["model"], "stream": False,
            "options": {"temperature": CONFIG["temperature"], "seed": CONFIG["seed"]},
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}
    if json_only:
        body["format"] = "json"
    try:
        r = requests.post(CONFIG["provider_url"], json=body, timeout=120)
        r.raise_for_status()
        return r.json()["message"]["content"].strip()
    except Exception as e:
        print(f"[orchestrate:chat_once] {e}")
        traceback.print_exc()
        return ""


def llm(system, user):
    """Replaces the stand-in: every pattern below now calls the real model."""
    CALLS.append(system[:24])
    return chat_once(system, user)


SUPERVISOR = ("You are an orchestrator. Choose the next step and reply with ONLY JSON. "
              "Available sub-agents: extractor, writer, polisher. "
              'Reply {"action":"call","agent":"<name>","input":"<text>"} '
              'to delegate, or {"action":"stop","answer":"<final text>"} when done.')


def model_supervisor(task, transcript):
    """A real supervisor.  supervise() already counts this call and parses the reply."""
    return chat_once(SUPERVISOR, f"TASK: Write the digest for these messages.\n{task}\n\n"
                                 f"TRANSCRIPT SO FAR:\n{json.dumps(transcript, indent=2)}",
                     json_only=True)
```

**What one real `llama3.2` run (temp 0, seed 42) showed:**
- `POLISH` kept the facts but wrote `"Thursday, 7pm"`, failing `check_times`'s exact substring `"Thursday at 7pm"`.
- The router stayed inside its closed set but misclassified pizza as `event` (closed sets catch invented labels, not wrong ones; catching wrong labels needs a labeled test set).
- The supervisor skipped `extractor` and tried to stop 5 times; `supervise()` refused every stop and ended at turn 6 (7 calls) with an honest `"nothing checked"`.

> **Checkpoint 5 (code route).**  Add your real-model rows to the Checkpoint 4 table and note which stop condition fired.

## No-Code Route: Run the Protocol by Hand

1. **Pipeline:** Save `EXTRACT`, `DRAFT`, and `POLISH` as Open WebUI presets (or Langflow nodes), pass outputs by hand, and verify every day and time yourself.
2. **Router:** Save `CLASSIFY` as a preset; route anything outside `event`/`change`/`question` to `needs_human`.
3. **Supervisor:** Save `SUPERVISOR` as a preset, enforce roster/check/repeat/6-turn limits yourself, and log every turn and call count in a spreadsheet.

## Where These Controls Appear in the Lab

| Today | In the Multi-Agent Patterns lab |
|---|---|
| `CONFIG["spawn_budget"]` | `round_budget` and `num_rounds` in `config.json` |
| Malformed-decision stop | Invalid critic JSON fails closed as `"revise"` and logs it (Part A) |
| Newest checked text on early stop | Budget exhaustion returns final draft with critique attached (Part A) |
| `check_times` at a seam | `ANSWER:` extraction with located warning (Part B) |
| `CALLS` counter | Model-call count vs. single call (Parts A–C; matched-budget shootout in [Measuring Multi-Agent Patterns](https://www.billmongan.com/Ursinus-CS357/Tutorials/MultiAgentMeasurement)) |
| Located errors (`[orchestrate:chat_once]`) | Wrapped model calls printing located error + traceback |

---

# Part VII: Exercises and Reflection (Self-Paced)

## Exercises

1. **A supervisor that stops correctly.**  Write `careful_supervisor(task, transcript)` that stops with the newest transcript entry where `check == "ok"`.  Run it in this page, then add one matching sentence to `SUPERVISOR` on the code route.
   *You've succeeded when:* `supervise()` returns `done` in 4 turns (7 calls) in this page, and you can explain why 7 is still more than the pipeline's 3.

2. **Add a fact-check stage to the Part II pipeline.**  Add `verify_stage(facts, final_digest)` and test it with a planted `"Thursday"` -> `"Friday"` error:

```python
   def verify_stage(facts, final_digest):
       return llm(
           """You are a fact-checker. Compare the digest to the extracted facts.
           Return JSON: {"consistent": true/false, "issues": ["list any discrepancies"]}.
           Output only the JSON.""",
           f"Extracted facts:\n{facts}\n\nDigest to verify:\n{final_digest}",
           temperature=0.0  # deterministic: fact-checking should not vary
       )

   # Test with a seeded error: change "Thursday" to "Friday" in the final digest
   corrupted = final.replace("Thursday", "Friday")
   result = verify_stage(facts, corrupted)
   print("Verification result:", result)  # should report the date discrepancy
   ```

   *You've succeeded when:* `verify_stage` flags the planted date change in `issues` and returns `"consistent": true` on an uncorrupted digest, and you can compare when to trust `verify_stage` vs. `check_times`.

## Reflection Prompt

Answer one at each level in your notebook:
- **Personal:** Think of a team project where unclear roles or a premature "done" caused trouble.  Which seam or check would have caught it?
- **Technical:** Name one task from your Final Project whose steps cannot be listed before runtime, and which stop condition in Step 3 you need first.
- **Societal:** If an organization replaces a fixed approval workflow with a dynamic supervisor, what does an auditor lose, and which controls from today would you require?

-> Coming Up Next: *Critique, Consensus, and the LLM Judge: One Loop, Three Uses* replaces the programmatic check with a critic model, consensus voting, and an LLM judge.  Keep `supervise` and your Cost Table ready.

## Further Reading

- [Orchestration Patterns](https://www.billmongan.com/Ursinus-CS357/Tutorials/OrchestrationPatterns): a pipeline, a router, and a supervisor, each on its own, in Python and by hand with presets.
- [Measuring Multi-Agent Patterns](https://www.billmongan.com/Ursinus-CS357/Tutorials/MultiAgentMeasurement): the measurement the lab leaves out.
- The [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate), where the budget, the fail-closed parse, and the call counts are graded.
- [Agent Teams](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentTeams): a monolith versus a team, topology and shared state, ending with a sketch of your own project's team.
- [Pydantic AI From the Loop Up](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time): the RAG lab's agent caps its loop with `UsageLimits(request_limit=4)`, the same budget idea enforced by a framework instead of your own `range()`.
- [Agent Frameworks](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks), for frameworks that build the supervisor pattern for you, and what they move into their own prompts when they do.
- [From Second Brain to Chief of Staff: one personal agent followed into production](https://www.billmongan.com/Ursinus-CS357/Tutorials/OrchestrationPatterns#part-iii-production-operations)
- Anthropic engineering blog.  "Building Effective Agents" (2024, online).  The workflow patterns in this deck.
- Wu et al. "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation."  (2023).
