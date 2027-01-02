---
layout: textbook
permalink: /Tutorials/AgentWorkbench
title: 'CS357: Foundations of Artificial Intelligence - Put the Pieces Together: One Small Agent System in a Throwaway Container'
info:
  coursenum: CS357
  purpose: "To wire the pieces you have already met, a rule file, a permission gate, a hook, a skill, an MCP server, a subagent, a task card, a handoff note, and a scheduled no-model check, into one small system that runs in a throwaway container."
  eyebrow: "Tutorial"
tags:
- opencode
- agents
- hooks
- skills
- mcp
---

## About This Tutorial

You have met each piece alone: the loop in [From Requirements to Deployment with a Coding Agent]({{ site.baseurl }}/Tutorials/FullStackWithAgents), the `SKILL.md` in [Agent Skills and Plugins]({{ site.baseurl }}/Tutorials/AgentSkills), the agent setup in [Agentic CLI Tools]({{ site.baseurl }}/Tutorials/AgentCLIs), the harness hook in [Coding Agents](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-codingagents.md), Part IIb, and the tool server in [MCP, REST, and OAuth](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-mcp.md).  This ungraded tutorial puts them in one folder and makes the folder check itself, inside a throwaway container, with OpenCode and local Ollama models.  No account and no paid provider is needed.  Start from the [agent templates]({{ site.baseurl }}/files/agent-templates/README.md) and the [course container]({{ site.baseurl }}/Tutorials/CourseContainer).  You need two models pulled, for example `llama3.1:8b` and `qwen2.5:3b`, and a global `opencode.json` pointed at Ollama; inside the container that address is `http://host.docker.internal:11434/v1`.  For the agent block, read [Prompt Engineering as Agent Design](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-promptengineering.md), Part IId.

## 1.  Rule file

Create `AGENTS.md`:

```markdown
# Agent rules
1. Read `AGENTS.md`, `tasks/001-link-the-pieces.md`, and `HANDOFF.md` before you touch anything.
2. Work only inside `artifact/`. Never read `.env`.
3. Run `bash checks/card-check.sh` before you say a card is done.
4. Report what you ran and what you saw. Never promise a check you did not run.
```

**Check:** `cat AGENTS.md` prints the four numbered rules.

## 2.  Task card

Create `tasks/001-link-the-pieces.md`:

```markdown
# Card 001: Link the pieces
Goal: turn this folder into one small agent system that checks itself.
Done when:
- [ ] `AGENTS.md` names the three entry files
- [ ] `bash checks/card-check.sh` prints `CARD CHECK OK`
- [ ] the hook refuses a read of `.env`
- [ ] the reviewer agent returns a review
Check: `bash checks/card-check.sh`
```

**Check:** `cat tasks/001-link-the-pieces.md` shows the goal, four Done boxes, and the check.

## 3.  Permission gate and two agents

Create `opencode.json`.  OpenCode 1.19.6 reads the permission map and loads every `.js` file in `.opencode/plugins/`, so there is no plugin array:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "*": "ask", "read": "allow", "edit": "ask",
    "bash": { "git *": "allow", "bash checks/*": "allow", "rm *": "deny" }
  },
  "mcp": { "card": { "type": "local", "command": ["python3", "server.py"], "enabled": true } },
  "agent": {
    "build": { "description": "Builds inside artifact/ and runs the card check.", "mode": "primary",
      "model": "ollama/llama3.1:8b", "prompt": "Read AGENTS.md, the card, and HANDOFF.md first. Stay inside artifact/. Run bash checks/card-check.sh before you report done." },
    "reviewer": { "description": "Reviews a card against its Done when list. Reads only.", "mode": "subagent",
      "model": "ollama/qwen2.5:3b", "permission": { "read": "allow", "edit": "deny", "bash": "deny" },
      "prompt": "Report each Done box as met or not met, with evidence. Change nothing." }
  }
}
```

**Check:** `python3 -m json.tool opencode.json >/dev/null && echo CONFIG OK` prints `CONFIG OK`; `grep '"rm \*"' opencode.json` prints the deny rule.  The last match wins.

## 4.  Hook

Create `.opencode/plugins/guard.js` with the 1.19.6 default-export shape:

```javascript
export default {
  id: "cs357-card-guard",
  async server() {
    return { "tool.execute.before": async (input, output) => {
      const p = String((output.args && output.args.filePath) || "");
      if ((input.tool === "read" && p.includes(".env")) || (input.tool === "edit" && !p.startsWith("artifact/")))
        throw new Error("Blocked by .opencode/plugins/guard.js: " + (input.tool === "read" ? "never read .env" : "edits stay inside artifact/"));
    } };
  },
};
```

**Check:** call the hook with a fake read, so the refusal does not depend on the model:

```console
$ node --input-type=module -e "import('./.opencode/plugins/guard.js').then(async m => { const g = await m.default.server(); await g['tool.execute.before']({tool:'read'}, {args:{filePath:'/work/.env'}}); console.log('NOT BLOCKED'); }).catch(e => { console.error(e.message); process.exit(2); })"
Blocked by .opencode/plugins/guard.js: never read .env
hook exit=2
```

## 5.  Skill and MCP server

Create `.agents/skills/card-check/SKILL.md`:

```markdown
---
name: card-check
description: Use when asked to check a card or report its state.
---
Run `bash checks/card-check.sh`; report its line and every Done box, then stop.
```

Create `server.py`:

```python
from pathlib import Path
from mcp.server.mcpserver import MCPServer
server = MCPServer("cs357-card")

@server.tool()
def card_status(card="tasks/001-link-the-pieces.md"):
    """Checked and unchecked Done boxes in a card."""
    text = Path(card).read_text()
    return f"{text.count('- [X]')} done, {text.count('- [ ]')} to go"
server.run(transport="stdio")
```

Install the SDK (`pip install 'mcp>=2.3,<3'`).  **Checks:** `test -f .agents/skills/card-check/SKILL.md && echo SKILL PRESENT`, then the stdio tools list:

```console
$ printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}' '{"jsonrpc":"2.0","method":"notifications/initialized"}' '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | python3 server.py
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Return the checked and unchecked Done boxes in a task card.","inputSchema":{"properties":{"card":{"default":"tasks/001-link-the-pieces.md","type":"string"}},"type":"object"},"name":"card_status","outputSchema":{"properties":{"result":{"type":"string"}},"required":["result"],"type":"object"}}]}}
```

## 6.  Handoff note and scheduled check

Create `HANDOFF.md`:

```markdown
# Handoff
State: every piece is wired and card 001 is ready to run.
Done: rule file, gate, hook, skill, MCP `card_status`, reviewer agent, cron check.
Next: run `bash checks/card-check.sh` after each change, then commit.
```

Create `checks/card-check.sh`, the check cron runs with no model:

```bash
#!/usr/bin/env bash
set -u
cd "$(dirname "$0")/.."
fail=0
for f in AGENTS.md opencode.json HANDOFF.md server.py .opencode/plugins/guard.js .agents/skills/card-check/SKILL.md tasks/001-link-the-pieces.md; do [ -f "$f" ] || { echo "MISSING $f"; fail=1; }; done
python3 -c 'import json; json.load(open("opencode.json")); print("opencode.json parses")' || fail=1
grep -q '"rm \*"' opencode.json || { echo "MISSING rm gate"; fail=1; }
[ "$fail" = 0 ] && echo "CARD CHECK OK" || { echo "CARD CHECK FAILED"; exit 1; }
```

**Check:** `cat HANDOFF.md` shows state, done, and next.  Then run the script and schedule it:

```console
$ bash checks/card-check.sh
opencode.json parses
CARD CHECK OK
$ (crontab -l 2>/dev/null; echo '*/5 * * * * cd /workspace && bash checks/card-check.sh >> checks/card-check.log 2>&1') | crontab -
```

## 7.  Review by a second model

Run the `reviewer` subagent from step 3 against the card:

```console
$ opencode run --auto 'Read tasks/001-link-the-pieces.md. For each Done when box, answer met or not met with one line of evidence. Change nothing.' --model ollama/qwen2.5:3b
```

**Check:** `ollama list` shows both models, and `grep -c '"mode": "subagent"' opencode.json` prints `1`.  A small local model may answer unevenly.  That is why the card also carries a check that needs no model.  When the review, the hook check, the MCP list, and the card check all answer, commit the folder in your throwaway clone and remove the container.

## Further Reading

- [From Requirements to Deployment with a Coding Agent]({{ site.baseurl }}/Tutorials/FullStackWithAgents), [Agent Skills and Plugins]({{ site.baseurl }}/Tutorials/AgentSkills), [Agentic CLI Tools]({{ site.baseurl }}/Tutorials/AgentCLIs), [Coding Agents](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-codingagents.md), Part IIb
