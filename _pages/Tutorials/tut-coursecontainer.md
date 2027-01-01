---
layout: textbook
permalink: /Tutorials/CourseContainer
redirect_from:
  - /Tutorials/SetupBasics
title: 'CS357: Foundations of Artificial Intelligence - The Course Container'
info:
  coursenum: CS357
  purpose: "To build and enter the single course container in session 5, verify the tools inside it, set Git identity and a push credential, and update it later."
  eyebrow: "Tutorial"
  numbering: false
tags:
- setup
- containers
- opencode
- reference
---

## About This Tutorial

The one course container carries OpenCode, Oh My Pi and herdr together, and it arrives with Local AI in session 5. Week 1 does not need it: the [setup and shell tutorial]({{ site.baseurl }}/Tutorials/Shell) covers the terminal, Python, Git and installing OpenCode directly on your host. This page starts where that one ends.

You need Docker Desktop installed (step A1) and a clone of `cs357-work` (the Git section of the setup tutorial). Work through A1 to A6 in order.

## A1. Install Docker Desktop

Download Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop/) for macOS, Windows or Linux, run the installer, and start the application. Confirm the installation:

```bash
docker run hello-world
```

You should see `Hello from Docker!` and a message that the installation works.

> - `docker: command not found`: the installer has not run, or the terminal predates it. Reopen the terminal.
> - `Cannot connect to the Docker daemon`: open Docker Desktop and wait for it to finish starting.
> - On Windows, the first start asks you to enable WSL2 or Hyper-V. Accept and restart when asked.

## A2. Create and Clone `cs357-work`

Create the repository on GitHub from the course template, then clone it:

```bash
cd ~
git clone https://github.com/YOURUSERNAME/cs357-work.git
cd cs357-work
git remote -v
```

`git remote -v` prints an `origin` fetch and push line pointing at your repository.

> - `repository not found`: the clone URL has the wrong username or the repository is private and you are not signed in. Run `gh auth status`.

## A3. Add the Course Container Files

```bash
cd ~/cs357-work
mkdir -p .devcontainer
cd .devcontainer
curl -fsSL -o Dockerfile https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/files/devcontainer/Dockerfile
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/files/devcontainer/docker-compose.yml
curl -fsSL -o devcontainer.json https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/files/devcontainer/devcontainer.json
cd ..
git add .devcontainer
git commit -m "Add course dev container configuration"
```

You should have `.devcontainer/Dockerfile`, `docker-compose.yml` and `devcontainer.json` inside `cs357-work`.

> - `curl: (6) Could not resolve host`: you are offline, or the repository path moved. Check the URL against the course materials.

## A4. Build and Enter the Container

```bash
cd ~/cs357-work/.devcontainer
docker compose build
docker compose run --rm cs357
```

Your prompt changes to something like `student@a1b2c3d4e5f6:/workspace$`: you are inside.

> - `docker compose build` fails on a download: reopen Docker Desktop and retry once; a corporate proxy may need the Docker Desktop network settings.
> - The container prompt never appears: run `docker compose ps`, then `docker compose logs` and read the last lines.

## A5. Verify the Tools Inside

```bash
promptfoo --version
opencode --version
python3 -c "import spacy; nlp = spacy.load('en_core_web_sm'); print('spacy OK:', nlp('Agents plan and act.')[0].pos_)"
```

Each prints a version, or `spacy OK: VERB`.

> - A module error inside the container: the image is out of date. Update it with the appendix below.

## A6. Git Identity and a Push Credential

Inside the container:

```bash
cd /workspace
git config user.name "Your Name"
git config user.email "you@example.com"
git config credential.helper 'cache --timeout=7200'
```

On your host, before you run the container, export a fine-grained token and let Compose pass it by name through the `environment:` block:

```bash
export GH_TOKEN=github_pat_yourtokenhere
```

The container mounts `~/.ssh` read-only, so your host key works there too.

> - Pushes ask for a password: `GH_TOKEN` was not exported on the host before `docker compose run`, or the credential cache timed out. Re-export it in a fresh host terminal.
> - Never paste a token into chat or a file you commit. Print the variable name, never its value.

## Appendix: Updating Your Container

When a newer course image is announced:

```bash
cd ~/cs357-work/.devcontainer
curl -fsSL -o Dockerfile https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/files/devcontainer/Dockerfile
git add Dockerfile && git commit -m "Update course container"
docker compose build
docker compose run --rm cs357
```

You should be back at the `student@...:/workspace$` prompt with the current image.

## Further Reading

- [Docker tutorial]({{ site.baseurl }}/Tutorials/Docker): images, ports, volumes and isolation.
- [Setup and shell]({{ site.baseurl }}/Tutorials/Shell): week-1 terminal, Python, Git and direct installs.
