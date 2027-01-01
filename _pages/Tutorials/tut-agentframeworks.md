---
layout: textbook
permalink: /Tutorials/AgentFrameworks
redirect_from:
  - /Tutorials/PydanticAI
title: 'CS357: Foundations of Artificial Intelligence - Agent Frameworks and Pydantic AI'
info:
  coursenum: CS357
  purpose: "To judge when an agent framework earns its weight, to see what it hides and what it cannot decide, and to build one small agent in Pydantic AI while naming every piece the framework took over."
  eyebrow: "Tutorial"
  numbering: false
tags:
- frameworks
- agents
- pydantic
- orchestration
---

{% include mathjax.html %}

## About This Tutorial

Every framework is a wager: the patterns it hides repeat often enough to justify hiding them. When the wager pays off you write an agent in twenty lines; when it does not, you spend an afternoon fighting the framework's assumptions. This tutorial compares the major frameworks, then builds one small agent in [Pydantic AI](https://ai.pydantic.dev) so you can say exactly which pieces the framework took over and which stayed yours.
{: .tb-lede}

Part I names what every framework hides and shows the same three-agent pipeline in three of them. Part II is a selection rubric and a LangChain hands-on. Part III builds the agent in Pydantic AI: tools, dependencies, a permission check, a human approval, structured output, limits, memory, a skill, and an MCP server. Part IV makes the context window visible. Read [Local Agent From Scratch]({{ site.baseurl }}/Tutorials/LocalAgentFromScratch) first; a framework is only a time saver once you can say what it does for you.

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|---|---|---|
| **Abstraction** | Hiding complexity behind a simpler interface | CrewAI's `Agent(role=...)` hides prompt construction, the call, tool routing, and memory |
| **Leaky abstraction** | An abstraction that fails to hide its complexity at the wrong moment | Debugging why one agent sees another's messages means reading the framework's state handling |
| **Plumbing vs decisions** | Plumbing is the repeated mechanics; decisions are the choices only you can make | A framework generates schemas and parses replies; you choose the tools, the stop rule, and the permission |
| **Tool** | A function the model may ask your program to run; its docstring and type hints become the schema | `@agent.tool_plain` |
| **Dependencies** (`deps`) | Objects your tools need at run time, supplied by your program, not the model | `RunContext[Deps]` |
| **`ModelRetry`** | An exception that sends a correction back to the model so the loop can recover | A date more than a year out |
| **Approval** | A tool call that pauses the run until a person says yes | `ApprovalRequired`, `DeferredToolRequests` |
| **Usage limits** | Hard caps: `request_limit` counts model calls, `tool_calls_limit` counts tool runs | `UsageLimits` |
| **Toolset** | A group of tools that live outside your file, such as an MCP server | `MCPToolset` |
{: .tb-full}

---

# Part I: What Frameworks Hide

Every agent system must solve the same four boilerplate problems: memory management, tool routing, prompt templating, and conversation history. Frameworks pre-solve them; the cost is abstraction leakage, which appears the moment the framework's assumptions diverge from your requirements.

| Framework | Best for | Abstraction | You control |
|---|---|---|---|
| Raw OpenAI / Ollama SDK | Learning how agents work | None | Everything |
| Agno, smolagents | Small agents, clean tool and memory APIs | Low | Prompts, schemas, memory |
| Pydantic AI | Typed single agents where you want to see each request | Low-medium | Instructions, tools, memory, MCP |
| LlamaIndex | Retrieval-heavy systems and RAG | Medium | Data connectors, query engine |
| AutoGen | Conversational multi-agent systems, code execution | Medium-high | Agent system messages |
| LangChain / LangGraph | Stateful pipelines with branching and loops | High | Graph structure |
| CrewAI | Role-based teams and demos | High | Role, goal, backstory |
| DeepAgents | Long-horizon tasks that plan and delegate | Very high | Tools and instructions |

The same three-agent pipeline, **Researcher -> Drafter -> Critic**, hides different machinery in each framework. In LangGraph the shared `PipelineState` is a blackboard any node can read; a key one node adds is visible to every downstream node, which is a leak. In CrewAI the `role`, `backstory`, and `goal` are injected into a system prompt you cannot see by default, and `{passages}` is filled from the previous task's output automatically. In AutoGen every agent sees every message in the shared `groupchat.messages` list. The handoff pattern, where one agent's output becomes another's entire context, is the leak-proof version: the executor sees only the brief.

<!-- run: id=cs357-tut-agentframeworks-1 viz=show -->
```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

class PipelineState(TypedDict):
    question: str
    passages: list[str]
    draft: str
    revision_notes: str

graph = StateGraph(PipelineState)
graph.add_node("researcher", researcher_chain)  # LCEL: prompt | llm | parser
graph.add_node("drafter",    drafter_chain)
graph.add_node("critic",     critic_chain)
graph.add_edge("researcher", "drafter")
graph.add_conditional_edges("critic", should_revise, {"yes": "drafter", "no": END})
app = graph.compile()
result = app.invoke({"question": q})
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentframeworks-1) <!-- code-viz link -->

The most common framework bugs require understanding the hidden layer: why agent A sees agent B's messages, why the state carries stale data, why a simple task received a 3,000-token system prompt. A framework absorbs plumbing first; the decisions stay visible in your code, and that is where your bugs live. DeepAgents is the exception: it absorbs the decisions too.

## Choosing the Right Tool

Choose by fit, not by ecosystem. Raw SDK code is right for learning and for precise control over the prompt. Reach for a framework when you catch yourself copying the same memory or tool-routing code into every agent, or when you spend more time debugging infrastructure than task logic. A rapid prototype favours CrewAI or Agno; a production system that needs audit logs and step-by-step debugging favours LangGraph with LangSmith; an open-ended task that must plan and delegate favours DeepAgents. DeepAgents hides the loop itself: when the agent plans badly, the behaviour you must debug lives in the framework's prompt and control flow, not in your code.

## A LangChain Agent on Ollama

LangChain wraps every provider behind one chat interface. `ChatOllama` is the wrapper for your local server; its `.invoke()` does what your hand-written `requests.post` did, with retry, parsing, and formatting hidden inside. The `@tool` decorator builds the JSON schema from the function's type hints and docstring, and `bind_tools` attaches the schemas to every request. The loop below is the same shape as the hand-written one, so you can see what moved into the framework: the framework absorbed schema generation, request formatting, and `tool_calls` parsing; the registry, the step budget, the stopping decision, and the execution stayed yours.

<!-- run: id=cs357-tut-agentframeworks-5 viz=show -->
```python
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage, ToolMessage

@tool
def days_between(start_iso: str, end_iso: str) -> str:
    """Returns the number of days between two ISO dates (YYYY-MM-DD)."""
    from datetime import date
    d0, d1 = date.fromisoformat(start_iso), date.fromisoformat(end_iso)
    return str((d1 - d0).days)

llm_with_tools = llm.bind_tools([days_between])
registry = {"days_between": days_between}   # still YOUR security boundary

messages = [HumanMessage("How many days between 2026-08-31 and 2026-12-07?")]
for _ in range(4):                          # perceive-plan-act, same as the hand-written loop
    ai = llm_with_tools.invoke(messages)    # framework: HTTP, formatting, parsing
    messages.append(ai)
    if not ai.tool_calls:                   # yours: the stopping decision
        print(ai.content)
        break
    for call in ai.tool_calls:              # yours: execution and its gates
        result = registry[call["name"]].invoke(call["args"])
        print(f"[tool] {call['name']}({call['args']}) -> {result}")
        messages.append(ToolMessage(content=result, tool_call_id=call["id"]))
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentframeworks-5) <!-- code-viz link -->

A two-agent handoff is one agent's output becoming the other's entire context. The executor sees only the brief, not the original question and not the clarifier's system prompt, so the cross-talk leak of a shared group chat cannot happen. The trade is information loss: if the brief omits something essential, the executor cannot recover it.

## Raising the Ceiling with a Deep Agent

DeepAgents, built on the same LangGraph, takes the loop away. It ships a planning tool, sub-agents that run in isolated context windows, a virtual filesystem for offloading long intermediate results, and a built-in system prompt. You supply the tools and instructions; when to plan, when to spawn a sub-agent, and what to write to disk are the framework's decisions.

<!-- run: id=cs357-tut-agentframeworks-7 viz=show -->
```python
# pip install deepagents   (talks to your local Ollama)
from deepagents import create_deep_agent
from langchain_core.tools import tool

@tool
def days_between(start_iso: str, end_iso: str) -> str:
    """Returns the number of days between two ISO dates (YYYY-MM-DD)."""
    from datetime import date
    d0, d1 = date.fromisoformat(start_iso), date.fromisoformat(end_iso)
    return str((d1 - d0).days)

agent = create_deep_agent(
    model="ollama:llama3.2",
    tools=[days_between],
    system_prompt="You are a scheduling assistant. Plan before you answer.",
)
result = agent.invoke({"messages": "How many days until the final on 2026-12-07, "
                                   "and what should I study each week?"})
print(result["messages"][-1].content)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentframeworks-7) <!-- code-viz link -->

Two things decide whether a deep agent works: the provider must be reachable and its integration installed, and the model must support tool calling, because planning and delegation are built out of tool calls. You can give a sub-agent its own model, so a small cheap model plans while a stronger one drafts.

---

# Part II: Pydantic AI, One Responsibility at a Time

Pydantic AI sits low on the abstraction ladder. An `Agent` holds a model, instructions, and tools; `run_sync` runs the same loop you wrote by hand; a hook lets you inspect every request. Everything runs against your local Ollama server. The default model for tool calling is `qwen2.5:3b`, which calls tools far more reliably than `llama3.2`; set `MODEL=llama3.2` to compare.

<!-- run: id=cs357-tut-pydanticai-1 viz=show -->
```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install "pydantic-ai-slim[openai,mcp]==2.54.0" "fastmcp==4.0.11" "pytest==8.*"
ollama pull qwen2.5:3b
ollama pull llama3.2
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-1) <!-- code-viz link -->

Save this helper as `common.py`. `make_model()` is the only place the code names a model, and `show_trace()` prints every message in a run so you can compare it with the `[tool]` lines your hand-written loop printed.

<!-- run: id=cs357-tut-pydanticai-2 viz=show -->
```python
# common.py: one place that says which model the agent talks to, plus a trace printer.
import os
os.environ.setdefault("PYDANTIC_AI_NO_BANNER", "1")
from pydantic_ai.models.openai import OpenAIChatModel
from pydantic_ai.providers.ollama import OllamaProvider

def make_model():
    """A local Ollama model through its OpenAI-compatible endpoint. No hosted fallback."""
    provider = OllamaProvider(base_url=os.environ.get("BASE_URL", "http://localhost:11434/v1"),
                              api_key=os.environ.get("API_KEY"))
    return OpenAIChatModel(os.environ.get("MODEL", "qwen2.5:3b"), provider=provider)

def show_trace(messages):
    """Print every message part in a run: who wrote it, and what it said."""
    for m in messages:
        for part in m.parts:
            kind = part.part_kind
            if kind == "tool-call":
                print(f"  [{kind}] {part.tool_name}({part.args})")
            elif kind in ("tool-return", "retry-prompt"):
                print(f"  [{kind}] {getattr(part, 'tool_name', '')} -> {str(part.content)[:120]!r}")
            elif hasattr(part, "content"):
                print(f"  [{kind}] {str(part.content)[:120]!r}")
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-2) <!-- code-viz link -->

**Tools.** A decorated function's docstring and type hints become the JSON schema the model sees. The framework validates the arguments, dispatches the call, and appends the result; your program decides which functions exist and when to stop. The trace is the same protocol as the hand-written loop: a user message, a model reply that asks for a tool, a tool result your program wrote, and a final reply.

<!-- run: id=cs357-tut-pydanticai-3 viz=show -->
```python
# step1_paired.py: the Tool Use deck's two tools, now registered with Pydantic AI.
from datetime import date
from pydantic_ai import Agent, UsageLimits
from common import make_model, show_trace

agent = Agent(make_model(),
    instructions="Answer date questions. Use the tools for today's date and for day counts; never guess them.",
    model_settings={"temperature": 0.0, "seed": 42})

@agent.tool_plain
def get_today() -> str:
    """Returns today's date in ISO format (YYYY-MM-DD)."""
    return date.today().isoformat()

@agent.tool_plain
def days_until(target: date) -> int:
    """Returns the number of days from today until the target date (positive means the future).

    Args:
        target: The target date, for example 2026-12-07.
    """
    return (target - date.today()).days

result = agent.run_sync("How many days until the last day of classes, December 7, 2026?",
                        usage_limits=UsageLimits(request_limit=4))
print(result.output)
show_trace(result.all_messages())
print(result.usage)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-3) <!-- code-viz link -->

Line the run up against the hand-written loop. The framework took the message history, the tool schema, the dispatch, the argument validation, the retry on a bad value, the loop, and the limits. It did not take the permission rule, the approval prompt, the decision to bound re-asking, or the check of the file: those stay yours. A tool call guarantees the right number reached the model; it does not guarantee the model used it, which is why arithmetic moves into code and why tests check tool results rather than final sentences.

**Dependencies, permission, and approval.** Validation answers "is this a well-formed date?"; it does not answer "may the agent write to this file?" Those are different questions, and a framework that answers the first can make it easy to forget the second. Three checks happen in order: the framework validates the arguments; your code checks permission; a person approves the write. A bad value goes back to the model as a retry; a permitted write pauses with `ApprovalRequired` and the run ends early with `DeferredToolRequests` until a person decides. The file is the truth, not the model's description of it: check the side effect, not the sentence.

<!-- run: id=cs357-tut-pydanticai-5 viz=show -->
```python
# step3_deps.py: typed dependencies, a validated tool, a permission check, and a human approval.
from dataclasses import dataclass, field
from datetime import date
from pathlib import Path
from pydantic_ai import (Agent, ApprovalRequired, DeferredToolRequests, DeferredToolResults,
                         ModelRetry, RunContext, ToolDenied, UsageLimits)
from common import make_model, show_trace

@dataclass
class Deps:
    today: date
    notes_dir: Path
    allowed_courses: set[str] = field(default_factory=lambda: {"CS357", "MATH211"})

agent = Agent(make_model(), deps_type=Deps, output_type=[str, DeferredToolRequests],
    instructions="You help a student track deadlines. Use the tools; never guess dates.",
    model_settings={"temperature": 0.0, "seed": 42})

@agent.tool
def days_until(ctx: RunContext[Deps], target: date) -> int:
    """Returns the number of days from today until the target date.

    Args:
        target: The target date, for example 2026-12-07.
    """
    if target.year > ctx.deps.today.year + 1:
        raise ModelRetry(f"{target} is more than a year out; check the year.")
    return (target - ctx.deps.today).days

@agent.tool
def save_deadline(ctx: RunContext[Deps], course: str, due: date, title: str) -> str:
    """Saves a deadline to the student's notes file for one course.

    Args:
        course: A course code such as CS357.
        due: The due date.
        title: A short title for the deadline.
    """
    if course not in ctx.deps.allowed_courses:
        return f"refused: {course} is not one of this student's courses"
    if not ctx.tool_call_approved:
        raise ApprovalRequired()
    path = ctx.deps.notes_dir / f"{course}.md"
    with path.open("a") as f:
        f.write(f"- {due.isoformat()}: {title}\n")
    return f"saved to {path.name}"
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-5) <!-- code-viz link -->

**Structured output.** Sometimes the answer should be data, not prose. The model extracts; your code computes. A schema guarantees the shape, an output validator adds a rule the schema cannot express, and arithmetic stays in Python, where a 3B model gets it wrong and a dozen lines of code get it right.

<!-- run: id=cs357-tut-pydanticai-7 viz=show -->
```python
# step4_output.py: the answer as a validated object. The model extracts; your code computes.
from datetime import date
from pydantic import BaseModel, Field
from pydantic_ai import Agent, ModelRetry, NativeOutput, UsageLimits
from common import make_model

class Deadline(BaseModel):
    event: str = Field(description="What the deadline is, in a few words")
    target: date

agent = Agent(make_model(), output_type=NativeOutput(Deadline), retries=3,
    instructions="Extract the deadline the user names.",
    model_settings={"temperature": 0.0, "seed": 42})

@agent.output_validator
def not_in_the_past(output: Deadline) -> Deadline:
    if output.target < date.today():
        raise ModelRetry(f"{output.target} has already passed; re-read the year in the request.")
    return output

result = agent.run_sync("Countdown to the last day of classes, 2026-12-07.",
                        usage_limits=UsageLimits(request_limit=4))
print(result.output)
print(f"{result.output.event}: {(result.output.target - date.today()).days} days left")
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-7) <!-- code-viz link -->

**The loop, node by node.** `run_sync` runs a loop; `agent.iter` walks it. `ModelRequestNode` is your call to the model, `CallToolsNode` is your dispatch step, and `End` is your stopping condition. `UsageLimits` is your step budget: `request_limit` caps model calls and `tool_calls_limit` caps tool runs, and one reply can ask for several tools, so the two limits trip in different places.

<!-- run: id=cs357-tut-pydanticai-8 viz=show -->
```python
# step5_loop.py: walk the agentic loop one node at a time, then trip each kind of limit.
import asyncio
from datetime import date
from pydantic_ai import Agent, UsageLimitExceeded, UsageLimits
from common import make_model

agent = Agent(make_model(), instructions="Use the tools for dates; never guess them.",
              model_settings={"temperature": 0.0, "seed": 42})

@agent.tool_plain
def get_today() -> str:
    """Returns today's date in ISO format (YYYY-MM-DD)."""
    return date.today().isoformat()

@agent.tool_plain
def days_until(target: date) -> int:
    """Returns the number of days from today until the target date."""
    return (target - date.today()).days

QUESTION = "What is today's date, and how many days until 2026-12-07?"

async def walk():
    async with agent.iter(QUESTION, usage_limits=UsageLimits(request_limit=5)) as run:
        async for node in run:
            name = type(node).__name__
            if name == "CallToolsNode":
                calls = [p.tool_name for p in node.model_response.parts if p.part_kind == "tool-call"]
                print(f"{name}: model asked for {calls or 'no tools (final answer)'}")
            else:
                print(name)
    print(run.result.output)

async def trip_limits():
    for limits in (UsageLimits(request_limit=1), UsageLimits(tool_calls_limit=1)):
        try:
            await agent.run(QUESTION, usage_limits=limits)
            print(limits, "-> finished within the limit")
        except UsageLimitExceeded as e:
            print(limits, "->", str(e).split(".")[0])

asyncio.run(walk())
asyncio.run(trip_limits())
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-8) <!-- code-viz link -->

**Memory.** Short-term memory is the message list, handed back with `message_history`; long-term memory is the same list saved to disk. A history processor decides how much is sent on each call, so the file can grow without the window growing with it. A trimmed history must still begin with a request, and a tool call must never be separated from its result.

<!-- run: id=cs357-tut-pydanticai-9 viz=show -->
```python
# step6_memory.py: short-term memory is the message list; saving it to disk makes it long-term.
from pathlib import Path
from pydantic_ai import Agent, ModelMessagesTypeAdapter
from pydantic_ai.capabilities import ProcessHistory
from common import make_model

HISTORY = Path("history.json")

def keep_recent(messages):
    """Send only the last six messages. The file keeps everything; the window does not."""
    recent = messages[-6:]
    while recent and not isinstance(recent[0], ModelRequest):   # never start on a model reply
        recent = recent[1:]
    return recent

agent = Agent(make_model(), instructions="You are a concise study assistant.",
              capabilities=[ProcessHistory(keep_recent)],
              model_settings={"temperature": 0.0, "seed": 42})

history = ModelMessagesTypeAdapter.validate_json(HISTORY.read_bytes()) if HISTORY.exists() else []
question = input("you> ") or "My name is Sam and my exam is on Friday. What is my name?"
result = agent.run_sync(question, message_history=history)
print("agent>", result.output)
HISTORY.write_bytes(ModelMessagesTypeAdapter.dump_json(result.all_messages(), indent=2))
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-9) <!-- code-viz link -->

**Skills.** A skill is a prompt the agent loads only when it fits. The agent sees a one-line menu on every call, and a tool returns a skill's full text on demand; the registry, not the model's string, decides what can be read. On the first request the skill costs one line; on the second its whole body sits in the window as a tool result.

<!-- run: id=cs357-tut-pydanticai-10 viz=show -->
```python
# step7_skills.py: a skill menu in the instructions, and a tool that loads one skill on demand.
from datetime import date, timedelta
from pathlib import Path
from pydantic import BaseModel
from pydantic_ai import Agent, ModelRetry, UsageLimits
from common import make_model, show_trace

class SkillCard(BaseModel):
    name: str
    description: str

def read_skill(path: Path) -> tuple[SkillCard, str]:
    _, front, body = path.read_text().split("---", 2)
    fields = dict(line.split(":", 1) for line in front.strip().splitlines())
    return SkillCard(**{k.strip(): v.strip() for k, v in fields.items()}), body.strip()

SKILLS = {p.parent.name: read_skill(p) for p in sorted(Path("skills").glob("*/SKILL.md"))}

agent = Agent(make_model(), model_settings={"temperature": 0.0, "seed": 42})

@agent.instructions
def skill_menu() -> str:
    menu = "\n".join(f"- {card.name}: {card.description}" for card, _ in SKILLS.values())
    return ("You are a concise study assistant. When a skill fits the task, call load_skill "
            "first and follow it.\nSkills:\n" + menu)

@agent.tool_plain
def load_skill(name: str) -> str:
    """Loads the full instructions for one skill by name."""
    if name not in SKILLS:       # the registry, not the path, decides what can be read
        raise ModelRetry(f"No skill named {name!r}. Choose one of: {', '.join(SKILLS)}")
    return SKILLS[name][1]

@agent.tool_plain
def days_until(target: date) -> int:
    """Returns the number of days from today until the target date."""
    return (target - date.today()).days

exam = (date.today() + timedelta(days=5)).isoformat()
result = agent.run_sync(f"My calculus exam is on {exam} and covers series, integrals, and limits. Plan my studying.",
                        usage_limits=UsageLimits(request_limit=6, tool_calls_limit=4))
print(result.output)
show_trace(result.all_messages())
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-10) <!-- code-viz link -->

**MCP.** Move the tool out of your program and into a server process. The model still sees a description going in and a result coming back, so the window is unchanged, but the server decides for itself what its tools may do; an approval gate in your agent cannot reach inside it. Connect only servers you trust, and give them only the access their tools need.

<!-- run: id=cs357-tut-pydanticai-12 viz=show -->
```python
# step8_mcp.py: discover the server's tools over MCP, then hand them to an agent.
import asyncio
from pathlib import Path
from fastmcp import Client
from pydantic_ai import Agent, UsageLimits
from pydantic_ai.mcp import MCPToolset
from common import make_model, show_trace

async def inspect_server():
    async with Client(Path("calendar_server.py")) as client:          # starts the server over stdio
        for tool in await client.list_tools():
            print(f"tools/list -> {tool.name}: {tool.input_schema}")
        result = await client.call_tool("days_until", {"target": "2026-12-07"})
        print("tools/call ->", result.data)

asyncio.run(inspect_server())

agent = Agent(make_model(), toolsets=[MCPToolset(Path("calendar_server.py"))],
              instructions="Use the tools for dates; never guess them.",
              model_settings={"temperature": 0.0, "seed": 42})
result = agent.run_sync("How many days until 2026-12-07?", usage_limits=UsageLimits(request_limit=4))
print(result.output)
show_trace(result.all_messages())
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-12) <!-- code-viz link -->

**Testing without a model.** `TestModel` and `FunctionModel` swap the model for a fake, so the checks that matter most run in a second with no Ollama: a bad date becomes a retry, a valid argument for the wrong course is refused, a permitted write still pauses for a person, and the two limits trip where they should.

<!-- run: id=cs357-tut-pydanticai-13 viz=show -->
```python
# test_agents.py: test the plumbing with no model at all. Run with: python -m pytest -q test_agents.py
from datetime import date
from pathlib import Path
import pytest
from pydantic_ai import DeferredToolRequests, ModelResponse, TextPart, ToolCallPart, UsageLimitExceeded, UsageLimits
from pydantic_ai.models.function import AgentInfo, FunctionModel
from pydantic_ai.models.test import TestModel
from step3_deps import Deps, agent as deadline_agent

def deps(tmp_path: Path) -> Deps:
    return Deps(today=date(2026, 10, 7), notes_dir=tmp_path)

def test_a_bad_date_goes_back_to_the_model_as_a_retry(tmp_path):
    def respond(messages, info: AgentInfo) -> ModelResponse:
        return ModelResponse(parts=[ToolCallPart("days_until", {"target": "next Tuesday"})])
    with deadline_agent.override(model=FunctionModel(respond)):
        result = deadline_agent.run_sync("q", deps=deps(tmp_path))
    kinds = [p.part_kind for m in result.all_messages() for p in m.parts]
    assert "retry-prompt" in kinds and "tool-return" not in kinds

def test_valid_arguments_are_not_permission(tmp_path):
    def respond(messages, info: AgentInfo) -> ModelResponse:
        return ModelResponse(parts=[ToolCallPart("save_deadline",
            {"course": "HIST101", "due": "2026-11-17", "title": "essay"})])
    with deadline_agent.override(model=FunctionModel(respond)):
        result = deadline_agent.run_sync("q", deps=deps(tmp_path))
    ret = [p for m in result.all_messages() for p in m.parts if p.part_kind == "tool-return"][0]
    assert ret.content.startswith("refused") and not list(tmp_path.iterdir())
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-pydanticai-13) <!-- code-viz link -->

---

# Part III: The Context Window Is the Whole Interface

Every framework feature reaches the model as text in the context window: instructions, memory, the skill menu, every connected tool, and each tool result all arrive as text on every call that carries them. A hook that runs before each request lets you print exactly what will be sent. Read the printout after each feature you add. That is why the [Memory and Context]({{ site.baseurl }}/Tutorials/MemoryAndContext) principle matters here: a server with thirty tools costs thirty descriptions whether or not the agent uses one, and a skill that is loaded sits in the window as a tool result. The framework absorbed the plumbing; what goes into the window is still yours to choose.

## Where This Goes Next

The [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate) builds the critique and debate loops this framework can wrap, and [Measuring Multi-Agent Patterns]({{ site.baseurl }}/Tutorials/MultiAgentMeasurement) asks whether they earn their calls. [Agent Teams]({{ site.baseurl }}/Tutorials/AgentTeams) composes these patterns into a project team.

## Further Reading

- Pydantic AI documentation: [agents](https://ai.pydantic.dev/agent/), [tools](https://ai.pydantic.dev/tools/), [deferred tools and approval](https://ai.pydantic.dev/deferred-tools/), [message history](https://ai.pydantic.dev/message-history/), [MCP client](https://ai.pydantic.dev/mcp/client/), [testing](https://ai.pydantic.dev/testing/)
- [FastMCP on PyPI](https://pypi.org/project/fastmcp/) and the [Model Context Protocol specification](https://modelcontextprotocol.io)
- Chase, H. "LangChain Blog: LangGraph: Multi-Actor Applications with LLMs" (2024); Wu et al. "AutoGen" arXiv:2308.08155 (2023); CrewAI documentation; Agno documentation
- LangChain documentation: [DeepAgents](https://github.com/langchain-ai/deepagents) and [deep agents overview](https://docs.langchain.com/oss/python/deepagents/overview)
- Course notebook: [langchain_ollama_multiagent_tutorial.ipynb](https://www.billmongan.com/Ursinus-CS357/files/notebooks/langchain_ollama_multiagent_tutorial.ipynb)
