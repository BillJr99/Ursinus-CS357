<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-devenvironment.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Your AI Workbench: Shell, Git, and Your First Coding Agent

Today you build the bench you will work at for the rest of the semester, and by the end of it you will have watched an AI agent write code on your own machine.

The bench has four parts, and we build them in order: **the shell** (Step 0, the language you give every one of these tools their instructions in), **a model server** (Step 1), **a versioned workspace** (Step 2), and **a coding agent** (Step 3) that ties them together.  Everything runs directly on your own machine this week.  The single course container (OpenCode, Oh My Pi, and `herdr` in one box) arrives with Local AI in session 5, and Step 5 points forward to it.

Work through the steps in order.  Each practice step shows the command *and* the output you should expect.  If your machine cannot run any part of this, the *Fallbacks* section at the end covers Codespaces and lab machines.

### What each step produces for the Overview assignment

Most of what the Overview assignment asks you to paste comes out of this page.  Capture the output of each proof command as you go, and you will not have to redo any of it.

| Step | The command that proves it | The Overview item it satisfies |
|---|---|---|
| 1 | `ollama --version`, `ollama list`, and `curl http://localhost:11434/api/tags` | Part 1A, Steps 1 and 3 |
| 2 | `git remote -v` | Part 1.5, Step 2 (the repository you will push to) |
| 3 | `opencode --version`, `/models`, one answered prompt | Part 1B, Step 5 |
| 3.4 | `python3 hello_agent.py`, then `git log --oneline` after the push | Part 1A, Step 4, and Part 1.5, Step 2 |
| 3.5 | The `uv` commands | Part 1.5, Step 3 |

---

## Directions and Group Roles

Today is a hands-on build day rather than a discussion, so the POGIL roles work a little differently.  Keep them, and rotate them at Step 3.

- **Manager**: keeps the build moving and makes the call to skip ahead.  Nobody should be stuck on one step while the room moves on.
- **Recorder**: logs every command and every error *verbatim*, including the ones that got fixed.  That log is most of what the Overview assignment asks you to submit.
- **Presenter**: at the end, demos the team's working stack, including the coding-agent run in Step 3, and reports the one thing that took longest.
- **Reflector**: watches for friction the rest of the team stops noticing, and notes which failures were *environment* problems versus *instruction* problems.

Help each other.  This session is graded through the Overview assignment, not through who finishes first.

---

## Key Concepts

Step 0 defines the shell vocabulary.  These are the terms the rest of the page assumes.

| Term | Plain-English Definition | Where You'll Meet It |
|------|--------------------------|----------------------|
| **Shell** | The program that reads your typed line and runs it. On macOS and Linux it is usually `zsh` or `bash`; on Windows, use PowerShell or WSL2 | The `$` (or `PS>`) prompt waiting for you |
| **Working directory** | The folder the shell currently considers "here." Every relative path is measured from it | `pwd` prints it; `cd somewhere` changes it |
| **PATH** | The ordered list of folders the shell searches when you type a program's name. Not in any of them, and you get `command not found` | `echo $PATH` |
| **Repository (repo)** | A folder whose entire history git tracks, so any past state can be restored and any change can be undone | `cs357-work`, created in Step 2 and pushed to GitHub in Step 3.4 |
| **Commit** | A saved point in that history, with a message saying what changed and why | Step 3.4. Commit at every working stopping point |
| **Coding agent** | A program that takes a goal in plain English, reads your files, proposes edits and commands, and loops until it is done or you stop it | `opencode`, installed in Step 3 and given one small job there |
| **Action log** | The running account an agent prints as it works, naming each file it opens or writes and each command it runs | The log the agent prints as it edits `hello_agent.py` |
| **`AGENTS.md`** | A file of standing instructions an agent reads automatically, so you stop retyping context | Written in Step 3.5, and grown for the rest of the semester |

---

## Today's Plan

Anything marked self-paced is for outside class, and nothing graded assumes it.

1. Check what everyone already has installed, and pair up anyone whose tools did not survive the download
2. Steps 0 through 2: the shell, Ollama on the host, and your GitHub repository
3. Step 3: install OpenCode, point it at your model, and hand it one small job
4. Step 5: what the container adds in session 5

**Doing this on your own, outside class?**  Follow the same steps in the same order and skip the roles.  Budget about ninety minutes, most of it downloads: start the Step 1 model pull as soon as you reach it, and read ahead while it runs.

---
## Step 0: The Shell, Briefly

Every step below, and every lab this semester, is typed into a **shell**.  If `cd`, `|`, and `$PATH` are already comfortable, skim the table and go to Step 1.  If they are not, this section is what makes everything after it make sense instead of feeling like incantation.

A shell is not complicated.  It reads one line of text, runs the command named at the front of it, and prints what comes back.  That is the entire contract.  Everything else is vocabulary.  The full beginner's treatment, with files, pipes, redirection, environment variables, and processes, is the [Setup and Shell tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell).

| Term | What it means | How you see it |
|------|---------------|----------------|
| **Terminal** | The window the shell runs inside. The shell is the engine; the terminal is the dashboard | Terminal.app, Windows Terminal, or the panel at the bottom of VS Code |
| **Pipe** (`\|`) | Sends the output of the command on the left straight into the command on the right, with no file in between | `grep ERROR agent.log \| wc -l` counts error lines |
| **Redirect** (`>`, `>>`) | Sends output into a file instead of onto your screen. `>` overwrites, `>>` appends | `python3 run_eval.py > results.txt` |
| **Environment variable** | A named value the shell hands to every program it launches. The standard way to pass configuration without typing it into your code | `export OLLAMA_HOST=http://localhost:11434` |

### The eight commands that carry the whole course

```bash
pwd                 # where am I?
ls -la              # what is here, including hidden files like .git
cd ~/cs357          # go there ( ~ means your home directory )
cat notes.md        # print a file
less agent.log      # page through a long file ( q to quit )
grep ERROR agent.log      # print only the lines containing ERROR
python3 script.py         # run a program (Windows: python script.py)
ps aux | grep ollama      # is that process actually running? (minimal images: apt install procps)
```

Two more you will want the first time something hangs: **Ctrl-C** interrupts whatever is running in the foreground, and **Ctrl-D** (or `exit`) leaves the shell you are in.

### Read before you run

This is a course about handing work to systems that act on your behalf, so start the habit here: **read a command before you press Enter, especially one you pasted.**  Ask three questions.

1.  *What does it change?* `ls` and `grep` only read. `rm`, `mv`, and `>` destroy or overwrite.
2.  *Where does it point?* `rm -rf build/` deletes a folder in your project. `rm -rf /` attacks your whole machine.  One character.
3.  *Who wrote it?*  A command from these notes and a command a chatbot produced for you deserve different amounts of trust, and by Step 3 you will be running commands an agent proposed.

A classmate pastes you this and says it will clean up the workspace:

```bash
rm -rf ~ /cs357-work/scratch
```

What does it actually do?

[( )] Deletes the `scratch` folder inside `cs357-work`
[(X)] Deletes your entire home directory, then complains that `/cs357-work/scratch` does not exist
[( )] Nothing; the space makes it invalid
[( )] Asks for confirmation before deleting anything

> **Why this answer?**  There is a space after the tilde.  That splits one path into two arguments, and the first one is your home directory.  This is not a trick question; it is a real and well documented way people have lost their work, and it is the class of mistake you are being asked to catch in a command a machine hands you.

---

## Step 1: Ollama on the Host, First

Everything in this course talks to a local model, so the model server comes first, **installed natively on your machine**.

1.  Install [Ollama](https://ollama.com/download) for your operating system.
2.  Pull the course model (about 2 GB; do this on good wifi):

```bash
ollama pull llama3.2
```

3.  Verify the server answers **from your terminal**:

```bash
ollama --version
ollama list
curl http://localhost:11434/api/tags
```

Expected: a version string, `ollama list` showing `llama3.2:latest`, then a JSON blob whose `"models"` list includes `llama3.2`.  (The Overview assignment asks you to submit a transcript of exactly this.  Capture your output as you go and you will not have to redo it.)

> - `ollama: command not found`: reopen the terminal, or find the binary (`ls /usr/local/bin/ollama`) and add its directory to `PATH`.
> - The pull stalls: rerun `ollama pull llama3.2`; it resumes rather than restarting.
> - `Connection refused` from `curl`: the server is not running.  Start the Ollama desktop app, or run `ollama serve` in its own terminal and leave it open.

Note the address you just used: `localhost:11434`.  Hold that thought.  In Step 5 you will meet a second name for the same server, and knowing why is the point of the container design.

---

## Step 2: Create Your Workspace Repository on GitHub

Your lab work lives in a private GitHub repository named `cs357-work`, the folder you will keep versioned and pushed all semester.

**Git comes first.**  Check that it is installed:

```bash
git --version
```

If that fails, install it for your system:

| System | Install Git |
|---|---|
| macOS | Run any `git` command and accept the offer to install the developer tools, or `brew install git` |
| Windows | `winget install --id Git.Git -e`, then open a new PowerShell window |
| Ubuntu or WSL2 | `sudo apt install git` |

Then set your identity once; every commit records it:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --get user.name
```

Expected: `git --version` prints a version such as `git version 2.43.0`, and the last command prints the name you just set.

> - `fatal: unable to auto-detect email address` or `Please tell me who you are` at the first commit: you skipped the two `git config --global` lines.  Run them, then commit again.

1.  Install the GitHub CLI (`brew install gh` on a Mac with Homebrew, `winget install --id GitHub.cli` on Windows, or the apt recipe on [cli.github.com](https://cli.github.com/) for Ubuntu or WSL2).  Confirm with `gh --version`.
2.  Sign in once.  Look for a key you already trust first:

```bash
ls -al ~/.ssh
gh auth login
```

Choose **GitHub.com**, **SSH**, let it generate a key if you have none, then **Login with a web browser** and paste the one-time code.  Confirm with `gh auth status`.

3.  Create the repository and clone it, in one command:

```bash
cd ~
gh repo create cs357-work --private --clone
cd cs357-work
git remote -v
```

Expected:

```text
origin  git@github.com:YOURUSERNAME/cs357-work.git (fetch)
origin  git@github.com:YOURUSERNAME/cs357-work.git (push)
```

The clone is a git repository that already knows its GitHub remote, the versioned half of the environment.

> - `gh: command not found`, or `'gh' is not recognized`: not installed, or the terminal predates the install.  Reopen the terminal.
> - `gh auth status` says you are not logged in, or a `gh` command returns 401: run `gh auth login` again.  Tokens expire once or twice a semester.
> - `git@github.com: Permission denied (publickey)`: `ssh-add -l` lists loaded keys, `ssh-add ~/.ssh/id_ed25519` loads yours, and the public half must appear under Settings -> SSH and GPG keys.

---

## Step 3: Your First Coding Agent

Everything so far has been you typing commands.  Now you hand the same bench to an agent and watch it type them instead.

A **coding agent** is the agent loop from the *Agent Loop* activity, wired to your file system and your terminal instead of a calculator.  You state a goal in plain English; it reads your files, proposes edits and commands, asks permission at the gates you leave open, runs what you approve, reads the result, and loops.  Same perceive-plan-act cycle, much larger blast radius, which is why you work in a git repository from Step 2.  If it makes a mess, `git checkout .` undoes the mess.

We use **OpenCode** because it speaks to any OpenAI-compatible backend, so it talks to the Ollama server already running on your machine without an account, an API key, or a bill.

### 3.1 Install it

One row for your system, from [opencode.ai](https://opencode.ai/):

| System | Install OpenCode |
|---|---|
| macOS, Linux, or WSL2 | `curl -fsSL https://opencode.ai/install \| bash` |
| Any system with Node.js 20 or newer | `npm i -g opencode-ai` |
| Native Windows, in PowerShell | `choco install opencode` or `scoop install opencode` |

Verify:

```bash
opencode --version
```

That first command pipes a script off the internet into a shell, which is the thing Step 0 told you to think twice about.  Two reasons it is defensible: the URL is the project's own documented installer, and you can read it first with `curl -fsSL https://opencode.ai/install` before piping.

> - `opencode: command not found` right after the installer succeeded: the installer puts the binary in `~/.opencode/bin`, which is not on your `PATH` yet.  Reopen the terminal (the installer adds a PATH line to your shell config), or run `export PATH="$HOME/.opencode/bin:$PATH"` for this session.

### 3.2 Point it at your own model

OpenCode reads a file called `opencode.json`, and the name matters: it is not `config.json`.  If OpenCode later reports no provider or no models, this file name is the first thing to check.  Put it at the root of your `cs357-work` repository, so it applies to that project and survives every session:

```bash
cd ~/cs357-work
cat > opencode.json <<'JSON'   # PowerShell: notepad opencode.json, paste what stands between the two markers, save
{
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": { "llama3.2": { "name": "llama3.2 (raw Ollama)" } }
    }
  }
}
JSON
```

Because OpenCode runs natively this week, `localhost` is correct.  (In session 5, inside the container, the same block uses `host.docker.internal`.)  A project-level file configures that repository; a copy in `~/.config/opencode/opencode.json` configures everything you open.  The distinction starts to matter in the *MCP* session, when a configuration can attach a whole tool server to a project.

Verify:

```bash
opencode
```

Then type `/models` and confirm your Ollama provider is listed.  **Tab** cycles the primary agents, `build` and `plan`; `plan` may read and propose but cannot change files.  Make a habit of reading which one the input line names before you press Enter.

> - No provider listed: check the file name, then the location, then that the JSON parses with `python3 -m json.tool opencode.json`.

### 3.3 Write a first program that crosses to the model

Before the agent touches anything, make one small file yourself, so you know what the starting state looks like.  PowerShell: `notepad hello_agent.py`, paste what stands between the two markers, save.

```bash
cat > hello_agent.py <<'PYEOF'
import requests

response = requests.post(
    "http://localhost:11434/api/chat",
    json={
        "model": "llama3.2",
        "messages": [{"role": "user", "content": "Say hello to CS357 in five words."}],
        "stream": False,
    },
)
print(response.json()["message"]["content"])
PYEOF
python3 hello_agent.py
```

Expected: one short model-generated greeting.  A sentence of text means success; a `ConnectionError` means revisit Step 1.  The `requests` library may need installing first; the Overview assignment's Step 4 names two supported ways and one trap.

Commit both files before any agent runs, so `git checkout` has something to restore and the tree is clean when the agent starts:

```bash
git status --short
git add opencode.json hello_agent.py
git commit -m "Add the first agent files"
git push -u origin main
```

Expected: `git status --short` shows `?? hello_agent.py` and `?? opencode.json`; the commit prints a line beginning `[main`; the push ends with `main -> main`.  The first push in an empty repository needs `-u origin main`; if your branch has another name, run `git branch -M main` first.

### 3.4 Hand the agent one small job

With `hello_agent.py` sitting there, still in `~/cs357-work`:

```bash
opencode
```

Type, as your goal:

```text
Add a docstring to hello_agent.py explaining what it does, and print the
model's reply with a "Model says: " prefix. Do not change anything else.
```

Watch what happens, and *watch it deliberately*.  The agent shows you what it intends to change before it changes it.  Read the action log.  Approve it.  Then, back at the shell:

```bash
git status --short     # which files it touched
git diff               # read what the agent changed before you stage it
python3 hello_agent.py
git add hello_agent.py
git commit -m "First coding-agent edit"
git push
git log --oneline
```

Scroll back through the action log before you leave the session.  That record, every file opened and every command run, is the only account of what the agent did, and it is gone when you quit.

> **You've succeeded when** the action log names a file you can then open and explain line by line, and the script still runs.  If the agent broke it, that is a perfectly good outcome for today: `git checkout hello_agent.py` and try a smaller instruction.

### 3.5 Leave it standing instructions, and stand up the environment

Every tool in this family reads a project instruction file so you stop retyping context.  For OpenCode the file is `AGENTS.md` in your project root.  PowerShell: `notepad AGENTS.md`, paste what stands between the two markers, save.

```bash
cat > AGENTS.md <<'MD'
# cs357-work

My CS357 lab workspace.

- The model server is on my machine at http://localhost:11434 (llama3.2).
- Python 3, standard library plus `requests`. Ask before adding a dependency.
- Every script must handle network errors and print a located message, e.g. [lab1:chat].
- Small, readable functions with docstrings. No cleverness I would not want to grade.

## GitHub: try gh, fall back to git, then ask

1. Reach for `gh` first for anything GitHub-side: creating and cloning
   repositories, issues, pull requests, reviews. Confirm once per session
   with `gh auth status`.
2. Fall back to `git` for what it does on its own: pull, add, commit, push,
   log, status. Say in your next message that you fell back, and why.
3. If both fail, stop and ask me. A push that prompts for a password, or a
   401 or 403 from either tool, means there is no working credential here.
   Tell me which command failed and what it said. Do not switch the remote
   between HTTPS and SSH, do not ask me to paste a token into a file, and
   do not retry in a loop.

## Credentials

Never ask me to paste a token, key, or password into this conversation, and
never print one into your output. If a task needs a secret, stop and tell me
which environment variable should hold it, then assume it is set.
MD
git add AGENTS.md
git commit -m "Add standing instructions for the agent"
git push
```

Only `AGENTS.md` is new here; the other files are already committed.  The third rule matters for your safety.  An agent that hits an authentication failure will try to fix it, because fixing things is what you asked it to do, and every repair available to it is worse than stopping.  "Stop and tell me" is not the agent's instinct.  It is a rule you give it.

That file is a **system prompt you keep in version control**.  You will refine it all semester.

### 3.6 The reproducible Python environment

Later labs install more packages.  The course standard is [uv](https://docs.astral.sh/uv/), and the Overview assignment's Part 1.5 walks through it.  In one line each: macOS with Homebrew `brew install uv`; elsewhere the standalone installer from astral.sh; Windows `winget install --id=astral-sh.uv -e`.  Then:

```bash
cd ~/cs357-work
uv init
uv venv
uv add requests
uv run python -c "import requests; print(requests.__version__)"
```

Expected: `Installed` lines that include `requests`, then a version number.

Three files now exist in the repository: `pyproject.toml` and `uv.lock` belong in version control, and `.venv/` does not.  Add one line to `.gitignore` and commit:

```bash
echo ".venv/" > .gitignore      # PowerShell: notepad .gitignore with the single line .venv/
git add .gitignore pyproject.toml uv.lock
git commit -m "Ignore the virtual environment"
git push
```

---

## Step 4: Three Properties to Insist On

Look back at what just happened.  You gave a program permission to change files on your computer, and it did.  The reason that was reasonable is not that you trusted the model.  It is that the bench gives you three specific properties, and they are the vocabulary for the rest of this course.

| Property | The question it answers | What gave it to you today | What its absence looks like |
|---|---|---|---|
| **Observability** | *What did it actually do?* | The plan before the change, then the action log after it, then the file itself | An agent that reports "done, I fixed the bug" and you have no independent way to check |
| **Reversibility** | *Can I undo it?* | `git checkout .`, because you started from a clean tree and pushed to GitHub | An afternoon's work quietly overwritten with no version history to restore from |
| **Isolation** | *What could it have reached?* | Nothing yet, honestly: this week the agent runs on your own machine.  Session 5 adds the container, whose one mount bounds what agent code can touch | An agent running with your credentials, one bad path away from your documents |

Notice two things about that table.

They are independent.  You can have any two without the third, and each combination fails differently.  Observability without reversibility means you get to watch the damage in detail.  Reversibility without isolation means you can restore the repository and not the credential that leaked out of it.

None of them come from the model.  They are properties of the *environment* you put the model in.  That is why we spent a session on the bench before we spent one on the agent, and it is why isolation arrives deliberately in session 5 rather than being assumed now.

A student runs a coding agent directly in their home directory, outside any repository, and carefully reads every change before approving it.  Which of the three properties do they have?

[( )] All three; reading the changes covers it
[(X)] Observability only.  Nothing bounds what the agent can reach, and nothing can restore a file it overwrote
[( )] Observability and reversibility, since they could retype anything lost
[( )] None; reading a change is not real observability

> **Why this answer?**  Reading the action log is genuine observability and it is worth something.  The trap is believing it is worth everything.  Careful review catches a bad change you are shown; it does nothing about a file the agent touched outside the change it described, and it gives you no way back once the write has landed.

---

## Step 5: What the Container Adds in Session 5

Week 1 runs natively on purpose: fewer moving parts while you learn the shell and the agent loop.  In session 5, alongside Local AI, the course builds its single container with OpenCode, Oh My Pi, and `herdr` inside.

The idea is **isolation**: the container sees exactly one folder of your machine, mounted as its workspace, and the agent inside it cannot reach the rest.  Inside that container, `localhost` means *the container*, not your machine, so your code reaches the host Ollama server at `http://host.docker.internal:11434`.  That one hostname is the whole difference between the two addresses you have seen today.

When the session arrives, the [Course Container tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/CourseContainer) builds and enters it, and the [Docker tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker) explains images, ports, volumes, and isolation from first principles.  Nothing in this week assumes it.

---

## Model: What Did You Just Delegate?

Look back at the session you just ran, with your team.

### Critical Thinking Questions

1.  Name the four parts of the agent loop in what you just watched: where did OpenCode **perceive**, **plan**, **act**, and **remember**?  Point at specific things on your screen, not at the diagram.

   > *Hint: Reading your files is one of them.  The action log is another.  Your approval sits between two of them, which is the whole point.*

2.  You approved a change before it was applied.  What, precisely, would have been different if you had approved without reading?  Name a specific bad outcome that the reading step was your only defense against.

3.  Why does the course have you install Ollama on your machine in Week 1 and only build the container in Session 5?  Give one reason that is about learning and one that is about safety.

   > *Hint: What does the container buy you, and what does it hide?  Which of those do you want a beginner to meet first?*

4.  Compare two ways of telling this agent about your project: retyping the context at the start of every session, versus committing `AGENTS.md`.  Beyond convenience, what does putting the instructions under version control let you do that retyping does not?

   > *Hint: What happens when the instructions turn out to be wrong?  What can you do with a file that has a history?*

> **Common Misconception:** "The agent ran my code, so the agent understands my project."  It does not.  It read the text of some of your files and produced text that looked like a plausible edit.  Everything that made that edit *correct* was your reading of the change and the test you ran afterward.  The review step is not a formality you will outgrow with a better model; it is the part of the loop where a human is still doing the work.

---

## Troubleshooting

The entries are in step order.  Find the step you are on and work down its entries before you post in the course channel; when you do post, include the exact command and its full output.

**Step 0: `command not found` after an install.**  The tool is installed somewhere not on your `PATH`, or the terminal predates the install.  Reopen the terminal, then check `echo $PATH` (PowerShell: `$env:Path -split ";"`).

**Step 1: `ollama: command not found`.**  Reopen the terminal; if it persists, find the binary and add its directory to `PATH`.

**Step 1: `Connection refused` from `curl`.**  The Ollama server is not running.  Start the desktop app, or run `ollama serve` in its own terminal and leave it open.

**Step 1: the model pull stalls or fails.**  Rerun `ollama pull llama3.2`; it resumes rather than restarting.  Out of disk space partway through means clearing space and rerunning; the model is about 2 GB.

**Step 2: `gh: command not found`, or `'gh' is not recognized`.**  Install it from the Step 2 rows, then open a new terminal.

**Step 2: `gh auth status` says you are not logged in, or a `gh` command returns 401.**  `gh auth login` signs you back in.  Tokens do expire, so expect this once or twice a semester.

**Step 2: `git@github.com: Permission denied (publickey)`.**  `ssh-add -l` lists loaded keys and `ssh-add ~/.ssh/id_ed25519` loads yours; confirm the contents of `id_ed25519.pub` appear under Settings -> SSH and GPG keys, then retest with `ssh -T git@github.com`.

**Step 3.1: `opencode: command not found` right after the installer succeeded.**  The installer places the binary in `~/.opencode/bin`.  It also adds a PATH line to your shell config, so reopening the terminal usually fixes it; otherwise run `export PATH="$HOME/.opencode/bin:$PATH"`.

**Step 3.2: OpenCode starts but reports no provider or no models.**  Nine times out of ten the config is named `config.json` instead of `opencode.json`.  Check the file name first, then the location, then that the JSON parses with `python3 -m json.tool opencode.json`.

**Step 3.3: `ModuleNotFoundError: No module named 'requests'`.**  Install it in the Python you actually run: `python3 -m pip install requests` after activating a virtual environment, or `uv add requests` and run with `uv run`.  See the Overview assignment's Step 4 for both supported routes.

**Step 3.4: the agent proposes an edit that is obviously wrong, or loops on the same failed idea.**  Expected behavior for a 3B local model.  Stop it with Ctrl-C, `git checkout .` to discard, and give a smaller, more concrete instruction.

---

## Quick Reference

| Task | Command |
|------|---------|
| Start the model server | `ollama serve`, or the Ollama desktop app; `ollama pull llama3.2` once |
| Confirm the server answers | `curl http://localhost:11434/api/tags` |
| Create and clone the workspace | `gh repo create cs357-work --private --clone` |
| Sign in to GitHub once | `gh auth login`, then `gh auth status` |
| Install the coding agent | `curl -fsSL https://opencode.ai/install \| bash` (or `npm i -g opencode-ai`) |
| Point the agent at your model | `opencode.json` at the repository root, `baseURL` = `http://localhost:11434/v1` |
| Standing instructions for the agent | `AGENTS.md` in the repo root, committed |
| Undo whatever the agent did | `git checkout .` (or `git checkout <file>`) |
| Reproducible Python | `uv init`, `uv venv`, `uv add <package>`, `uv run python ...` |
| Container in session 5 | [Course Container tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/CourseContainer) |
| How the container works | [Docker tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker) |
| Shell, in full | [Setup and Shell tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell) |

---

## Fallbacks

**Codespaces.** If your machine cannot run the tools, or you are on a lab machine you cannot install on, GitHub Codespaces runs the same course in a cloud development container.  Create a codespace on your `cs357-work` repository and run the same commands there.  Give the first boot ten minutes.

**Shared GPU time.** If your laptop cannot run a local model, use Codespaces or a lab machine and tell me in the first week.  If the course gets shared GPU time, I announce it in class.

---

## Further Reading

- [The Setup and Shell tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell): the terminal, files, pipes, environment variables, and processes, in full
- [The Course Container tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/CourseContainer): session 5's single container, built and verified
- [The Docker tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker): images, containers, ports, volumes, and isolation
