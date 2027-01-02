---
layout: assignment
permalink: /Assignments/ToolsMCP
title: "CS357: Foundations of Artificial Intelligence - Lab: Tools and MCP"

info:
  coursenum: CS357
  purpose: "To connect an agent to a tool server someone else wrote, over the protocol the field is standardizing on, and to do it without ever handing the model, the chat, or a configuration file a password or key."
  tilt:
    task: "Pick an existing MCP server, connect to it either from a short Python client (code route) or by prompting opencode to configure it for you (no-code route), and show the client discovering the server's tools and then calling one.  Sign in, where the server needs it, outside the chat, find where the credential landed, and narrow what the server is allowed to do."
    criteria: "I assess a working discover-then-invoke round trip, a clear account of where your credential lives and how you narrowed the server's reach, and a short writeup on what MCP standardizes and what you are trusting when you run someone else's tool definitions.  The full breakdown is in the rubric below."
  points: 65
  goals:
    - To connect a client to an existing MCP server and show tool discovery followed by a successful invocation
    - To say precisely what MCP standardizes that a hand-rolled tools list does not
    - To keep credentials out of the model's reach and out of the chat, and to name the trust question raised by running someone else's tool definitions
  rubric:
    - weight: 26
      description: "Credentials and Scope"
      preemerging: "A password, key, or token appears in the chat, the configuration file, the code, or the submission."
      beginning: "No secret is exposed, but the writeup does not say where sign-in happened or where the credential is stored."
      progressing: "The writeup says where sign-in happened (browser, device code, or not at all) and where the resulting credential is stored, and shows that it is absent from the configuration and the chat."
      proficient: "As progressing, plus one deliberate narrowing of the server's reach (read-only mode, a tool preset or allowlist, or a project-level rather than global configuration) with the tool list before and after.  A server that needs no sign-in earns this row by explaining why no credential exists and what a public endpoint implies, plus the same narrowing."
    - weight: 34
      description: "Understanding"
      preemerging: "No writeup questions answered."
      beginning: "The questions are answered in general terms that could describe any API."
      progressing: "The writeup says what MCP standardizes, names the trust question, and explains why the tool fired when it did."
      proficient: "As progressing, and each answer points at something in your own transcript or configuration rather than at the protocol in the abstract."
    - weight: 25
      description: "Writeup and Reproducibility"
      preemerging: "No writeup, or one that cannot be followed."
      beginning: "A writeup exists, but a reader could not repeat the connection from it."
      progressing: "The route, the server, the client or configuration, and the commands are recorded well enough to repeat."
      proficient: "Fully reproducible, with the route named at the top and an AI-use disclosure."
    - weight: 10
      description: "Using the Draft Feedback"
      preemerging: "The final submission does not mention the draft feedback."
      beginning: "The feedback is named, but the final work does not show the changes it prompted."
      progressing: "The final work shows some of the feedback applied, with a note naming the changes."
      proficient: "The final submission names the draft feedback that changed the work and shows the change in the writeup, the configuration, or the evidence."
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
  first_draft:
    description: "A complete attempt at the credential, narrowing, and writeup work, scored 1 to 3 in each category. I return written feedback; use it in the final."
    rubric:
      - description: "Credential handling"
        one: "A password, key, or token appears in the chat, the configuration, the code, or the submission."
        two: "No secret is exposed, but the writeup does not say where sign-in happened or where the credential lives."
        three: "The writeup says where sign-in happened and where the credential is stored, and shows it is absent from the configuration and the chat."
      - description: "Scope narrowing"
        one: "No narrowing of the server's reach is attempted."
        two: "A narrowing is named but not shown with evidence."
        three: "One deliberate narrowing is made and the tool list before and after is shown."
      - description: "Writeup questions"
        one: "No writeup questions answered."
        two: "The questions are answered in general terms that could describe any API."
        three: "Each answer points at something in your own transcript or configuration."
      - description: "Reproducibility"
        one: "The route cannot be followed."
        two: "A reader could not repeat the connection from the writeup."
        three: "The route, server, client or configuration, and commands are recorded well enough to repeat, with an AI-use disclosure."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
  readings:
    - rtitle: "MCP: Connecting Agents to Tools and Your Obsidian Vault"
      rlink: "Activities/liascript-mcp.md"
      liapage: true
    - rtitle: "Hugging Face MCP Course (built with Anthropic): protocol, building a server, connecting clients"
      rlink: "https://huggingface.co/learn/mcp-course/"
    - rtitle: "Optional background: MCP, REST, and OAuth 2.0, for what happens behind the sign-in page"
      rlink: "../Tutorials/LocalAgentFromScratch#part-iii-mcp-rest-and-oauth-20"

tags:
  - lab

---

# Lab: Tools and MCP

In the *Tool Use and Function Calling* session you watched a model ask for a tool and your code run it.  In the *MCP* session you saw the same idea standardized.  The Model Context Protocol (MCP) lets a **server** advertise its tools, so that any MCP-aware **client** can discover them at runtime and call them without anyone writing glue code for that particular pairing.  In this lab, we'll take one small, complete step with that idea.  You connect to an MCP server that someone else already wrote, you watch your client discover what it offers, and you make one call.  If the server needs you to sign in, you do that without ever typing a password or key into a chat window or a configuration file.

By the end, you'll have a working connection to a real service, a transcript that shows the protocol doing its job, and an answer to two questions that every agent you build from here on will raise: where does my credential live, and what am I trusting when I run someone else's tools?

## Three Deliverables

This lab has three hand-ins, and the lab is worth 115 points in all. The [course schedule]({{ site.baseurl }}/) lists the date of each one. Each hand-in has its own rubric: the [Part 1 rubric]({{ site.baseurl }}/Assignments/ToolsMCPPart1) (35 points), the first draft rubric below (15 points), and the rubric rows above for the Part 2 final (65 points).

| Deliverable | What you hand in | Points | Rubric |
|---|---|---|---|
| [Part 1]({{ site.baseurl }}/Assignments/ToolsMCPPart1) | A working connection: the tool list, then one successful call, and a question where the tool should not fire | 35 | MCP Round Trip, on the Part 1 page |
| First draft | A complete attempt at the rest: the credential and narrowing evidence and the five writeup questions | 15 | The first draft rubric below |
| Part 2 final | The revised writeup, with a short note on how the draft feedback changed the work | 65 | The rubric rows above |

The first draft is scored 1 to 3 in five categories, for 15 points, and the usual late-work policy applies to it as to all work. I return written feedback on it, and the final is graded partly on how you used that feedback. Part 1 is the connection checkpoint; the draft and the final cover the rest of the lab.

**Project tie-in.** Choose a server, and one tool it offers, that your team's outside partner or project track could use, and say in the writeup how connecting to it would help them. The connection is a first step toward the project, not a separate exercise.

> **Time budget.** Across the three hand-ins, about two hours: thirty minutes to pick a server and connect, thirty to get the transcript you want, and an hour for the writeup.

---

## Choose Your Path

The rubric, the evidence, and the writeup questions are the same on both routes.  What differs is whether you write the client yourself or let an agent configure one for you.  Pick **one** route; you do not need to do both.  The agent on the No-code route is opencode, an AI coding assistant that runs in your terminal and can edit files in the folder you start it in.

| Route | What you do | What you need | Pick this if |
|-------|-------------|---------------|--------------|
| [**Code**]({{ site.baseurl }}/Assignments/ToolsMCPCode) | Write a short Python client (about 30 lines) that connects to a server, lists its tools, and calls one | Python 3 and the `mcp` package; `uvx` or `npx` only if you pick a local server | You want to see the protocol's two steps, discovery and invocation, as lines of code you own |
| [**No-code**]({{ site.baseurl }}/Assignments/ToolsMCPNocode) | Prompt opencode to add an MCP server to your project's configuration, review what it wrote, sign in outside the chat, and use the server's tools from a conversation | opencode, and for the OneNote example, Node.js (for `npx`) and a Microsoft account | You want your attention on *when the agent chooses to call a tool* and on where the credential goes, rather than on the plumbing |

> **Watch out.** Do not read the No-code row as "the version without the hard part."  The hard part of this lab is explaining where your credential lives and why the agent called the tool when it did, and those questions are identical on both routes.

---

## Step 1: Pick a Server

Every server below is one you can use **without creating an OAuth app, registering anything in a developer portal, or pasting a key**.  They fall into three groups by how you sign in.

| Server | What it reaches | How you sign in | Address or command | Route |
|--------|-----------------|-----------------|--------------------|-------|
| **Microsoft Learn** | Search and read Microsoft's documentation | None | `https://learn.microsoft.com/api/mcp` | Either |
| **DeepWiki** | Ask questions about any public GitHub repository | None | `https://mcp.deepwiki.com/mcp` | Either |
| **Grep by Vercel** | Search code across public GitHub repositories | None | `https://mcp.grep.app` | Either |
| **Context7** | Up-to-date library and framework documentation | None | `https://mcp.context7.com/mcp` | Either |
| **Time** (local) | Current time and time-zone conversion | None; runs on your machine | `uvx mcp-server-time` | Either |
| **Filesystem** (local) | Read files in one folder you name | None; runs on your machine | `npx -y @modelcontextprotocol/server-filesystem <folder>` | Either |
| **Notion** | Your Notion pages and databases | Browser sign-in, handled by opencode | `https://mcp.notion.com/mcp` | No-code |
| **Linear** | Issues and projects in Linear | Browser sign-in, handled by opencode | `https://mcp.linear.app/mcp` | No-code |
| **Asana** | Your Asana tasks and projects | Browser sign-in, handled by opencode | `https://mcp.asana.com/sse` | No-code |
| **Atlassian** | Jira and Confluence | Browser sign-in, handled by opencode | `https://mcp.atlassian.com/v1/sse` | No-code |
| **OneNote** (community server) | Your OneNote notebooks, sections, and pages | Device code, in a terminal | `npx -y @softeria/ms-365-mcp-server --preset onenote` | No-code |

The no-sign-in servers are the quickest path and are a fine choice on either route.  One server is enough for this lab.  The browser sign-in servers are only worth picking if you already use that service: the point is to reach your own data, not to create an account for a lab.

> **Why no app registration?**  The browser sign-in servers support *dynamic client registration*.  When opencode first gets a 401 from one of them, it registers itself with the server, opens your browser to the service's own sign-in page, and stores the token it gets back.  The OneNote server ships with its own public client ID and uses the *device code* flow: it prints a short code, you enter that code at Microsoft's sign-in page in your browser, and the server stores the token.  In neither case do you create anything in a developer portal, and in neither case does a secret pass through the chat.  The [MCP, REST, and OAuth 2.0 tutorial]({{ site.baseurl }}/Tutorials/LocalAgentFromScratch#part-iii-mcp-rest-and-oauth-20) explains what is happening behind that sign-in page, if you are curious.

> **OneNote, specifically.**  Microsoft does not publish an official OneNote MCP server.  The example uses `@softeria/ms-365-mcp-server`, an open-source community server, which makes it a good case for the trust question in Part 2.  Sign in with a **personal** Microsoft account, and set `MS365_MCP_TENANT_ID=consumers` so the sign-in survives its first refresh.  A college account may be blocked by an administrator-consent screen.  If you see one, switch to a personal account or pick another server; do not ask IT to approve it for a lab.

> **Avoid for this lab.**  Any server whose instructions start with "register an application," "create an OAuth client," or "paste your personal access token into the config."  Those servers work, but they put a long-lived secret in a place you then have to protect, and that is a different lesson.

---

## Part 2: Both Routes, the Writeup

Answer each question in a short paragraph, and point at your own transcript or configuration as you go.

1. **What MCP standardizes.**  Your client or agent learned the server's tool names, descriptions, and argument schemas at runtime.  What would you have had to write by hand without MCP, and what would break the next time the server added or renamed a tool?
2. **Where the credential lives.**  Where did sign-in happen, where is the resulting token stored, and who can read it?  What would have been different if you had pasted a key into `opencode.json` or into the chat?  For a no-sign-in server: why is there no credential, and what does a public endpoint imply about what you should send it?
3. **How you narrowed it.**  What did you do to limit the server's reach (read-only, a preset, project-level configuration, a single folder), and what disappeared from the tool list when you did?  Include the tool list before and after.
4. **The trust question.**  You ran tool definitions that someone else wrote, and those descriptions go straight into your model's context.  What could a malicious or careless server do with that, and what in your setup limits it?
5. **When the tool fired.**  For your two questions, why did the tool fire, or should it fire, for one and not the other?  Which words in the tool's description made the difference?

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| The client or opencode lists zero tools | The server is not running, the command in the configuration is wrong, or the address is mistyped | For a local server, run its command by hand first and check that it starts.  For a remote one, run `opencode mcp debug <name>` |
| `opencode mcp list` says `No MCP servers configured`, and your `opencode.json` is in this folder | The first listing in a folder opencode has not opened before can come back empty | Run the same command again.  On a second run it lists your server |
| A 401, or a sign-in page that loops | You have not signed in yet, or the token expired | Run `opencode mcp auth <name>` again, or rerun the OneNote `--login` command |
| "Need admin approval" at the Microsoft sign-in | A college account whose administrators restrict third-party apps | Use a personal Microsoft account, or pick another server |
| A local server fails on the first run with `Connection closed` | `uvx` or `npx` was still downloading the server when the client gave up waiting | Run the server's command once by hand (for example `uvx mcp-server-time --help`), then run the client again |
| `uvx: command not found` or `npx: command not found` | uv or Node.js is not installed | Install uv (`python3 -m pip install uv`, with your virtual environment active) or Node.js, or pick a remote server instead |
| `error: externally-managed-environment` from `pip install` | Your operating system manages its own Python and refuses packages installed directly into it, because they could break the tools that depend on it | Install inside a virtual environment, with the commands below this table |
| The agent answers from memory and never calls the tool | The question does not match the tool's description, or the model was not told the tools exist | Ask more specifically, or ask first what tools it has.  Note it in Part 2, question 5: it is a finding, not a failure |
| A local server works on your host but not from inside the course container | Inside a container, `localhost` and the installed programs are the container's own | Run the client, and the server it launches, on the same side of the container wall |

**Fixing `externally-managed-environment`.**  You ran `pip install` outside a virtual environment.  These commands give this lab its own Python and packages, and the last line checks that the SDK loads:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install "mcp>=2"
python3 -c "import mcp.client.streamable_http; print('mcp ok')"
```

You should see `mcp ok`.  Run the `source` line again in each new terminal, before you run your client.  Do not use `--break-system-packages`.

---

## Deliverables

| File or artifact | What it shows | Rubric row |
|------------------|---------------|------------|
| Code: `mcp_client.py` and its full output.  No-code: the reviewed `opencode.json` and the exported session | Discovery, then a successful invocation, and a question where the tool did not fire | MCP Round Trip (35, Part 1) |
| The first draft: a complete attempt at the credential and narrowing evidence and the five writeup questions | A complete attempt at the rest of the lab, submitted on time | First Draft Rubric (15) |
| How you signed in, where the credential is stored (a file listing, not its contents), and the tool list before and after your narrowing | The credential is outside the chat and the config, and the server's reach is deliberate | Credentials and Scope (26) |
| Answers to the five Part 2 questions | What MCP standardizes, what you are trusting, and why the tool fired | Understanding (34) |
| A writeup with the route and the server named at the top, the commands you ran, and an AI-use disclosure | A reader could repeat your connection | Writeup and Reproducibility (25) |
| The draft-feedback note (final) | What the draft feedback changed in the writeup, the configuration, or the evidence | Using the Draft Feedback (10) |
| Submitted on time | The final is submitted by its due date | Submitted on time (5) |

The Part 2 rows are rubric weights out of 100, and the Part 2 final is worth 65 points; the Part 1 (35) and first draft (15) rows are the separate deliverables.

---

## Self-Check Before You Submit

- [ ] The route and the server are named at the top of the writeup.
- [ ] Part 1 (the connection) is submitted on time.
- [ ] The first draft (the credential and narrowing evidence and the five writeup questions) is complete and submitted on time.
- [ ] The final writeup is revised using the draft feedback, with a note naming the feedback that changed the work.
- [ ] The transcript shows the tool list first, and then one successful call with its result.
- [ ] One question where the tool did not fire, or should not, with the reason.
- [ ] No password, key, or token appears anywhere in the submission, the configuration, or the chat.
- [ ] The writeup says where you signed in and where the credential is stored, or why there is none.
- [ ] One narrowing of the server's reach, with the tool list before and after.
- [ ] All five Part 2 questions are answered, each pointing at your own evidence.
- [ ] You signed out and revoked access when you were done (sign-in servers only).
