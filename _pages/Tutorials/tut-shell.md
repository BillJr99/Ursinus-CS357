---
layout: textbook
permalink: /Tutorials/Shell
redirect_from:
  - /Tutorials/SetupBasics
  - /Tutorials/FilesystemIsolation
  - /Tutorials/GitHubPowerTools
  - /Tutorials/PythonEssentials
title: 'CS357: Foundations of Artificial Intelligence - Setup and the Shell'
info:
  coursenum: CS357
  purpose: "To set up a beginner's machine for week 1 without Docker: open a terminal, move and save files, install Python, clone with Git and GitHub, read the shell an agent proposes, and install OpenCode directly."
  eyebrow: "Tutorial"
  numbering: false
tags:
- setup
- shell
- git
- python
- reference
---

## About This Tutorial

Week 1 needs no container. You install OpenCode directly on your own machine, learn the shell it runs in, put Python and Git in place, and make a GitHub token. The single course container (opencode, Oh My Pi and herdr together) arrives with Local AI in session 5; the [Docker tutorial]({{ site.baseurl }}/Tutorials/Docker) covers it then.

**Week 1, in order:** open a terminal and save a file; work with files, pipes and redirection; install Python and pip; install Git, sign in to GitHub, and clone `cs357-work`; set environment variables and `PATH`; learn the Python the labs use; and install OpenCode against your local Ollama model. Everything after OpenCode works is under **Later in the course** at the end.

Work through the sections in order and run every code block as you meet it. Each step says what to do, what you should see, and one line per failure with its fix.

## 1. Open a Terminal and Save a File {#opening-a-terminal-moving-around-and-saving-a-file}

Every setup step happens at a terminal, and several ask you to save a file.

**1. Open a terminal.**

| System | How to open it | What the prompt looks like |
|---|---|---|
| macOS | Press Cmd+Space, type `Terminal`, press Enter (also in **Applications > Utilities**) | `you@laptop ~ %` |
| Windows, PowerShell | Start menu, type `PowerShell`, press Enter (not Command Prompt). On Windows 11, right-clicking Start and choosing **Terminal** opens it too | `PS C:\Users\you>` |
| Windows, WSL2 Ubuntu | Start menu, type `Ubuntu`, press Enter | `you@laptop:~$` |
| Linux | Press Ctrl+Alt+T, or open Terminal from the applications menu | `you@laptop:~$` |
| VS Code, any system | Press Ctrl+\` (backtick), or **View > Terminal**. It opens in the folder you have open | one of the above |

**2. Find where you are and move.** Run each line and watch the output.

<!-- run: id=cs357-tut-shell-2 viz=show -->
```bash
pwd               # print the folder you are in
ls                # list what is here (ls -la also shows hidden files)
cd projects       # change directory INTO the folder named "projects"
cd ..             # go UP one level to the parent folder
cd ~              # jump directly to your home directory
cd -              # jump back to wherever you just were (like a browser Back button)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-shell-2) <!-- code-viz link -->

`~` is your home folder: `/Users/you` on macOS, `C:\Users\you` in PowerShell, `/home/you` in WSL2 Ubuntu. From WSL2 your Windows files are under `/mnt/c/Users/you`. Do the course's work in `~/cs357`, or in the `cs357-work` clone from Section 4. Press **Tab** to finish a name you started typing, and the up arrow to recall the last command. `history` lists what you typed.

In PowerShell, `pwd`, `ls`, `cd` and `mkdir` work as written. Two differ: `ls -la` becomes `Get-ChildItem -Force` (or `dir -Force`), and `cd -` has no equivalent, so type the path instead. `history` becomes `Get-History`.

> **Try it.** Run `mkdir -p ~/cs357 && cd ~/cs357 && pwd` (PowerShell: `mkdir ~/cs357; cd ~/cs357; pwd`). You should see a path ending in `cs357`.
>
> - `pwd` prints nothing recognizable: you are not in a shell. Open a terminal from the table above.
> - `mkdir` says the folder exists: that is fine; `cd` into it and continue.
> - In older PowerShell, `&&` is not understood: use `;` between commands.

**3. Save a file.** When a step says "save this as `notes.txt`," `cd` into the folder it belongs in, then use one of these.

| Editor | Where it works | How to save |
|---|---|---|
| **nano** | macOS, Linux, WSL2 | `nano notes.txt`, paste (Cmd+V on macOS; right-click or Ctrl+Shift+V in Ubuntu), **Ctrl+O** then **Enter**, **Ctrl+X** to exit |
| **vim** | Every Unix system | `vim notes.txt`, press **i**, paste, **Esc**, type `:wq` and **Enter**. Stuck: **Esc**, `:q!`, **Enter** leaves without saving |
| **VS Code** | Any system | `code .` from the folder, **File > New File**, paste, **Ctrl+S** (Cmd+S on macOS); type the full name with its extension and check the editor did not add `.txt` |
| **Notepad** | PowerShell without nano | `notepad notes.txt`, click **Yes**, paste, save, close. For one line, `Set-Content notes.txt "model: llama3.2"` writes it directly |

Confirm with `ls` (the name appears) and `cat notes.txt` (the contents appear).

> - `ls` does not show the file: you saved into another folder. `pwd` tells you which one.
> - The editor changed the name or added `.txt`: rename with `mv notes.txt.txt notes.txt`.

### Where am I typing? {#where-am-i-typing}

Read the prompt before every command.

| Your prompt looks like | You are on | What `localhost` means there |
|---|---|---|
| `you@laptop ~ %`, `you@laptop:~$`, or `PS C:\Users\you>` | Your host: macOS, Linux, WSL2 Ubuntu or PowerShell | Your laptop, where Ollama listens |
| `student@a1b2c3d4e5f6:/workspace$` | Inside the course container (session 5) | The container itself, where nothing listens |

On a command that names Ollama's address, leave `localhost:11434` on your host. Inside the container, replace `localhost` with `host.docker.internal`; that substitution belongs to the Docker tutorial.

## 2. Files, Pipes, and Reading a Command

**Working with files.** These ten commands cover almost everything the labs ask for.

| Command | What it does | Example |
|---|---|---|
| `mkdir lab1` | Creates an empty directory | `mkdir lab1` |
| `touch notes.md` | Creates an empty file, or updates its timestamp | `touch notes.md` |
| `cp notes.md backup.md` | Copies a file | `cp notes.md backup.md` |
| `mv backup.md old/` | Moves a file, or renames it | `mv old.txt new.txt` |
| `cat notes.md` | Prints the whole file | `cat notes.md` |
| `less big.log` | Pages a large file; `q` quits, `/keyword` searches | `less big.log` |
| `head -5 data.csv` | Prints the first five lines | `head -20 data.csv` |
| `tail -f agent.log` | Follows a growing log; **Ctrl+C** stops | `tail -f agent.log` |
| `rm scratch.txt` | Deletes permanently, with no undo | `rm scratch.txt` |
| `rm -r scratch_dir/` | Deletes a directory and everything inside it | treat it like a chainsaw |

In PowerShell, `touch` is `New-Item notes.md`, `less` is `more`, `head` is `Get-Content data.csv -Head 5`, `tail -f` is `Get-Content agent.log -Wait`; the rest match. `rm` and `rm -r` are just as permanent in PowerShell.

> **Try it.** Run `touch notes.txt`, then `ls -la`. You should see `notes.txt` with size 0.

**Pipes and redirection.** A pipe `|` sends one command's output into the next command's input. Read each line as a sentence and predict the output before running it.

<!-- run: id=cs357-tut-shell-1 viz=cast -->
```bash
grep "ERROR" agent.log | wc -l          # error count
ls -la | sort -k5 -n | tail -3          # the three largest files
cat results.csv | grep "fail" | head -10
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-shell-1) <!-- code-viz link -->

Redirection writes to files instead of the screen: `>` overwrites, `>>` appends, `2>` captures errors.

<!-- run: id=cs357-tut-shell-3 viz=show -->
```bash
python run_eval.py > results.txt      # OVERWRITES results.txt
python run_eval.py >> results.txt     # appends
python run_eval.py > out.txt 2> err.txt   # stdout and stderr separately
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-shell-3) <!-- code-viz link -->

Memorize four names: `grep` searches text, `wc` counts, `sort` sorts, `find` locates files (`find . -name "*.json"`). Everything else can be looked up. In PowerShell they are `Select-String`, `Measure-Object -Line`, `Sort-Object` and `Get-ChildItem -Recurse -Filter *.json`.

> - Running the same command twice loses the first output: `>` truncates the file. Use `>>` when you mean to keep it, or name files by run number.
> - Nothing in `out.txt` after a crash: the traceback went to the error stream. Use `2>` as well.

**Read a compound command before you run it.** An agent will propose lines like this one:

```bash
cd ~/projects/demo && ls -la && cat config.json | head -20
```

`cd` changes folder, `&&` runs the next command only if the previous one succeeded, `ls -la` lists everything, `cat` prints the file, and `| head -20` keeps the first twenty lines.

> - `command not found`: the program is missing or not on `PATH` (Section 3).
> - A fast-scrolling chained line hides its middle commands: approve one plain command at a time while you learn.

## 3. Install Python and pip {#installing-python-and-pip}

The Overview assignment runs a Python script early, and every lab assumes a working Python. Check what you already have:

```bash
python3 --version
python3 -m pip --version
```

In PowerShell spell them `python --version` and `python -m pip --version`. If both print a version, and the first is 3.11 or later, you are done. Otherwise install Python from the row for your system; pip comes with it.

| System | How to install Python | Then |
|---|---|---|
| macOS with Homebrew | `brew install python@3.12` (install [Homebrew](https://brew.sh/) first if needed) | Open a new terminal window |
| macOS without Homebrew | Download the installer from [python.org/downloads](https://www.python.org/downloads/) and run it | Open a new terminal window |
| Windows, PowerShell | Download the installer from [python.org/downloads](https://www.python.org/downloads/) and check **Add Python to PATH** on the first screen, or run `winget install --id Python.Python.3.12 -e` | Open a new PowerShell window so `PATH` loads |
| WSL2 Ubuntu or Linux | `sudo apt update && sudo apt install python3 python3-pip python3-venv` | Nothing; it works in the same window |

**What you should see.** `python3 --version` prints `Python 3.12.x`, and `python3 -m pip --version` prints a pip version and the path of the Python it belongs to.

> - `python3: command not found` right after installing: the terminal predates the install. Open a new one.
> - On Windows, typing `python` opens the Microsoft Store: close it and run the installer; afterwards, open **Manage app execution aliases** and turn off the `python.exe` and `python3.exe` entries.
> - `No module named pip`: `python3 -m ensurepip --upgrade` on macOS and Windows, `sudo apt install python3-pip` on Ubuntu.
> - `error: externally-managed-environment` on Ubuntu or Debian: use a virtual environment (Section 6), never `--break-system-packages`.

**Why every pip command starts with `python3 -m`.** A machine can hold several Pythons, and a bare `pip install` may target a different one than the `python3` you run scripts with. `python3 -m pip install requests` runs pip from inside the Python you name, so the library lands where that Python looks for it.

## 4. Git and GitHub

You need Git itself, a GitHub account signed in through `gh`, a clone of `cs357-work`, and a token. Do these in order.

### Install Git

Check what you have:

```bash
git --version
```

If it prints a version, you are done. Otherwise install it for your system:

| System | How to install Git |
|---|---|
| macOS with Homebrew | `brew install git` (or run `git` once and accept Apple's Command Line Tools offer) |
| macOS without Homebrew | Download the installer from [git-scm.com](https://git-scm.com/) and run it |
| Windows, PowerShell | Download from [git-scm.com](https://git-scm.com/), or run `winget install --id Git.Git -e` |
| WSL2 Ubuntu or Linux | `sudo apt update && sudo apt install git` |

**What you should see.** `git version 2.x.x`.

> - `git: command not found` right after installing: the terminal predates the install. Open a new one.
> - On Windows, the installer asks where to put Git on `PATH`; accept the default, **Git from the command line and also from 3rd-party software**.

### Set your Git identity

Git stamps every commit with a name and email. Set both once, for your whole machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**What you should see.** Nothing. Check it with `git config user.name` and `git config user.email`, which print what you set.

> - `git commit` says `*** Please tell me who you are` or `fatal: unable to auto-detect email address`: run both commands above, then commit again.

### Install `gh` and sign in

**Install `gh`.** macOS with Homebrew: `brew install gh`. Windows: download from [cli.github.com](https://cli.github.com/). Ubuntu or WSL2: `sudo apt install gh`.

**Sign in:**

```bash
gh auth login
```

Choose **GitHub.com**, **HTTPS**, and **Git operations protocol HTTPS**, and when it asks to authenticate, choose **Login with a web browser**. Copy the one-time code it prints, open the page, paste the code, and approve.

**What you should see.** `gh auth status` prints `✓ Logged in to github.com account YOURUSERNAME` plus a final parenthesized part naming where the login is kept.

> - `gh auth login` fails on a locked-down machine: use SSH instead (the alternative at the end of this section).
> - `gh: command not found` right after installing: reopen the terminal.

### Create `cs357-work` and clone it {#create-cs357-work-and-clone-it}

Create the repository on GitHub, then clone it. One way:

1. On [github.com](https://github.com/), click **New repository**, name it `cs357-work`, choose **Private**, check **Add a README file**, and click **Create repository**.

**What you should see.** Your repository page at `github.com/YOURUSERNAME/cs357-work`.

Then clone it. Replace `YOURUSERNAME` with your GitHub username:

```bash
cd ~
git clone https://github.com/YOURUSERNAME/cs357-work.git
cd cs357-work
git remote -v
```

**What you should see.** `git remote -v` prints an `origin` fetch and push line pointing at your repository:

```
origin  https://github.com/YOURUSERNAME/cs357-work.git (fetch)
origin  https://github.com/YOURUSERNAME/cs357-work.git (push)
```

> - `repository not found`: the clone URL has the wrong username, or the repository is private and you are not signed in. Run `gh auth status`.
> - A prompt for a username and password: the repository is private and your host has no GitHub credential yet. Finish the token below, or use GitHub Desktop.

### The daily Git loop

This is the loop you will use every lab. Run it in `~/cs357-work`:

```bash
git status                                  # what changed?
git add notes.txt                           # stage one file (git add . stages everything)
git commit -m "Add notes"                   # save a snapshot with a message
git push                                    # send it to GitHub
```

**What you should see.** `git status` lists your changed files; `git commit` prints a line beginning `[main` and your message; `git push` ends with `main -> main`.

> - `fatal: not a git repository`: you are not inside the clone. `cd ~/cs357-work` and try again.
> - `rejected ... failed to push some refs`: someone else pushed first. Run `git pull --rebase`, then `git push` again.
> - A password prompt: paste your GitHub token, not your account password. If it keeps asking, export `GH_TOKEN` (below) or use the SSH alternative.
> - `git commit` without `-m` drops you into an editor. If it is `vim`, type `:q!` and press **Enter** to leave; always pass `-m`.

### Make a token, and put it in your environment {#making-a-token-and-putting-it-in-your-environment}

A later lab and every tool you point at GitHub need a token. Go to [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new) and create a **fine-grained** token with *Only select repositories*, the narrowest permissions that do the job (**Contents: Read and write** at minimum), and an expiration at or beyond the end of the semester.

**What you should see.** The token is displayed once, and it begins with `github_pat_`. Copy it before you leave the page.

**Put the token in your environment.** A configuration file names a variable; the shell holds the value.

| System | For this terminal | To make it stick |
|---|---|---|
| macOS (zsh), Linux, WSL2 Ubuntu | `export GITHUB_PAT=github_pat_yourtokenhere` | Add the same line to `~/.zshrc` on macOS, or `~/.bashrc` on Linux and WSL2, then open a new terminal |
| Windows, PowerShell | `$env:GITHUB_PAT = "github_pat_yourtokenhere"` | `[Environment]::SetEnvironmentVariable("GITHUB_PAT", "github_pat_yourtokenhere", "User")`, then open a new PowerShell window |

Check it without printing it:

```bash
[ -n "$GITHUB_PAT" ] && echo set
```

PowerShell: `if ($env:GITHUB_PAT) { "set" }`.

**What you should see.** `set`.

> - Never paste a token into chat, into an agent prompt, or into a file you commit. Print the variable name, never its value.
> - `gh` reads `GH_TOKEN` (or `GITHUB_TOKEN`), not `GITHUB_PAT`. Export `GH_TOKEN` too if a tool asks for it: `export GH_TOKEN="$GITHUB_PAT"`.

**Other ways to clone (choose at most one).**

| Tool | Best for | Verify with |
|---|---|---|
| VS Code | Anyone already working in VS Code: Source Control (Ctrl+Shift+G) > **Clone Repository**, or **Git: Clone** from the Command Palette | `git log --oneline` in the integrated terminal |
| GitHub Desktop | Anyone who would rather not type git commands yet: install [GitHub Desktop](https://desktop.github.com/), sign in, add the local folder, publish | `git log --oneline` from Repository > Open in terminal |

GitHub Desktop bundles Git for Windows but not `gh`; signing in to Desktop does not sign in `gh`. Do both anyway, because the coding-agent sessions drive GitHub from a terminal.

### Alternative: do it by hand, with `ssh-keygen` {#alternative-do-it-by-hand-with-ssh-keygen}

`gh auth login` automates a three-step exchange that is worth seeing once, and if `gh` will not install on your machine you need it anyway.

**Check for a key you already have.**

```bash
ls -al ~/.ssh
```

If `id_ed25519.pub` (or `id_rsa.pub`) is listed and you know its passphrase, skip to registering it.

**Create one.** Use the email address tied to your GitHub account:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Press Enter for the default location, and set a passphrase. Then load it into the agent:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Register the public half with GitHub.** Print the `.pub` file, which is the public one:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add it at [github.com/settings/keys](https://github.com/settings/keys) as an **Authentication Key**, test with `ssh -T git@github.com`, and clone with `git clone git@github.com:YOURUSERNAME/cs357-work.git`.

> - Never paste or send the file without the `.pub` extension, which is the private key.
> - `ssh-add` says the agent is not running: run `eval "$(ssh-agent -s)"` first, or on Windows start the OpenSSH Authentication Agent service.

## 5. Environment Variables and PATH

Environment variables are named values the shell passes to every program it launches. `export` makes one visible to child processes such as `ollama` and `opencode`.

<!-- run: id=cs357-tut-shell-4 viz=show -->
```bash
echo $HOME
export OLLAMA_HOST=http://localhost:11434
export OLLAMA_MODELS=$HOME/ollama-models
env | grep OLLAMA
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-shell-4) <!-- code-viz link -->

Variables set with `export` vanish when the terminal closes. To keep one, append the export line to `~/.zshrc` (macOS) or `~/.bashrc` (Linux, WSL2), then open a new terminal. In PowerShell, set one with `$env:OLLAMA_HOST = "http://localhost:11434"` and make it permanent by adding the line to the file named by `$PROFILE`.

`PATH` is the ordered list of directories the shell searches for commands. `which python3` shows where a command resolves (PowerShell: `Get-Command python`), and `echo $PATH` shows the list (PowerShell: `$env:Path -split ";"`).

> - `command not found` after an install: the tool is installed somewhere not on `PATH`. Reopen the terminal, then check `echo $PATH`.
> - Two teammates get different `python3 --version` output: `PATH` is searched left to right and stops at the first match, so an earlier directory wins.

## 6. Python Basics

The labs' code uses a small, repeatable set of Python ideas. Each example runs in a file or at `python3`.

**Keep packages per project with `venv`.**

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install requests numpy
```

Install `requests` and `numpy` in the virtual environment before the examples that import them. Run the `source` line again in each new terminal, because activating lasts only as long as the terminal does.

> - `ensurepip is not available`: on Ubuntu or WSL run `sudo apt install python3-venv`, delete the partial folder with `rm -rf .venv`, and start again.
> - `externally-managed-environment`: your operating system manages its own Python. The virtual environment is the fix; never use `--break-system-packages`.

**Lists and dictionaries.**

```python
words = ["agent", "", "tool", "loop", ""]
print([w.upper() for w in words if w])      # ['AGENT', 'TOOL', 'LOOP']

message = {"role": "user", "content": "Hello"}
print(message["role"])                      # user
```

**Strings and files.**

```python
name, score = "planner", 0.8765
print(f"{name} scored {score:.2f}")          # planner scored 0.88

from pathlib import Path
folder = Path("demo_notes")
folder.mkdir(exist_ok=True)
(folder / "note.txt").write_text("hello")
print((folder / "note.txt").read_text())     # hello
```

**JSON and errors.** A model's reply is only text, so it is not always valid JSON. Parse it inside a `try`:

```python
import json

text = "Sure! Here is the JSON"
try:
    data = json.loads(text)
except json.JSONDecodeError as error:
    print("not JSON:", error.msg)
    data = {}
print(data)                                 # {}
```

**What you should see.** `not JSON: Expecting value` and then `{}`. With a valid string such as `'{"ok": 1}'`, `json.loads` returns a dictionary and the except block is skipped.

**A model call over HTTP.**

```python
import requests
response = requests.post(
    "http://localhost:11434/v1/chat/completions",
    json={"model": "llama3.2",
          "messages": [{"role": "user", "content": "Say hello in one sentence."}]},
    timeout=30,
)
print(response.json()["choices"][0]["message"]["content"])
```

This needs Ollama running with `llama3.2` pulled. The reply varies.

**Regular expressions, counting, arrays and async.**

```python
import re
from collections import Counter
text = "SCORE: 3\nreasoning\nSCORE: 5"
print(re.findall(r"SCORE: (\d+)", text))    # ['3', '5']
print(Counter(["red", "blue", "red"]))      # Counter({'red': 2, 'blue': 1})

import numpy as np
vectors = np.array([[3.0, 4.0], [0.0, 2.0]])
print(vectors / np.linalg.norm(vectors, axis=1, keepdims=True))
```

### async and await {#async-and-await}

`async def` defines a coroutine, `await` pauses it until a result arrives, and `asyncio.run` starts the outermost one. The labs use this shape for concurrent model calls.

## 7. OpenCode, Installed Directly

The course container arrives in session 5, but you install the agent now and use it on your host. The model it talks to in week 1 is `llama3.2` from your local Ollama server, the same model the Overview assignment pulls.

**Install OpenCode** for your system, from [opencode.ai](https://opencode.ai/):

| System | Install |
|---|---|
| macOS, Linux, or WSL | `curl -fsSL https://opencode.ai/install \| bash` |
| Any system with Node.js 20 or newer | `npm i -g opencode-ai` |
| Native Windows, in PowerShell | `choco install opencode` or `scoop install opencode` |

Then in a project folder save this as `opencode.json` to point it at your local Ollama server:

<!-- run: id=cs357-tut-setupbasics-3 viz=show -->
```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": { "llama3.2": { "name": "llama3.2", "tools": true } }
    }
  },
  "model": "ollama/llama3.2"
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-setupbasics-3) <!-- code-viz link -->

**What you should see.** `opencode --version` prints a version string. Start `opencode` in that folder, type `/models`, and confirm your Ollama provider is listed; then ask it one question, such as "what files are in this directory?" It answers from `llama3.2`.

Run `opencode` in that folder, type a request, and press **Tab** to switch between **Build** and **Plan**; Plan cannot change files. Useful prompts: `@file` attaches a file, `!ls -la` runs a shell command in the message, `/init` writes an `AGENTS.md`, `/models` changes the model, `/compact` shrinks a long conversation.

> - `opencode: command not found`: reopen the terminal, or finish the install from the OpenCode page.
> - It lists no models: confirm Ollama is running (`ollama list`) and that `baseURL` ends in `/v1`.
> - An empty provider list: check the file is named `opencode.json`, not `config.json`, and that the JSON parses with `python3 -m json.tool opencode.json`.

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

Then browse to `http://localhost:3000` (Docker) or `http://localhost:8080` (pip), create the admin account, and confirm `llama3.2` appears in the model selector.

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
