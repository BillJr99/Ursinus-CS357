---
layout: assignment
permalink: /Assignments/Overview
title: "CS357: Foundations of Artificial Intelligence - Overview"

info:
  coursenum: CS357
  purpose: "To get your local AI stack and your coding agent working before the labs depend on them, capture a baseline snapshot of your thinking about AI that you will revisit at the end of the semester, and launch your team."
  tilt:
    task: "Install and verify a working local AI environment and coding agent, and write a short baseline reflection on AI agency and trust."
    criteria: "I grade this on a complete setup-verification transcript and a specific, personal reflection in equal measure.  Please read the rubric below for the details."
  points: 100
  goals:
    - To install and verify a working local AI environment including Ollama, a pulled model, a Python API call, and a coding agent answering from that same local model
    - To demonstrate baseline command-line, git, and Python-environment fluency by navigating a shell, cloning and committing to a repository, and creating a reproducible environment with uv
    - To articulate personal baseline beliefs about AI agency, trust, and delegation with specific examples
  rubric:
    - weight: 38
      description: Environment Setup and Verification
      preemerging: Little or no evidence that the environment was attempted
      beginning: Some components installed, but the verification transcript is missing or incomplete
      progressing: Ollama installed and verified with a transcript, with a minor omission such as a missing model listing, missing version information, or a missing coding-agent check, or the command-line and git checkpoint is incomplete
      proficient: The transcript shows all four Ollama steps completed with verbatim terminal output, the output of ollama --version, ollama list showing at least one model, the curl /api/tags JSON response, and the Python script output including a non-empty "content" field, plus the fifth step, the output of opencode --version and one answered prompt from your local model, plus the operating system name and version; the command-line and git checkpoint (Part 1.5) is also complete, showing the shell-navigation commands, the output of gh auth status, a git commit/push transcript (command line or GitHub Desktop), and the uv environment creation; any failed step includes the verbatim error message, a stated hypothesis, and what was tried
    - weight: 38
      description: Reflection Essay
      preemerging: The reflection is missing or does not address the prompts
      beginning: The reflection addresses some prompts superficially without naming specific tools or moments
      progressing: The reflection addresses all four sections with specific examples, but the connection between the two delegation examples is not analyzed or the "What I Want to Build" section is vague
      proficient: All four sections are present and addressed with concrete specifics, a named AI tool and a described moment of surprise in "My AI Experience," a personal definition of agency distinct from any course reading in "What Agent Means to Me," a pair of delegation examples where the contrast between the two is explicitly analyzed, and a "What I Want to Build" description naming what the system would do, who would use it, and what working would look like
    - weight: 19
      description: Submission
      preemerging: An incomplete submission is provided
      beginning: The submission is provided but is disorganized, the transcript and the reflection are hard to tell apart, or one is missing
      progressing: All required components are present in a single file, with a minor omission such as an unlabeled transcript section or missing OS information
      proficient: A single well-organized PDF or Markdown file with each component clearly labeled, the five-step setup transcript with version and OS details, the Part 1.5 command-line and git checkpoint, and the four-section reflection, with the collaboration and time questions answered at the end
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
  readings:
    - rtitle: "Welcome Activity"
      rlink: "https://www.billmongan.com/Ursinus-CS357-Overview"
    - rtitle: "Week 1 setup: the Your AI Workbench activity, built together in class - shell, Git, Ollama, and OpenCode installed directly on your own machine"
      rlink: "Activities/liascript-devenvironment.md"
      liapage: true
    - rtitle: "The Shell, in Full: pipes, redirection, background jobs, and PATH, if the shell is new to you"
      rlink: "../Tutorials/Shell"

tags:
  - intro
  - ai
  - agents

---

In this warmup you install your local AI stack and your coding agent, and write a short baseline reflection on your experiences with AI.  The stakes are low on purpose: the point is working tools before the labs depend on them, and a snapshot of your thinking to revisit at the end of the term.

There are no wrong answers in the reflection.  Your team charter is **not** part of this assignment; it comes separately once teams are announced (see [Working as a Team]({{ site.baseurl }}/Projects/Teams#3-charter-one-page)).  See the course schedule for the due date; this assignment sits in Class Activities and Participation.

> **Time budget.** About four and a half to six hours: two to two and a half hours for the tool setup, one to one and a half hours for the command-line, git, and uv checkpoint, and one to one and a half hours for the baseline reflection.  The model pull is about 2 GB and is the longest wait, so start it first and write the reflection while it runs.

## What a Strong Submission Looks Like

1.  **The transcript is complete and honest.**  It shows the actual terminal output (version numbers, model names, the API response), copied faithfully; a made-up or paraphrased transcript earns nothing.
2.  **The reflection is personal and specific.**  It names a real AI tool you used, describes a real moment of surprise or confusion, and takes an actual position on agency and trust.

---

## Before You Start

This is the first thing you install for the course, and it needs no container.  Everything below runs directly on your own machine: the shell, Python, Git, Ollama, and the coding agent.  The single course container (OpenCode, Oh My Pi, and `herdr` together) arrives with Local AI in session 5, and you do not need it for this assignment.

| You need | Why |
|---|---|
| A laptop you can install software on | Ollama, Python, Git, and OpenCode are installed on your own machine |
| A GitHub account | Part 1.5 pushes a repository there, and you keep that repository all semester |
| About 4 GB of free disk | The model is about 2 GB; the tools and Python packages take the rest |

If any of those is a problem, say so this week rather than in week four.  A lab-machine route exists and takes some scheduling; if your machine cannot run the local model at all, see [Fallbacks and Frequently Asked Questions]({{ site.baseurl }}/Assignments/OverviewFallbacks).

### The setup map

Each stage ends with a command whose output you paste into your submission, so you can always tell whether a stage is done.

| Stage | What you do | The command that proves it |
|---|---|---|
| 0 | Open a terminal, move around, save a file, check Python, and note your operating system | `pwd`; `python3 --version` |
| 1 | Install Ollama and pull a small model | `ollama list` |
| 2 | Chat with the model once | `ollama run llama3.2 "..."` |
| 3 | Confirm the REST API answers | `curl http://localhost:11434/api/tags` |
| 4 | Call the model from Python | `python3 ollama_check.py` |
| 5 | Install the coding agent and point it at that model | `opencode --version` |
| 6 | Navigate a shell and search a file | `grep -n "localhost" notes.txt` |
| 7 | Authenticate `gh`, then commit and push | `gh auth status`, then `git log --oneline` |
| 8 | Create a reproducible Python environment | `uv run python -c "import requests; print(requests.__version__)"` |
| 9 | Write the baseline reflection | none |
| W | Optional: install OpenWebUI, the browser chat over Ollama | Browse to `http://localhost:8080` |

> **Do the stages in this order.**  Start Stage 1 first, because the model download runs in the background; write the reflection (Stage 9) while it runs.  Then finish Stages 2 through 5, and do Stages 6 through 8 last.

> **If a stage fails, document it and move on.**  A documented failure earns full credit for that stage: quote the error verbatim, state your hypothesis about the cause, and say what you tried.  "It worked eventually" earns nothing.

---

## Part 1: Tool Setup

Part 1A stands up the local model stack (Steps 1-4); Part 1B stands up the coding agent that talks to it (Step 5).  Do them in order.

### Step 0. Open a terminal and confirm Python

Open a terminal; the [Setup and Shell tutorial]({{ site.baseurl }}/Tutorials/Shell#opening-a-terminal-moving-around-and-saving-a-file) has the opening table for macOS, Windows, WSL2, and Linux.  Run:

```bash
pwd
python3 --version
```

On Windows PowerShell the Python command is `python --version`; in WSL2 and Linux, `python3` is correct.  You should see a path ending in your home directory and a Python version of 3.11 or newer.

**Paste.**  Your operating system name and version, and the Python and pip version lines.

**Next:** Step 1.

---

### Step 1. Install Ollama, pull a small model, and confirm both

Install [Ollama](https://ollama.com/download) for your operating system; the [Local Models tutorial]({{ site.baseurl }}/Tutorials/LocalModels#hardware-what-fits-and-what-is-fast) walks the install and the model choice.  Then open a new terminal and run:

```bash
ollama --version
ollama pull llama3.2
ollama list
```

You should see a version string, a download that ends in `success`, and a table from `ollama list` with a `llama3.2:latest` row.  The pull is the longest wait on this page.

**Paste.**  The `ollama --version` line and the `ollama list` table.

**Next:** Step 2.

---

### Step 2. Run a CLI sanity check

```bash
ollama run llama3.2 "Say hello in five words."
```

You should see one short line of text from the model.  On CPU-only hardware the first reply can take a minute, which is normal.

**Paste.**  The command and the reply.

**Next:** Step 3.

---

### Step 3. Verify the REST API responds

```bash
curl http://localhost:11434/api/tags
```

You should see a JSON object that begins `{"models":[{"name":"llama3.2:latest", ...`.

**Paste.**  The JSON.  Trim it to the first few lines if it is long.

**Next:** Step 4.

---

### Step 4. Call the model from Python

The script imports `requests`, a library that is not part of Python.  Install it with uv, the course standard; the [uv tutorial]({{ site.baseurl }}/Tutorials/Uv#install-uv) has the install table and the commands.  Then make a working folder and save the script there:

```bash
mkdir -p ~/cs357 && cd ~/cs357
```

Save this as `ollama_check.py`:

```python
import requests, json

response = requests.post(
    "http://localhost:11434/api/chat",
    json={
        "model": "llama3.2",
        "messages": [{"role": "user", "content": "What is 2 + 2?"}],
        "stream": False
    }
)
print(json.dumps(response.json(), indent=2))
```

Run it from the directory the file lives in:

```bash
python3 ollama_check.py
```

On Windows in PowerShell the command is `python ollama_check.py`; if you used uv, run `uv run python ollama_check.py` instead.  You should see a JSON object with a `"message"` block whose `"content"` field holds the model's answer.

**Paste.**  The printed JSON.

> - `can't open file ... No such file or directory` means you are in a different directory than the one you saved into.  `ls`, or `dir` on Windows, shows which.

**Next:** Step 5, or the optional OpenWebUI install first.

---

### Optional: Install OpenWebUI, the chat interface over Ollama

OpenWebUI gives you a browser chat over the same model, and the no-code paths in later labs use it.  Nothing in this assignment depends on it; the install routes are in [Shell: Later in the Course]({{ site.baseurl }}/Tutorials/ShellLater#optional-install-openwebui-the-chat-interface-over-ollama).

---

### Step 5. Install the coding agent and point it at your local model

The agent is **OpenCode**.  Install it with the [Agent CLIs tutorial]({{ site.baseurl }}/Tutorials/AgentCLIs#5-install-opencode-and-create-opencodejson) or the [Setup and Shell tutorial]({{ site.baseurl }}/Tutorials/Shell#7-opencode-installed-directly); the Week 2 lab depends on this step.  Install the command-line version, not only the beta desktop app, because this assignment and every lab ask for terminal output.

**Point it at your model.**  OpenCode reads `opencode.json`, never `config.json`; a wrong name is silently ignored.  Save it at a project root for that project, or in your home directory for everything.  Because OpenCode runs natively here, `localhost` is correct:

```json
{
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": { "llama3.2": { "name": "llama3.2 (raw Ollama)" } }
    }
  }
}
```

**Verify it.**

```bash
opencode --version
```

Then start `opencode`, type `/models`, and confirm your Ollama provider is listed.  Ask it one question ("what files are in this directory?" is enough).  You should see a version string, a `/models` list that names your Ollama provider, and an answer to your question.  A small local model answers slowly and sometimes oddly; that is the model, not your setup.

**Paste.**  The version string, and the question with the agent's answer.

---

## Part 1.5: Command-Line and Git Checkpoint

Every lab this semester runs from a terminal, lives in a git repository, and depends on a reproducible Python environment.  The [Setup and Shell tutorial]({{ site.baseurl }}/Tutorials/Shell#4-git-and-github) explains every command in this part; capture the output of each step.

### Step 1. Navigate and search

```bash
mkdir -p ~/cs357 && cd ~/cs357 && pwd && ls -la
printf 'model: llama3.2\nhost: http://localhost:11434\nagent: opencode\n' > notes.txt
cat notes.txt
grep -n "localhost" notes.txt
```

You should see `pwd` print a path ending in `cs357`, `cat` print your three lines, and `grep` print `2:host: http://localhost:11434`.

**Paste.**  Every command with its output.

> - In native PowerShell, `printf` and `grep` are Unix tools.  Use `Set-Content notes.txt "model: llama3.2"` and `Select-String localhost notes.txt`, or do this checkpoint from WSL2 or Git Bash so the commands match.
> - `touch notes.txt` creates the file but leaves it empty, and a search over an empty file matches nothing.

**Next:** Step 2.

---

### Step 2. Authenticate to GitHub with `gh`, then commit and push

The [Setup and Shell tutorial]({{ site.baseurl }}/Tutorials/Shell#4-git-and-github) installs Git, signs you into `gh`, and clones `cs357-work`.  Then set your identity and confirm the sign-in:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
gh auth status
ssh -T git@github.com
```

Then commit and push:

```bash
printf '# CS357 scratch repository\n' > README.md
git add README.md
git commit -m "first commit"
git push -u origin main
git log --oneline
```

**Paste.**  The `gh auth status` block and the `git log --oneline` output.

> - `git commit` without `-m` drops you into an editor.  If it is `vim`, `:q!` leaves it.
> - `git push` complains if your default branch is not named `main`: `git branch -M main` fixes it.

**Next:** Step 3.

---

### Step 3. Reproducible Python with uv

Install uv and create the environment; the [uv tutorial]({{ site.baseurl }}/Tutorials/Uv#create-the-environment) has the install table and the `venv` fallback.  Then, in `~/cs357`:

```bash
cd ~/cs357
uv init
uv venv
uv add requests
uv run python -c "import requests; print(requests.__version__)"
```

**Paste.**  The output of all four commands.

---

## Part 2: Baseline Reflection

Write about one page addressing all four prompts below, captured now to compare with your thinking at the end of the term.  There are no wrong answers.

**Reflection Template** (use these as section headings; write a paragraph under each):

### My AI Experience So Far

Describe which AI tools you use, for what purposes, and how often.  Then describe one specific moment when an AI output surprised you, either because it was better than you expected, or because it failed in an unexpected way.  Name the tool, describe the task, and describe the surprise.

### What "Agent" Means to Me Right Now

Write your own definition of what makes a system an "agent" rather than just a program or a tool.  You do not need to match any textbook definition; write what you actually think.  After the semester, we will return to this and see how your thinking changed.

### What I Would and Would Not Delegate

Name one task you would happily hand to an AI agent and one you would not.  For each, write one or two sentences explaining the specific reason: what is it about that task that makes delegation feel appropriate or inappropriate?  The difference between your two examples is more interesting than either example alone.

### What I Want to Build

Describe one thing you hope to be able to build or do by the end of the semester that you cannot do today.  Be as concrete as you can: what would it do, who would use it, and what would "working" look like?

---

## Troubleshooting

Work down this table before you post in the course channel.  If none of it helps, post the exact command you ran and its full output.

| Stage | Symptom | Likely cause | Fix |
|---|---|---|---|
| 0 | On Windows, `'ollama' is not recognized`, or `curl` prints something odd | You are in Command Prompt or an old PowerShell window from before the install | Open a fresh PowerShell window so the updated `PATH` loads, and use PowerShell for every command on this page |
| 0 | `python3: command not found` on Windows | Windows Python installs as `python` | Use `python` wherever this page says `python3` |
| 0 | `python3: command not found` on macOS or Linux, or `python` opens the Microsoft Store on Windows | Python is not installed, or the terminal window predates the install | Install it from the Step 0 rows, then open a new terminal.  On Windows, turn off the `python.exe` and `python3.exe` entries under **Manage app execution aliases** |
| 0 | `No module named pip` | Python was installed without its package installer | `python3 -m ensurepip --upgrade` on macOS and Windows; `sudo apt install python3-pip` on Ubuntu and WSL2 |
| 0 | `python3 -m pip --version` names a different Python than the one you just installed | Several Pythons on the machine, and `PATH` finds an older one first | `which python3` (PowerShell: `Get-Command python`) shows which one wins; open a new terminal after the install, and always write `python3 -m pip` rather than a bare `pip` |
| 1 | `ollama: command not found` after installing | The installer put the binary somewhere not on your `PATH`, or the terminal predates the install | Restart the terminal; if it persists, find the binary and add its directory to `PATH` |
| 1 | The model download stalls or fails partway | Network interruption on a 2 GB transfer | Rerun `ollama pull llama3.2`; it resumes rather than restarting |
| 3 | The `curl` to `/api/tags` says connection refused | The Ollama *server* is not running, which is separate from Ollama being installed | Start the desktop app, or run `ollama serve` in its own terminal and leave it open |
| 4 | `ModuleNotFoundError: No module named 'requests'` | The library is not installed in the Python you are running | `python -m pip install requests`, then rerun the script from the same terminal |
| 4 | `error: externally-managed-environment` from `pip install` | Ubuntu and Debian protect the system Python from pip, and you installed outside a virtual environment | `python3 -m venv ~/cs357/.venv`, `source ~/cs357/.venv/bin/activate`, then rerun the install and the script in that terminal; or use `uv` from Part 1.5, Step 3 |
| 4 | PowerShell: `Activate.ps1 cannot be loaded because running scripts is disabled on this system` | The default execution policy blocks the activation script | `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` once, then rerun `.\.venv\Scripts\Activate.ps1` |
| 5 | `opencode` reports no provider or no models | Almost always the config **file name**: it must be `opencode.json`, not `config.json` | Fix the name, then check the location, then check that the JSON parses with `python3 -m json.tool opencode.json` |
| 5 | `opencode: command not found` right after the installer succeeded | The installer puts the binary in `~/.opencode/bin`, which is not on your `PATH` yet | Reopen the terminal (the installer edits your shell config), or `export PATH="$HOME/.opencode/bin:$PATH"` |
| 7 | `gh: command not found`, or `'gh' is not recognized` | Not installed, or the terminal predates the install | Install it from the 2a table, then open a new terminal |
| 7 | `gh auth status` says you are not logged in, or a `gh` command returns 401 | The sign-in lapsed or the token expired | `gh auth login` signs you back in.  Tokens do expire, so expect this once or twice a semester |
| 7 | `git push` rejected, "authentication failed" | GitHub no longer accepts account passwords over HTTPS | `gh auth login` and then `gh auth setup-git` gives git a credential over HTTPS, or move the remote to SSH |
| 7 | `git@github.com: Permission denied (publickey)` | The key is not loaded in the agent, or its public half was never added to GitHub | `ssh-add -l` lists loaded keys and `ssh-add ~/.ssh/id_ed25519` loads yours; confirm the public half appears under Settings -> SSH and GPG keys; retest with `ssh -T git@github.com` |
| 8 | `uv: command not found` | Not installed, or not on `PATH` yet | Install it from the Step 3 table, then open a new terminal or run `source $HOME/.local/bin/env`; if it still fails, use the documented `python -m venv` fallback and say so |
| 8 | `brew install uv` says your macOS version is unsupported | Homebrew is older than your macOS | `brew update`, then rerun `brew install uv` |

---

## Deliverables

Submit a single PDF or markdown file containing:
- Your tool setup transcript (all five steps, including `opencode --version` and one answered prompt, plus version and OS info)
- Your command-line and git checkpoint transcript (Part 1.5: navigation, `gh auth status`, git commit/push, uv environment)
- Your baseline reflection (one page, four sections)

## If You Cannot Install Locally

If a step fails, use the [Troubleshooting](#troubleshooting) table.  If your machine cannot run the tools, see [Fallbacks and Frequently Asked Questions]({{ site.baseurl }}/Assignments/OverviewFallbacks). It covers Codespaces, lab machines, shared GPU time, the session 5 course container, and the two most common questions.
