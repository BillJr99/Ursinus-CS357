---
layout: assignment
permalink: /Assignments/ToolsMCPPart1
title: "CS357: Foundations of Artificial Intelligence - Lab: Tools and MCP, Part 1: The Round Trip"

info:
  coursenum: CS357
  purpose: "To connect an agent to a tool server someone else wrote, and to show the protocol's two steps, discovery and invocation, working."
  tilt:
    task: "Connect to an existing MCP server from a short Python client (code route) or by prompting opencode to configure it (no-code route), list the server's tools, call one, and show a question where the tool should not fire."
    criteria: "I assess a working discover-then-invoke round trip. The rubric below spells out the row."
  points: 35
  goals:
    - To connect a client to an existing MCP server and show tool discovery followed by a successful invocation
  rubric:
    - weight: 95
      description: "MCP Round Trip"
      preemerging: "No MCP server is connected, or the connection is configured but never used."
      beginning: "A server is connected and some output is shown, but the transcript does not show discovery and invocation as separate steps."
      progressing: "A transcript shows the client listing the server's tools and then one successful call with its result."
      proficient: "As progressing, plus one input or question that should not need the tool, with evidence that the tool was not called for it.  On the code route the evidence is the client's own output; on the no-code route it is the exported opencode session, where each tool call appears as its own entry."

    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
tags:
  - lab

---
This is the first hand-in of the [Tools and MCP lab]({{ site.baseurl }}/Assignments/ToolsMCP). The server choices, the steps, and the choice between the code and no-code routes are on that page; this page only says what to hand in and how to check it. The first draft and the final are separate hand-ins, and the [course schedule]({{ site.baseurl }}/) lists the date of each one.

## What to Hand In

| File or artifact | What it shows |
|------------------|---------------|
| Code: `mcp_client.py` and its full output.  No-code: the reviewed `opencode.json` and the exported session | Discovery, then a successful invocation, and a question where the tool did not fire |

## Self-Check Before You Submit

- [ ] The route and the server are named at the top of my submission.
- [ ] The transcript shows the tool list first, and then one successful call with its result.
- [ ] One question where the tool did not fire, or should not, with the reason.
- [ ] No password, key, or token appears anywhere in the submission, the configuration, or the chat.
