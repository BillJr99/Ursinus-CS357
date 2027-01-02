---
layout: textbook
permalink: /Tutorials/AgentCLIs
title: 'CS357: Foundations of Artificial Intelligence - Agentic CLI Tools and OpenCode Setup'
redirect_from:
  - /Tutorials/OpenCodeSetup
info:
  coursenum: CS357
  purpose: "To install and compare the major terminal coding agents, stand up a complete opencode configuration, and teach the review discipline their changes demand."
  eyebrow: "Tutorial"
  numbering: false
tags:
- coding-agents
- cli
- tooling
- setup
---

## About This Tutorial

The agent loop you study in this course ships today as a family of **terminal programs**: you describe a goal, the agent reads your files, proposes shell commands and edits, asks permission at the gates, and iterates.  This tutorial installs the major tools from zero, teaches the shared workflow they all follow, and walks opencode end to end.  We take it in this order: **the shared anatomy and the big five -> project context, gates, and modes -> opencode's file, provider, contract, skill, and GitHub -> the local gateway -> VS Code, containers, and unattended agents**.
{: .tb-lede}

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|------|--------------------------|--------------------------|
| **Agent loop** | Observe the environment, plan, use a tool, observe the result, repeat until done | Section 1 |
| **REPL** | An interactive session where you type, the program responds, and you keep going | Section 2 |
| **Permission gate** | A pause point where the tool asks you to approve or refuse an action before it runs | Sections 2, 4, 8 |
| **Permission mode** | A session-wide default that decides which gates still interrupt you | Section 4 |
| **Context file** | A project file (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) read automatically at startup | Section 3 |
| **`opencode.json`** | The one opencode configuration file: providers, permissions, instructions, plugins, tool servers | Sections 5-8 |
| **Scope** | Whether a setting applies to one project or to every project | Section 5 |
| **Provider** | Where models come from: an adapter, an address, and a list of models | Section 6 |
| **Skill** | A directory holding a `SKILL.md`, loaded on demand when its description matches | Section 7 |
| **Plugin** | Code that runs at defined moments and can refuse a tool call outright | Section 7 |
| **Gateway / base URL** | A local proxy between your CLI and any model, so you can swap models without changing the tool | Section 10 |
| **Tailnet** | A private network your own devices join, each with a stable address only your devices can reach | Section 14 |
{: .tb-full}

## The Three Paradigms: Chat, Code, and Cowork

AI assistants have settled into three paradigms, distinguished by **who runs the actions and where those actions land**.  A **chat** assistant is a colleague on the phone: they tell you what to do, you do it.  A **code** agent is a contractor handed the keys to *one room*: they do the work, you approve each consequential step.  A **cowork** agent is an assistant loose in your *whole office*: they open apps and run errands across your desktop.

| Paradigm | What you do | Who runs the actions | Autonomy | Example tools |
|----------|-------------|----------------------|----------|---------------|
| **Chat** | Converse in a window; copy answers and code out yourself | **You** run everything by hand | None | ChatGPT, Claude.ai, LM Studio chat, Ollama chat |
| **Code** | Give a goal in a terminal or IDE; the agent reads, edits, runs tests, and loops | **The agent** acts on your repository, behind gates | Medium-high, gated | Claude Code, opencode, Codex CLI, Gemini CLI, pi, herdr |
| **Cowork** | Delegate general computer and document tasks | The agent drives apps and the desktop | High, task-scoped | Claude Cowork, OpenWork |
{: .tb-full}

The whole of this tutorial lives in the **code** column.  The paradigms mark a ladder of blast radius: chat can only mislead you, code can change your repository, and cowork can touch anything on your machine, so the oversight lessons below matter more as you climb.

---

# Part I: One Anatomy, Many Tools

## 1.  What Every Agentic CLI Shares

Agentic CLIs look different, but every one runs the same agent loop: a **REPL-style chat** in your project directory; **file tools** scoped to it; a **shell tool** that proposes commands; **permission gates** before consequential actions; a **project context file** read at startup; and a growing convergence on **MCP** for external tools.  Once you can drive one, you can drive them all.

| Tool | Maker | Install | Context file | Personality |
|------|-------|---------|--------------|-------------|
| Claude Code | Anthropic | `npm i -g @anthropic-ai/claude-code` (Node 20+) | `CLAUDE.md` | Most fully featured: subagents, a rich MCP ecosystem, fine-grained gates |
| Codex CLI | OpenAI | `npm i -g @openai/codex` | `AGENTS.md` | TOML config naming several providers |
| Gemini CLI | Google | `npm i -g @google/gemini-cli` | `GEMINI.md` | Generous free tier; three-tier skill discovery |
| opencode | opencode.ai | `curl -fsSL https://opencode.ai/install \| bash` | `AGENTS.md` | Most provider-flexible: any OpenAI-compatible backend |
| pi | pi.dev | `npm i -g @mariozechner/pi-coding-agent` | `pi.md` (optional) | Deliberately stripped down: no gates, for low-stakes exploration |
{: .tb-full}

`npm i -g` sometimes wants `sudo`, which installs as root and complains later; a Node version manager (`nvm`) or a container avoids it.

## 2.  The First Session, Step by Step

From zero to a working session, with Claude Code as the example:

<!-- run: id=cs357-tut-agentclis-1 viz=show -->
```bash
node --version                                # 1. confirm Node 20+
npm install -g @anthropic-ai/claude-code      # 2. install
cd ~/projects/my-first-agent-project          # 3. ALWAYS start in the project dir
claude                                        # 4. launch; authenticate when prompted
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentclis-1) <!-- code-viz link -->

Inside the session: describe a small goal, watch the agent read the directory, review each proposed edit and command at its gate, approve or refuse, and iterate.  Shared in-session commands: `/help`, `/clear`, `/model`, and `Ctrl+C` twice to leave.  **Start the tool in the right directory**: the working directory *is* the agent's world, and the most common beginner error is launching from `~` and granting the agent your entire home directory.

## 3.  Project Context Files: Standing Instructions

Every tool reads a **project instruction file** (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) from the project root at startup.  It is the place for standing instructions that survive every session.  A starter worth copying:

```markdown
# Project
One paragraph: what this is, who uses it, what "working" means.

# Conventions
Language version, formatter, test command, naming rules.

# Boundaries
Files and directories to never touch. Secrets never to read or print.

# How to verify
The exact command that proves a change is good: `pytest -q`, `npm test`.
```

Commit that file.  It is the cheapest reliability improvement available, and it is reviewable by your teammates in a pull request like any other code.

## 4.  Permission Gates and Modes

A **gate** is a pause point the harness enforces; a **mode** is a session-wide default that decides which gates still interrupt you.  Calibrate deliberately: auto-approve reads, gate writes, and *always* gate `rm`, `git push`, network calls to new hosts, and anything touching credentials.  A "skip all permissions" mode belongs inside a throwaway container, never on your host.

| Mode | What it does | Gates you still see | Reach for it when |
|------|--------------|---------------------|-------------------|
| **Plan / read-only** | Reads and reasons; changes nothing until you approve | Every write and shell command | Exploring an unfamiliar codebase |
| **Default (ask)** | Acts, but pauses at each consequential gate | Every write, shell command, irreversible action | Ordinary supervised work |
| **Auto-accept edits** | File edits apply without a prompt; shell commands still gate | Shell commands, network calls, `rm`, `git push` | A well-scoped task in a git repo you can `reset` |
| **Full-auto / bypass** | No gates at all | None | Almost never; only in a throwaway container with no network and no credentials |
{: .tb-full}

The labels differ by tool: Claude Code cycles with **Shift+Tab**; Codex has a `--full-auto` flag; Gemini CLI a `--yolo` flag; opencode offers a plan-style review; pi is always full-auto.  A mode is how you *spend your oversight budget*.  The mistake is not picking a permissive mode; it is picking one without matching it to the task's blast radius.

---

# Part II: OpenCode End to End

Every lab this semester runs through **opencode**, and every piece of it is configured in one file.  This part walks the whole setup once.

## 5.  Install opencode and create `opencode.json`

Install the command-line version even if you prefer the desktop window:

| System | Install |
|---|---|
| macOS, Linux, WSL2 | `curl -fsSL https://opencode.ai/install \| bash` |
| Node already present | `npm i -g opencode-ai` |
| Windows, PowerShell | `winget install --id sst.opencode` |
| The course container | Nothing; it is in the image |

Verify in a **new** terminal: `opencode --version`.  If it prints `command not found`, the binary is in `~/.local/bin`, not yet on your `PATH`; add it to `~/.bashrc` or `~/.zshrc`.

`opencode.json` is read from two places, **merged, not replaced**:

| System | Project scope | Global scope |
|---|---|---|
| macOS, Linux, WSL2 | `opencode.json` at the repository root | `~/.config/opencode/opencode.json` |
| Windows | `opencode.json` at the repository root | `%USERPROFILE%\.config\opencode\opencode.json` |

Create the global file first, so every project inherits a working model:

<!-- run: id=cs357-tut-opencodesetup-1 viz=show -->
```bash
mkdir -p ~/.config/opencode
cat > ~/.config/opencode/opencode.json <<'JSON'
{
  "$schema": "https://opencode.ai/config.json"
}
JSON
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-opencodesetup-1) <!-- code-viz link -->

Check that it parses after each hand edit: `python3 -m json.tool ~/.config/opencode/opencode.json`.  opencode treats a malformed file like a missing one.

## 6.  Adding a Provider

A provider tells opencode where models come from: `npm` is the adapter, `options` holds the address and credential, and `models` lists what the endpoint serves.  The course runs on **Ollama**, so nothing leaves your laptop and nothing costs money.

<!-- run: id=cs357-tut-opencodesetup-3 viz=show -->
```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "llama3.2": { "name": "llama3.2 (local)" }
      }
    }
  }
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-opencodesetup-3) <!-- code-viz link -->

**The address rule.**  Use `http://localhost:11434/v1` when opencode runs on the same machine as Ollama.  Use `http://host.docker.internal:11434/v1` when opencode runs **inside a container**, because `localhost` inside a container means the container, where nothing is listening.

Run `/models` to confirm.  An empty list is almost always a file named `config.json`, a file in neither location, or JSON that does not parse; check the name first.

**An external provider, if you ever add one.**  Nothing in this course requires a paid provider.  Any OpenAI-compatible service wires up the same way; only the address, key, and model names change.  The file holds the **name** of a variable, never its value:

```json
{
  "provider": {
    "acmeai": {
      "npm": "@ai-sdk/openai-compatible",
      "options": { "baseURL": "https://api.acme.example/v1", "apiKey": "{env:ACME_API_KEY}" },
      "models": { "acme-medium": { "name": "Acme Medium" } }
    }
  }
}
```

Set the value in your shell (`export ACME_API_KEY=...`) or a `chmod 600` file (`{file:~/.secrets/acme-key}`); a config file that contains a key is a key you have committed.  For a sign-in service, run `/connect`: the credential goes into opencode's own store, never into `opencode.json`, which is what makes the file safe to commit.
### OpenCode v2: a custom provider through an AI gateway

On **OpenCode v2** the block is spelled differently: `providers` (plural), the adapter under `package`, the address under `settings`, and the credential in an `env` list.  Write it to `~/.config/opencode/opencode.jsonc`:

<!-- run: id=cs357-tut-opencodesetup-6 viz=show -->
```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "custom": {
      "name": "Custom AI",
      "env": ["MY_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "YOUR URL HERE"
      },
      "models": {
        "cloudflare_ai_gateway.anthropic/claude-sonnet-5": {
          "name": "Claude Sonnet 5 (Custom AI)"
        }
      }
    }
  },
  "model": "custom/cloudflare_ai_gateway.anthropic/claude-sonnet-5"
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-opencodesetup-6) <!-- code-viz link -->

Then `opencode service set env MY_API_KEY "..."` and `opencode service start`.  The file names the variable, never its value.

## 7.  Add a Skill and a Plugin

A **skill** adds instructions the model may load; a **plugin** adds code that runs whether the model likes it or not.  A skill is a directory holding a `SKILL.md`; there is no install command, because opencode reads each `SKILL.md` and offers the skill when its `description` matches.  Put project skills in `.agents/skills/` and user skills in `~/.config/opencode/skills/`.  Two rules cause almost every failure: the directory name must match `name:`, and the `description` names the occasion, not the topic.  [Agent Skills and Plugins]({{ site.baseurl }}/Tutorials/AgentSkills) covers authoring one worth installing.

A plugin is JavaScript or TypeScript that runs at defined moments and can refuse a tool call.  This optional one queries each provider on startup and fills the `models` map, so you do not hand-edit it after every `ollama pull`.  It needs opencode 1.18.29+ on v1 or 2.0.x on v2.  Restart opencode after adding a plugin.

<!-- run: id=cs357-tut-opencodesetup-14 viz=show -->
```json
{
  "plugin": [
    "git+https://github.com/BillJr99/opencode-auto-models.git"
  ]
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-opencodesetup-14) <!-- code-viz link -->

## 8.  Write `AGENTS.md` and Close the Permission Gates

`AGENTS.md` is a Markdown file at the project root holding the standing instructions you would otherwise retype every session.  opencode reads it **on its own**; the `instructions` key in `opencode.json` names *additional* files to load alongside it.  The two are not alternatives.

A **permission** entry is a gate the harness enforces, so the model does not get a vote:

<!-- run: id=cs357-tut-opencodesetup-10 viz=show -->
```json
{
  "permission": {
    "*": "ask",
    "bash": {
      "*": "ask",
      "git *": "allow",
      "rm *": "deny"
    },
    "edit": "ask"
  }
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-opencodesetup-10) <!-- code-viz link -->

Values are `allow`, `ask`, or `deny`; keys are tool names (`bash`, `edit`, `read`, `webfetch`, `skill`).  **The last matching rule wins.**  Reverse the `git *` and `rm *` lines and `"*": "ask"` swallows the git rule.  Git is allowed unattended on purpose: it is how the project stays reversible.  This block stays on; the answer to "this is a lot of prompts" is a better permission block, not a flag that allows all of them.  Restart opencode after editing it.

## 9.  Reach GitHub, Two Ways

An agent files issues, opens pull requests, and reads review comments.  There are two routes, and your permission rules care about the difference.

**Route one, `gh` through the shell.**  The GitHub CLI is a command, so the agent reaches it through its shell tool, where your permission rules already apply.  Install it (`brew install gh`, `winget install --id GitHub.cli`), then `gh auth login`.  A **401** is about identity (re-run `gh auth login`); a **403** is about permission (`gh auth refresh -s <scope>`).  Give the agent a token scoped to one repository, never your personal one.

**Route two, the GitHub MCP server.**  A tool server advertises each operation as a named tool, so the agent calls `github_create_issue` rather than composing a command line, and your rules match one spelling:

```json
{
  "mcp": {
    "github": {
      "type": "remote",
      "url": "https://api.githubcopilot.com/mcp/",
      "oauth": false,
      "headers": { "Authorization": "Bearer {env:GITHUB_SCRATCH_PAT}" }
    }
  }
}
```

Put this block in the **project** `opencode.json` of the repository it serves; a global tool server is advertised in every project and spends context whether or not you use it.  Name the variable after what its token can reach.

---

## The Agent Block: From System Prompt to Agent Definition {#the-agent-block}

Passing personas and temperatures as arguments breaks down as soon as a team needs repeatable agents with hard boundaries.  In opencode, the `agent` map in `opencode.json` declares those choices in a versioned file.  The *Prompt Engineering as Agent Design* deck introduces the idea; this is the reference.

| Key | What it sets | Why it matters |
|---|---|---|
| `description` | One sentence on when to use this agent | Required; primary agents route subagent calls from it |
| `prompt` | System prompt (inline or file) | Versioned persona from the prompt-engineering deck |
| `model` | `provider/model` (e.g., `ollama/llama3.2`) | Per-agent model choice from the prompt-engineering deck |
| `temperature`, `top_p` | Sampling dials | Low for checks, higher for brainstorming; change one at a time |
| `permission` | `allow`, `ask`, or `deny` per tool | Enforced by code; an instruction can be argued with, a `deny` cannot |
| `mode` | `primary` or `subagent` | Direct chat vs called by another agent (`@reviewer`) |
| `steps` | Maximum iterations | Hard stop condition so a confused agent halts |

## Three Agents, Three Jobs

```json
{
  "agent": {
    "reviewer": {
      "description": "Reviews a change for correctness and clarity. Never edits.",
      "mode": "subagent",
      "model": "ollama/llama3.2",
      "temperature": 0.1,
      "permission": { "read": "allow", "edit": "deny", "bash": "deny" },
      "prompt": "You review changes. Report what you find. Change nothing."
    },
    "builder": {
      "description": "Implements a written spec inside artifact/. Use after a plan is approved.",
      "mode": "primary",
      "model": "ollama/llama3.2",
      "temperature": 0.4,
      "steps": 40,
      "permission": { "read": "allow", "edit": "allow", "bash": "ask" },
      "prompt": "Implement spec.md inside artifact/ and nowhere else."
    },
    "planner": {
      "description": "Proposes an approach and stops. Never writes to disk.",
      "mode": "subagent",
      "temperature": 0.7,
      "permission": { "read": "allow", "edit": "deny", "bash": "deny" },
      "prompt": "Propose an implementation, then stop. Do not edit anything."
    }
  }
}
```

`reviewer` uses low temperature (`0.1`) and denies `edit` so it reports rather than silently fixing; `builder` keeps `bash` on `ask` as the permission gate; `planner` explores at `0.7` with zero write access and inherits the default `model`.

A teammate copies `builder`, rewrites the prompt, and leaves `"bash": "ask"` untouched.  What is the strongest reason this is fine?

a)  It is not fine; every agent should set `bash` to `deny`
b)  `ask` preserves the gate, so the copy inherits a deliberate capability boundary
c)  It is fine because the prompt changed
d)  It is fine because the temperature is unchanged

<details markdown="1"><summary>Answer</summary>

**b)** `ask` preserves the gate, so the copy inherits a deliberate capability boundary.  The prompt is a request the model can argue with; the permission entry is enforced by the harness, and leaving it at `ask` keeps that boundary intact.

</details>

Subagents keep both **context** (intermediate reads stay out of the primary agent's window) and **blast radius** (a caller cannot lend capabilities a subagent lacks) small.  *Orchestration and Multi-Agent Patterns* covers sequencing them.

---

# Part III: The Local Gateway

## 10.  One Address, Three Ways to Write It

Every local endpoint is reachable at one of three addresses, and picking the wrong one produces a connection error that looks like a broken install.  The rule: **`localhost` means the machine this process is running on.**

| Where the CLI runs | Ollama | OpenWebUI | LiteLLM gateway |
|---|---|---|---|
| Natively on your laptop | `http://localhost:11434/v1` | `http://localhost:3000/api/v1` | `http://localhost:4000/v1` |
| Inside a container | `http://host.docker.internal:11434/v1` | `http://host.docker.internal:3000/api/v1` | `http://host.docker.internal:4000/v1` |
{: .tb-full}

On Linux, `host.docker.internal` has to be requested with `--add-host=host.docker.internal:host-gateway`.  Ollama listens on `127.0.0.1` only by default; a container cannot reach that even with the right hostname, so start it as `OLLAMA_HOST=0.0.0.0 ollama serve` on your own laptop.

Pointing a commercial CLI at the local gateway is two environment variables:

<!-- run: id=cs357-tut-agentclis-4 viz=show -->
```bash
export ANTHROPIC_BASE_URL=http://localhost:4000   # redirect all API calls to local gateway
export ANTHROPIC_API_KEY=sk-litellm-local         # dummy key accepted by the local proxy
claude        # now running against local models through the gateway
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentclis-4) <!-- code-viz link -->

The other tools take the same redirect in their own config: Codex in `~/.codex/config.toml`, Aider in `~/.aider.conf.yml`, opencode and pi through their provider blocks.  With Ollama, OpenWebUI, and the gateway all registered, re-ask the same question through each: the same answer everywhere means the model; different answers mean your retrieval or routing.

---

# Part IV: VS Code, Containers, and Unattended Agents

## 11.  Driving Agents from VS Code

Three levels of integration.  **The integrated terminal** (Ctrl+`) runs any CLI with zero configuration.  **Official extensions** for Claude Code and Codex surface the session in a panel and render changes in the native change view.  **Editor-native agents** such as KiloCode live inside VS Code with language-server access.  Start with level one; you debug best in the layer you understand.

## 12.  Containerized Invocation

The course runs every CLI tool inside a dedicated container with an identity directory, the shared workspace, and an optional read-only skills directory.  The standard pattern:

<!-- run: id=cs357-tut-agentclis-9 viz=show -->
```bash
docker run --rm -it \
  --add-host=host.docker.internal:host-gateway \
  -v "$HOME/agents/commercial/claude/home:/home/agent" \
  -v "$HOME/agents/workspace:/workspace" \
  -w /workspace \
  commercial-ai:latest claude
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentclis-9) <!-- code-viz link -->

`--rm` deletes the container on exit; `--add-host` reaches the host gateway; the `-v` mounts keep settings persistent and scope the world to the workspace; `-w /workspace` makes that the working directory.  The [Introduction to Docker]({{ site.baseurl }}/Tutorials/Docker) and [the course container]({{ site.baseurl }}/Tutorials/CourseContainer) tutorials build the image and explain each flag.

## 13.  Terminal Multiplexing: Sessions That Outlive Your Connection

A **terminal multiplexer** (`tmux` or `screen`) runs your shell inside a persistent server not tied to your terminal, so you can detach the view without stopping the work.

<!-- run: id=cs357-tut-agentclis-10 viz=show -->
```bash
tmux new -s agents        # start a persistent session named "agents"
claude                    # launch a long agent task inside it

# press Ctrl-b then d      -> DETACH: the view closes, the agent keeps running

# ... close your laptop, ride the train, open it again ...
tmux attach -t agents     # REATTACH from anywhere, even a fresh SSH login
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentclis-10) <!-- code-viz link -->

## 14.  Reaching the Machine: The Network Step

To get back to the machine from outside your network, do not port-forward or publish a public IP.  A **tailnet** (Tailscale, built on WireGuard) gives each of your devices a stable `100.x` address that only your other devices can reach, with no router change and no open port.

<!-- run: id=cs357-tut-agentclis-11 viz=show -->
```bash
curl -fsSL https://tailscale.com/install.sh | sh   # macOS and Windows have installers instead
sudo tailscale up                                  # opens a browser once, to sign in
tailscale ip -4                                    # prints this machine's tailnet address
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-agentclis-11) <!-- code-viz link -->

Install Tailscale on your phone, sign in with the same account, and `ssh you@100.92.14.7` works from anywhere.  A tailnet address belongs to the **device**, not the network, so it survives a Wi-Fi-to-cellular handoff.  A tailnet is a route, not a permission boundary: set `OPENCODE_SERVER_PASSWORD` even on a private tailnet.

## 15.  herdr: An Agent-Aware Multiplexer

`tmux` is agent-*ignorant*: a pane running Claude Code is just bytes on a screen.  **herdr** adds agent awareness: a persistent headless server keeps every pane alive, and a TUI client shows whether each agent is **blocked**, **working**, or **done**.  Learn plain `tmux` first; reach for herdr when "which one needs me?" becomes the real question.

## 16.  The "Walk Away and Come Back" Discipline

Persistence cuts both ways: **detaching does not pause an agent.**  It keeps reading, editing, running commands, and spending tokens while you are gone.  Before you walk away, set the permission **mode** deliberately and prefer the scoped container from Section 12, with no credentials and a workspace you can `git reset`.  *The less you are watching, the more the environment, not your attention, has to keep the agent safe.*

---

## Exercises

1.  *Install two.*  Install Claude Code plus one other tool from the table, authenticate both, and run the same small task in a fresh directory.  Keep both transcripts and write one paragraph comparing how the two tools handled permission gates or file reads.  *You've succeeded when:* each transcript shows the full exchange and your comparison names at least one concrete difference.

2.  *Break it on purpose, three ways.*  Starting from a working opencode setup, cause each failure and record the symptom: rename `opencode.json` to `config.json`; delete a closing brace; name a skill directory something that does not match its `name:` field.  *You've succeeded when:* you recognize all three on sight.

## Reflection Prompt

**Personal level:** These tools place a capable agent one keystroke from your filesystem, and the differences between them are mostly differences in how much friction they put between intention and action.  After today, where do you personally want that friction?

**Technical level:** The working directory, the context file, and the permission gates form a three-layer scoping system.  Describe what each layer controls and what breaks if you remove any one of them.

**Societal level:** The models these tools connect to are trained on data you did not consent to, by companies whose values you did not set, on infrastructure you do not own.  Is your answer about friction the same for the students you might someday supervise?

## Where This Goes Next

*Your AI Workbench* builds the container these agents run in.  *Coding Agents* takes the permission block apart and drives the issue-to-pull-request loop.  *Agent Skills and Plugins* designs a skill worth writing.  *MCP* explains what a tool server buys you.  *Introduction to Docker* and *Terminal and Filesystem Isolation* build the container from first principles.

## Further Reading

- Each tool's official docs: docs.anthropic.com (Claude Code), the Codex CLI repository, the Gemini CLI repository, opencode.ai, pi.dev.
- opencode documentation, [opencode.ai/docs](https://opencode.ai/docs/): the configuration reference, provider list, and permissions page.  When this tutorial and the documentation disagree, the documentation is newer.
- The Model Context Protocol site (modelcontextprotocol.io); **herdr** (github.com/ogulcancelik/herdr); **tmux** (github.com/tmux/tmux/wiki); **Tailscale** (tailscale.com/kb).
- W. Mongan, "Building a Private AI Stack" (billmongan.com, May 2026): the containerized invocation and gateway routing patterns in full.
