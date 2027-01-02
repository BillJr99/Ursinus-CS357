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

The bench has four parts, built in order: **the shell** (Step 0), **a model server** (Step 1), **a versioned workspace** (Step 2), and **a coding agent** (Step 3).  Everything runs natively this week; the course container arrives in session 5 (Step 5).

Work through the steps in order.  Each practice step shows the command *and* the output you should expect.  If your machine cannot run any part of this, the *Fallbacks* section at the end covers Codespaces and lab machines.

**Learning Goals:**
- Use the shell commands and the read-before-you-run habit the course relies on.
- Install Ollama on your host and confirm it serves a model.
- Create a versioned workspace repository on GitHub and push to it.
- Install a coding agent, point it at your own model, and hand it one small job.

## What each step produces for the Overview assignment

Capture the output of each proof command as you go; it is what the Overview assignment asks for.

| Step | The command that proves it | The Overview item it satisfies |
|---|---|---|
| 1 | `ollama --version`, `ollama list`, and `curl http://localhost:11434/api/tags` | Part 1A, Steps 1 and 3 |
| 2 | `git remote -v` | Part 1.5, Step 2 (the repository you will push to) |
| 3 | `opencode --version`, `/models`, one answered prompt | Part 1B, Step 5 |
| 3.4 | `python3 hello_agent.py`, then `git log --oneline` after the push | Part 1A, Step 4, and Part 1.5, Step 2 |
| 3.5 | The `uv` commands | Part 1.5, Step 3 |

---

## Directions and Group Roles

Keep the POGIL roles and rotate them at Step 3.  The **Manager** keeps the build moving; the **Recorder** logs every command and error verbatim; the **Presenter** demos the working stack; the **Reflector** notes which failures were environment problems and which were instruction problems.  This session is graded through the Overview assignment.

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

A shell reads one line, runs the command at the front, and prints the result.  The full beginner's treatment, with files, pipes, redirection and environment variables, is the [Setup and Shell tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell); its [later page](https://www.billmongan.com/Ursinus-CS357/Tutorials/ShellLater) adds processes.  The table is the vocabulary the rest of this page assumes.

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

**Read a command before you press Enter, especially one you pasted.**  Three questions: what does it change (`ls` reads; `rm`, `mv` and `>` destroy or overwrite); where does it point (`rm -rf build/` against `rm -rf /` is one character); and who wrote it (these notes and a chatbot's output deserve different trust).

A classmate pastes you this and says it will clean up the workspace:

```bash
rm -rf ~ /cs357-work/scratch
```

What does it actually do?

[( )] Deletes the `scratch` folder inside `cs357-work`
[(X)] Deletes your entire home directory, then complains that `/cs357-work/scratch` does not exist
[( )] Nothing; the space makes it invalid
[( )] Asks for confirmation before deleting anything

> **Why this answer?**  The space after the tilde splits one path into two arguments; the first is your home directory.  This is a real, documented way people lose work.

---

## Step 1: Ollama on the Host, First

The course talks to a local model, so the model server comes first, **installed natively on your machine**.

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

Expected: a version string, `llama3.2:latest` in `ollama list`, and `llama3.2` in the `"models"` list.  The Overview assignment wants this transcript.

> - `ollama: command not found`: reopen the terminal, or add the binary's directory to `PATH`.
> - Pull stalls: rerun `ollama pull llama3.2`; it resumes.
> - `Connection refused`: start the Ollama app, or run `ollama serve` and leave it open.

Remember `localhost:11434`; Step 5 introduces the container's name for the same server.

---

## Step 2: Create Your Workspace Repository on GitHub

Your lab work lives in the private GitHub repository `cs357-work`, kept versioned and pushed all semester.  Check git first:

```bash
git --version
```

If that fails, install it for your system:

| System | Install Git |
|---|---|
| macOS | Run any `git` command and accept the offer to install the developer tools, or `brew install git` |
| Windows | `winget install --id Git.Git -e`, then open a new PowerShell window |
| Ubuntu or WSL2 | `sudo apt install git` |

Set your identity once; every commit records it:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --get user.name
```

Expected: `git --version` prints a version such as `git version 2.43.0`, and the last command prints the name you just set.

> - `fatal: unable to auto-detect email address` or `Please tell me who you are` at the first commit: you skipped the two `git config --global` lines.  Run them, then commit again.

1.  Install the GitHub CLI (`brew install gh`, `winget install --id GitHub.cli`, or the apt recipe on [cli.github.com](https://cli.github.com/)).  Confirm with `gh --version`.
2.  Sign in once.  Look for a key you already trust first:

```bash
ls -al ~/.ssh
gh auth login
```

Choose **GitHub.com**, **SSH**, generate a key if needed, then **Login with a web browser**.  Confirm with `gh auth status`.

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

The clone already knows its GitHub remote.

> - `gh: command not found`: reinstall, then reopen the terminal.
> - Not logged in, or a 401: run `gh auth login` again; tokens expire once or twice a semester.
> - `git@github.com: Permission denied (publickey)`: `ssh-add -l` lists loaded keys, `ssh-add ~/.ssh/id_ed25519` loads yours, and the public half must appear under Settings -> SSH and GPG keys.

---

## Step 3: Your First Coding Agent

Now hand the bench to an agent and watch it type the commands.  A **coding agent** is the agent loop from *Agent Loop*, wired to your files and terminal; it reads, proposes, asks at the gates you leave open, runs what you approve, and loops.  We use **OpenCode**, which speaks to the Ollama server with no account, key or bill.  The [Agentic CLI Tools tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs) compares it with the other agents you will meet.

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

That command pipes a script off the internet into a shell.  It is the project's own documented installer, and you can read it first with `curl -fsSL https://opencode.ai/install`.

> - `opencode: command not found` right after the installer succeeded: the installer puts the binary in `~/.opencode/bin`, which is not on your `PATH` yet.  Reopen the terminal (the installer adds a PATH line to your shell config), or run `export PATH="$HOME/.opencode/bin:$PATH"` for this session.

### 3.2 Point it at your own model

OpenCode reads `opencode.json`, not `config.json`.  Put it at the root of `cs357-work` so it applies to that project and survives every session:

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

Natively this week, `localhost` is correct; in session 5 the container uses `host.docker.internal`.  A project-level file configures that repository rather than every project you open; a copy in `~/.config/opencode/opencode.json` configures everything you open.  The distinction starts to matter in the *MCP* session, when a configuration can attach a whole tool server to a project.

Run `opencode`, type `/models`, and confirm the Ollama provider.  **Tab** cycles `build` and `plan`; `plan` can read and propose but not edit.  Check which agent the input line names before you press Enter.

> - No provider listed: check the file name, the location, and that the JSON parses with `python3 -m json.tool opencode.json`.

### 3.3 Write a first program that crosses to the model

Make one small file yourself first, so you know the starting state.  PowerShell: `notepad hello_agent.py`.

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

Expected: one short greeting.  A `ConnectionError` means revisit Step 1; the `requests` install routes are in the Overview assignment's Step 4.

Commit both files before the agent runs, so `git checkout` has something to restore:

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

The agent shows what it intends to change before it changes it.  Read the action log, approve, then:

```bash
git status --short     # which files it touched
git diff               # read what the agent changed before you stage it
python3 hello_agent.py
git add hello_agent.py
git commit -m "First coding-agent edit"
git push
git log --oneline
```

The action log is the only account of what the agent did, and it is gone when you quit.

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

Only `AGENTS.md` is new here.  Its credential rules are yours, not the agent's instinct: an agent that cannot authenticate will try to fix it, and every repair is worse than stopping.  You will refine this system prompt all semester.

### 3.6 The reproducible Python environment

The course standard is [uv](https://docs.astral.sh/uv/).  Install it with Homebrew, the standalone installer, or `winget install --id=astral-sh.uv -e`.  Then:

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

You gave a program permission to change files, and it did.  That was reasonable because of three properties of the bench, not because you trusted the model:

| Property | The question it answers | What gave it to you today | What its absence looks like |
|---|---|---|---|
| **Observability** | *What did it actually do?* | The plan before the change, then the action log after it, then the file itself | An agent that reports "done, I fixed the bug" and you have no independent way to check |
| **Reversibility** | *Can I undo it?* | `git checkout .`, because you started from a clean tree and pushed to GitHub | An afternoon's work quietly overwritten with no version history to restore from |
| **Isolation** | *What could it have reached?* | Nothing yet, honestly: this week the agent runs on your own machine.  Session 5 adds the container, whose one mount bounds what agent code can touch | An agent running with your credentials, one bad path away from your documents |

They are independent: any two without the third fails differently.  Observability without reversibility lets you watch the damage; reversibility without isolation restores the repository but not a leaked credential.  None come from the model; they are properties of the *environment*, which is why isolation arrives in session 5 rather than being assumed now.

A student runs a coding agent directly in their home directory, outside any repository, and carefully reads every change before approving it.  Which of the three properties do they have?

[( )] All three; reading the changes covers it
[(X)] Observability only.  Nothing bounds what the agent can reach, and nothing can restore a file it overwrote
[( )] Observability and reversibility, since they could retype anything lost
[( )] None; reading a change is not real observability

> **Why this answer?**  Reading the log is real observability, but it catches only changes you are shown and offers no way back after a write lands.

---

## Step 5: What the Container Adds in Session 5

Week 1 runs natively on purpose.  In session 5 the course builds its single container with OpenCode, Oh My Pi and `herdr` inside.  **Isolation** means the container sees one mounted folder, and `localhost` there means the container; the host Ollama server is `http://host.docker.internal:11434`.  The [Course Container tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/CourseContainer) builds and enters it; the [Docker tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker) explains images, ports, volumes and isolation.  Nothing this week assumes it.

---

## Model: What Did You Just Delegate?

Look back at the session you just ran, with your team.

### Critical Thinking Questions

1.  Name the four parts of the agent loop in what you just watched: where did OpenCode **perceive**, **plan**, **act**, and **remember**?  Point at specific things on your screen, not at the diagram.

   > *Hint: Perceive reads files; the action log records acts; your approval sits between plan and act.*

2.  You approved a change before it was applied.  What, precisely, would have been different if you had approved without reading?  Name a specific bad outcome that the reading step was your only defense against.

3.  Why does the course have you install Ollama on your machine in Week 1 and only build the container in Session 5?  Give one reason that is about learning and one that is about safety.

   > *Hint: What does the container buy, and what does it hide?*

4.  Compare two ways of telling this agent about your project: retyping the context at the start of every session, versus committing `AGENTS.md`.  Beyond convenience, what does putting the instructions under version control let you do that retyping does not?

   > *Hint: What can you do with a file that has a history?*

> **Common Misconception:** "The agent ran my code, so the agent understands my project."  It does not.  It read the text of some of your files and produced text that looked like a plausible edit.  Everything that made that edit *correct* was your reading of the change and the test you ran afterward.  The review step is not a formality you will outgrow with a better model; it is the part of the loop where a human is still doing the work.

---

## Troubleshooting

Most failures repeat the note beside their step. Three that do not:

- `command not found` after an install: reopen the terminal so the new `PATH` applies, then check `echo $PATH`.
- A publickey refusal: load your key with `ssh-add`, and confirm its public half is listed on your GitHub account.
- OpenCode reports no provider or no models: the file must be named `opencode.json`, sit at the repository root, and parse with `python3 -m json.tool`.

The full shell treatment is in the [Setup and Shell tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell); container-side errors are in the [Course Container tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/CourseContainer).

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

**Codespaces.** If your machine cannot run the tools, create a codespace on `cs357-work` and run the same commands there; give the first boot ten minutes.

**Shared GPU time.** If your laptop cannot run a local model, use Codespaces or a lab machine and tell me in the first week.

---

## Exercises

1. **Run the setup end to end in a fresh folder.** Make a practice folder named `workbench-check` next to `cs357-work`, run `git init` in it, add one short text file, check that `llama3.2` is pulled, point `opencode.json` at `http://localhost:11434/v1`, and ask the agent to explain that file.  Your `cs357-work` repository stays as it is.
   *You've succeeded when:* `curl http://localhost:11434/api/tags` lists the model, and the agent's reply names the file's actual contents.

2. **Break one thing on purpose, then fix it.** In `workbench-check`, rename `opencode.json` or point it at a port with nothing listening, run a task, and record the exact error and the fix.  Then restore the working state.
   *You've succeeded when:* your log names the symptom, the cause, and the command that restored the setup.

---

## Reflection Prompt

**Personal:** Which step took you the longest, and was the problem the tool or the instruction?

**Technical:** The workbench gives an agent read and write access to one folder. Which property (observability, isolation, or reversibility) would you add first, and what would it cost?

**Societal:** A student who cannot run the tools at home leans on Codespaces or a lab machine. What does that dependency do to who can take the course?

---

## Further Reading

- [The Setup and Shell tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell): the terminal, files, pipes and environment variables, in full; [Shell: Later in the Course](https://www.billmongan.com/Ursinus-CS357/Tutorials/ShellLater) adds processes
- [The Course Container tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/CourseContainer): session 5's single container, built and verified
- [The Docker tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker): images, containers, ports, volumes, and isolation
