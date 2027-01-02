---
layout: textbook
permalink: /Tutorials/Uv
title: "CS357: Foundations of Artificial Intelligence - Python Environments with uv"
info:
  coursenum: CS357
  purpose: "To install uv, the course's Python environment manager, and use it to create a reproducible project environment for the labs."
  eyebrow: "Tutorial"
  numbering: false
tags:
- python
- uv
- setup
---

## About This Tutorial

The course standard for a Python environment is [uv](https://docs.astral.sh/uv/).  This page installs it and shows the four commands every lab uses.  The [Setup and Shell tutorial]({{ site.baseurl }}/Tutorials/Shell) covers `venv` and `pip`, the built-in alternative.
{: .tb-lede}

## Install uv

| System | Install uv |
|---|---|
| macOS, with Homebrew | `brew install uv` |
| macOS, Linux, or WSL2 Ubuntu | `curl -LsSf https://astral.sh/uv/install.sh \| sh`, then open a new terminal or run `source $HOME/.local/bin/env` |
| Windows, PowerShell | `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 \| iex"`, or `winget install --id=astral-sh.uv -e` |
| Any system, through pipx | `pipx install uv` (then `pipx ensurepath`) |

## Create the environment

Then, in `~/cs357`:

```bash
cd ~/cs357
uv init
uv venv
uv add requests
uv run python -c "import requests; print(requests.__version__)"
```

**What you should see.**  `uv add` prints `Installed` lines that include `requests`, and the last command prints a version number such as `2.32.3`.

Three files now exist in the repository: `pyproject.toml` and `uv.lock` belong in version control, and `.venv/` does not.  Add one line to `.gitignore` and commit:

```bash
echo ".venv/" > .gitignore      # PowerShell: notepad .gitignore with the single line .venv/
git add .gitignore pyproject.toml uv.lock
git commit -m "Ignore the virtual environment"
```

> - `uv: command not found` means the installer's directory is not on your `PATH` yet; restart the terminal, or run `source $HOME/.local/bin/env`.
> - `uv add` complains that no `pyproject.toml` was found: run `uv init` in the same directory first.
> - Skip `uv init` if you already ran it; uv refuses with `Cannot initialize a project ... pyproject.toml already exists`.
> - If you cannot install uv, fall back to `python3 -m venv .venv`, `source .venv/bin/activate`, and `python3 -m pip install requests` (PowerShell: `.\.venv\Scripts\Activate.ps1`), and note in your submission that you used the fallback.

## Other ways to install a library

| Tool | The command | What it does, and when to use it |
|---|---|---|
| **pip in a virtual environment** | macOS, Linux, or WSL2: `cd ~/cs357`, `python3 -m venv .venv`, `source .venv/bin/activate`, then `python3 -m pip install requests`.  PowerShell: `python -m venv .venv`, `.\.venv\Scripts\Activate.ps1`, then `python -m pip install requests` | A private library folder for one project.  Activating it (the prompt gains a `(.venv)` prefix) makes `python3` and `pip` mean that copy; activate it again in every new terminal.  Installing without one stops with `error: externally-managed-environment` on Ubuntu, Debian, and a fresh WSL2 Ubuntu |
| **pipx** | `pipx install requests` | Stops with `No apps associated with package requests`, and that is the right answer: pipx installs *programs*, not libraries for your scripts to import |
