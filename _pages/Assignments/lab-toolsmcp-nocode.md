---
layout: assignment
permalink: /Assignments/ToolsMCPNocode
title: "CS357: Foundations of Artificial Intelligence - Lab: Tools and MCP, No-code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The no-code route through the Tools and MCP lab: have opencode configure an existing MCP server, sign in outside the chat, and show discovery, one invocation, and a question where the tool should not fire. Part 1 is the connection (due October 22); the first draft and Part 2 are the credential evidence and the writeup (due October 29 and November 5)."
  goals:
    - To have opencode add an MCP server to a project configuration and review what it wrote
    - To sign in outside the chat and find where the credential is stored
    - To show discovery, one invocation, and a question where the tool should not fire, in one saved session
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

# Lab: Tools and MCP, No-code Route

This is the **no-code route** through the [Tools and MCP lab]({{ site.baseurl }}/Assignments/ToolsMCP): opencode writes the MCP configuration, you review it, sign in outside the chat, and use the server's tools from a conversation. The purpose, the route choice, [Step 1: Pick a Server]({{ site.baseurl }}/Assignments/ToolsMCP#step-1-pick-a-server), the writeup, the deliverables, and the rubric are on the main page. Do Step 1 there first, then work through Part 1 below. **Part 1** (Steps B.1 to B.4) is due October 22, the **first draft** October 29, and **Part 2** (the credential evidence and the writeup) November 5. Troubleshooting for both routes is on the main page.

> **Time budget.** Plan on the two hours from the main page, plus up to half an hour if you use a browser sign-in server and the device-code flow takes a few tries.

---

## Before You Start

- **No-code route:** opencode installed and working (the [OpenCode setup tutorial]({{ site.baseurl }}/Tutorials/OpenCodeSetup) covers this), and a fresh, empty project folder to run it in.  For the OneNote example, also Node.js, so that `npx --version` prints a version.  (`npx` downloads a Node.js package and runs it in one step; `uvx`, from the uv tool, does the same for Python packages.  Several servers in the table on the [main page]({{ site.baseurl }}/Assignments/ToolsMCP#step-1-pick-a-server) start this way.)

---

## Part 1: The Connection (due October 22)

Suppose you ask an agent to set up a connection to your notes, and it replies, "Sure, just paste your password here."  You would be handing a secret to a chat log that you do not control.  On this route, we'll have opencode write the configuration, but you stay in charge of three things: what it writes, where you sign in, and where the credential ends up.

### Step B.1: Ask opencode to Configure the Server

**Goal:** get opencode to propose an MCP entry in this project's `opencode.json` without asking you for any secret.

Open a terminal in a fresh, empty project folder and start opencode there.  Give it a prompt that says which server, where the configuration goes, how narrow it should be, and what it must not ask you for.  Here is the OneNote version; adapt the server line for any other server in the table on the [main page]({{ site.baseurl }}/Assignments/ToolsMCP#step-1-pick-a-server):

```text
Add the OneNote MCP server to this project's opencode.json (not my global config).
Use the community server @softeria/ms-365-mcp-server, run with npx, limited to the
OneNote preset and in read-only mode, for a personal Microsoft account
(MS365_MCP_TENANT_ID=consumers).
Do not ask me for any password, key, client secret, or token, and do not put one in
the file. I will sign in myself, outside this chat.
Show me the file before you save it.
```

For a remote server with browser sign-in, the prompt is shorter, because opencode handles the sign-in itself: *"Add the Notion MCP server at https://mcp.notion.com/mcp to this project's opencode.json as a remote server. Do not ask me for any key or token; I will run `opencode mcp auth` myself."*

> **You should see.**  opencode shows you the proposed contents of `opencode.json` and waits before saving.  If it asks you for a password, key, or token instead, say no and repeat the constraint.

### Step B.2: Read What It Wrote Before You Accept It

**Goal:** know exactly what will run, and confirm that nothing secret is in the file, before you accept it.

An MCP configuration entry is a command that will run on your machine, or an address your agent will send data to.  Read it the way you would read a script someone emailed you.  For the OneNote prompt, a good result looks like this:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "onenote": {
      "type": "local",
      "command": ["npx", "-y", "@softeria/ms-365-mcp-server", "--preset", "onenote", "--read-only"],
      "environment": { "MS365_MCP_TENANT_ID": "consumers" },
      "enabled": true
    }
  }
}
```

Before you accept it, answer three questions in your notes:

- What exact command or address will run?
- Is there anything secret in the file?  There should not be.
- Which flag or field limits what the server can do?

> **You should see.**  An answer to each of the three questions in your notes, and a saved `opencode.json` with no secret in it.

If opencode put a placeholder such as `"YOUR_TOKEN_HERE"` in the file, or asked you to paste one, say no and repeat the constraint.

### Step B.3: Sign In Outside the Chat

**Goal:** sign in through the service's own page, so that the credential never passes through opencode's chat.

Quit opencode, then sign in from a terminal.

- **OneNote (device code):**

  ```bash
  MS365_MCP_TENANT_ID=consumers npx -y @softeria/ms-365-mcp-server --login
  ```

  It prints a web address and a short code.  Open the address in your browser, enter the code, and sign in with your personal Microsoft account.  The terminal reports success, and the server stores the token encrypted on your machine.

- **Browser sign-in servers (Notion, Linear, Asana, Atlassian):**

  ```bash
  opencode mcp auth notion      # use the name from your opencode.json
  ```

  Your browser opens the service's own sign-in and consent page.  Read what it asks permission for before you click Allow.  The note in your writeup about what you granted is part of the Credentials row.

- **No-sign-in servers:** skip this step, and say in your writeup why no credential was needed.

> **You should see.**  A success message in the terminal or the browser, and at no point a request to type a password or key into opencode.

### Step B.4: Discover, Then Use

**Goal:** show discovery, one invocation, and one question where the tool should not fire, all in one saved session.

Confirm that opencode can see the server, then start it again:

```bash
opencode mcp list
```

> **You should see.**  Your server listed under the name from your `opencode.json`.  If it is missing or shows an error, see the first two rows of *Troubleshooting* on the [main page]({{ site.baseurl }}/Assignments/ToolsMCP#troubleshooting).

In a new opencode session, ask:

1. *"What tools does the onenote server give you?"*  This is discovery.
2. A question that needs the server, such as *"List the sections in my notebook called Personal."*  This is invocation.
3. A question that does not, such as *"What is 17 times 23?"*  The tool should not fire.

**Predict:** before you ask the second question, which of the tools from the first answer do you expect opencode to call, and why?

Export the session with `/export`, which opens the conversation as Markdown in your editor, and save it, so the tool calls appear as their own entries.  A screenshot of the final answer is not enough; the evidence is the record of the tool being called, or not called.

> **You should see.**  In the exported Markdown, the tool call for question 2 as its own entry, and no tool call for question 3.

## Part 2: The Credential and the Writeup (draft October 29, final November 5)

### Step B.5: Find the Credential, Then Clean Up

**Goal:** show where the credential is stored without revealing it, then sign out.

Find out where the credential went.  opencode stores browser sign-in tokens in `~/.local/share/opencode/mcp-auth.json`; the OneNote server keeps its own in an encrypted file under `~/.config/ms-365-mcp-server/` on Linux, `~/Library/Application Support/ms-365-mcp-server/` on macOS, or `%APPDATA%\ms-365-mcp-server\` on Windows, with the encryption key held in your operating system's credential store.  **Do not open the file or paste its contents anywhere.**  It is enough to show that it exists (`ls -l` on the file) and that `opencode.json` contains no secret.

When you are done, sign out: `opencode mcp logout <name>` for browser sign-in servers, or `npx -y @softeria/ms-365-mcp-server --logout` for OneNote.  Then revoke the app's access in the service's own account settings.

> **You should see.**  An `ls -l` line showing that the credential file exists, which goes in your submission, and, after you sign out and revoke, the app no longer listed in the service's account settings.  For a no-sign-in server, there is no file to find; say so in Part C.

**The first draft is due October 29.**  Hand in a complete attempt at the whole lab: the reviewed `opencode.json`, the exported session showing discovery, one invocation, and a question where the tool did not fire, the credential evidence from Step B.5, and answers to the five Part C questions on the main page.  A complete attempt earns 10 points; an incomplete or late draft earns zero.  I return written feedback.

**Part 2 is due November 5.**  Revise the writeup using the draft feedback, and add a note naming the feedback that changed the work.  Then go to the [Self-Check Before You Submit]({{ site.baseurl }}/Assignments/ToolsMCP#self-check-before-you-submit) on the main page.
