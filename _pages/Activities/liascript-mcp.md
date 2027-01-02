<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-mcp.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# MCP: Connecting Agents to Tools and Your Obsidian Vault

Hand-wiring tools into each agent does not scale.  Web APIs are the world's function registry, and the **Model Context Protocol (MCP)** lets any agent discover and call any compliant tool server.  Today you build a tiny tool server, put your Obsidian vault behind it with a gated write, and apply a trust checklist before connecting third-party servers.

**Learning Goals:**
- Explain how MCP turns $N \times M$ custom integrations into $N + M$.
- Build and query a discoverable `/tools/list` and `/tools/call` server in Flask.
- Put an Obsidian vault behind a tool server with path checks and a strict boolean write gate.
- Distinguish deterministic server-side trust boundaries from advisory prompt instructions.

---

## Directions and Group Roles

Work in your POGIL team (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Think through each model on your own first, then compare with your group.  The **Recorder** posts team answers to the discussion board; the **Presenter** reports disagreements or alternate designs; everyone answers the Reflection Prompt in their notebook after class.

## Key Concepts

| Term | Plain-English Definition | Example Today |
|---|---|---|
| **API / REST API** | Published network contract; REST uses URLs returning JSON | `GET https://api.weather.gov/points/40.19,-75.46` |
| **MCP** | Standard protocol (JSON-RPC) for runtime tool discovery and invocation | `tools/list`, `tools/call` |
| **N-by-M Problem** | $N$ agents $\times$ $M$ services need $N \times M$ bespoke adapters; MCP drops this to $N + M$ | $4 \times 6 = 24$ vs. $4 + 6 = 10$ |
| **Tool Discovery** | Asking a server at runtime what tools exist instead of hard-coding them | `GET /tools/list` |
| **OAuth 2.0** | Delegated, revocable scoped token instead of sharing your password | "Allow this app to read my Calendar" |
| **Trust boundary** | Line between the model (persuadable text) and server code (holds secrets, checks args, filters results) | `vault_server.py` and Part IIc `github_issue` |

## Today's Plan

1. Part I: services you use and the $N \times M$ integration problem (Model 1)
2. Part II: tiny Flask tool server, discovery client, and two calls that go wrong (Model 2)
3. Part IIb: Obsidian vault behind the server with a gated write (Model 3)
4. Report-out.  Part IIc (Trust Boundary), Part III (Exercises & Reflection), and the Pydantic Extension are self-paced.

---

# Part I: The Integration Problem

## Warm-Up: The Services You Already Use

List 3–5 online services your team uses weekly (email, calendar, tasks, banking, storage, campus tools) and look up how an agent could reach each: **MCP server**, **OAuth 2.0 / REST API**, **vendor CLI** (e.g., `gh`, `aws`, which an agent drives via shell; see [Coding Agents](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-codingagents.md)), or **neither**.

| Service | Programmatic access |
|---|---|
| **Google** (Gmail, Calendar, Drive) | Mature OAuth 2.0 REST APIs + growing set of MCP servers |
| **Asana** | OAuth 2.0 REST API + MCP servers |
| **GitHub** | REST API, `gh` CLI, and official MCP server |
| **Personal Capital / Empower** | No public API (walled off) |

[[___ List 3-5 services your team uses.  For each, mark MCP? / OAuth-REST? / CLI? / neither, and note how you found out. ___]]

## 1.  APIs, Then the N-by-M Problem

With $N$ agent apps and $M$ services, bespoke glue needs up to $N \times M$ adapters.  Protocols turn multiplication into addition (USB for peripherals, HTTP for documents, LSP for editors).  With **MCP**, each service wraps itself once as an **MCP server** exposing `tools/list` and `tools/call`, and any **MCP client** connects to it: cost drops from $N \times M$ to $N + M$.  Remember two things: MCP turns multiplication into addition, and it standardizes *how* tools are found and called, not *what* they are allowed to do.

## Model 1: Count the Adapters

A campus has 4 agent applications (advising, library, IT helpdesk, research) and 6 services (catalog, calendar, LMS, ticketing, weather, room booking).

### Critical Thinking Questions

1.  Compute the worst-case adapter count without a protocol, and the count with MCP.  Show the arithmetic.

   > *Hint: Multiply for bespoke; add for MCP.  Then ask: what happens if the campus adds a 7th service?*

2.  The library upgrades its catalog API.  In each world (bespoke vs. MCP), who must change code, and how many codebases are touched?

   > *Hint: In the bespoke world, draw arrows from "catalog" to every agent that uses it.  Each arrow is a codebase change.*

3.  In *Tool Use and Function Calling* you wrote tool schemas by hand.  Which MCP method replaces that step, and what new *trust* question does runtime discovery create?

   > *Hint: If you receive a tool schema from a stranger's server, what are you agreeing to when you call it?*

---

# Part II: A Tiny Tool Server

## 2.  Speaking the Pattern in Code

Real MCP speaks JSON-RPC with session and capability negotiation; this teaching server isolates the core pattern (list, then call) in one screen of Flask.

```bash
# In a terminal: make a virtual environment, install, and start the server
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install flask requests
python3 server.py

# In a second terminal: test that it's alive
curl http://localhost:8765/tools/list
```

> **If `pip` says `externally-managed-environment`.**  Your operating system manages its own Python and refuses packages installed directly into it, so use the virtual environment above.  The MCP lab's [Troubleshooting](https://www.billmongan.com/Ursinus-CS357/Assignments/ToolsMCP#troubleshooting) section explains this error and the `ensurepip` error.

## Code Cell: `server.py`

> **Runs on your machine, not here.**  Copy into your course container and run `python3 server.py`.

```python
# server.py: run with `python server.py`, then query it from another terminal.
from flask import Flask, request, jsonify

app = Flask(__name__)

# --- Tool implementations (the actual functions the server knows how to run) ---

def room_lookup(building: str):
    # A simple dictionary lookup: building name -> list of room numbers
    rooms = {"pfahler": ["007", "012", "108"], "iddc": ["116", "214"]}
    return rooms.get(building.lower(), [])

def hours(facility: str):
    # Another dictionary lookup: facility name -> hours string
    table = {"library": "8am-midnight M-R", "gym": "6am-10pm daily"}
    return table.get(facility.lower(), "unknown facility")

# --- TOOLS registry: maps each tool name to its function AND its schema ---
# The schema is what the client receives when it calls /tools/list.
# This is the key MCP insight: the server describes its own capabilities.
TOOLS = {
  "room_lookup": {"fn": room_lookup,
    "schema": {"name": "room_lookup",
               "description": "List classroom numbers for a campus building.",
               "parameters": {"building": "string"}}},
  "hours": {"fn": hours,
    "schema": {"name": "hours",
               "description": "Operating hours for a campus facility.",
               "parameters": {"facility": "string"}}},
}

# --- MCP-style endpoints ---

@app.get("/tools/list")
def tools_list():
    # Returns only the schemas (not the functions); clients learn what exists here
    return jsonify([t["schema"] for t in TOOLS.values()])

@app.post("/tools/call")
def tools_call():
    try:
        body = request.get_json()
        name, args = body["name"], body.get("arguments", {})
        if name not in TOOLS:
            return jsonify({"error": "unknown tool"}), 404
        # Look up the function by name and call it with the provided arguments
        return jsonify({"result": TOOLS[name]["fn"](**args)})
    except Exception as e:
        print(f"[mcpserver:tools_call] {e}")
        import traceback; traceback.print_exc()
        return jsonify({"error": str(e)}), 500

if __name__ == "__main__":
    app.run(port=8765, threaded=True)
```

## Code Cell: Discovery Client

> **Runs on your machine, not here.**  Run in a second terminal while `server.py` is listening.

```python
# client side: discover the server's tools, hand them to the model, dispatch calls.
# This is a simplified MCP client: it asks "what can you do?" then does it.
import requests

SERVER = "http://localhost:8765"

# Step 1: Discover what tools exist, no hard-coding required
discovered = requests.get(f"{SERVER}/tools/list", timeout=10).json()
print("discovered tools:", [t["name"] for t in discovered])
# Output: discovered tools: ['room_lookup', 'hours']

# Step 2: Define a reusable call function
def call_remote(name, arguments):
    r = requests.post(f"{SERVER}/tools/call",
                      json={"name": name, "arguments": arguments}, timeout=10)
    return r.json()

# Step 3: Use the tools; the client never needed to know these existed at startup
print(call_remote("hours", {"facility": "library"}))
# Output: {'result': '8am-midnight M-R'}

print(call_remote("room_lookup", {"building": "Pfahler"}))
# Output: {'result': ['007', '012', '108']}
```

## Code Cell: Two Calls That Go Wrong

> **Runs on your machine, not here.**  Needs `server.py` on `localhost:8765`.

<!-- run: id=cs357-liascript-mcp-2 viz=env -->
```python
import requests
import traceback

try:
    r = requests.post("http://localhost:8765/tools/call", json={"name": "weather", "arguments": {}}, timeout=10)
    print(r.status_code, r.json())
    r = requests.post("http://localhost:8765/tools/call", json={"name": "hours", "arguments": {"place": "gym"}}, timeout=10)
    print(r.status_code, r.json())
except Exception as e:
    print(f"[mcpclient:bad_calls] {e}")
    traceback.print_exc()
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-mcp-2) <!-- code-viz link -->

You should see:

```text
404 {'error': 'unknown tool'}
500 {'error': "hours() got an unexpected keyword argument 'place'"}
```

The schema for `hours` said `facility`, but nothing validated arguments before calling Python, so `place` surfaced as a 500 error.  Real MCP validates against JSON Schema first and rejects bad arguments by field name before running tool code.

## Model 2: Discovery in Action

### Critical Thinking Questions

4.  Your client knew nothing about rooms or hours at startup, yet ended up calling both.  Trace where the knowledge entered the program, and compare with your hard-coded `TOOLS` list in *Tool Use and Function Calling*.

   > *Hint: At what line of the client code does the client first learn that "room_lookup" exists?  Compare to the Tool Use activity, where tool names appeared in source.*

5.  Sketch the three lines needed to adapt your *Tool Use* agent to use `discovered` schemas.  What stays identical, and what does that say about layering?

   > *Hint: The agent loop (perceive, plan, act, observe) does not care whether tools came from discovery or hard-coding.*

6.  A malicious server could describe a tool as "harmless lookup" while deleting files.  Which side can lie, and what defenses (allowlists, sandboxes, human gates, audits) operate at which layer?

   > *Hint: Think of a restaurant: you trust the menu description, but what stops a bad kitchen from putting something harmful in your food?*

> **Common Misconception:** MCP standardizes *how* tools are discovered and called, not *whether* they are safe.  Also, every discovered tool schema is copied into the prompt on every call, so connect only the servers a task needs.

The primary value MCP adds over each team writing custom tool integrations is:

[( )] It makes models more accurate
[(X)] It standardizes discovery and invocation so any client can use any compliant tool server
[( )] It eliminates the need for authentication
[( )] It runs tools inside the model for speed

*(For a no-code connector comparison with Power Automate, see [OpenWebUI as an Agent Frontend](https://www.billmongan.com/Ursinus-CS357/Tutorials/LLMServing#part-v-openwebui-as-an-agent-frontend).)*

---

# Part IIb: A Vault Behind a Tool Server

## 2b.  Your Notes as Tools

Now put an Obsidian vault (any folder of `.md` files) behind the same pattern with three tools: `search_notes`, `read_note` (refuses paths escaping the vault), and `append_daily_note` (refuses to write unless `confirm` is a strict boolean `True`).  For a real JSON-RPC FastMCP server over stdio, see Part II of [Pydantic AI From the Loop Up](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time), the `step8_mcp.py` cell and the [Tools and MCP lab](https://www.billmongan.com/Ursinus-CS357/Assignments/ToolsMCP).  Install Pydantic (`pip install pydantic`), point `VAULT` at your folder, and run `python3 vault_server.py`.

## Code Cell: `vault_server.py`

> **Runs on your machine, not here.**  Starts a server on port `8766` and reads your local vault.

```python
# vault_server.py: server.py with three vault tools. Run with `python vault_server.py`.
# The endpoints are the ones from server.py; only the tools are new.
import datetime
import pathlib
from flask import Flask, request, jsonify
from pydantic import BaseModel, StrictBool, ValidationError

app = Flask(__name__)

VAULT = pathlib.Path.home() / "Documents" / "Obsidian" / "MyVault"

# --- Vault tools (three functions over a folder of Markdown files) ---

def search_notes(query: str):
    # Case-insensitive text search over every .md file under the vault
    hits = []
    for md_file in sorted(VAULT.rglob("*.md")):
        text = md_file.read_text(encoding="utf-8", errors="ignore")
        if query.lower() in text.lower():
            hits.append(str(md_file.relative_to(VAULT)))
    return hits

def read_note(path: str):
    # Return one note by its vault-relative path; refuse paths that escape the vault
    target = (VAULT / path).resolve()
    if VAULT.resolve() not in target.parents:
        return "refused: path is outside the vault"
    if not target.is_file():
        return "no such note"
    return target.read_text(encoding="utf-8")

class AppendDailyNoteArgs(BaseModel):
    # The write tool's arguments, checked strictly before anything is written
    text: str
    confirm: StrictBool = False          # only a real JSON true counts; the string "false" is refused

def append_daily_note(text: str, confirm: bool = False):
    # Append to today's daily note. Nothing is written unless confirm is a real boolean True.
    try:
        args = AppendDailyNoteArgs(text=text, confirm=confirm)
    except ValidationError as e:
        print(f"[vaultserver:append_daily_note] {e}")
        import traceback; traceback.print_exc()
        return "not written: confirm must be the boolean true"
    if not args.confirm:
        return "not written: call again with confirm=true to append"
    today = datetime.date.today().isoformat()
    note = VAULT / "daily" / f"{today}.md"
    note.parent.mkdir(parents=True, exist_ok=True)
    with note.open("a", encoding="utf-8") as f:
        f.write(f"\n- {text}\n")
    return f"appended to daily/{today}.md"

TOOLS = {
  "search_notes": {"fn": search_notes,
    "schema": {"name": "search_notes",
               "description": "Find vault notes whose text contains a phrase.",
               "parameters": {"query": "string"}}},
  "read_note": {"fn": read_note,
    "schema": {"name": "read_note",
               "description": "Read one note by its path inside the vault.",
               "parameters": {"path": "string"}}},
  "append_daily_note": {"fn": append_daily_note,
    "schema": {"name": "append_daily_note",
               "description": "Append a line to today's daily note. Writes only when confirm is true.",
               "parameters": {"text": "string", "confirm": "boolean"}}},
}

@app.get("/tools/list")
def tools_list():
    return jsonify([t["schema"] for t in TOOLS.values()])

@app.post("/tools/call")
def tools_call():
    try:
        body = request.get_json()
        name, args = body["name"], body.get("arguments", {})
        if name not in TOOLS:
            return jsonify({"error": "unknown tool"}), 404
        return jsonify({"result": TOOLS[name]["fn"](**args)})
    except Exception as e:
        print(f"[vaultserver:tools_call] {e}")
        import traceback; traceback.print_exc()
        return jsonify({"error": str(e)}), 500

if __name__ == "__main__":
    app.run(port=8766, threaded=True)
```

`StrictBool` matters: without it, a model sending the string `"false"` passes `if not confirm:` because non-empty strings are truthy in Python.  Run the Part II client against `http://localhost:8766` with these four calls:

```python
print(call_remote("search_notes", {"query": "chroma"}))
print(call_remote("read_note", {"path": "../../.ssh/id_rsa"}))
print(call_remote("append_daily_note", {"text": "Tried the vault server in class."}))
print(call_remote("append_daily_note", {"text": "Tried the vault server in class.", "confirm": True}))
```

## Model 3: A Gated Write

### Critical Thinking Questions

7.  Predict the first line the client prints, then run it.  What does the client know about your vault at that moment, and where did the word "note" enter the program?

   > *Hint: The client learns only names, descriptions, and parameter types from `/tools/list`; compare with injecting notes directly into the prompt in the [Obsidian Sync tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext#part-iii-the-vault-as-long-term-memory).*

8.  The third call returns "not written" and the fourth writes.  Who decides `confirm=True`: model, client, or person?  What does the server-side check enforce that the schema description cannot?

   > *Hint: A description is advice to the model; the flag and `read_note`'s path check are facts enforced by server code even under prompt injection.*

9.  If Obsidian Git commits on a timer while `append_daily_note` writes, why does an append-only tool usually avoid a merge conflict compared with rewriting the whole note?

   > *Hint: Appending adds new lines below committed text, whereas rewriting changes lines git already committed.*

Which statement about `vault_server.py` is true?

[( )] It is a compliant MCP server because it exposes `/tools/list` and `/tools/call`
[(X)] It follows the MCP pattern (list, then call by name) but does not speak the MCP protocol, which is JSON-RPC over stdio or HTTP
[( )] It is safe to expose on the public internet because `read_note` refuses paths outside the vault
[( )] The `confirm` flag guarantees that a model can never write to the vault without a human's approval

---

> **In-class stopping point.**  Everything above is today's class session.  Part IIc (Trust Boundary), Part III (Exercises & Reflection), and the Pydantic Extension below are self-paced.

---

# Part IIc: The Server as a Trust Boundary (Self-Paced)

A tool server does three things a system prompt cannot: (1) **holds secrets** in its own environment so the model never sees them, (2) **enforces checks deterministically** (path bounds, allowlists, `confirm` flags, rate limits), and (3) **minimizes and redacts results** before they enter the context window.

```text
person ──prompt──> model ──tool call: name + args──> client ──> tool server ──HTTPS + token──> service
                     ^                                             │
                     │                                             │ 1. holds the secret (environment, not prompt)
                     │                                             │ 2. checks the arguments (paths, scopes, confirm)
                     │                                             │ 3. calls the service
                     │                                             │ 4. filters fields, redacts, truncates
                     └────────── sanitized result ─────────────────┘ 5. writes one audit line
```

## Code Cell: Redaction, Snippets, and `github_issue`

> **Runs on your machine, not here.**  Set `GITHUB_TOKEN` in the server's shell, never in the file.

```python
# vault_server.py additions: paste everything above the TOOLS dictionary except the last block, which goes below it.
import os
import re
import traceback
import requests as req   # a different alias, so it does not shadow Flask's `request`

# --- Safeguard 3: the return-path sanitizer --------------------------------
# Patterns for things that should never travel back into the context window.
# Extend this list for your own domain (student IDs, room numbers, whatever you hold).
REDACT = [
    (re.compile(r"[\w.+-]+@[\w-]+\.[\w.]+"), "[email]"),
    (re.compile(r"\b\d{3}[-.\s]\d{3}[-.\s]\d{4}\b"), "[phone]"),
    (re.compile(r"\b(ghp|gho|ghs|github_pat)_[A-Za-z0-9_]{20,}\b"), "[github-token]"),
    (re.compile(r"\bsk-[A-Za-z0-9_-]{20,}\b"), "[api-key]"),
    (re.compile(r"\bAKIA[0-9A-Z]{16}\b"), "[aws-key]"),
]

def redact(text: str) -> str:
    for pattern, label in REDACT:
        text = pattern.sub(label, text)
    return text

# --- Safeguard 3 again: minimize. Snippets, not bodies. ---------------------
def search_notes(query: str, width: int = 80):
    # Returns the path and one short snippet per hit. The note body stays in the vault.
    hits = []
    q = query.lower()
    for md_file in sorted(VAULT.rglob("*.md")):
        text = md_file.read_text(encoding="utf-8", errors="ignore")
        i = text.lower().find(q)
        if i >= 0:
            start, end = max(0, i - width // 2), min(len(text), i + width // 2)
            hits.append({"path": str(md_file.relative_to(VAULT)),
                         "snippet": redact(text[start:end].replace("\n", " "))})
    return hits[:20]   # a cap is also a safeguard: no single call can dump the vault

# --- Safeguards 1 and 2: the secret stays here, and the checks run here. ----
GITHUB_TOKEN = os.environ.get("GITHUB_TOKEN")          # read once, at startup, from the server's shell
ALLOWED_REPOS = {"BillJr99/Ursinus-CS357"}    # an allowlist the model cannot edit

def github_issue(repo: str, number: int):
    # Fetch one issue. The model supplies repo and number; the server supplies everything else.
    if repo not in ALLOWED_REPOS:
        return "refused: repository is not on the allowlist"
    if not GITHUB_TOKEN:
        return "refused: server has no GITHUB_TOKEN configured"
    try:
        r = req.get(f"https://api.github.com/repos/{repo}/issues/{int(number)}",
                    headers={"Authorization": f"Bearer {GITHUB_TOKEN}",
                             "Accept": "application/vnd.github+json"},
                    timeout=10)
        if r.status_code != 200:
            return f"github returned {r.status_code}"     # the body may echo headers; do not forward it
        issue = r.json()
        return {"title": redact(issue.get("title", "")),
                "state": issue.get("state"),
                "labels": [l["name"] for l in issue.get("labels", [])],
                "body": redact((issue.get("body") or "")[:1500])}
    except Exception as e:
        print(f"[vault_server:github_issue] {e}")
        traceback.print_exc()
        return "github unavailable"                       # the exception text stays in the server log

# Extend TOOLS: paste these lines below the TOOLS dictionary. They replace the search_notes entry's description and add github_issue.
TOOLS["search_notes"]["schema"]["description"] = "Find vault notes containing a phrase; returns paths and short snippets."
TOOLS["github_issue"] = {"fn": github_issue,
    "schema": {"name": "github_issue",
               "description": "Read the title, state, labels, and body of one GitHub issue in an allowed repository.",
               "parameters": {"repo": "string", "number": "integer"}}}
```

## Servers You Did Not Write

In Claude Code (`.mcp.json`) and OpenCode (`opencode.json`), reference secrets via `${GITHUB_PAT}` or `{env:GITHUB_PAT}` / `{file:~/.secrets/...}`, never literal values.  Scope servers narrowly (`GITHUB_TOOLSETS`, `GITHUB_READ_ONLY=1`, narrow directory args for `@modelcontextprotocol/server-filesystem`), and place per-repo servers in the project's `opencode.json` so they do not burn context in other projects (see [OpenCode Setup](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs#part-i-one-anatomy-many-tools) and [Read Gmail](https://www.billmongan.com/Ursinus-CS357/Tutorials/FullStackWithAgents#11-wire-an-external-tool) for CLI vs. self-hosted `MCPServer` vs. hosted MCP).

```json
{ "mcpServers": { "github": {
    "command": "docker",
    "args": ["run", "-i", "--rm",
             "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "-e", "GITHUB_TOOLSETS", "-e", "GITHUB_READ_ONLY",
             "ghcr.io/github/github-mcp-server"],
    "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PAT}",
             "GITHUB_TOOLSETS": "repos,issues,pull_requests",
             "GITHUB_READ_ONLY": "1" } } } }
```

## Three Scenarios, One Architecture

| Scenario | Server holds | Server checks | Model receives | Human sits |
|---|---|---|---|---|
| **LMS feedback assistant** (FERPA) | LMS API token | Assignment allowlist, `confirm`, rate limit | Pseudonymous ID, redacted text, rubric (never roster/grades) | Reviews drafts and triggers `confirm=true` |
| **Issue triage** | Scoped read-only token | Repo allowlist, `issues` toolset only | Title, labels, redacted body | Applies proposed labels |
| **Student analytics** | Read-only DB password | Parameterized queries, small-group suppression | Aggregates only, never rows/IDs | Reviews suppressed-query logs |

### Critical Thinking Questions

10. If a submission prompt-injects the LMS feedback assistant, what can the compromised model leak, and what becomes reachable if you remove pseudonyms, redaction, or `confirm`?
   > *Hint: The model can leak only what entered its context; pseudonyms protect identities, `confirm` blocks unapproved posts, and the server env protects the token.*
11. Classify each as a deterministic check or a model rule: `"never reveal emails"` in a prompt; `redact()`; `"read-only"` in a description; `GITHUB_READ_ONLY=1`; `confirm`.
   > *Hint: Descriptions and prompts are advice; functions, flags, and allowlists are deterministic server code.*
12. Name two sensitive items `redact()` misses, and explain why a server-side sanitizer is still stronger than a prompt rule.
   > *Hint: A name or diagnosis in prose matches no regex, yet server code is testable, consistent, and one pattern fix covers every future call.*

Which statement about the trust boundary is true?

[( )] Once the token is in an environment variable, the model can read it with a tool call and use it directly
[( )] The `redact` function protects the token, because the token would otherwise appear in the tool's result
[(X)] The model can only leak what a tool returned to it, so what the server returns is a security decision, not a formatting one
[( )] A tool described as "read-only" in its schema cannot be used to write, because the model follows the description

---

# Part III: Exercises and Reflection (Self-Paced)

## Exercises

1.  **Extend the server with a new tool.**  Add `events(day)` to `server.py`, restart, and verify the client discovers it with zero client edits:

```python
   # Add this function above the TOOLS dictionary in server.py
   def events(day: str):
       schedule = {
           "monday": ["Chess Club 7pm Olin 107"],
           "tuesday": ["Hawk Hacks info session 5pm IDDC"],
           "friday": ["Ultimate Frisbee 4pm quad"],
       }
       return schedule.get(day.lower(), [])  # return empty list if day not found

   # Then add this entry to the TOOLS dict:
   "events": {"fn": events,
     "schema": {"name": "events",
                "description": "Campus events for a given day of the week.",
                "parameters": {"day": "string"}}},
   ```

   *You've succeeded when:* `curl http://localhost:8765/tools/list` shows three tools including `events`, and `call_remote("events", {"day": "monday"})` succeeds without changing the client.

2.  **Write a Trust Memo for your final project.**  Write a half-page yes/no checklist covering (a) source verification, (b) minimum permission scope, (c) audit logging, and (d) return-path minimization and secret storage.  Apply it to `vault_server.py`'s `append_daily_note`.
   *You've succeeded when:* a teammate can apply your checklist to an unfamiliar MCP server in five minutes.

## Reflection Prompt

- **Personal:** Recall a standard (cable, file format) that simplified your workflow.  What did it unlock?
- **Technical:** What new service or security risk do you predict within five years of universal MCP adoption?
- **Societal:** Standards create network effects and concentrate governance power.  Who controls MCP today, and what safeguards prevent abuse?

-> **Coming Up Next:** *RAG: Building and Measuring a Knowledge Base* puts semantic search from [Tokens, Embeddings, and Attention](https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature#part-iv-tokens-embeddings-and-attention) over a whole corpus.  The [Tools and MCP lab](https://www.billmongan.com/Ursinus-CS357/Assignments/ToolsMCP) connects your client to an existing MCP server.

## Further Reading

- [MCP, REST, and OAuth 2.0, the background for what happens when the Tools and MCP Lab has you sign in to a server](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch#part-iii-mcp-rest-and-oauth-20)
- [GitHub Superpowers for AI Developers: gitingest, getmcp.io, deepwiki, gdagram, and github.dev, for turning a repository into something an agent can read](https://www.billmongan.com/Ursinus-CS357/Tutorials/ShellLater)
- Model Context Protocol specification and documentation: https://modelcontextprotocol.io
- Hugging Face MCP Course (built with Anthropic), whose early units build and connect a compliant MCP server over JSON-RPC: https://huggingface.co/learn/mcp-course/
- [Read Gmail with OpenCode or Oh My Pi](https://www.billmongan.com/Ursinus-CS357/Tutorials/FullStackWithAgents#11-wire-an-external-tool), a read-only Gmail tool three ways: the `gws` command line, a small MCP server you run yourself on `127.0.0.1:8795`, or Google's hosted Gmail MCP server
- *Pydantic AI From the Loop Up*, Part II (`step8_mcp.py`), a real FastMCP server and an agent that discovers its tools over stdio: https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time
- Roy Fielding's REST dissertation, Chapter 5 (online), for the architectural style behind web APIs.
- Anthropic.  "Introducing the Model Context Protocol" (2024, online).

---

# Extension: Strict Tool Arguments With Pydantic (Self-Paced)

`StrictBool` accepts only real booleans (`"false"` fails), and `extra="forbid"` rejects undeclared keys and emits `'additionalProperties': False` in the generated JSON Schema:

```python
# P8: an MCP write tool's arguments as a strict Pydantic model
import traceback
from pydantic import BaseModel, ConfigDict, Field, StrictBool, ValidationError

class AppendDailyNoteArgs(BaseModel):
    """Append a line to today's daily note. Writes only when confirm is true."""
    model_config = ConfigDict(extra="forbid")          # unknown keys are an error, not ignored
    text: str = Field(min_length=1, max_length=500)
    confirm: StrictBool = False                        # only a real JSON true counts

for args in ({"text": "Tried the vault server in class.", "confirm": True},
             {"text": "Tried the vault server in class.", "confirm": "false"},
             {"text": "x", "confirm": True, "path": "../../.bashrc"}):
    try:
        a = AppendDailyNoteArgs.model_validate(args)
        print("OK      ", a)
    except ValidationError as e:
        print("REFUSED ", "; ".join(f"{x['loc'][0]}: {x['msg']}" for x in e.errors()))
        traceback.print_exc()

# What a server's tool list would advertise for this tool, generated rather than typed by hand:
print(AppendDailyNoteArgs.model_json_schema())
```

You should see one call accepted and two refused, then the generated schema:

```text
OK       text='Tried the vault server in class.' confirm=True
REFUSED  confirm: Input should be a valid boolean
REFUSED  path: Extra inputs are not permitted
{'additionalProperties': False, 'description': "Append a line to today's daily note. Writes only when confirm is true.", 'properties': {'text': {'maxLength': 500, 'minLength': 1, 'title': 'Text', 'type': 'string'}, 'confirm': {'default': False, 'title': 'Confirm', 'type': 'boolean'}}, 'required': ['text'], 'title': 'AppendDailyNoteArgs', 'type': 'object'}
```
