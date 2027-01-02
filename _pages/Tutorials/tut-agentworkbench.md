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
- mcp
---

## About This Tutorial
**What you build.**  One folder holding a rule file, a permission gate, a hook, a skill, an MCP server, a subagent reviewer, a task card, a handoff note, and a no-model cron check.  The folder checks itself, inside a throwaway container.
**What you need.**  The [course container]({{ site.baseurl }}/Tutorials/CourseContainer) with OpenCode; two local models, for example `llama3.1:8b` and `qwen2.5:3b`; a global `opencode.json` pointed at Ollama, using `http://host.docker.internal:11434/v1` inside the container ([Agentic CLI Tools]({{ site.baseurl }}/Tutorials/AgentCLIs)).
**Where each piece was taught.**  Rule file, card, and handoff: the [agent templates]({{ site.baseurl }}/files/agent-templates/README.md).  Gate and hook: [Coding Agents](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-codingagents.md), Part IIb.  Skill: [Agent Skills and Plugins]({{ site.baseurl }}/Tutorials/AgentSkills).  Agent block: [Prompt Engineering as Agent Design](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-promptengineering.md), Part IId.  Tool server: [Agent Frameworks]({{ site.baseurl }}/Tutorials/AgentFrameworks), Part II.
Only Step 7 needs a model.  Steps 0 through 6 and Step 8 use the shell alone.

## 0.  Folder
From the project root:
```bash
mkdir -p artifact tasks checks .opencode/plugins .agents/skills/card-check
printf 'The pieces are wired here.\n' > artifact/hello.txt
```
**Check:** `cat artifact/hello.txt` prints the line, and `test -d .agents/skills/card-check && echo SKILL DIR READY` prints `SKILL DIR READY`.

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
Goal: turn this folder into one small agent system that checks itself, starting from artifact/hello.txt.
Done when:
- [ ] `AGENTS.md` names the three entry files
- [ ] `bash checks/card-check.sh` prints `CARD CHECK OK`
- [ ] the hook refuses an edit outside `artifact/` and a read of `.env`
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
    "*": "ask", "read": "allow", "edit": "ask", "task": "allow",
    "bash": { "git *": "allow", "bash checks/*": "allow", "cat *": "deny", "rm *": "deny" }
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
**Check:** `python3 -m json.tool opencode.json >/dev/null && echo CONFIG OK` prints `CONFIG OK`, and `grep '"rm \*"' opencode.json` prints the deny rule.  The last match wins.

## 4.  Hook
Create `.opencode/plugins/guard.js`.  OpenCode passes absolute paths, so the guard resolves them against the project folder before comparing, and it watches `read`, `write`, and `edit`:
```javascript
import path from "node:path";
export default {
  id: "cs357-card-guard",
  async server() {
    return { "tool.execute.before": async (input, output) => {
      const abs = path.resolve(process.cwd(), String((output.args && output.args.filePath) || ""));
      const art = path.resolve(process.cwd(), "artifact") + path.sep;
      if (["read", "write", "edit"].includes(input.tool) && path.basename(abs) === ".env")
        throw new Error("Blocked by .opencode/plugins/guard.js: never touch .env");
      if (["write", "edit"].includes(input.tool) && !abs.startsWith(art))
        throw new Error("Blocked by .opencode/plugins/guard.js: edits stay inside artifact/");
    } };
  },
};
```
**Checks:** call the exported hook twice with the same shape, once inside and once outside `artifact/`:
```console
$ node --input-type=module -e "import('./.opencode/plugins/guard.js').then(async m => { const g = await m.default.server(); await g['tool.execute.before']({tool:'edit'}, {args:{filePath:process.cwd()+'/artifact/note.txt'}}); console.log('ALLOWED'); }).catch(e => { console.error(e.message); process.exit(2); })"
ALLOWED
$ node --input-type=module -e "import('./.opencode/plugins/guard.js').then(async m => { const g = await m.default.server(); await g['tool.execute.before']({tool:'edit'}, {args:{filePath:process.cwd()+'/HANDOFF.md'}}); console.log('ALLOWED'); }).catch(e => { console.error(e.message); process.exit(2); })" || echo "hook exit=$?"
Blocked by .opencode/plugins/guard.js: edits stay inside artifact/
hook exit=2
```
A shell command such as `cat .env` never reaches this hook, which sees tool calls.  The `cat *` deny rule in `opencode.json` stops that one.  Other commands that can print a file, such as `head .env`, fall to the `ask` rule, so read what you approve.

## 5.  Skill and MCP server
Create `.agents/skills/card-check/SKILL.md`:
```markdown
---
name: card-check
description: Use when asked to check a card or report its state.
---
Run `bash checks/card-check.sh`; report its line and every Done box, then stop.
```
Create `server.py`.  Markdown boxes arrive in both cases, so it counts `- [X]` and `- [x]`:
```python
from pathlib import Path
from mcp.server.mcpserver import MCPServer
server = MCPServer("cs357-card")
def card_status(card="tasks/001-link-the-pieces.md"):
    """Return the checked and unchecked Done boxes in a task card."""
    text = Path(card).read_text()
    done = text.count("- [X]") + text.count("- [x]")
    return f"{done} done, {text.count('- [ ]')} to go"
server.tool()(card_status)
if __name__ == "__main__":
    server.run(transport="stdio")
```
Install the SDK (`pip install 'mcp>=2.3,<3'`).  **Checks:** `test -f .agents/skills/card-check/SKILL.md && echo SKILL PRESENT`; the stdio tools list; and a card with one lower-case box:
```console
$ printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}' '{"jsonrpc":"2.0","method":"notifications/initialized"}' '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | python3 server.py
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Return the checked and unchecked Done boxes in a task card.","inputSchema":{"properties":{"card":{"default":"tasks/001-link-the-pieces.md","type":"string"}},"type":"object"},"name":"card_status"}]}}
$ printf '# t\n\nDone:\n- [x] one\n- [X] two\n- [ ] three\n' > artifact/sample-card.md
$ python3 -c 'import server; print(server.card_status("artifact/sample-card.md"))'
2 done, 1 to go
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
**Check:** `cat HANDOFF.md` shows state, done, and next, and `bash checks/card-check.sh` prints:
```console
opencode.json parses
CARD CHECK OK
```
The course image has no cron daemon, so the host schedules a `docker exec` into a container you keep open:
```console
$ docker exec cs357-work sh -c 'cd /workspace && bash checks/card-check.sh >> checks/card-check.log 2>&1'
$ docker exec cs357-work cat checks/card-check.log
opencode.json parses
CARD CHECK OK
```
Host crontab line: `*/5 * * * * docker exec cs357-work sh -c 'cd /workspace && bash checks/card-check.sh >> checks/card-check.log 2>&1'`.  The path is `/workspace`, the mount point in the [course container]({{ site.baseurl }}/Tutorials/CourseContainer).

## 7.  Review by a second model
Ask the primary agent to call the reviewer by name, the way OpenCode 1.19.6 launches a subagent:
```console
$ opencode run --agent build '@reviewer Read tasks/001-link-the-pieces.md. For each Done when box, answer met or not met with one line of evidence. Change nothing.'
```
The command has no `--auto`.  The `task` rule in `opencode.json` allows the call to the reviewer, and the reviewer itself denies `edit` and `bash`.  **Check:** `ollama list` shows both models, and `grep -c '"mode": "subagent"' opencode.json` prints `1`.

## 8.  Whole-system check
The card check covers the files and the gate, Step 4 covers the hook, Step 5 covers the MCP server, and Step 7 is the only step that needs a model.  When all of them answer, commit the folder in your throwaway clone and remove the container.
