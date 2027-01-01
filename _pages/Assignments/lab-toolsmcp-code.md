---
layout: assignment
permalink: /Assignments/ToolsMCPCode
title: "CS357: Foundations of Artificial Intelligence - Lab: Tools and MCP, Code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The code route through the Tools and MCP lab: write a short Python MCP client, connect it to an existing server, and show tool discovery followed by one successful invocation. Part 1 is the connection (due October 22); the first draft and Part 2 are the narrowing and the writeup (due October 29 and November 5)."
  goals:
    - To connect a client to an existing MCP server and show tool discovery followed by a successful invocation
    - To keep credentials out of the model's reach and out of the chat
    - To explain what MCP standardizes and what you are trusting when you run someone else's tool definitions
  readings:
    - rtitle: "MCP: Connecting Agents to Tools and Your Obsidian Vault"
      rlink: "Activities/liascript-mcp.md"
      liapage: true
    - rtitle: "Hugging Face MCP Course (built with Anthropic): protocol, building a server, connecting clients"
      rlink: "https://huggingface.co/learn/mcp-course/"
    - rtitle: "Optional background: MCP, REST, and OAuth 2.0, for what happens behind the sign-in page"
      rlink: "../Tutorials/MCPOAuth"

tags:
  - lab
---

# Lab: Tools and MCP, Code Route

This is the **code route** through the [Tools and MCP lab]({{ site.baseurl }}/Assignments/ToolsMCP): you write a short Python client that connects to an existing MCP server, lists its tools, and calls one. The purpose, the route choice, [Step 1: Pick a Server]({{ site.baseurl }}/Assignments/ToolsMCP#step-1-pick-a-server), the writeup, the deliverables, and the rubric are on the main page. Do Step 1 there first, then work through Part 1 below. **Part 1** (Steps A.1 to A.3) is due October 22, the **first draft** October 29, and **Part 2** (the narrowing and the writeup) November 5. Troubleshooting for both routes is on the main page.

> **Time budget.** Plan on the two hours from the main page, plus up to half an hour for the virtual environment and the `mcp` SDK install.  That install is the step that can eat time: if `pip` refuses with `externally-managed-environment`, the virtual environment above is the fix.

---

## Before You Start

> **Python you will use.**  The client uses `async` and `await`, which [Python Essentials]({{ site.baseurl }}/Tutorials/PythonEssentials#async-and-await) explains in a few lines.

- **Code route:** make a virtual environment, which gives this lab its own Python and packages.  Then install the official MCP Python SDK with `pip` (Python's package installer) and confirm that it imports.  The examples below were tested with version 2.2 of the SDK.

  ```bash
  python3 -m venv .venv
  source .venv/bin/activate        # Windows: .venv\Scripts\activate
  python3 -m pip install "mcp>=2"
  python3 -c "import mcp.client.streamable_http; print('mcp ok')"
  ```

  > **You should see.**  The line `mcp ok`.  If you see an error instead, the *If it fails* note under Step A.1 covers the common ones.  On Windows, if `python3` is not found, use `python` instead.

  > **If `pip` says `externally-managed-environment`.**  Your operating system manages its own Python (common on Ubuntu, Debian, WSL, and Homebrew), so it refuses packages installed directly into it, because they could break the tools that depend on it.  Nothing is wrong with your machine, and the virtual environment above is the fix: run the first two lines, and then install again.  Do not use `--break-system-packages`.  Run the `source` line again in each new terminal, before you run your client.

  > **If `python3 -m venv` says `ensurepip is not available`.**  On Ubuntu, Debian, and WSL, virtual environments come in a separate package.  Run `sudo apt install python3-venv`, delete the partial folder with `rm -rf .venv`, and then start again from the first line.  If that package name is not found, use the version-specific name the error message gives you, such as `python3.14-venv`.

---

## Part 1: The Connection (due October 22)

Suppose you want your program to search Microsoft's documentation.  Without MCP, you would read the service's API documentation, write a function for each operation, and describe each one to your model by hand.  With MCP, your program asks the server what it can do and gets back the names, descriptions, and argument formats on its own.  Let's see that happen in about 30 lines.

### Step A.1: Write the Client

**Goal:** connect to a server that needs no sign-in, list its tools, and call one of them.

An MCP session always follows the same three moves:

1. **Initialize.**  The client and server agree on a protocol version.
2. **Discover.**  The client asks `tools/list` and receives each tool's name, description, and input schema.
3. **Invoke.**  The client sends `tools/call` with a tool name and arguments, and receives a result.

The SDK wraps each move in one method call.  Save the following as `mcp_client.py`.  It connects to the Microsoft Learn server, which needs no sign-in.

```python
import asyncio
import json
import traceback

from mcp import ClientSession
from mcp.client.streamable_http import streamable_http_client

SERVER_URL = "https://learn.microsoft.com/api/mcp"


async def main():
    # Open an HTTP connection to the server.  The connection hands back two streams:
    # one we read the server's messages from, and one we write ours to.
    async with streamable_http_client(SERVER_URL) as (read, write, *_):
        async with ClientSession(read, write) as session:
            await session.initialize()                       # move 1: agree on a protocol version

            listing = await session.list_tools()             # move 2: tools/list
            print(f"Discovered {len(listing.tools)} tools:")
            for tool in listing.tools:
                print(f"- {tool.name}: {(tool.description or '').splitlines()[0][:80]}")
                print(f"  arguments: {json.dumps(tool.input_schema.get('properties', {}))[:160]}")

            result = await session.call_tool(                # move 3: tools/call
                "microsoft_docs_search", {"query": "What is the Model Context Protocol?"}
            )
            print("\nResult (first 400 characters):")
            print(result.content[0].text[:400])


try:
    asyncio.run(main())
except Exception as e:
    print("[mcp_client:main]", e)
    traceback.print_exc()
```

Notice what is **not** in this file.  There is no list of tools, no description of `microsoft_docs_search`, and no schema for its arguments.  The client learned all of that from the server at runtime.  In other words, the only thing the client knew ahead of time was where the server lives.  That is the thing a hand-rolled `tools` list cannot do, and Part C asks you to say why it matters.

**Predict:** the file names one tool, `microsoft_docs_search`.  Where will the names of any *other* tools come from when you run it?

Run it:

```bash
python3 mcp_client.py
```

> **You should see.**  Three tools, then the opening of a search result.  The descriptions and the result text change as Microsoft updates its documentation:

```text
Discovered 3 tools:
- microsoft_docs_search: Search official Microsoft/Azure documentation to find the most relevant and trus
  arguments: {"query": {"description": "a query or topic about Microsoft/Azure products, services, platforms, developer tools, frameworks, or APIs", "type": "string", "defau
- microsoft_code_sample_search: Search for code snippets and examples in official Microsoft Learn documentation.
  arguments: {"query": {"description": "a descriptive query, SDK name, method name or code snippet related to Microsoft/Azure products, services, platforms, developer tools,
- microsoft_docs_fetch: Fetch and convert a Microsoft Learn documentation webpage to markdown format. Th
  arguments: {"url": {"description": "URL of the Microsoft documentation page to read", "type": "string"}}

Result (first 400 characters):
{"results":[{"title":"Data agent as Model Context Protocol server","content":"# Data agent as Model Context Protocol server\nThe Model Context Protocol (MCP) is an emerging standard ...
```

> **If it fails.**  `ModuleNotFoundError: No module named 'mcp'` means the install went to a different Python; run `python3 -m pip install "mcp>=2"`.  `ImportError: cannot import name 'streamable_http_client'` means you have the older 1.x SDK, where the function was spelled `streamablehttp_client`; upgrade, or use that spelling.  A connection error from inside the course container means that container cannot reach the internet; try it on your host.

### Step A.2: Point It at Your Server

**Goal:** run the same client against the server you picked in Step 1, and call one of its tools.  If you picked Microsoft Learn, Step A.1 already did this, and you can go straight to the *Paste into your submission* note at the end of this step.

If you picked a different **remote** server from the table on the [main page]({{ site.baseurl }}/Assignments/ToolsMCP#step-1-pick-a-server), change `SERVER_URL`, run the client once to see the tool list, and then change the `call_tool` line to use one of the names and argument shapes you just discovered.

> **You should see.**  For a remote server, the same shape as in Step A.1: a count of discovered tools, one line per tool with its arguments, and then the opening of the result from the tool you chose.

If you picked a **local** server, the server runs as a process on your machine and talks over its standard input and output (*stdio*) instead of HTTP.  Replace the import and the first `async with` line.  The protocol lets you keep the rest of the file unchanged:

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

SERVER = StdioServerParameters(command="uvx", args=["mcp-server-time"])

async def main():
    async with stdio_client(SERVER) as (read, write):
        async with ClientSession(read, write) as session:
            ...  # initialize, list_tools, call_tool exactly as before
```

For the time server, a call such as `session.call_tool("get_current_time", {"timezone": "America/New_York"})` returns the current time in that zone.  Check the names and argument shapes against your own discovery output rather than trusting this page.

> **Do this first.**  The first time `uvx` runs a server, it downloads the server and its dependencies, and the client can give up waiting before the download finishes.  Fetch the server once by hand before you run the client:
>
> ```bash
> uvx mcp-server-time --help
> ```

> **You should see.**  For the time server, two tools, then the current time in New York.  Your timestamp will differ:

```text
Discovered 2 tools:
- get_current_time: Get current time in a specific timezone
  arguments: {"timezone": {"type": "string", "description": "IANA timezone name (e.g., 'America/New_York', 'Europe/London'). Use 'Etc/UTC' as local timezone if no timezone p
- convert_time: Convert time between timezones
  arguments: {"source_timezone": {"type": "string", "description": "Source IANA timezone name (e.g., 'America/New_York', 'Europe/London'). Use 'Etc/UTC' as local timezone if

Result:
{
  "timezone": "America/New_York",
  "datetime": "2026-10-15T11:39:33-04:00",
  "day_of_week": "Thursday",
  "is_dst": true
}
```

> **Paste into your submission.**  Your final `mcp_client.py` and its full output.

### Step A.3: Show When the Tool Should Not Fire

**Goal:** predict, from the tool descriptions alone, when an agent should call a tool and when it should not.

Your client calls the tool because you told it to.  An agent decides for itself.  Let's show both sides of that decision with the smallest possible experiment.  Write down two questions, one that the server's tools can answer and one that they cannot (for Microsoft Learn, "how do I create an Azure storage account?" against "what is 17 times 23?").  For each, say which tool, if any, an agent *should* call and with what arguments, and justify it from the tool descriptions your client printed.  Those descriptions are all the model would have to decide from.

> **You should see.**  In your notes, two questions, each with either a tool name and its arguments or "no tool," and a sentence that points at the words in the description that decided it.  That is enough for this step; no code is required.

> **Go further (ungraded).**  Hand the discovered tools to a local model and let it choose.  (Ollama is a program that runs language models on your own machine.)  Convert each discovered tool into the function-calling format from the *Tool Use* session (`name`, `description`, and `parameters` set to `tool.input_schema`), send both questions to Ollama with `qwen2.5:3b` and those tools attached, and when the model asks for a tool, run it with `session.call_tool` and feed the result back.  Did the model's choices match your predictions?

---

## Part 2: The Narrowing and the Writeup (draft October 29, final November 5)

### Step A.4: Narrow the Server's Reach

**Goal:** limit what the server can do, and capture the tool list before and after.

Pick one limit your server offers: read-only mode, a tool preset or allowlist, or a single folder for the filesystem server.  Turn it on in the server command or the client configuration, and run the discovery step again.  The main page's Part C question 3 asks for the tool list before and after.

> **You should see.**  Two tool lists, with at least one tool or capability gone from the second.  If your server offers no limit, say so and explain what a public endpoint implies; the Credentials row on the main page covers this case.

**The first draft is due October 29.**  Hand in a complete attempt at the whole lab: `mcp_client.py` and its full output, the tool list before and after your narrowing, and answers to the five Part C questions on the main page.  A complete attempt earns 10 points; an incomplete or late draft earns zero.  I return written feedback.

**Part 2 is due November 5.**  Revise the writeup using the draft feedback, and add a note naming the feedback that changed the work.  Then go to the [Self-Check Before You Submit]({{ site.baseurl }}/Assignments/ToolsMCP#self-check-before-you-submit) on the main page.
