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

In *The Agent Loop* our agent found tool calls with string patterns like `calc(3+4)`.  That works in a demo and fails in the real world: users write "calculate 3 plus 4" or "what is 3+4?", and the regex matches nothing.  Worse, a model asked to call a tool in free text might write "I will now call the calculator with the arguments 3 and 4": grammatical and useless to a regex.  Structured function calling gives a formal protocol: the model returns a JSON object your code can execute reliably, the difference between telling a colleague "please send the email" and a computer sending a formatted API request.

A tool is a typed function the model may ask for.  You describe each tool with a schema: a name, a natural-language description, and typed parameters.  The description is not documentation for humans; it is *the only thing the model knows about what the tool does*, so writing it clearly is prompt engineering.  Ollama accepts a `tools` list.  When the model chooses a tool, the API returns a structured `tool_calls` field instead of prose:

```
request:  messages + tools=[{name, description, parameters}]
response: message.tool_calls = [{function: {name: "get_weather", arguments: {"city": "Collegeville"}}}]
```

Your program runs the function, appends the result as a `tool` role message, and calls the model again.  That is the perceive-plan-act loop with the parsing risk removed.  The model never executes anything; it only *asks*.  Authority lives in your code, and that is where governance will attach.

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

   > *Hint: The model must decide: should I use `lookup`?  What do I pass to it?  Team A's description says nothing about what the tool does or what it expects.  The model might guess, pass the wrong thing, or not call the tool at all.  For Team B: the description says "course code like CS357"; does the user's question contain a course code?*

2.  The model passes `course_code="the AI class"`.  Whose bug is this (the model's or the schema's), and what one schema change reduces it?

   > *Hint: The model is trying to be helpful by passing what the user said.  But the schema's parameter description should have told the model what *format* is expected.  Adding an example ("e.g., CS357 or BIO110") and a constraint ("must be a valid department abbreviation followed by a 3-digit number") gives the model the signal it needs to recognize that "the AI class" is not a valid argument.*

---

## Model 1b: Four Ways to Ask for Structure, and What Each One Guarantees

Model 1 treated the schema as an interface.  Before you trust one, you need to know what enforces it.  "I asked for JSON" and "JSON is the only thing that can come out" are different promises, and only one of them survives a bad day.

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

Notice the column that does not exist: none of the four guarantees that the answer is *correct*.  A grammar constraint buys you a parse, not a fact.

### Critical Thinking Questions

3.  The two-tool agent in Part II parses the model's output.  Which of these four modes does it use, and which specific line of its code would break first if the model answered in prose one time in fifty?

   > *Hint: Look at where the code reaches into the response for a field.  What happens to that expression when the field is not there?*

4.  A tool call comes back with `{"days": "seven"}` where your schema declared an integer.  Which of the four guarantees was violated, which one would have caught it, and where in your agent loop should the check live so that the model gets a chance to fix it?

   > *Hint: There is a difference between rejecting the call and telling the model why you rejected it.  Only one of those lets the loop recover.*

The sections below go further, into schema design and a full validation pipeline.  What you need today is the habit of asking, of any structured output, "what is enforcing this?"

# Part II: Native Function Calling

## 2.  A Two-Tool Agent

In this part you run a working two-tool agent.  It knows today's date and can compute a deadline.  Watch the `[tool]` lines: each marks a moment where your program, not the model, ran a function and handed the result back.

The code below defines two tools, `get_today` and `days_until`, in JSON Schema format, then runs a perceive-plan-act loop: receive input, decide, run a tool or answer, repeat.  The loop calls whichever tool the model requests.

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

The agent above talks straight to Ollama on port `11434`.  In many setups, **OpenWebUI** sits in front with an OpenAI-compatible endpoint on port `3000`.  The protocol is identical; the same `TOOLS` list travels in the request.  Three things change: the URL, an `Authorization: Bearer` key, and the response shape.  OpenAI-style responses nest the reply under `choices[0].message`, and `arguments` arrives as a JSON string you must `json.loads`.

Whether native tool calling works depends on the model.  A tool-capable model (`llama3.1`/`llama3.2`, `qwen2.5`, `mistral-nemo`) fills in `tool_calls`; a model without tool training answers in prose, and you fall back to the week-1 parsing.

> **Which model for tool calling?**  `qwen2.5:3b` (about 1.9 GB) is the course's recommended model for tool calling.  It is the size of `llama3.2` and calls tools more reliably: `llama3.2` sometimes wrote a tool call as plain text or ignored a result.  The agent above uses `qwen2.5:3b`; `llama3.2` remains for plain chat.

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

The point is *portability*: you describe a function once as a schema, and the same description drives tool use against Ollama, OpenWebUI, and any other OpenAI-compatible server.  Your tools and executor loop do not change; only the transport does.

---

# Part III: What a Tool Call Costs in the Context Window

Part II traced the *messages* in a tool call.  This part traces the *tokens*.  Everything the model can see shares one fixed-size buffer, the context window (see *Memory and the Small Context Window Principle*): the system prompt, the history, every tool schema, and every tool result.  Tools are not free riders in that buffer.  Knowing their token cost separates an agent that stays fast and accurate from one that slows down and picks the wrong tool.  MCP, next session, changes where schemas come from, not where they land: every tool a server advertises is one more schema.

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

Two facts fall out of this ledger.  First, the two schemas cost about 150 tokens on every turn, used or not; they are standing furniture, like the system prompt.  Offer twenty tools and you carry twenty schemas in every request.  Second, each tool use is a **round-trip**: the request and the result both stay in the history.  A tool that returns 200 tokens of results costs 200 tokens on every later turn, because the whole history is re-sent.  This is the same accounting as the "Bloated Agent" ledger in *Memory and the Small Context Window Principle*.

### Critical Thinking Questions

8.  An agent is offered 15 tools, each with a schema costing about 80 tokens, but a typical conversation only ever uses 2 of them.  How many tokens per turn go to tool schemas, and how many of those go to tools that are never called in this conversation?

   > *Hint: Every offered schema rides along every turn regardless of use. $15 \times 80$ is the standing cost; only 2 tools are used, so how many schemas' worth is pure overhead here?*

9.  A research tool returns 500 tokens of retrieved text.  The agent then has a 10-turn conversation.  Roughly how many token-turns does that one result consume, and why is that different from the cost of the *request* that triggered it?

   > *Hint: A result appended to history is re-sent on every later turn.  Multiply the result size by the remaining turns.  The request is small; the result is the heavy part that lingers.*

You offer an agent 12 tools but a given conversation only calls 1 of them.  What is the token cost of the other 11 tool schemas?

[( )] Zero; schemas only cost tokens when their tool is actually called
[( )] They cost tokens once, on the first turn only
[(X)] They cost tokens on every turn of the conversation, because all offered schemas sit in the prompt whether or not they are called
[( )] They are stored on the server and never count against the context window

## Model 4: Fewer Tools, Cleaner Context, and Subagents

Two practices follow from the ledger.

Limit the tools you offer.  Beyond the token cost, a long tool list *degrades tool selection*: the more near-duplicate options crowd the list, the more often the model picks wrong or fills arguments poorly.  Offer the smallest set of well-described tools the task needs.

Use subagents to keep each context focused.  When a task needs many tools or produces large intermediate results, hand a narrow sub-task to a **subagent** that runs in its *own* context window with only the tools and brief it needs, and returns only the answer.  The main context never accumulates the sub-task's schemas and scratch work.  This is the small-context-window principle (*Memory and the Small Context Window Principle*), subagents with isolated context (*Agent Frameworks*), and orchestration where each stage sees only what it needs (*Orchestration and Multi-Agent Patterns*).  The ledger above is *why* those patterns work.

### Critical Thinking Questions

10.  You have built 30 tools across a semester.  A new task needs 3 of them.  Give two distinct reasons (one about tokens, one about accuracy) why you should offer only those 3 rather than all 30.

   > *Hint: One reason is the standing schema cost from Model 3.  The other is what a crowded menu does to the model's chance of selecting the right tool and filling its arguments correctly.*

11.  A subagent runs a 12-tool research sub-task and returns a 3-sentence summary to the main agent.  What does the main agent's context *avoid* carrying, compared to doing the research inline itself?

   > *Hint: Think about what stays in history when you do the work inline: the schemas, every tool request, every raw result.  What comes back from the subagent instead?*

Why does offering an agent *fewer, well-chosen* tools tend to improve tool-selection accuracy?

[( )] Fewer tools make each schema description longer automatically
[(X)] A shorter, less redundant menu gives the model fewer wrong or near-duplicate options to confuse, so it more reliably picks and fills the right one
[( )] The model can only read the first tool in any list
[( )] Fewer tools disable the context window limit

> **Common Misconception:** It feels safe to give an agent *every* tool it might need.  It is not free.  Every tool is a schema in the context on every turn (raising cost and latency) *and* one more option the model can pick by mistake.  Offer the minimal tool set and push overflow work into subagents, not a giant toolbox and a bloated prompt.

---

# Part IV: Synthesis and Practice

With the protocol understood, this section has you build three tools (`get_today`, `days_until`, and `course_lookup`) and watch how the model chooses from the description field alone.

## Hands-On: Build and Call a Tool

The full build (three tool definitions, the executor, and the agent loop) is practice for after class; see [Local Agent From Scratch](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch) and [Pydantic AI From the Loop Up](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time).  Today's session covers the *protocol* and its costs.

## 3.  Exercises

1.  *Third tool.*  Implement `course_lookup(course_code)` backed by a small dictionary of five courses, and show a question that chains it with `days_until`.

   - *What to do:* Add `COURSES = {"CS357": {"title": "Foundations of AI", "meets": "MWF 10am", "prereqs": "CS174", "final": "2026-12-16"}, ...}` and `def course_lookup(course_code): return str(COURSES.get(course_code, "Course not found"))`.  Add it to TOOLS and REGISTRY, then ask "How many days until the final exam for the AI course?" so the agent must look up the date first.
   - *You've succeeded when:* The agent calls both tools in order without being told, and the `[tool]` trace shows the chain.

2.  *Read-write taxonomy.*  Classify ten plausible tools as read-only, reversible-write, or irreversible-write, and propose a default policy for each class.  Keep this taxonomy: it becomes part of your project governance document.

   - *What to do:* Choose 10 tools from this list (or your own): web search, calendar read, calendar write, file read, file delete, grade lookup, post to social media, send email, order pizza, book a flight.  Classify each by the worst-case consequence of an unintended call.
   - *Starter hint:* Read-only: no state change.  Reversible-write: can be undone.  Irreversible-write: cannot (a sent email, a deleted account, a public post).  Say who must confirm each class and what log to keep.
   - *You've succeeded when:* You have a table of 10 tools with class and policy, and can explain why irreversible-write needs the strongest governance.

---

## Reflection Prompt

*Personal:* With tools, an agent's words become actions.  Recall an instruction that was carried out too literally and produced an unintended result.  What would "ask a clarifying question first" look like as an agent design feature, and when should it be required?

*Technical:* The registry is a security boundary, but not the only one.  For a `send_email(to, body)` tool, list three code-level safeguards (not prompt-level) and the attack or mistake each prevents.

*Societal:* Tool-calling agents act at machine speed: thousands of emails, purchases, or file changes in seconds.  Name one domain (medicine, law, finance, education) where this speed helps and one where it is a serious risk.  What body should set the rules for how fast agents may act?

---

## -> Coming Up Next

Your agents can now call tools reliably.  The wobble in *Why Different Answers Every Time?* (https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature) makes a tool call risky: a schema the model fills in differently on each run is one your parser must survive, which is why we pinned the temperature.  Next session, *MCP: Connecting Agents to Tools and Your Obsidian Vault* lets an agent discover tools.  The schemas you wrote feed the Tools and MCP lab.

When you are ready to stop writing the loop yourself:

1. *Pydantic AI From the Loop Up* (https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time): the same two tools in a framework, then permissions, approval, memory, skills, and a real MCP server.
2. Part V of *Agent Frameworks* (https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentFrameworks), which prints the context window each framework feature produces.

The Pydantic extension below is core Pydantic; Pydantic AI uses the same validation for every tool argument.

---

## 4.  Further Reading

- Ollama tool-calling documentation: https://github.com/ollama/ollama/blob/main/docs/api.md
- Schick et al. "Toolformer: Language Models Can Teach Themselves to Use Tools."  *NeurIPS* (2023).
- Mialon et al. "Augmented Language Models: A Survey."  *TMLR* (2023).
- [Monte Carlo retirement simulation notebook](https://www.billmongan.com/Ursinus-CS357/files/notebooks/MonteCarloRetirement.ipynb), a complete tool-calling case study: the simulation is a schema-described tool, and an agent chooses its parameters, invokes it, and reads the chart.  It runs as-is with offline sample responses.

---

# Extension: Checking Tool Calls With Pydantic (self-paced)

A model hands your program text.  Your program needs data: a date it can subtract, a tool name it can look up, a boolean it can trust.  Pydantic is a small library that turns one into the other or refuses, and this extension uses it to put a check at the two places this activity's tools meet the model: the arguments of a tool call, and the shape of a structured reply.  Each cell adds one idea, and every cell runs without a model, because each one replaces the model with a few written-out replies; the cells marked "Runs on your machine" make the same calls against Ollama.  Run `pip install pydantic` once in your course container first.

## Key Concepts: Pydantic

| Term | Plain-English Definition | Where You'll Meet It |
|:-----|:------------------------|:------------------------|
| **Model (Pydantic)** | A Python class, written with type annotations, that describes the shape a piece of data must have.  It is unrelated to a language model; the word is shared by accident | Every cell: `class DaysUntilArgs(BaseModel)` |
| **Validation** | Checking data against a model.  Valid data comes back as a typed Python object; invalid data raises `ValidationError`, which says which field failed and why | `model_validate` in Part I |
| **JSON Schema** | A standard JSON description of a data shape.  Tool schemas and Ollama's `format` field both use it, and Pydantic generates it from a model | `model_json_schema()` in Parts I and II |
| **Structured output** | Asking the model for a reply in a fixed shape, either by describing the shape in the prompt or by sending the schema so the server constrains what the model can produce | Part II |
| **Semantic validity** | Whether valid data is also *correct*.  A schema can require a date; it cannot require the right date | Parts IV and VI |


## 1.  From a Hand-Written Schema to a Model

Earlier in this activity you wrote each tool's schema by hand: a name, a description, and a JSON description of its parameters.  A Pydantic model is the same information written once, as a class, so that the schema and the check come from one place.

## Code Cell: The Schema

```python
# P1: one tool's arguments, written as a Pydantic model
from datetime import date
from pydantic import BaseModel, Field

class DaysUntilArgs(BaseModel):
    """Arguments for days_until: the number of days from today until the given ISO date."""
    target_iso: date = Field(description="The target date in YYYY-MM-DD format")

print(DaysUntilArgs.model_json_schema())
```

You should see one dictionary, the JSON Schema for the class:

```text
{'description': 'Arguments for days_until: the number of days from today until the given ISO date.', 'properties': {'target_iso': {'description': 'The target date in YYYY-MM-DD format', 'format': 'date', 'title': 'Target Iso', 'type': 'string'}}, 'required': ['target_iso'], 'title': 'DaysUntilArgs', 'type': 'object'}
```

Read the cell one line at a time.  `class DaysUntilArgs(BaseModel)` declares a shape.  `target_iso: date` says the one field must be a date, not merely a string.  `Field(description=...)` is the sentence the model will read when it decides how to fill the field, so it is part of the prompt.  `model_json_schema()` turns the class into the schema you used to type by hand.  Find `'required': ['target_iso']` and `'format': 'date'` in the output: both came from the one annotation line.

## Code Cell: The Check

The same class now checks a call.  The first argument is what a well-behaved model sends; the second is a string that is not a date, the kind of thing a model passes when it copies the user's words instead of converting them.

```python
# P2: validate what the model asked for, before anything runs
import traceback
from datetime import date, timedelta
from pydantic import BaseModel, Field, ValidationError

class DaysUntilArgs(BaseModel):
    """Arguments for days_until: the number of days from today until the given ISO date."""
    target_iso: date = Field(description="The target date in YYYY-MM-DD format")

good = {"target_iso": (date.today() + timedelta(days=62)).isoformat()}   # what a well-behaved model sends
bad = {"target_iso": "the last day of classes"}                          # a string, but not a date

for args in (good, bad):
    try:
        parsed = DaysUntilArgs.model_validate(args)
        print("OK  ", type(parsed.target_iso).__name__, (parsed.target_iso - date.today()).days, "days away")
    except ValidationError as e:
        print(f"[pydantic_tut:p2] {e}")
        traceback.print_exc()
```

You should see one success and one refusal (the traceback that follows on stderr names files on your own machine):

```text
OK   date 62 days away
[pydantic_tut:p2] 1 validation error for DaysUntilArgs
target_iso
  Input should be a valid date or datetime, invalid character in year [type=date_from_datetime_parsing, input_value='the last day of classes', input_type=str]
    For further information visit https://errors.pydantic.dev/2.13/v/date_from_datetime_parsing
```

`model_validate` does two jobs at once.  The good call comes back as a real `date`, which is why the next line can subtract today from it.  The bad call never reaches any function; the error names the field, the rule, and the value that broke it.

### Questions to Work Through

1.  The model passed `"the last day of classes"` for `target_iso`.  Whose bug is that: the model's, the description's, or the validator's?

    *Hint:* The model was trying to help by passing what the user said.  The description is the only thing that tells it the format, and the validator is the backstop when the description fails.  Which of the three can you change without retraining anything?

2.  Remove `: date` from `target_iso` (leave `str`) and run the check again.  What passes now that did not before, and where would the failure show up instead?

---

## 2.  The Registry Runs Only Checked Calls

The tool registry from Part II maps a tool name to a function, and it is a security boundary: a name that is not in it cannot run.  Here each entry also carries the argument model, the tool list the model sees is generated from those models, and every call is validated before its function runs.  The three calls are written out by hand in the shape Ollama returns them, so the cell needs no model.

## Code Cell: A Validated Registry

```python
# P3: a two-tool registry in which every call is validated before it runs
import json
import traceback
from datetime import date, timedelta
from pydantic import BaseModel, Field, ValidationError

class GetTodayArgs(BaseModel):
    """Returns today's date in ISO format (YYYY-MM-DD). Call this whenever you need to know the current date before computing a duration or deadline."""

class DaysUntilArgs(BaseModel):
    """Returns the number of days from today until the given ISO date. The result is positive if the date is in the future and negative if it has passed."""
    target_iso: date = Field(description="The target date in YYYY-MM-DD format")

def get_today(args: GetTodayArgs) -> str:
    return date.today().isoformat()

def days_until(args: DaysUntilArgs) -> str:
    return str((args.target_iso - date.today()).days)

# name -> (argument model, function).  The registry is still the security boundary.
REGISTRY = {"get_today": (GetTodayArgs, get_today),
            "days_until": (DaysUntilArgs, days_until)}

# The TOOLS list the model sees is GENERATED from the models, not typed by hand.
TOOLS = [{"type": "function",
          "function": {"name": name,
                       "description": model.__doc__,
                       "parameters": model.model_json_schema()}}
         for name, (model, _) in REGISTRY.items()]

def run_tool_call(call):
    """Validate one tool call, run it, and return the text for the tool-role message."""
    name = call["function"]["name"]
    if name not in REGISTRY:
        return f"error: unknown tool {name!r}"
    model, fn = REGISTRY[name]
    try:
        args = model.model_validate(call["function"]["arguments"] or {})
    except ValidationError as e:
        print(f"[pydantic_tut:p3] {e}")
        traceback.print_exc()
        # The error goes BACK to the model as the observation, so the loop can recover.
        return f"error: invalid arguments for {name}: {e.errors()[0]['msg']}. Send target_iso as YYYY-MM-DD."
    return fn(args)

print(json.dumps(TOOLS[1], indent=2))

# Three tool calls in the shape Ollama returns them (written by hand here: no model needed).
in_62_days = (date.today() + timedelta(days=62)).isoformat()
calls = [
    {"function": {"name": "days_until", "arguments": {"target_iso": in_62_days}}},
    {"function": {"name": "days_until", "arguments": {"days": "seven"}}},
    {"function": {"name": "send_email", "arguments": {"to": "everyone"}}},
]
for c in calls:
    print("->", run_tool_call(c))
```

You should see the generated schema for `days_until`, then one result per call:

```text
{
  "type": "function",
  "function": {
    "name": "days_until",
    "description": "Returns the number of days from today until the given ISO date. The result is positive if the date is in the future and negative if it has passed.",
    "parameters": {
      "description": "Returns the number of days from today until the given ISO date. The result is positive if the date is in the future and negative if it has passed.",
      "properties": {
        "target_iso": {
          "description": "The target date in YYYY-MM-DD format",
          "format": "date",
          "title": "Target Iso",
          "type": "string"
        }
      },
      "required": [
        "target_iso"
      ],
      "title": "DaysUntilArgs",
      "type": "object"
    }
  }
}
-> 62
[pydantic_tut:p3] 1 validation error for DaysUntilArgs
target_iso
  Field required [type=missing, input_value={'days': 'seven'}, input_type=dict]
    For further information visit https://errors.pydantic.dev/2.13/v/missing
-> error: invalid arguments for days_until: Field required. Send target_iso as YYYY-MM-DD.
-> error: unknown tool 'send_email'
```

Three calls, three outcomes.  The first runs and returns 62.  The second sends `days` instead of `target_iso` and is refused, and the line `return f"error: invalid arguments ..."` sends that refusal *back to the model* as the tool's result, which is what lets an agent loop recover on its next turn.  The third names a tool that was never registered, so it cannot run at all.  Rejecting a call and telling the model why are different things; only the second lets the loop continue.

> **Runs on your machine, not here.**  This version is this activity's `agent()` with one line changed: `REGISTRY[name](**args)` becomes `run_tool_call(c)`.  It sends real requests to the Ollama server on your own laptop at `localhost:11434`, which a web page has no route to, so it is not run here and no output is shown.  Run it in your course container and read the `[tool]` lines it prints.

```python
# P3 on your machine: the tool use deck's agent() with validated dispatch (needs Ollama on localhost:11434)
import traceback
import requests
from datetime import date
from pydantic import BaseModel, Field, ValidationError

class GetTodayArgs(BaseModel):
    """Returns today's date in ISO format (YYYY-MM-DD). Call this whenever you need to know the current date before computing a duration or deadline."""

class DaysUntilArgs(BaseModel):
    """Returns the number of days from today until the given ISO date. The result is positive if the date is in the future and negative if it has passed."""
    target_iso: date = Field(description="The target date in YYYY-MM-DD format")

def get_today(args: GetTodayArgs) -> str:
    return date.today().isoformat()

def days_until(args: DaysUntilArgs) -> str:
    return str((args.target_iso - date.today()).days)

REGISTRY = {"get_today": (GetTodayArgs, get_today),
            "days_until": (DaysUntilArgs, days_until)}
TOOLS = [{"type": "function",
          "function": {"name": name, "description": model.__doc__,
                       "parameters": model.model_json_schema()}}
         for name, (model, _) in REGISTRY.items()]

def run_tool_call(call):
    """Validate one tool call, run it, and return the text for the tool-role message."""
    name = call["function"]["name"]
    if name not in REGISTRY:
        return f"error: unknown tool {name!r}"
    model, fn = REGISTRY[name]
    try:
        args = model.model_validate(call["function"]["arguments"] or {})
    except ValidationError as e:
        print(f"[pydantic_tut:p3real] {e}")
        traceback.print_exc()
        return f"error: invalid arguments for {name}: {e.errors()[0]['msg']}. Send target_iso as YYYY-MM-DD."
    return fn(args)

def agent(question, max_steps=4):
    msgs = [{"role": "user", "content": question}]
    for _ in range(max_steps):
        try:
            r = requests.post("http://localhost:11434/api/chat", json={
                "model": "qwen2.5:3b", "stream": False, "tools": TOOLS,
                "options": {"temperature": 0.0, "seed": 42},
                "messages": msgs}, timeout=120).json()["message"]
        except Exception as e:
            print(f"[pydantic_tut:p3real] {e}")
            traceback.print_exc()
            return ""
        msgs.append(r)
        calls = r.get("tool_calls") or []
        if not calls:
            return r["content"]
        for c in calls:
            result = run_tool_call(c)                 # was: REGISTRY[name](**args)
            print(f"[tool] {c['function']['name']}({c['function']['arguments']}) -> {result}")
            msgs.append({"role": "tool", "content": result})
    return "step budget exceeded"

if __name__ == "__main__":
    print(agent("How many days until Demo Day, December 16, 2026?"))
```

## 3.  Structured Output: The Schema Goes Out, the Check Comes Back

A tool call is one kind of structured reply.  Any reply can be structured: you can ask the model to answer in a fixed shape.  Asking in the prompt ("answer in JSON") only encourages the shape.  Sending the schema in Ollama's `format` field lets the server constrain which tokens the model may produce, so the reply fits the schema.  Either way, the same model checks the reply on the way back.

## Code Cell: Prompt Only, Then `format`

The stand-in server below returns the two replies you would typically get: a friendly sentence before the JSON when you only asked, and bare JSON when you sent the schema.

```python
# P4: structured output.  The schema goes TO the model; the reply comes BACK through the same model.
import traceback
from typing import Literal
from pydantic import BaseModel, Field, ValidationError

class Sentiment(BaseModel):
    sentiment: Literal["positive", "neutral", "negative"]
    confidence: float = Field(ge=0.0, le=1.0)

schema = Sentiment.model_json_schema()      # this dict is what goes in the "format" field

def fake_ollama_chat(body):
    """A stand-in for POST /api/chat that returns two canned replies in Ollama's shape."""
    if "format" in body:   # constrained: the server only lets schema-valid JSON out
        content = '{"sentiment": "negative", "confidence": 0.93}'
    else:                  # unconstrained: "please answer in JSON"
        content = 'Sure! Here is the JSON:\n{"sentiment": "negative", "confidence": 0.93}'
    return {"message": {"role": "assistant", "content": content}}

prompt = "Classify the sentiment of: 'The product broke after one day.'"
requests_to_try = [
    ("prompt only  ", {"model": "llama3.2", "messages": [{"role": "user", "content": prompt + " Answer in JSON."}]}),
    ("format=schema", {"model": "llama3.2", "messages": [{"role": "user", "content": prompt}], "format": schema}),
]
for label, body in requests_to_try:
    raw = fake_ollama_chat(body)["message"]["content"]
    try:
        result = Sentiment.model_validate_json(raw)
        print(label, "->", result)
    except ValidationError as e:
        print(f"[pydantic_tut:p4] {label.strip()}: {e.errors()[0]['type']}: {e.errors()[0]['msg']}")
        traceback.print_exc()
```

You should see the prompt-only reply refused at its first character, and the `format` reply accepted:

```text
[pydantic_tut:p4] prompt only: json_invalid: Invalid JSON: expected value at line 1 column 1
format=schema -> sentiment='negative' confidence=0.93
```

`Literal[...]` restricts a field to a fixed set of strings, and `Field(ge=0.0, le=1.0)` restricts a number to a range.  Neither one makes the label *right*.  A reply can fit the schema and still call a broken product positive; that is semantic validity, and no schema checks it.

> **Runs on your machine, not here.**  The same request against a live Ollama, using the `ollama` package.  If your code uses `requests` instead, the only change to your payload is one key, `"format": Sentiment.model_json_schema()`, beside `"options"`.

```python
# P4 on your machine: the same request against a live Ollama (pip install ollama)
import traceback
from typing import Literal
from ollama import chat
from pydantic import BaseModel, Field, ValidationError

class Sentiment(BaseModel):
    sentiment: Literal["positive", "neutral", "negative"]
    confidence: float = Field(ge=0.0, le=1.0)

try:
    response = chat(
        model="llama3.2",
        messages=[{"role": "user", "content": "Classify the sentiment of: 'The product broke after one day.'"}],
        format=Sentiment.model_json_schema(),          # the schema travels in the request
        options={"temperature": 0, "seed": 42},
    )
    result = Sentiment.model_validate_json(response.message.content)   # and is checked on return
    print(result)
except ValidationError as e:
    print(f"[pydantic_tut:p4real] {e}")
    traceback.print_exc()
except Exception as e:
    print(f"[pydantic_tut:p4real] {e}")
    traceback.print_exc()
```

### Questions to Work Through

3.  In the validated registry, the refused call returns a string instead of raising.  Trace what the agent loop does with that string on its next turn, and what would happen to the loop if `run_tool_call` raised instead.

4.  The `format` reply passed validation.  Name one way it could still be wrong, and say what kind of check would catch it.

    *Hint:* Compare the label with the sentence being classified.  Is that a question about the shape of the reply or about its meaning?
