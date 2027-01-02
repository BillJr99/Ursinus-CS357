---
layout: textbook
permalink: /Tutorials/ShellLater
title: 'CS357: Foundations of Artificial Intelligence - Shell: Later in the Course'
info:
  coursenum: CS357
  purpose: "The optional shell material from the Setup and Shell tutorial: processes, agent folder permissions, Oh My Pi, OpenWebUI, a hosted endpoint, herdr, GitHub reading tools and command-line references."
  eyebrow: "Tutorial"
tags:
- setup
- shell
- reference
---

## Later in the course

Everything from here is optional in week 1. Install or read it when the work calls for it.

### Processes

A running program is a process with a PID. The lifecycle commands:

<!-- run: id=cs357-tut-shell-5 viz=show -->
```bash
some_long_command        # foreground; the prompt waits
Ctrl+C                   # interrupt it
some_server &            # background; the prompt returns and prints a PID
ps aux | grep ollama     # find a process
kill 12345               # polite stop
kill -9 12345            # last resort; the process cannot clean up
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-shell-5) <!-- code-viz link -->

PowerShell: `Get-Process ollama`, `Stop-Process -Id 12345` (add `-Force` for the `kill -9` form), `Get-NetTCPConnection -LocalPort 3000` for a port.

> - Closing a terminal does not kill a background server. Check with `ps aux | grep ollama` in a new terminal and `kill <PID>` it.
> - `command not found` after an install: the tool is installed somewhere not on `PATH`. Reopen the terminal, then check `echo $PATH`.

### Permissions for an Agent's Folders

Give each agent its own folders with tight modes:

```bash
mkdir -p ~/agents/researcher/{config,memory,logs,workspace}
chmod 700 ~/agents/researcher                 # only the owner enters
mkdir -p ~/agents/knowledgebase
chmod 755 ~/agents/knowledgebase             # others may read, not write
mkdir -p ~/agents/out
chmod 750 ~/agents/out                       # group may read, others nothing
```

`chmod 700` gives the owner read, write and enter and nobody else anything. `755` lets everyone read and enter but only the owner write. `750` adds group read. Without tight modes, another user on the machine could read an agent's memory and logs. When you mount a folder into a container in session 5, `-v "$HOME/agents/project:/work"` is read-write and `-v "$HOME/notes:/reference:ro"` is read-only.

### Oh My Pi

Oh My Pi (`omp`) is a second coding agent, so that later you can give two agents one task and compare them. Install from [omp.sh](https://omp.sh/): macOS, Linux and WSL2 with `curl -fsSL https://omp.sh/install | sh`; native Windows in PowerShell with `irm https://omp.sh/install.ps1 | iex`. Then save `~/.omp/agent/models.yml`:

<!-- run: id=cs357-tut-setupbasics-5 viz=show -->
```yaml
providers:
  ollama:
    baseUrl: http://localhost:11434/v1
    api: openai-completions
    auth: none
    models:
      - id: "llama3.2"
        name: "llama3.2"
        reasoning: false
        input: [text]
        contextWindow: 16384
        maxTokens: 4096
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-setupbasics-5) <!-- code-viz link -->

Make it the default in `~/.omp/agent/config.yml` with `modelRoles: { default: "ollama/llama3.2" }`, and check with `omp models ollama`. Type `/plan` (or Alt+Shift+P) for read-only planning and `/mcp list` to see connected tools.

> - `omp: command not found`: reopen the terminal, or finish the install from the Oh My Pi page.

### Optional: Install OpenWebUI, the chat interface over Ollama {#optional-install-openwebui-the-chat-interface-over-ollama}

OpenWebUI is a private web front end over your Ollama server. Nothing graded needs it, but the Local Agent lab's no-code path assumes it.

Route 1, Docker (session 5 or later):

<!-- run: id=cs357-tut-setupbasics-8 viz=show -->
```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data --name open-webui --restart always \
  ghcr.io/open-webui/open-webui:main
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-setupbasics-8) <!-- code-viz link -->

Route 2, pip (works now, no Docker):

<!-- run: id=cs357-tut-setupbasics-9 viz=show -->
```bash
python3 -m venv owui
source owui/bin/activate        # PowerShell: .\owui\Scripts\Activate.ps1
python3 -m pip install open-webui
open-webui serve
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-setupbasics-9) <!-- code-viz link -->

Then browse to `http://localhost:3000` (Docker) or `http://localhost:8080` (pip), create the admin account, and confirm `llama3.2` appears in the model selector.  To call the server from another tool, create an API key: click your initials (bottom left), then **Settings**, **Account**, **API Keys**.  The key authenticates requests to your own server and never leaves your machine.

> - Empty model dropdown on the Docker route: open **Admin Panel > Settings > Connections** and set the Ollama URL to `http://host.docker.internal:11434`.
> - `externally-managed-environment` during the pip install: the virtual environment is the fix; do not use `--break-system-packages`.

### Optional 5d: connect a hosted endpoint, if you are given one {#optional-5d-connect-a-hosted-endpoint-if-you-are-given-one}

If you are given an OpenAI-compatible address and key, install the auto-models plugin by asking opencode to `install this opencode plugin https://github.com/BillJr99/opencode-auto-models`, restart, add a second provider entry to `opencode.json` with only its `baseURL`, then store the key with `/connect` under **Other**. Paste the key only at the `/connect` prompt, never into a normal message.

### Optional: install herdr while you are here {#optional-install-herdr-while-you-are-here}

herdr is an agent-aware terminal multiplexer; the later labs assume it. Install with `curl -fsSL https://herdr.dev/install.sh | sh` on macOS, Linux and WSL2; `brew install herdr` with Homebrew; native Windows `powershell -ExecutionPolicy Bypass -c "irm https://herdr.dev/install.ps1 | iex"`. Confirm with `herdr --version`. The course container already contains it.

### GitHub reading tools

The syllabus reading *GitHub Superpowers for AI Developers* and the MCP deck both send you to these domain-swap tools, which turn a repository into something you or an agent can read:

- `github.dev`: press `.` on any GitHub repository page to open a full VS Code editor in the browser.
- `gitingest.com`: flatten a repository into one AI-readable text block with a token count.
- [deepwiki.com](https://deepwiki.com/): generate Wikipedia-style documentation and answer questions about a repository.

The live-MCP half of that reading, `getmcp.io`, lives in the MCP deck, not here.

### Command-Line Survival: reference (use as needed, not required reading cover-to-cover) {#command-line-survival-reference-use-as-needed-not-required-reading-cover-to-cover}

| Resource | What it is for |
|---|---|
| [The Docker tutorial]({{ site.baseurl }}/Tutorials/Docker) | Images, containers, ports, volumes, isolation, the course container |
| [tldr pages](https://tldr.sh/) | Plain-language cheat sheets (`tldr tar`) |
| [explainshell](https://explainshell.com/) | Paste a command and read each flag |
| [ShellCheck](https://www.shellcheck.net/) | Finds bugs in shell scripts |
| `curl`, [HTTPie](https://httpie.io/), [jq](https://jqlang.github.io/jq/) | JSON APIs such as Ollama and MCP |

### Walkthrough and Reflection

Use the terminal simulator for the navigation and virtual-environment steps:
[simulate the shell basics](https://billjr99.github.io/Ursinus-CS357/viz/?mode=simulate#cs357-tut-shell-basics).

### Further Reading

- MIT, *The Missing Semester of Your CS Education*: the shell lectures.
- William Shotts, *The Linux Command Line* (free PDF online).
- [GitHub CLI manual](https://cli.github.com/manual/).
