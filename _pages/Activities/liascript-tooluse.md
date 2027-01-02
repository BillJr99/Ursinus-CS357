<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-tooluse.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Tool Use and Function Calling

In *Hallucinations and Evaluating Agent Outputs*, you matched tool use to the hallucinations it fixes: facts the model should look up rather than recall.  Today you build that tool use.  Our agent from *The Agent Loop* pulled `calc(...)` out of free text with a regular expression, and that worked until it did not.  Today we upgrade to **structured function calling**: the model emits a machine-readable request to run a function, and your program runs it.  We cover why structure beats parsing, how to write a tool schema, native function calling with Ollama, and safety boundaries.

This session connects to the [Local Agent lab](https://www.billmongan.com/Ursinus-CS357/Assignments/LocalAgent); the [Tools and MCP lab](https://www.billmongan.com/Ursinus-CS357/Assignments/ToolsMCP) builds on it and on the MCP session.

---

## Directions and Group Roles

Work in your POGIL team with rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Think each model and question through on your own first, then talk it over with your group.  The Recorder posts your answers to the Class Activity Questions board; the Presenter reports out wherever you disagreed.  After class, respond to the reflective prompt on your own.

---

## Key Concepts

| Term | Plain-English Definition | Example You'll See Today |
|------|--------------------------|--------------------------|
| **Tool (Function)** | A typed, named function that an agent can ask your program to run on its behalf.  The model never runs code itself; it asks your program to run the function and report the result. | `get_today()` returns today's date; `days_until("2026-12-07")` returns the number of days |
| **Tool Schema** | A structured description of a tool: its name, a natural-language description (the only thing the model knows about what the tool does), and a list of typed parameters.  Written in JSON Schema format. | `{"name": "days_until", "description": "Returns days from today to the given ISO date", "parameters": {"target_iso": {"type": "string"}}}` |
| **`tool_calls` Field** | The structured field the model returns, instead of prose, when it decides to use a tool.  It holds the tool name and the argument values as a JSON object, not free text. | `{"function": {"name": "days_until", "arguments": {"target_iso": "2026-12-07"}}}` |
| **Tool Registry** | A dictionary in your code that maps tool names to real Python functions.  Your code uses it to look up and run the function the model asked for.  It is a security boundary. | `REGISTRY = {"get_today": get_today, "days_until": days_until}` |
| **Perceive-Plan-Act Loop** | The cycle an agent runs: receive input (perceive), decide what to do, including which tool to call (plan), run the tool and observe the result (act), then repeat.  Tool calling formalizes the "act" step. | The `agent()` function loops up to `max_steps=4` times through this cycle |
| **Read-Only vs. Irreversible-Write** | A way to classify tools by the consequences of their actions.  Read-only tools (look up a date, search the web) are safe to call without confirmation.  Irreversible-write tools (send an email, delete a file, post to social media) need human approval before they run. | `get_today()` is read-only; a hypothetical `send_email()` is irreversible-write |
| **Context window** | The fixed-size token buffer that holds *everything* the model can see on a given turn: the system prompt, the conversation history, every tool schema, and every tool result.  Nothing outside it exists to the model. | A model with a 128K-token window; see the *Memory and the Small Context Window Principle* activity |
| **Tool-definition token cost** | Each tool's schema (name, description, and parameter spec) occupies tokens in the prompt on *every* turn it is offered, not only when the tool is called.  Ten tools are ten schemas riding along in the context for the whole conversation. | A 5-parameter tool schema might cost ~120 tokens every turn |
| **Tool round-trip** | A single tool use adds tokens to the context *twice*: once for the model's `tool_calls` request, and again for the `tool`-role result your code appends.  Both stay in the history for the rest of the conversation. | A search tool returning 200 tokens of results leaves 200 tokens in context permanently |

---

## Today's Plan

Anything marked self-paced is for outside class, and nothing graded assumes it.

1. Part I, the contract: a schema is an interface
2. Model 1b, the four ways to ask for structure and what each one guarantees
3. Part II, the two-tool agent, built and traced
4. Part III, what a tool call costs in the context window
5. Part IV, exercises and the reflection prompt

---
# Part I: From Parsing to Protocol

## 1.  The Contract

The regex approach from *The Agent Loop* activity breaks on real user input.  Structured function calling fixes it: the model returns a machine-readable JSON request instead of prose, and authority over execution moves into your code.

Regex parsing breaks on real input ("calculate 3 plus 4").  Structured function calling gives a formal protocol: the model returns a JSON object your code executes.  A tool is a typed function with a name, a natural-language description and typed parameters; that description is *the only thing the model knows about what the tool does*.  Ollama accepts a `tools` list and answers with a structured `tool_calls` field:

```
request:  messages + tools=[{name, description, parameters}]
response: message.tool_calls = [{function: {name: "get_weather", arguments: {"city": "Collegeville"}}}]
```

Your program runs the function, appends the result as a `tool` message, and calls the model again.  The model never executes anything; it asks.  Authority lives in your code, and that is where governance attaches.

---

## Model 1: Schema as Interface

Two teams expose the same function with different schemas:

| | Team A | Team B |
|-|--------|--------|
| **Tool name** | `lookup` | `course_lookup` |
| **Description** | "looks stuff up" | "Given an Ursinus course code like CS357, returns the course title, meeting times, and prerequisites from the live catalog." |
| **Parameter name** | `s` | `course_code` |
| **Parameter description** | (none) | "An Ursinus course code in the format DEPT followed by a 3-digit number, e.g., CS357 or MATH375." |
| **Example / In Our Course** | Model sees only: name="lookup", description="looks stuff up" | Model sees: name="course_lookup", description tells it what format to pass and what it will receive back |

### Critical Thinking Questions

1.  For the user question "When does the AI class meet?", which schema gives the model enough signal to (a) choose the tool and (b) construct correct arguments?  Name the failure mode Team A invites.

   > *Hint: Team A's description says nothing about the tool or its argument; the model may guess or skip the call.*

2.  The model passes `course_code="the AI class"`.  Whose bug is this (the model's or the schema's), and what one schema change reduces it?

   > *Hint: The schema should state the format; add an example and a constraint so "the AI class" is visibly invalid.*

---

## Model 1b: Four Ways to Ask for Structure, and What Each One Guarantees

Schema design is only half the question; the other half is what enforces the shape.  "I asked for JSON" and "only JSON can come out" are different promises.

Here is one prompt handled by four mechanisms:

```
PROMPT: "Classify the sentiment of: 'The product broke after one day.'"

Plain text          "The sentiment of this review is clearly negative. The customer
                     is unhappy because the product failed quickly."
                     -> no parse; fragile regex; breaks when phrasing shifts

JSON mode           {"sentiment": "negative", "reasoning": "Product failure"}
                     -> usually works, but prose can still come out on a bad day

Tool / function     tool_calls=[{"name":"classify","args":{"sentiment":"negative"}}]
                     -> structure guaranteed; the values are still the model's guess

Grammar-constrained {"sentiment": "negative"}
                     -> nothing else is samplable; the schema is enforced at decode time
```

| Mode | What actually enforces it | Guarantee | How it fails |
|---|---|---|---|
| **Plain text** | Nothing | None | Unparseable, and the format drifts when you reword the prompt or change model version |
| **JSON mode** | A line in the system prompt | Soft: usually valid JSON | The model ignores the instruction when context is long, when it is uncertain, or when the question triggers a refusal.  Nothing catches this |
| **Function calling** | The API wraps the output in a call schema | The call is structurally valid and argument types match | Wrong tool chosen, required argument omitted, or right type with wrong meaning |
| **Grammar-constrained decoding** | The sampler masks every token that would violate the grammar | Syntactic validity is guaranteed at the token level | Valid format, wrong meaning; very complex grammars can degrade answer quality |

None of the four guarantees correctness; a grammar buys a parse, not a fact.

### Critical Thinking Questions

3.  The two-tool agent in Part II parses the model's output.  Which of these four modes does it use, and which specific line of its code would break first if the model answered in prose one time in fifty?

   > *Hint: Find the expression that reads a field; what happens when it is absent?*

4.  A tool call comes back with `{"days": "seven"}` where your schema declared an integer.  Which of the four guarantees was violated, which one would have caught it, and where in your agent loop should the check live so that the model gets a chance to fix it?

   > *Hint: Rejecting differs from explaining; only one lets the loop recover.*

Ask of any structured output: what is enforcing this?

# Part II: Native Function Calling

## 2.  A Two-Tool Agent

The agent knows today's date and computes a deadline.  `[tool]` lines mark moments where your program, not the model, ran a function.  The code defines `get_today` and `days_until` as JSON Schema, then loops: receive, decide, run a tool or answer, repeat.

---

## Code Cell

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page has no route to.  Copy it into your course container and run it there.

<!-- run: id=cs357-liascript-tooluse-1 viz=agent record -->
```python
import json
import requests
from datetime import date

def get_today():
    return str(date.today())

def days_until(target_iso):
    try:
        d = date.fromisoformat(target_iso)
        return str((d - date.today()).days)
    except Exception as e:
        print(f"[tooluse:days_until] {e}")
        import traceback; traceback.print_exc()
        return "error: bad date"

TOOLS = [
  {"type": "function", "function": {
     "name": "get_today",
     "description": "Returns today's date in ISO format (YYYY-MM-DD). Call this whenever you need to know the current date before computing a duration or deadline.",
     "parameters": {"type": "object", "properties": {}, "required": []}}},
  {"type": "function", "function": {
     "name": "days_until",
     "description": "Returns the number of days from today until the given ISO date. The result is positive if the date is in the future and negative if it has passed.",
     "parameters": {"type": "object",
                    "properties": {"target_iso": {"type": "string",
                                                  "description": "The target date in YYYY-MM-DD format, e.g., 2026-12-07"}},
                    "required": ["target_iso"]}}},
]
REGISTRY = {"get_today": get_today, "days_until": days_until}

def agent(question, max_steps=4):
    msgs = [{"role": "user", "content": question}]
    for _ in range(max_steps):
        try:
            r = requests.post("http://localhost:11434/api/chat", json={
                "model": "qwen2.5:3b", "stream": False, "tools": TOOLS,
                "options": {"temperature": 0.0, "seed": 42},
                "messages": msgs}, timeout=120).json()["message"]
        except Exception as e:
            print(f"[tooluse:agent] {e}")
            import traceback; traceback.print_exc()
            return ""
        msgs.append(r)
        calls = r.get("tool_calls") or []
        if not calls:
            return r["content"]
        for c in calls:
            name = c["function"]["name"]
            args = c["function"]["arguments"] or {}
            result = REGISTRY[name](**args) if name in REGISTRY else "unknown tool"
            print(f"[tool] {name}({args}) -> {result}")
            msgs.append({"role": "tool", "content": result})
    return "step budget exceeded"

print(agent("How many days until Demo Day, December 16, 2026?"))
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-tooluse-1) <!-- code-viz link -->

You should see one `[tool]` line followed by a one-sentence answer that states the number of days.  The `[tool]` line has this shape, with today's count in place of the placeholder:

```text
[tool] days_until({'target_iso': '2026-12-16'}) -> <number of days>
```

It counts days to Demo Day, 2026-12-16 (on 2026-11-16, 30).  The model may call `get_today` first, which adds a second `[tool]` line above this one.

---

## Model 2: Trace the Protocol

The message sequence is the core of a tool-calling agent.  If you can say what each message contains and who wrote it (human, model, or your code), you understand the control flow and where to add governance.  The trace is also your debugging tool: when an agent misbehaves, find the message with the wrong information.

### Critical Thinking Questions

5.  List the exact sequence of messages exchanged for the question above (roles and brief content descriptions).  Which message did our Python code write, rather than a human or the model?

   > *Hint: The sequence is: (1) user message with the question, (2) model response with a tool_call request, (3) ??? written by Python code, (4) model response with the final answer.  What does message 3 contain?  Look at the line `msgs.append({"role": "tool", "content": result})`; who wrote that line of the conversation?*

6.  The registry lookup `REGISTRY[name]` is a security boundary.  What does it prevent that a Python `eval` of the model's text output would not?

   > *Hint: If the model could request execution of arbitrary Python code strings (like `eval("import os; os.system('rm -rf /')")`), what would happen?  The registry only allows functions that you explicitly added to it.  What is the maximum damage a malicious or confused model can do through the registry?*

7.  Add (on paper) a `send_email(to, body)` tool.  Which single line of today's code would you wrap with a human-confirmation gate, and why there rather than in the prompt?

   > *Hint: Find the line `result = REGISTRY[name](**args)`.  Where would a confirmation dialog fit?  Why is code more reliable than adding "always ask before sending email" to the prompt?*

> **Common Misconception:** Many beginners assume the language model "executes" the tool itself.  It does not.  The model only *describes* which function it wants called, in structured JSON.  Your program reads that, looks up the function in the registry, calls it, and sends the result back.  The model never has direct access to your file system or network; your code mediates all of it, and that is where governance lives.

In native function calling, the component that actually executes the function is:

[( )] The language model, inside its forward pass
[( )] The Ollama server, automatically
[(X)] Your program, after reading the model's structured request
[( )] The vector database

> **From this loop to a framework.**  Every line of `agent()` is something a framework would do for you: keep `msgs`, send `TOOLS`, look up `REGISTRY[name]`, append the `tool` message, stop after `max_steps`.  Write it by hand first, so you know what you are handing over.  Then read *Pydantic AI From the Loop Up* (https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time), which runs this task in Pydantic AI and lists what stays your job: the permission check, approval before a write, and checking the answer.

---

## 2b.  The Same Tools, Served Through OpenWebUI

**OpenWebUI** can sit in front with an OpenAI-compatible endpoint on port `3000`.  Same `TOOLS`; only the URL, a bearer key and the response shape change (reply under `choices[0].message`, `arguments` as a JSON string).  Tool-capable models fill `tool_calls`; others answer in prose and need week-1 parsing.  Use `qwen2.5:3b` for tool calling; `llama3.2` sometimes writes a call as text.

---

## Code Cell

> **Runs on your machine, not here.**  This cell talks to the OpenWebUI server on your own laptop at `localhost:3000`, which a web page has no route to.  Copy it into your course container and run it there.

```python
import os, json, requests
from datetime import date

# get_today / days_until / TOOLS / REGISTRY are reused unchanged from the cell above.

OPENWEBUI_URL = os.environ.get("OPENWEBUI_URL", "http://localhost:3000")
API_KEY       = os.environ.get("OPENWEBUI_API_KEY", "sk-...")

def agent_openwebui(question, max_steps=4):
    msgs = [{"role": "user", "content": question}]
    for _ in range(max_steps):
        r = requests.post(
            f"{OPENWEBUI_URL}/api/chat/completions",              # OpenAI-compatible path
            headers={"Authorization": f"Bearer {API_KEY}"},
            json={"model": "llama3.2", "messages": msgs,
                  "tools": TOOLS, "temperature": 0.0},            # SAME schema as Ollama
            timeout=120,
        ).json()
        m = r["choices"][0]["message"]                            # OpenAI nests under choices
        msgs.append(m)
        calls = m.get("tool_calls") or []
        if not calls:
            return m["content"]
        for c in calls:
            name = c["function"]["name"]
            args = c["function"]["arguments"]
            if isinstance(args, str):                             # OpenAI returns args as JSON text
                args = json.loads(args or "{}")
            result = REGISTRY[name](**args) if name in REGISTRY else "unknown tool"
            print(f"[tool] {name}({args}) -> {result}")
            # OpenAI-style tool result must reference the call it answers:
            msgs.append({"role": "tool", "tool_call_id": c.get("id", name), "content": result})
    return "step budget exceeded"

print(agent_openwebui("How many days until Demo Day, December 16, 2026?"))
```

The point is portability: one schema drives Ollama, OpenWebUI and any OpenAI-compatible server; only the transport changes.

---

# Part III: What a Tool Call Costs in the Context Window

The system prompt, history, every tool schema and every tool result share one fixed context window.  Schemas are standing furniture: they ride along every turn, called or not.  MCP changes where schemas come from, not where they land.

## Model 3: The Token Ledger of a Tool Call

Return to the message sequence from Model 2 and attach an approximate token cost to each piece.  Exact counts depend on the tokenizer, so these numbers are illustrative, but the *structure* is exact.  Suppose the agent is offered two tools and answers "How many days until the final exam?"

| # | What enters the context | Author | Approx. tokens | Stays in context after? |
|---|---|---|---|---|
| 0 | System prompt | You (setup) | ~150 | Yes, every turn |
| 0 | **Schema for `get_today`** | You (setup) | ~60 | **Yes, every turn, called or not** |
| 0 | **Schema for `days_until`** | You (setup) | ~90 | **Yes, every turn, called or not** |
| 1 | User question | Human | ~12 | Yes |
| 2 | Model's `tool_calls` request | Model | ~25 | Yes |
| 3 | `tool`-role result your code appends | **Your code** | ~15 | Yes |
| 4 | Model's next `tool_calls` (chained) | Model | ~30 | Yes |
| 5 | Second `tool`-role result | Your code | ~10 | Yes |
| 6 | Final natural-language answer | Model | ~20 | Yes |

Schemas cost tokens every turn, used or not.  Each tool use is a round-trip: request and result both stay in the resent history, so a 200-token result costs 200 tokens on every later turn.

### Critical Thinking Questions

8.  An agent is offered 15 tools, each with a schema costing about 80 tokens, but a typical conversation only ever uses 2 of them.  How many tokens per turn go to tool schemas, and how many of those go to tools that are never called in this conversation?

   > *Hint: $15 \times 80$ tokens ride every turn; only 2 tools are used.*

9.  A research tool returns 500 tokens of retrieved text.  The agent then has a 10-turn conversation.  Roughly how many token-turns does that one result consume, and why is that different from the cost of the *request* that triggered it?

   > *Hint: Multiply the result size by the remaining turns; the result lingers, not the request.*

You offer an agent 12 tools but a given conversation only calls 1 of them.  What is the token cost of the other 11 tool schemas?

[( )] Zero; schemas only cost tokens when their tool is actually called
[( )] They cost tokens once, on the first turn only
[(X)] They cost tokens on every turn of the conversation, because all offered schemas sit in the prompt whether or not they are called
[( )] They are stored on the server and never count against the context window

## Model 4: Fewer Tools, Cleaner Context, and Subagents

Offer the fewest well-described tools: a crowded menu also degrades selection.  Push overflow work to a **subagent** in its own context, which returns only the answer, so schemas and scratch work never enter the main history.

### Critical Thinking Questions

10.  You have built 30 tools across a semester.  A new task needs 3 of them.  Give two distinct reasons (one about tokens, one about accuracy) why you should offer only those 3 rather than all 30.

   > *Hint: Standing schema cost, and a crowded menu's effect on selection.*

11.  A subagent runs a 12-tool research sub-task and returns a 3-sentence summary to the main agent.  What does the main agent's context *avoid* carrying, compared to doing the research inline itself?

   > *Hint: Inline, schemas and raw results stay in history; a subagent returns only the answer.*

Why does offering an agent *fewer, well-chosen* tools tend to improve tool-selection accuracy?

[( )] Fewer tools make each schema description longer automatically
[(X)] A shorter, less redundant menu gives the model fewer wrong or near-duplicate options to confuse, so it more reliably picks and fills the right one
[( )] The model can only read the first tool in any list
[( )] Fewer tools disable the context window limit

> **Common Misconception:** Giving every tool is not free: each schema costs tokens every turn and adds a wrong choice.  Offer the minimum and push overflow to subagents.

---

# Part IV: Synthesis and Practice

You build a third tool, `course_lookup`, and watch the model choose from descriptions alone.

## Hands-On: Build and Call a Tool

The full build is practice for after class: [Local Agent From Scratch](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch) and [Pydantic AI From the Loop Up](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time).

## 3.  Exercises

1.  *Third tool.*  Implement `course_lookup(course_code)` backed by a small dictionary of five courses, and show a question that chains it with `days_until`.

   - *What to do:* Add `COURSES = {"CS357": {"title": "Foundations of AI", "meets": "MWF 10am", "prereqs": "CS174", "final": "2026-12-16"}, ...}` and `def course_lookup(course_code): return str(COURSES.get(course_code, "Course not found"))`.  Add it to TOOLS and REGISTRY, then ask "How many days until the final exam for the AI course?" so the agent must look up the date first.
   - *You've succeeded when:* The agent calls both tools in order without being told, and the `[tool]` trace shows the chain.

2.  *Read-write taxonomy.*  Classify ten plausible tools as read-only, reversible-write, or irreversible-write, and propose a default policy for each class.  Keep this taxonomy: it becomes part of your project governance document.

   - *What to do:* Choose 10 tools from this list (or your own): web search, calendar read, calendar write, file read, file delete, grade lookup, post to social media, send email, order pizza, book a flight.  Classify each by the worst-case consequence of an unintended call.
   - *Starter hint:* Read-only changes nothing; reversible-write can be undone; irreversible-write cannot. Name the confirmer and log per class.
   - *You've succeeded when:* Your table has class and policy, and you can defend the strongest governance for irreversible-write.

---

## Reflection Prompt

*Personal:* Recall an instruction carried out too literally.  What would "ask a clarifying question first" look like, and when must it fire?

*Technical:* For `send_email(to, body)`, list three code-level safeguards and the attack each prevents.

*Societal:* Agents act at machine speed.  Name one domain where that helps and one where it risks harm, and who should set the speed rules.

---

## -> Coming Up Next

Your agents can now call tools reliably.  The wobble in *Why Different Answers Every Time?* (https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature) makes a tool call risky: a schema the model fills in differently on each run is one your parser must survive, which is why we pinned the temperature.  Next session, *MCP: Connecting Agents to Tools and Your Obsidian Vault* lets an agent discover tools.  The schemas you wrote feed the Tools and MCP lab.

## 4.  Further Reading

- Ollama tool-calling docs: https://github.com/ollama/ollama/blob/main/docs/api.md
- Schick et al. "Toolformer" (NeurIPS 2023); Mialon et al. "Augmented Language Models" (TMLR 2023).
- [Monte Carlo retirement notebook](https://www.billmongan.com/Ursinus-CS357/files/notebooks/MonteCarloRetirement.ipynb): a complete tool-calling case study.

---

| Term | Plain-English Definition |
|:-----|:------------------------|
| **Model (Pydantic)** | A Python class, written with type annotations, that describes the shape a piece of data must have.  Unrelated to a language model; the word is shared by accident. |
| **Validation** | Checking data against a model.  Valid data comes back as a typed object; invalid data raises `ValidationError`. |
| **JSON Schema** | A standard JSON description of a data shape; Pydantic generates it from a model. |
| **Structured output** | Asking for a reply in a fixed shape, described in the prompt or constrained by the server. |
| **Semantic validity** | Whether valid data is also *correct*; a schema can require a date, not the right date. |

The self-paced Pydantic extension (a model for each tool's arguments, validation before dispatch, a generated tool list, and structured output) is already built step by step in [Pydantic AI From the Loop Up](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time): `Deadline` as a model, `Field` for its description, and an output validator with `NativeOutput`.
