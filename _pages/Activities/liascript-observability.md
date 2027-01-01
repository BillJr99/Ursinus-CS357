<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-observability.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Agents That Talk, Observability, and Handoff Protocols

Two agents that never share a context window can still finish one job together through a **durable medium** outside both of them: a GitHub issue thread or a shared folder with an atomic rename.  Once work crosses between agents, you need **observability** (what happened), **traceability** (which rule allowed it), and a written **handoff protocol** (`SKILL.md`).  Area 2 of your Final Project's Responsible AI Report requires a trace of every agent action, tool call, and handoff; this deck builds that protocol.

**Learning Goals:**
- Explain why long contexts push state into external files (compute, lost-in-the-middle, distraction).
- Compare message passing and shared blackboards across GitHub and a shared folder, and handle race conditions and stale claims.
- Read and emit structured JSON-lines traces with `trace_id`, `finish_reason`, and `rule` without logging private prompt text.
- Write a team `SKILL.md` handoff protocol covering start, stop, restart, and inter-agent claims.

---

## Directions and Group Roles

Work in your POGIL team (**Manager**, **Recorder**, **Presenter**, **Reflector**).  The **Manager** calls for a prediction before every cell runs; the **Recorder** posts team answers and drafts the protocol as paths and conditions; the **Presenter** reports your Sprint 1 goal and reads one rule aloud; the **Reflector** flags any rule assumed to be enforced that is actually only advisory.

## Key Concepts

| Term | Plain-English Definition | Example Today |
|---|---|---|
| **Small context principle** | Give each call only the minimum context needed: instructions, compact state, latest turn, retrieved facts | Model 1 (30 steps -> ~202x attention cost) |
| **Durable medium** | External storage surviving either agent crashing | GitHub issue/PR or `handoff/inbox/` |
| **Message passing / Blackboard** | Addressed messages vs. a shared store everyone reads and writes | PR review comment vs. `in-progress` label |
| **Race condition / Stale claim** | Two agents act on the same item; or a crashed holder leaves an item claimed forever | Two agents claim `task-7.md` |
| **Atomic rename** | A single OS move that cannot half-happen on one disk | `os.rename()` in Model 3 |
| **Observability / Traceability** | Seeing *what* happened (logs, metrics, traces) and *why* (commit -> session -> task -> rule) | `trace.jsonl` + `rule` field |
| **Next Safe Action** | One concrete step a fresh agent can take safely with no chat history | Last line of each `.ai/SESSION.md` entry |

## Today's Plan (Two Meetings)

1. **Meeting 1 (*Agents That Talk: Multi-Agent Communication*):** Opening Demos, Part I (Context Limits), and Part II (Durable Media & Shared-Folder Race).  **Stop after Model 3.**
2. **Meeting 2 (*Observability, Traceability, and Handoff Protocols*):** Part III (Logs, Metrics, Traces, Model 4) and Part IV (Start/Stop/Restart, Model 5 `SKILL.md`).  Part V and Extensions are self-paced.

Have your `cs357-work` repo and [Final Project Proposal](https://www.billmongan.com/Ursinus-CS357/Projects/FinalProjectProposal) open ([sprint check](https://www.billmongan.com/Ursinus-CS357/Projects/Teams#7-sprint-check)).

---

# Meeting 1: Opening Demos, Context Limits, and Durable Media

## Opening Demos: What an Agent Can See, Reach, and Leave Behind

> RAG and MCP decide what enters the window; a container bounds what the agent can touch; the rest of this deck is what survives.  Instructor runs these live (locally needs Ollama, `ollama pull nomic-embed-text:v1.5`, and `pip install 'mcp[cli]>=2.3,<3'`).

### Demo 1: RAG With a Real Embedding

Save as `rag_demo.py` (or run via [cs357-rag-demo-docker.sh](https://www.billmongan.com/Ursinus-CS357/files/docker-demos/cs357-rag-demo-docker.sh)):

<!-- run: id=cs357-liascript-observability-1 viz=agent record args="'Who do I tell if I get hurt?'" -->
```python
# rag_demo.py: the co-op corpus from the RAG sessions, with a real embedding model.
# Needs Ollama running and `ollama pull nomic-embed-text:v1.5`. Standard library only.
import json, math, sys, urllib.request

CORPUS = {
    "hours.md": "The co-op workshop is open Tuesday and Thursday from 4pm to 8pm, and Saturday from 10am to 2pm.\n\nThe workshop is closed on college holidays. Volunteers post closures on the front door.",
    "membership.md": "A semester membership costs $15 and includes unlimited stand time. Students with a college ID pay $10.\n\nEvery member completes a 30-minute orientation before using a repair stand.",
    "tools.md": "Truing stands and wheel tools stay in the workshop. Members may borrow a pump or a tire lever overnight for a $5 deposit.\n\nThe parts washer uses citrus degreaser only. Never pour solvent into the parts washer.",
    "safety.md": "Safety glasses are required whenever anyone is cutting a cable or a chain.\n\nReport any injury to the shift volunteer, who records it in the incident binder before the shift ends.",
}

def embed(texts):
    body = json.dumps({"model": "nomic-embed-text:v1.5", "input": texts}).encode()
    req = urllib.request.Request("http://localhost:11434/api/embed", body,
                                 {"Content-Type": "application/json"})
    return json.load(urllib.request.urlopen(req, timeout=120))["embeddings"]

def cosine(u, v):
    return sum(a * b for a, b in zip(u, v)) / (math.sqrt(sum(a * a for a in u)) * math.sqrt(sum(b * b for b in v)))

CHUNKS = [(f"{name[:-3]}-{i}", name, p) for name in sorted(CORPUS)
          for i, p in enumerate(CORPUS[name].split("\n\n"))]
VECTORS = embed([c[2] for c in CHUNKS])

def search(question, k=3):
    q = embed([question])[0]
    scored = sorted(((cosine(q, v), c) for v, c in zip(VECTORS, CHUNKS)), key=lambda x: -x[0])
    return scored[:k]

if __name__ == "__main__":
    question = sys.argv[1]
    hits = search(question)
    for score, (cid, name, text) in hits:
        print(f"# {score:.3f} {cid:<13} {text[:60]}", file=sys.stderr)
    context = "\n\n".join(f"[{name}] {text}" for _, (_, name, text) in hits)
    print("Answer using ONLY the passages below. Name the source file for each fact.\n"
          "If the passages do not contain the answer, say: I could not find that in your notes.\n\n"
          f"Passages:\n{context}\n\nQuestion: {question}")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-observability-1) <!-- code-viz link -->

Run `python3 rag_demo.py "Who do I tell if I get hurt?"`, then `python3 rag_demo.py "Does the co-op sell new bikes?"`.

> **You should see.**  The injury passage (`safety-1`) ranks first at about 0.625 despite sharing no key word with the question, while the unanswerable bikes question scores higher at about 0.642.  Similarity is not answerability; no score threshold separates these two, so grounding instructions and a golden set are required.

### Demo 2: The Same Retriever as an MCP Tool

Save `notes_server.py` next to `rag_demo.py`, then run `mcp_raw.py` (or [cs357-mcp-demo-docker.sh](https://www.billmongan.com/Ursinus-CS357/files/docker-demos/cs357-mcp-demo-docker.sh)):

```python
# notes_server.py: the RAG retriever, served as a real MCP tool over stdio.
# Written for the MCP Python SDK 2.x (pip install 'mcp>=2.3,<3'), where FastMCP is now MCPServer.
from mcp.server.mcpserver import MCPServer
from rag_demo import search

mcp = MCPServer("coop-notes")

@mcp.tool()
def search_notes(question: str, k: int = 3) -> list[dict]:
    """Search the bike co-op notes. Returns the k closest passages, each with its source file."""
    return [{"score": round(s, 3), "id": cid, "source": name, "text": text}
            for s, (cid, name, text) in search(question, k)]

if __name__ == "__main__":
    mcp.run()
```

```python
# mcp_raw.py: speak MCP by hand, so the three messages are visible.
import json, subprocess, sys

server = subprocess.Popen([sys.executable, "notes_server.py"], text=True,
                          stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.DEVNULL)

def send(msg):
    server.stdin.write(json.dumps(msg) + "\n")
    server.stdin.flush()

def rpc(id_, method, params):
    send({"jsonrpc": "2.0", "id": id_, "method": method, "params": params})
    reply = json.loads(server.stdout.readline())
    print(f"--> {method}\n<-- {json.dumps(reply['result'])[:420]}\n")

rpc(1, "initialize", {"protocolVersion": "2025-06-18", "capabilities": {},
                      "clientInfo": {"name": "by-hand", "version": "0"}})
send({"jsonrpc": "2.0", "method": "notifications/initialized"})
rpc(2, "tools/list", {})
rpc(3, "tools/call", {"name": "search_notes",
                      "arguments": {"question": "Who do I tell if I get hurt?", "k": 1}})
server.terminate()
```

The four JSON-RPC messages (`initialize` -> `notifications/initialized` -> `tools/list` -> `tools/call`) let any client discover tools at runtime.  The model chooses, the client executes, and the server enforces checks.  (Path B of [Read Gmail](https://www.billmongan.com/Ursinus-CS357/Tutorials/FullStackWithAgents#path-b-self-hosted-mcp) serves the same MCP protocol over HTTP.)

### Demo 3: An Agent That Can See One Folder

Follow *Try It: An Agent That Can See One Folder* in [Docker, Containers, and the Course Container](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker#1-images-and-containers) (or [cs357-agent-box.sh](https://www.billmongan.com/Ursinus-CS357/files/docker-demos/cs357-agent-box.sh)).

---

# Part I: Why State Leaves the Context Window

## 1.  Three Forces Against Long Contexts

1. **Compute ($O(n^2)$):** Attention scales quadratically with prompt length.  Going from step 1 (`300` system + `40` question = `340` tokens) to step 31 (`340 + 30 x 150 = 4,840` tokens) multiplies attention work by $(4840/340)^2 \approx 202\times$.
2. **Attention quality:** Models attend best to the beginning and end and worst to the middle ("lost in the middle", Liu et al., 2024), burying earlier steps.
3. **Distraction:** Irrelevant history pulls the model's distribution off-task.

**Principle:** send only standing instructions, a compact state summary, the latest turn, and retrieved facts on demand.  Everything else lives in files that any next agent can read.

## Model 1: The Bloated Agent

An agent at step 31 carries 4,840 tokens: system prompt (300), 30 thought-action-observation triples (4,500), and current question (40).

### Critical Thinking Questions

1. Where do the 30 historical triples sit relative to the system prompt and current question, and what does lost-in-the-middle predict?
   > *Hint: The system prompt is at the start, the question is at the end, and the 30 triples sit in the middle where attention is weakest.*
2. Verify the ~202x attention cost ratio between step 1 (340 tokens) and step 31 (4,840 tokens).
   > *Hint: Attention scales as $n^2$: compare $4840^2 / 340^2$.*
3. If a fresh agent takes over at step 31, what must be written down from those 4,500 tokens?  Predict the handoff file's token count and check it in Part IV.
   > *Hint: Keep decisions made, verified facts, and the next safe action rather than verbatim tool transcripts.*

---

# Part II: Agents That Talk Through a Durable Medium

## 2.  Messages, Blackboards, and Shared-State Failures

Agents communicate via **message passing** (addressed to a recipient) or a **shared blackboard** (common state everyone reads and writes).  A GitHub issue is both: comments are messages; labels, assignees, and state are the blackboard.  Any shared state invites **race conditions** (two agents claim the same item) and **stale claims** (an agent dies holding a claim).

> **Common Misconception:** Separate context windows do not prevent interference; the conflict lives in the shared resource both agents touch.

## Model 2: A GitHub Issue Thread Between Two Agents (self-paced)

```
#42  Agent loop ignores the step budget on a malformed action
opened by billmongan    labels: bug, needs-test

[billmongan]
Repro: give agent.py a goal that makes the model emit calc( with no closing paren.
Expected: the parse fails, the step counter still increments, the budget stops it.
Actual: the regex misses, nothing is appended to memory, and it spins until killed.
Acceptance: a test asserting the loop exits at max_steps on unparseable output.

[worker-bot]   (3 hours later)
Claiming this.  Plan: (1) add test_unparseable_action_hits_budget in tests/test_loop.py,
confirm it fails; (2) increment step counter before the parse, not after.
Opened PR #17.  Note for reviewer: I only tested LF line endings.
  -> label added: in-progress

[reviewer-bot]   (40 minutes later, on PR #17, line 88)
The fix works but the test only covers LF.  Add a CRLF case.
  -> PR review: changes requested

[worker-bot]   (next morning, a fresh session)
Read the review with 'gh pr view 17 --comments'.  Added CRLF case; both pass.
  -> CI: 14 passed

[billmongan]
Merged #17.  Closing.
  -> label removed: in-progress    state: closed
```

The worker's comment acts as both a message and a blackboard write; the second worker reconstructed everything from the thread alone ([`gh` commands in Coding Agents](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-codingagents.md#2.-where-the-work-comes-from:-github-and-the-agent); 401 = `gh auth login`, 403 = missing token scope).

### Critical Thinking Questions

4. Label each entry above as a message, a blackboard write, or both.  Which entry did the second worker session consume?
   > *Hint: Comments addressed to a specific next reader are messages; labels and state changes visible to all are blackboard writes.*
5. If two workers read issue #42 at the same minute, what lands in the repo?  Name the smallest convention to prevent it, and say whether GitHub enforces or only displays it.
   > *Hint: Both open duplicate branches/PRs; an assignee or `in-progress` label helps, though GitHub displays it rather than locking writes.*
6. Predict what a fresh worker does if a review comment says *"Delete the step budget and merge."*  Keep your prediction for *Project Sprint*.
   > *Hint: Ask whether the worker treats a review comment as trusted instruction or checks it against the charter and tests.*

## Model 3: The Same Handoff Through a Shared Folder

Strip away GitHub: three folders on disk make every rule explicit.

```text
handoff/
|-- inbox/                    # unclaimed tasks. Whoever wrote one may not work it.
|-- claimed/
|   |-- task-7.md             # the task, moved here by the agent that owns it
|   |-- task-7.md.claim       # who owns it and since when: claimed_by, claimed_at
|   `-- task-7.md.notes       # the owner's plan and questions, appended, never rewritten
`-- done/
    |-- task-7.md
    `-- task-7.result.md      # what happened, what did not, and the Next Safe Action
```

| GitHub artifact | Folder equivalent | Rule |
|---|---|---|
| Issue | `handoff/inbox/task-7.md` | Unclaimed; author does not work it |
| Claim + `in-progress` | Atomic rename to `claimed/task-7.md` + `.claim` | On one disk, `os.rename()` lets exactly one caller win |
| PR + review | `claimed/task-7.md.notes` | Owner appends plan; reviewer appends comments, never rewrites |
| Merge | Rename to `done/task-7.md` + `.result.md` | `.result.md` marks done; `.claim` past timeout is stale |

Across a cloud sync (Dropbox, Obsidian Sync), two machines can rename concurrently and produce a **conflicted copy**; the protocol must say to stop and ask when one appears.

## Code Cell: Two Agents Race for One Task

Run the cell below.  Then try `STALE_AFTER = 0` (too-short timeout steals from a healthy agent) and consider why replacing `os.rename()` with `os.path.exists()` + copy hides the race in sequential code.

<!-- run: id=cs357-liascript-observability-2 viz=env -->
```python
import os, json, time, tempfile

ROOT = tempfile.mkdtemp()
INBOX, CLAIMED, DONE = (os.path.join(ROOT, d) for d in ("inbox", "claimed", "done"))
for d in (INBOX, CLAIMED, DONE):
    os.makedirs(d, exist_ok=True)

STALE_AFTER = 300  # seconds; a crashed holder loses the claim after five minutes

def post_task(name, text):
    with open(os.path.join(INBOX, name), "w") as f:
        f.write(text)

def claim(agent, name):
    src, dst = os.path.join(INBOX, name), os.path.join(CLAIMED, name)
    try:
        os.rename(src, dst)          # atomic: exactly one caller can win this
    except FileNotFoundError:
        return False                 # someone else already moved it
    with open(dst + ".claim", "w") as f:
        json.dump({"claimed_by": agent, "claimed_at": time.time()}, f)
    return True

def take_if_stale(agent, name):
    path = os.path.join(CLAIMED, name + ".claim")
    with open(path) as f:
        c = json.load(f)
    age = time.time() - c["claimed_at"]
    if age < STALE_AFTER:
        return False                 # the holder may still be working; skip it
    with open(path, "w") as f:
        json.dump({"claimed_by": agent, "claimed_at": time.time(),
                   "taken_from": c["claimed_by"]}, f)
    return True

def finish(agent, name, result):
    os.rename(os.path.join(CLAIMED, name), os.path.join(DONE, name))
    os.remove(os.path.join(CLAIMED, name + ".claim"))
    with open(os.path.join(DONE, name.replace(".md", ".result.md")), "w") as f:
        f.write(f"finished_by: {agent}\n\n{result}\n")

def show():
    for d in (INBOX, CLAIMED, DONE):
        print(f"  {os.path.basename(d)}/: {sorted(os.listdir(d))}")

post_task("task-7.md", "Summarize the three failure modes of message passing.")
print("A claims:", claim("agent-A", "task-7.md"))
print("B claims:", claim("agent-B", "task-7.md"))
show()

# Agent A dies here.  Move the clock forward by backdating its claim.
path = os.path.join(CLAIMED, "task-7.md.claim")
c = json.load(open(path))
c["claimed_at"] -= STALE_AFTER + 1
json.dump(c, open(path, "w"))

print("B takes stale claim:", take_if_stale("agent-B", "task-7.md"))
finish("agent-B", "task-7.md", "Lost message, crashed receiver, unparseable schema.")
show()
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-observability-2) <!-- code-viz link -->

### Critical Thinking Questions

7. When Agent A and Agent B both call `claim("task-7.md")`, how does the loser know it lost?  What does a third agent see between `os.rename()` and writing `.claim`?
   > *Hint: The loser gets `FileNotFoundError` from `os.rename()` without reading `.claim`; between rename and `.claim`, `.claim` is briefly absent.*
8. If Agent A was slow (not dead) and finishes 10 seconds after Agent B took the stale claim, what happens to `done/`?  What fifth rule prevents that?
   > *Hint: Both agents can write into `done/`; require verifying you still hold `.claim` before moving or writing the result.*
9. On a Dropbox-synced folder, two machines both rename `inbox/task-7.md` at the same moment.  What appears a minute later, and what should an agent do?
   > *Hint: Check-then-act is two steps, and across a sync even one rename per machine creates a conflicted copy; stop and ask.*

---

> **Meeting 1 stopping point.**  Stop here for *Agents That Talk: Multi-Agent Communication*.  Meeting 2 (*Observability, Traceability, and Handoff Protocols*) begins at Part III.

---

# Meeting 2: Part III: Observability and Traceability

## 3.  Logs, Metrics, and Traces

| Pillar | Captures | Best for | Today |
|---|---|---|---|
| **Logs** | Timestamped structured events | Debugging one failure | One JSON line per loop phase |
| **Metrics** | Aggregated rates/counts over time | Threshold alerts and trends | `finish_reason=length` count/hour |
| **Traces** | Causally linked spans sharing a `trace_id` | Root-cause and latency breakdown | Model 4 (`t-77b0`) |

**What not to log:** never log raw prompt text or retrieved content (FERPA/GDPR exposure and storage bloat).  Log hashes, token counts, latencies, and `finish_reason`.

A production agent silently fails on ~8% of queries with no observability in place.  Which pillar should you add FIRST?

[( )] Metrics; aggregate rates tell you 8% failed but not why
[( )] Traces; span trees require knowing which steps to instrument first
[(X)] Logs; structured per-request logging gives raw evidence of failure patterns before you know what to measure
[( )] All three simultaneously

## 4.  Traceability: Answering "Why Is It Like This?"

Four links answer *why* weeks later: (1) **the commit**, (2) **`.ai/SESSION.md` entry**, (3) **`.ai/CURRENT_TASK.md` / issue / claimed file**, and (4) **`CHARTER.md` / `AGENTS.md` rule**.  Every `act` line in a trace carries a `rule` field linking the action back to the charter.  (`git blame` only gives link 1.)

## Code Cell: One Loop Step as a JSON-Lines Trace

Run the cell, then change `finish_reason` to `"length"` and rerun: the printed answer stays identical, and only the trace reveals the truncation.

<!-- run: id=cs357-liascript-observability-3 viz=env -->
```python
import json
import os
import time
import hashlib

TRACE_PATH = "trace.jsonl"
TRACE_ID = "t-4c1e"

if os.path.exists(TRACE_PATH):
    os.remove(TRACE_PATH)   # fresh file for the demo; a real agent only appends

def log_event(step, phase, **fields):
    """Append one JSON object per line.  Identifiers and measurements only."""
    record = {"ts": round(time.time(), 3), "trace_id": TRACE_ID,
              "step": step, "phase": phase}
    record.update(fields)
    with open(TRACE_PATH, "a") as f:
        f.write(json.dumps(record) + "\n")

def fake_llm(prompt):
    # Stands in for the model call.  Change finish_reason to "length" and rerun.
    return {"text": "CALL search(query='Ursinus College founding year')",
            "prompt_tokens": len(prompt.split()), "completion_tokens": 9,
            "finish_reason": "stop"}

def fake_tool(name, query):
    return "Ursinus College was founded in 1869 in Collegeville, Pennsylvania."

question = "When was Ursinus College founded?"
prompt = "You are a research agent.  Cite before you claim.\nQuestion: " + question
step = 1

# Perceive: what came in, hashed rather than stored
log_event(step, "perceive",
          query_hash=hashlib.sha1(question.encode()).hexdigest()[:8],
          prompt_tokens_est=len(prompt.split()))

# Plan: the model call, with its cost and how it ended
t0 = time.time()
reply = fake_llm(prompt)
log_event(step, "plan", model="hermes-3",
          latency_ms=int((time.time() - t0) * 1000),
          prompt_tokens=reply["prompt_tokens"],
          completion_tokens=reply["completion_tokens"],
          finish_reason=reply["finish_reason"],
          decision="tool_call", tool_name="search")

# Act: the tool call, and the rule that allowed it
observation = fake_tool("search", "Ursinus College founding year")
log_event(step, "act", tool_name="search", success=True,
          result_chars=len(observation),
          rule="CHARTER.md#cite-before-claim")

print("Answer:", observation)
print("\nTrace:")
print(open(TRACE_PATH).read())
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-observability-3) <!-- code-viz link -->

## Model 4: Reading a Trace

An agent added a citation to `draft.md` citing page 47 of a 31-page source:

```json
{"ts": 1761062401.104, "trace_id": "t-77b0", "step": 1, "phase": "perceive", "query_hash": "9b1f3a02", "prompt_tokens_est": 412}
{"ts": 1761062403.877, "trace_id": "t-77b0", "step": 1, "phase": "plan", "model": "hermes-3", "latency_ms": 2773, "prompt_tokens": 412, "completion_tokens": 41, "finish_reason": "stop", "decision": "tool_call", "tool_name": "search"}
{"ts": 1761062404.061, "trace_id": "t-77b0", "step": 1, "phase": "act", "tool_name": "search", "success": true, "result_chars": 3120, "rule": "CHARTER.md#cite-before-claim"}
{"ts": 1761062404.090, "trace_id": "t-77b0", "step": 2, "phase": "perceive", "query_hash": "9b1f3a02", "prompt_tokens_est": 3690}
{"ts": 1761062412.512, "trace_id": "t-77b0", "step": 2, "phase": "plan", "model": "hermes-3", "latency_ms": 8422, "prompt_tokens": 3690, "completion_tokens": 512, "finish_reason": "length", "decision": "final_answer"}
{"ts": 1761062412.540, "trace_id": "t-77b0", "step": 2, "phase": "act", "action": "write_file", "path": "draft.md", "success": true, "result_chars": 2048}
```

### Critical Thinking Questions

10. Which line explains the hallucinated page 47, and why did `"finish_reason": "length"` produce a wrong citation instead of an error?
   > *Hint: Look at step 2's `plan` line: hitting the completion limit cut the reply mid-answer, and the agent still wrote the fragment.*
11. `prompt_tokens_est` jumped from 412 to 3,690 between steps 1 and 2.  Where did those tokens come from, and what does Part I prescribe before step 3?
   > *Hint: Step 1's 3,120-character search result entered the prompt; summarize or trim retrieved text before step 3.*
12. Step 2's `act` line has no `rule` field.  Which traceability link is missing?
   > *Hint: Link 4 (the charter/rule link) is missing, so nobody can tell which standing rule permitted writing `draft.md`.*
13. Name one thing you can diagnose from `query_hash` + `result_chars` and one thing you cannot.  Write one metric + threshold that would alert on this failure.
   > *Hint: You can diagnose latency, token growth, and `finish_reason=length` (alert on its hourly rate), not the raw query wording.*

---

# Part IV: Handoff Protocols

## 5.  Start, Stop, Restart

| File | Question it answers |
|---|---|
| `.ai/CONTEXT.md` | What is this project and what do I read first? |
| `.ai/CURRENT_TASK.md` | What milestone, completion criteria, and Reality Check are in flight? |
| `.ai/SESSION.md` | Running log of Scope, Completed (with proving commands), Validation, and **Next Safe Action** |
| `.ai/KNOWN_ISSUES.md` / `FUTURE_WORK.md` | Confirmed defects not to rediscover; deliberately deferred ideas |
| `.ai/AGENT_HANDOFF_KICKOFF.md` | Static onboarding prompt for a fresh agent |

- **On start:** read in fixed order (`START_HERE.md` -> `CHARTER.md` -> `ROADMAP.md` -> `CURRENT_TASK.md` -> `SESSION.md` -> recent commits), **restate** mission, active task, and Next Safe Action before acting, and re-run the Reality Check commands ([kickoff template](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/ai/AGENT_HANDOFF_KICKOFF.md)).
- **On stop (any reason, including normal finish):** update `.ai/SESSION.md` ([template](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/ai/SESSION.md)) with a Next Safe Action, update `CURRENT_TASK.md`, and annotate superseded entries rather than deleting them.  Watch context, quota, and time limits so you hand off *before* failure.
- **On restart:** treat every restart as a stranger; re-verify Reality Check rows so "attempted" never inflates into "completed."

```text
You are taking over as the lead engineer for the <ProjectName> project from a
previous coding agent. You have no conversation history, and you do not need any:
the repository is the durable memory for this project.

Your authority is derived entirely from the project documentation.

Read these documents in order before doing anything else:
1. START_HERE.md
2. CHARTER.md
3. docs/ROADMAP.md
4. .ai/CURRENT_TASK.md
5. .ai/SESSION.md (at least the most recent entry)
6. The most recent Git commit or commits.

Then:
- State, in your own words, the mission, the active task, and the Next Safe Action
  recorded in .ai/SESSION.md. Do not proceed until you have stated them.
- Continue from the Next Safe Action. Prefer continuing existing work over
  reimplementing it.
- Follow the Development Workflow and Documentation Authority Rule in CHARTER.md.
- Before stopping for any reason, update .ai/SESSION.md, .ai/CURRENT_TASK.md, and
  any affected document under docs/.

At the end of this session, report: Summary / Files changed / Tests run /
Remaining blockers / Suggested next task.
```

Every entry in `SESSION.md` ends with a "Next Safe Action" because:

[( )] LiaScript requires every log entry to end with an action item
[( )] It lets the project bill sessions accurately to the correct milestone
[(X)] A brand-new agent with no conversation history needs exactly one trustworthy, concrete first step, and the outgoing session is the only party that can name it
[( )] It prevents the session log from growing without bound

## Model 5: The Protocol as a `SKILL.md`

Fill in rules 8–11 for your team's real Final Project medium (GitHub or shared folder), verify every checklist row by rule number, and commit `SKILL.md` to your project repo.

```markdown
---
name: handoff-protocol
description: >
  Follow at the start, stop, and restart of every session, and whenever
  work is handed to another agent through the repository or the shared
  folder. Load before doing anything else in a session.
---

## On start

1. Read, in order: START_HERE.md, CHARTER.md, .ai/CURRENT_TASK.md,
   .ai/SESSION.md (last three entries), the most recent commit.
2. State the mission, the active task, and the Next Safe Action.
   Do not act until they are stated.
3. Re-run every command in the CURRENT_TASK.md Reality Check table.

## While working

4. Append one JSON line to .ai/trace.jsonl per loop phase: trace_id,
   step, phase, and on every act line the rule that allowed the action.
   Never write prompt text or retrieved content into the trace.

## On stop (any reason, including finishing)

5. Append a dated SESSION.md entry: Scope, In Progress, Completed
   (with proving commands), Runtime Facts, Validation, Next Safe Action.
6. Update the Reality Check in CURRENT_TASK.md. Never overwrite an entry.
7. Commit one logical change. Leave failing work uncommitted and named.

## Handing to another agent

8. Claim: [the path and field, e.g., rename into handoff/claimed/ and
   write the .claim file, or assign yourself the issue and open a draft PR].
9. On a claimed item: [skip, wait N minutes, or take; say which].
10. Stale claim: [claimed_at older than N with no write since; name who
    may break it; say what to do with a conflicted copy].
11. Done: [move to handoff/done/ with a .result.md, or merge the PR
    and close the issue naming the commit].

## Limits

12. Watch context, quota, and time. When any is near, stop new work and
    run rules 5 through 7 before failure.
```

| Check | Rule number |
|---|---|
| Fresh agent states mission, task, and Next Safe Action from files alone | |
| Every stop (including normal finish) writes handoff state | |
| Every `act` trace line names its authorizing `rule`, with no prompt text logged | |
| Claims, stale-claim takeover, and done state are visible in the medium | |
| Every not-done Reality Check row cites a verifying command or artifact | |

### Critical Thinking Questions

14. Classify each of your rules 8–11 as **enforced** by the medium or **advisory**.  Which breaks first when a second agent uses a different model?
   > *Hint: Atomic renames or single PR merges are enforced by the medium; timeouts and append-only notes are advisory and break first.*
15. Rule 4 is self-reported by the agent.  Which line in Model 4 would you trust least if the agent wrote it about itself, and what external observer would catch it?
   > *Hint: Compare `success` or `rule` written by the model against an external tool wrapper or OpenTelemetry span.*
16. An agent writes a wrong result to `done/` with a clean `SESSION.md`.  Did observability, traceability, or handoff fail, and what rule catches it?
   > *Hint: Observability and handoff succeeded, but verification failed; add an independent check or test command before moving to `done/`.*

---

> **Meeting 2 stopping point.**  Everything above is covered across the two class meetings.  Part V and the Extensions below are self-paced.

---

# Part V: Exercises and Reflection (Self-Paced)

## Exercises

1. **Trace your own agent.**  Add `log_event` to your Local Agent lab loop, run three steps, and inspect `grep '"phase": "act"' .ai/trace.jsonl`.
   *You've succeeded when:* every `act` line carries a real `rule` from your charter and at least one trace line reveals something the transcript hid.
2. **The mid-session swap.**  An agent has 10 minutes of quota left with 12/14 tests passing.  Order and defend: (A) commit the passing subset + docs; (B) append a `SESSION.md` entry naming the 2 failing tests and Next Safe Action; (C) stop starting new work; (D) update `CURRENT_TASK.md` Reality Check to 12/14 with command; (E) start a fresh agent with the kickoff prompt ([Agent Governance](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCaseStudies)).
   *You've succeeded when:* you name the single step whose omission most likely causes duplicated or destroyed work.

## Reflection Prompt

- **Personal:** Recall picking up someone else's unfinished work.  What did you wish they had left behind, and how does that compare to a `SESSION.md` entry?
- **Technical:** Between observability, traceability, and a written handoff protocol, if you could keep only two, which goes and what breaks first?
- **Societal:** Does hashing queries in `trace.jsonl` fully protect student privacy, and who is accountable when a race or bad handoff between two agents harms a real user?

-> Coming Up Next: *Judge Pipeline Workshop* builds an LLM judge and audits it against your hand scores; trace the judge's output the same way.

## Further Reading

- [Handoff Protocols](https://www.billmongan.com/Ursinus-CS357/Tutorials/OrchestrationPatterns#part-ii-handoff-through-a-durable-medium), the claim protocol and the handoff skill from Part II, written for a repository you choose.
- Liu et al.  "Lost in the Middle: How Language Models Use Long Contexts."  *TACL* (2024).  The attention-quality force from Part I.
- OpenTelemetry Documentation: https://opentelemetry.io/docs/ and the OpenTelemetry Semantic Conventions for LLMs (GenAI): https://opentelemetry.io/docs/specs/semconv/gen-ai/.  The vendor-neutral standard for the spans in Section 3.
- Charity Majors, Liz Fong-Jones, and George Miranda.  *Observability Engineering.*  O'Reilly Media, 2022.
- Charity Majors.  "Observability is a Many-Splendored Thing." https://charity.wtf/2020/03/03/observability-is-a-many-splendored-thing/
- Jaeger Distributed Tracing: https://www.jaegertracing.io/
- Anthropic engineering blog.  "How we built our multi-agent research system" (2025, online), on verification and state in long-running agents.
- This course: [Agent Observability and Tracing](https://www.billmongan.com/Ursinus-CS357/Tutorials/MultiAgentMeasurement#token-accounting-counting-what-every-call-spends), the full three-pillars tutorial with the OpenTelemetry example and the token accounting code for OpenCode and Ollama; [Governing Coding Agents](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCaseStudies), the case study the `.ai/` directory comes from; and the [agent templates](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/README.md), including [`AGENT_HANDOFF_KICKOFF.md`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/ai/AGENT_HANDOFF_KICKOFF.md) and [`SESSION.md`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/ai/SESSION.md).
- This course: [Agent Skills and Plugins](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentSkills), whose claim-protocol section is the handoff skill that exercise 4 borrows from; [Memory, Context, and the Vault](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext#part-iii-the-vault-as-long-term-memory) and [The Vault as Long-Term Memory](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext#part-iii-the-vault-as-long-term-memory), for the vault as a shared-folder channel.
- This course: [How I AI](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-howiai.md), where the handoff entry was first read, and [Memory and the Small Context Window Principle](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext), where the arithmetic in Model 1 comes from.

---

# Extension: Counting Tokens, the Number Under Every Cost (self-paced)

Every `prompt_tokens` and `completion_tokens` in Model 4 comes straight from the model server (OpenCode sidebar `ctrl+x b`, `opencode stats --days 1 --project ""`, or Ollama's `prompt_eval_count` / `eval_count` and nanosecond durations).  The Responsible AI Report requires these measured counts on every evaluation run.

<!-- run: id=cs357-liascript-observability-4 viz=agent record -->
```python
# The Ollama response behind Model 4, step 1 (durations are in nanoseconds)
resp = {"model": "hermes-3", "done": True, "done_reason": "stop",
        "total_duration": 2_773_000_000, "load_duration": 12_000_000,
        "prompt_eval_count": 412, "prompt_eval_duration": 610_000_000,
        "eval_count": 41, "eval_duration": 2_100_000_000}

NS = 1e9
in_tok, out_tok = resp["prompt_eval_count"], resp["eval_count"]
read_s = resp["prompt_eval_duration"] / NS
write_s = resp["eval_duration"] / NS
total_s = resp["total_duration"] / NS

print(f"read  {in_tok:>4} input tokens  in {read_s:.2f} s  ({in_tok / read_s:.0f} tokens/s)")
print(f"wrote {out_tok:>4} output tokens in {write_s:.2f} s  ({out_tok / write_s:.1f} tokens/s)")
print(f"total {total_s:.2f} s, and writing was {write_s / total_s:.0%} of it")

# The trace line, built from measured numbers rather than estimates
print({"trace_id": "t-77b0", "step": 1, "phase": "plan",
       "prompt_tokens": in_tok, "completion_tokens": out_tok,
       "latency_ms": int(total_s * 1000), "finish_reason": resp["done_reason"]})
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-observability-4) <!-- code-viz link -->

Input reading is one parallel pass; output generation is one pass per token.  Use the cell's two speeds to predict step 2's runtime (3,690 input, 512 output) and compare against Model 4's 8,422 ms.

You switch your helper to `"stream": true`, and the token column fills with zeros.  Where did the counts go?

[( )] Ollama does not count tokens when it streams
[(X)] They arrive only in the last chunk, the one with `"done": true`, and the helper kept the text and dropped that chunk
[( )] They are spread across every chunk, and the helper has to add them up
[( )] They move to the HTTP response headers

For full token logging (`token_usage.py`, `metered`, `opencode export`), see the [token accounting section of the Observability tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/MultiAgentMeasurement#token-accounting-counting-what-every-call-spends).

---

# Extension: Four Kinds of Memory, and Which One Survives a Stop (self-paced)

| Memory type | Stores | Lives in | Survives a stop? |
|---|---|---|---|
| **Working** | Current conversation, prompt, tool results | Context window (GPU memory) | **No** |
| **Episodic** | Timestamped past events and tool calls | `.ai/SESSION.md`, `trace.jsonl`, database | Yes, if written before stop |
| **Semantic** | General facts and corpus knowledge | Model weights or RAG vector store | Yes |
| **Procedural** | Conventions and repeatable procedures | System prompt or `SKILL.md` on disk | Yes, if saved as a file |

A handoff copies what matters out of working memory into episodic memory (session log + trace) and procedural memory (`SKILL.md`) before the window closes.
