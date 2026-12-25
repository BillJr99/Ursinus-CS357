<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-orchestrationworkshop.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Orchestration and Multi-Agent Patterns
Unit 3 starts here.  Instead of making one agent smarter, we have several simple agents work together: a model with one narrow job and a short prompt does better than the same model juggling five jobs.  We go from **why we decompose -> the pipeline -> the router -> the planner -> loops that recover -> the supervisor loop**, then build three of those patterns on **one task**, printing every intermediate output.

That task is a nightly club digest: five raw messages in, one short digest out, with every day and time intact.  The worked example first runs with a scripted stand-in, so every run repeats and every stop condition can fire on purpose.  Then you swap in Ollama by changing one function, or run the protocol by hand.  The [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357-Fall2026/Assignments/MultiAgentDebate) grades whether the loop stopped for a stated reason and how many model calls it spent.

## Directions and Group Roles

Work in your POGIL (Process Oriented Guided Inquiry Learning) team with your rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).

- **Manager:** asks for a prediction before every cell runs, especially the number of model calls.
- **Recorder:** keeps the team's answers to the questions and the cost table (Checkpoint 4).
- **Presenter:** reports which stop condition fired in the team's run on a real model.
- **Reflector:** watches for any decision the team handed to the model that a line of code could have made instead.

Work through the models and questions together and keep your answers, because the worked example comes back to them by number.  After class, answer the reflection prompt on your own in your notebook.

---

## Key Concepts
The [Orchestration Patterns tutorial]({{ site.baseurl }}/Tutorials/OrchestrationPatterns) defines the shared vocabulary: fixed pipeline, check in code, router, supervisor loop, roster, budget, stop condition, and fail closed.  Four terms this deck adds:

| Term | Plain-English Definition | Where You See It |
|---|---|---|
| **Orchestrator** | An agent, or a piece of code, that coordinates other agents: it decides which agent gets which task, in what order, and how their outputs combine.  It manages the work rather than doing it. | A campus event system that sends announcements to an ExtractAgent, then a DraftAgent, then a PolishAgent |
| **Subagent** | A specialized agent that takes one narrow task from the orchestrator, finishes it, and returns the result.  It usually knows nothing about the larger workflow. | The PolishAgent, which sees only a draft and returns a polished version |
| **Seam** | The boundary between two agents, where one agent's output becomes the next agent's input.  Most multi-agent bugs live here, because small differences in format or content compound down a pipeline. | A JSON field the next stage expects but the previous stage left out |
| **Planner** | A pattern in which a planning agent writes the step list at runtime, because the steps cannot be known in advance; workers carry out the steps, and the planner revises the plan when a worker reports a failure | "Plan my study schedule for finals, and adjust it as I report which topics I have finished." |

### Before You Start
**Have ready:** for the code route in Part VI, Ollama with `llama3.2` and Python with `requests` (the lab's Step 0.2).  For the no-code route, Open WebUI or Langflow pointed at Ollama.  The worked example in Part V needs nothing; its cells run in this page, in order.  The Part II code cell and the supervisor sketch run on your own machine.

## Today's Plan
1. Part I, decomposition (Model 1)
2. Part II, a pipeline and a router in code (Model 2)
3. Part V, the worked example through a pipeline, a router, and a supervisor (Checkpoints 1 to 4)
4. Model 4, who decides control flow (questions 7 to 9)
5. Reflection

Then **Read Before Next Class** (Part III loops and safety, Part IV the supervisor loop), and the **Extension** (Part VI a real model, Part VII exercises, Going Deeper).

## Part I: Decomposition


### 1.  Three Foundational Patterns

Narrow roles and clear handoffs kept the persona pipeline small; here we give that pattern its name and hand the control-flow decision to a model.

**Pipeline.**  Each stage's output is the next stage's input; each stage sees only what it needs.  Predictable and easy to debug, pipelines are the default when you know the workflow.

**Router.**  A classifier sends the input to one specialist; it stays reliable when its output is limited to a closed set.

**Planner.**  When the workflow is not known in advance, a planner writes the steps at runtime and revises them on failure; a step budget bounds it (Part III).

Here is the whole family, with where each one is covered in full:

| Pattern | Who decides the control flow | Reach for it when | Main risk | Where you met it |
|---|---|---|---|---|
| Sequential pipeline | You, before runtime | The steps are known and each refines the last | An error at a seam propagates silently downstream | Part II, Step 1 |
| Router / dispatch | You (the classifier only picks a label) | One input, several handlers, exactly one applies | A mis-classification sends the whole task to the wrong specialist | Part II, Step 2 |
| Parallel fan-out / gather | You (branches are independent by design) | N independent subtasks whose results combine | The aggregator hides disagreement or drops a branch's result | Going Deeper, 5c |
| Critique-refine | You (a bounded generator <-> critic loop) | A checkable quality bar that one pass misses | The loop never converges and burns the revision budget | Going Deeper, 5d |
| Debate / consensus | You (a fixed voting or clustering rule) | Uncertain or subjective answers needing robustness | Correlated agents "agree" on the same wrong answer | Going Deeper, 5e |
| Supervisor (dynamic) | An orchestrator LLM, each turn | The workflow cannot be enumerated in advance | Runaway spawning and unpredictable, hard-to-audit paths | Part IV, Step 3 |

The planner is left out because a model decides its control flow; Part IV covers it.

The fixed shapes, in one line each:

- **Sequential pipeline:** the steps are known and each stage refines the last.  This is the `digest_pipeline` from Part II and Step 1.  [Tutorial, section 2]({{ site.baseurl }}/Tutorials/OrchestrationPatterns)
- **Router / dispatch:** one input, several handlers, exactly one applies.  This is `route()` from Part II and Step 2.  [Tutorial, section 3]({{ site.baseurl }}/Tutorials/OrchestrationPatterns)
- **Parallel fan-out / gather:** N independent subtasks, then one aggregator.  It is built nowhere else in this course, so here is its sketch:

```text
              .--> [ Agent 1 ] --.
input --> split +--> [ Agent 2 ] --+--> [ Aggregate ] --> output
              '--> [ Agent N ] --'
```

- **Critique-refine:** a bounded generator/critic loop.  [Critique, Consensus, and the LLM Judge]({{ site.baseurl }}/Activities/CritiqueConsensusJudge)
- **Debate / consensus:** many agents, a fixed vote or clustering rule.  [Critique, Consensus, and the LLM Judge]({{ site.baseurl }}/Activities/CritiqueConsensusJudge) and [Stochastic Consensus]({{ site.baseurl }}/Assignments/MultiAgentDebate)



All of this leads to one design rule: **choose the least dynamic pattern that solves the problem.**  Pipelines before routers, routers before planners, and planners before free-roaming autonomy.


---

### Model 1: Match the Pattern

| Task | Best Pattern? |
|------|---------------|
| Every night, summarize the day's club announcements into one digest email draft. | ? |
| Triage incoming help-desk tickets to hardware, software, or accounts queues. | ? |
| "Plan my study schedule for finals, adapting if I fall behind on a topic." | ? |

#### Critical Thinking Questions

1.  Assign a pattern (pipeline, router, or planner) to each task, and justify each choice in one sentence using the design rule above.

   > *Hint: Ask whether you know the sequence before the task starts (pipeline), whether it is one classification (router), or whether it must change at runtime (planner).*

2.  In the triage task, the router sometimes invents a fourth category that is not on its list.  Give two different fixes: one that changes only the system prompt, and one that changes only the surrounding Python code and leaves the prompt alone.

   > *Hint: The prompt fix makes the closed set explicit; the code fix intercepts a stray label and keeps it out.*

3.  In the digest pipeline, name the intermediate output that passes from the Extract stage to the Draft stage.  Explain how inspecting it helps you find where a quality bug came from, compared with debugging one large prompt that does everything at once.

   > *Hint: A pipeline lets you check whether the facts were wrong or the draft misused them; a single prompt hides the stage.*

---

## Part II: A Pipeline and a Router in Code


### 2.  Small Agents, Explicit Seams

**Why this matters:** the code shows the main property of a well-designed orchestration: each agent's system prompt is one sentence long.  Each agent does one thing and returns a result, and the orchestrator passes that result, unchanged, to the next.  The seams are where the data flows, and a small error at a seam travels silently through the rest of the pipeline.

Run this on your own machine.  Start the model with `ollama run llama3.2`, then run the script in a second terminal:

```bash
# Start the local model server (do this once)
ollama run llama3.2

# In a second terminal, run your orchestration script
python orchestration.py
```

---

The full isolated practice is in the [Orchestration Patterns tutorial]({{ site.baseurl }}/Tutorials/OrchestrationPatterns).

### Code Cell

The code builds a three-stage pipeline (extract, draft, polish) and a two-stage router (classify, then dispatch).  Read the comments before you run it.

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page cannot reach.  Copy it into your course container and run it there.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-orchestrationworkshop-2) <!-- code-viz link -->

---

### Model 2: Reading the Seams


#### Critical Thinking Questions

4.  Each `llm` call in the pipeline has a one-sentence system prompt and sees only its own input.  Connect that choice to the "lost in the middle" finding from the memory module: models fail to use information that sits in the middle of a long context.

   > *Hint: A single prompt would hold all three jobs; where would the polish instruction sit, and what does lost-in-the-middle predict?*

5.  The router's guard, `label if label in SPECIALISTS else "software"`, quietly picks a default when the model returns an unexpected label.  Argue for or against that silent default.  Then describe what a louder failure would look like, and when you would prefer it.

   > *Hint: A silent default sends a ticket to the wrong queue and hides the failure; a louder failure logs, alerts, or raises.*

6.  The polish stage can introduce errors the extract stage never made, for example by changing "Thursday at 7" to "Friday at 7" while editing for concision.  Where in the pipeline would you add a verification step, and which tool or pattern from earlier in the course would you reuse for it?

   > *Hint: Add a verify stage after polish that checks the final output against the extracted facts.*

By the design rule in this deck, a team should reach for a planner agent only when:

[( )] The task involves more than two steps
[( )] Maximum autonomy is a project goal
[(X)] The sequence of steps cannot be determined before runtime
[( )] The budget allows a larger model

---

## Part V: Worked Example: One Task Through Three Patterns


### Setup: The Task, the Settings You Own, and the Stand-In

Five messages arrived: three events, one FAQ question, and one the categories did not plan for.  `CONFIG` holds the settings you own, outside any prompt.  Each system prompt is one sentence.  `llm()` is the one function every pattern calls; `CALLS` counts every call.

In this page `llm()` calls `stand_in()`, a set of fixed rules per role, not a language model.  In the polish stage it makes the mistake Question 6 warned about on purpose: it changes "Thursday" to "Friday" while editing for concision.  It also returns a label outside the closed set for the pizza message.  Both mistakes are scripted, so you can watch the controls catch them every time.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-orchestrationworkshop-1) <!-- code-viz link -->

**You should see:**

```text
5 messages; settings {'spawn_budget': 6, 'temperature': 0.0, 'seed': 42}
'event' 'Chess club | Thursday | 7pm | Olin 107'
```

### Step 1: A Fixed Pipeline With a Check at the Seam

**Goal:** extract, draft, and polish in an order you wrote, print every intermediate, and run a check in code.  The check is not a model call: a program verifies exactly whether "Thursday at 7pm" appears.  On failure the pipeline returns the last version that passed, with the problem attached.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-orchestrationworkshop-4) <!-- code-viz link -->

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

> **Checkpoint 1.**  The pizza message has no day or time, so the extract stage dropped it without a word.  Is that the right behavior for a digest, and where would you find out that it happened?  Then: the pipeline cost exactly three model calls.  Could you have said so before you ran it?  That is what a fixed pipeline buys you.

### Step 2: A Router in Front of the Pipeline

**Goal:** classify each message once into a closed set, then dispatch it.  Events and changes go to the digest pipeline, questions to an FAQ queue, and anything outside the set to a person.  Part II's router fell back silently; this one fails closed, the louder failure Question 5 asked for.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-orchestrationworkshop-5) <!-- code-viz link -->

**You should see:**

```text
event         -> digest                   Chess club meets Thursday at 7pm in Olin 107
event         -> digest                   Hawk Hacks is Saturday at 10am in IDDC. Brin
change        -> digest (marked UPDATED)  Ultimate frisbee pickup moved to Sunday at 2
question      -> FAQ queue                Does anyone know if the library is open late
announcement  -> needs_human              Free pizza in the lobby, first come first se

model calls: 5; 3 of 5 messages go on to the pipeline
```

> **Checkpoint 2.**  The stand-in invented a fifth label, `announcement`, just as Question 2 predicted a real router would.  Name the line that kept it out of the digest.  Then count: the router adds one model call per message, so routing these five messages cost five calls before the pipeline's three.  For which inputs is that cost worth paying?

### The Supervisor Sketch

The sketch is for reading and running on your machine.  Three things stay *yours*: the **roster**, the **spawn budget**, the **stop condition**.

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page cannot reach.  Copy it into your course container and run it there.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-orchestrationworkshop-3) <!-- code-viz link -->

**What you still own.**  Three levers stay in your code:

- **The roster.**  The supervisor calls only what you put on the menu.
- **The spawn budget.**  `range(SPAWN_BUDGET)` puts a hard ceiling on model calls.
- **The stop condition.**  You also stop it when the budget runs out, and flag the cut-off.

Frameworks make these same decisions inside their prompt; writing the loop yourself keeps them visible in ten lines.

### Step 3: A Supervisor Loop With a Budget and Stop Conditions

**Goal:** the same digest, but a model decides each turn which sub-agent runs next or whether to stop.  It replies in JSON, in the same two shapes as the sketch: `{"action": "call", "agent": ..., "input": ...}` or `{"action": "stop", "answer": ...}`.  Everything that keeps the loop safe lives in `supervise`, not in the supervisor:

- **The roster.**  Only `extractor`, `writer`, and `polisher` exist; any other name is refused and logged.
- **The budget.**  At most `CONFIG["spawn_budget"]` turns; each decision is a model call, so it is counted.
- **Four stop conditions**, each a `return` with a named status: the check passed (`done`); the decision was not valid JSON (fail closed); the same call twice (a loop); or the budget ran out.  Every early stop returns the newest text that passed the check and flags it.
- **A refused stop.**  The answer must pass `check_times` first (Part III).

The stand-in supervisor below is scripted to make a plausible mistake: it always stops with the newest text, whether or not that text passed the check.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-orchestrationworkshop-6) <!-- code-viz link -->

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

Read the transcript as the loop's log.  At turn 4 the supervisor tried to stop with the broken digest and the check refused it; it asked twice more, and the budget ended the run.  An early stop returns the newest *checked* text and reports that it stopped early.

Now make the other two stop conditions fire.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-orchestrationworkshop-7) <!-- code-viz link -->

**You should see:**

```text
turn 1: {"action": "call", "agent": "extractor", "input": "Chess club meets Thursday at 7pm 
   extractor -> Chess club | Thursday | 7pm | Olin 107 / Hawk Hacks | Saturd...  check=-
turn 2: {"action": "call", "agent": "extractor", "input": "Chess club meets Thursday at 7pm 
-> stubborn: stopped: repeated call to extractor (turns: 2, model calls: 3)

turn 1: Sure! First I will extract the events, then write the digest.
-> chatty: stopped: malformed decision (turns: 1, model calls: 1)
```

> **Checkpoint 3.**  For each of the three runs, name the stop condition that fired and the line of `supervise` that fired it.  Then answer Question 8 again with evidence from your screen: what happens at the moment the budget runs out, and why does the status say `stopped` instead of presenting the transcript as a finished answer?

### The Cost Table

**Checkpoint 4.**  The same digest, three ways.  Fill in the last two columns from your runs; the Recorder keeps the table.

| Pattern | Model calls | Who decided the order | Delivered a digest that passed the check? | Stopped because |
|---|---|---|---|---|
| Fixed pipeline (Step 1) | 3 | You, before the run | | |
| Router, then pipeline (Steps 2 and 1) | 5 + 3 | You; the model picks one label per message | | |
| Supervisor (Step 3) | 9 | The model, each turn | | |

The supervisor spent three times the pipeline's calls to reach the same checked draft, and it reached that draft only because your code refused its stop and capped its turns.  That is Part I's rule about choosing the least dynamic pattern, measured on one task.  A supervisor earns its cost only when you cannot write the order down in advance.

#### Common Mistakes

- **Putting the budget in the prompt.**  "Stop after six steps" is a request; `range(budget)` is a guarantee.
- **Trusting the supervisor's "stop."**  Check the answer against something a program can verify.
- **Returning the newest text on an early stop.**  Return the newest checked text and say the run stopped early.
- **Not counting the supervisor's own calls.**  Every decision is a model call.
- **Silent fallbacks.**  Fail closed and log it.
- **Trusting a check that had nothing to check.**  Treat an empty extraction as a failure.
- **Letting a parse error crash the loop.**  Wrap `json.loads` and stop with a named status.

---

### Model 4: Who Decides Control Flow?
The six-pattern table is in Part I.  These questions test whether you can choose a family and defend it, now that you have run the build.

#### Critical Thinking Questions

7.  A hospital wants an agent system to draft discharge summaries, and it must show a regulator that the process is auditable and treats comparable patients the same way.  Argue why a **fixed** pipeline is easier to certify than a supervisor loop, and name the property of each that a regulator would ask about.

    > *Hint: A fixed pipeline takes the same path every time and can be inspected at each seam; a supervisor's path is a model output.  Which makes "we tested this exact flow" true?*

8.  A supervisor loop gets a vague task, and on each turn it decides to start "one more researcher to be thorough."  Describe the runaway failure this invites, and explain exactly how the `SPAWN_BUDGET` in the Code Cell caps it, including what should happen at the moment the budget runs out.

    > *Hint: The budget turns an open-ended loop into a bounded one.  Look at the final `return`: why does it put `[stopped: ...]` in front?*

9.  You are handed a new task and have to pick a family before you write any code.  Give one concrete question about the task whose answer decides between a **fixed** shape and a **dynamic supervisor**, and explain why Part I's rule about the least dynamic pattern still applies one level up.

    > *Hint: Can you list the sequence (or set) of sub-agents before it starts?  If so, a fixed shape is cheaper and easier to debug.  A supervisor earns its unpredictability only when the answer is no.*

Which single property most distinguishes a supervisor (dynamic) orchestrator from a router (fixed)?

[( )] A supervisor uses a larger model than a router
[( )] A router can call tools but a supervisor cannot
[(X)] A router makes one classification decision and then hands off, while a supervisor makes a new control-flow decision on every turn and may spawn additional sub-agents

---

## Reflection Prompt
Answer one prompt at each level in your notebook.

**Personal:**

- Think of a team project where unclear roles caused confusion.  How does the pipeline/router/planner framework describe what went wrong, and what was the "seam" between two teammates?
- Think of a group project where someone declared a task done before it was.  What check would have caught it, and who should have owned it?

**Technical:**

- Describe one place where information lost at a seam could lead to a bad outcome, and the mechanism that would detect it.
- The supervisor reached the same checked draft at three times the cost.  Describe a task whose order you could not write down in advance, and which stop condition from Step 3 you would need first.

**Societal:**

- A pipeline of agents that each know only their own step can process sensitive data without any agent knowing the whole picture.  Is that privacy protection or blurred accountability?
- An organization replaces a fixed approval workflow with a supervisor agent "for flexibility," and every run now takes a different path.  What does an auditor lose?

*Reflection Question:* When does a multi-agent design help, and when does it just cost tokens?

