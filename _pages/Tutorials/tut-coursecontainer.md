---
layout: textbook
permalink: /Tutorials/CourseContainer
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

Download Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop/) for macOS, Windows or Linux, run the installer, and start the application.

> **Disk note.** Docker Desktop plus the course image (the ML libraries are hefty) needs roughly **8-10 GB** free, on top of Ollama's models. Clear space now, not mid-download.

> **Fallback for a weak laptop.** The local container stays the main route. If Docker or the model runs poorly on your machine, a free research cloud machine such as Jetstream2 can run the same image and model instead. Ask your instructor for the current fallback; do not put credentials in the repository.

**Windows only: install Ubuntu on WSL2 first.** Docker Desktop on Windows runs containers inside WSL2. Open **PowerShell as Administrator** and run `wsl --install -d Ubuntu`, reboot if it asks, then launch **Ubuntu** from the Start menu and set the UNIX username and password it prompts for. Do the rest of this page from the Ubuntu terminal. If `wsl --install` is not recognized, update Windows or follow Microsoft's manual WSL2 install steps.

**Windows only, after Docker Desktop is installed: check two settings.** Open Docker Desktop's **Settings** and verify both rows:

| Docker Desktop setting | Where to find it | Must be |
|---|---|---|
| Use the WSL 2 based engine | **Settings > General** | Checked |
| WSL Integration for Ubuntu | **Settings > Resources > WSL Integration** | The **Ubuntu** toggle **on**, then **Apply & Restart** |

Confirm the installation:

```bash
docker run hello-world
```

**What you should see.** `Hello from Docker!` and a message that the installation works.

> - `docker: command not found`: the installer has not run, the terminal predates it, or on Windows the WSL Integration toggle above is off. Reopen the terminal and check the setting.
> - `Cannot connect to the Docker daemon`: open Docker Desktop and wait for it to finish starting.
> - On Windows, the first start asks you to enable WSL2 or Hyper-V. Accept and restart when asked.

## A2. Create and Clone `cs357-work`

Create the repository in the setup tutorial's Git section ([create `cs357-work` and clone it]({{ site.baseurl }}/Tutorials/Shell#create-cs357-work-and-clone-it)) if you have not already, then clone it:

```bash
cd ~
git clone https://github.com/YOURUSERNAME/cs357-work.git
cd cs357-work
git remote -v
```

**What you should see.** `git remote -v` prints an `origin` fetch and push line pointing at your repository.

> - `repository not found`: the clone URL has the wrong username, or the repository is private and you are not signed in. Run `gh auth status`.

## A3. Add the Course Container Files

The course container is defined by three small files, which you keep in a `.devcontainer/` folder inside your clone. Read them; each one is commented line by line.

| File | What it does |
|---|---|
| [Dockerfile]({{ site.baseurl }}/files/devcontainer/Dockerfile) | The recipe for the course image; every package is commented with the lab that uses it |
| [docker-compose.yml]({{ site.baseurl }}/files/devcontainer/docker-compose.yml) | One-command build/run, the workspace bind mount, and the Linux `host.docker.internal` fix |
| [devcontainer.json]({{ site.baseurl }}/files/devcontainer/devcontainer.json) | VS Code Dev Containers configuration |

Run these from your clone:

```bash
cd ~/cs357-work
mkdir -p .devcontainer
cd .devcontainer
curl -fsSL -o Dockerfile https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/files/devcontainer/Dockerfile
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/files/devcontainer/docker-compose.yml
curl -fsSL -o devcontainer.json https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/files/devcontainer/devcontainer.json
cd ..
ls -la .devcontainer
```

**What you should see.** The three files, under exactly those names:

```
cs357-work/
  .devcontainer/
    Dockerfile
    docker-compose.yml
    devcontainer.json
  README.md
```

Open the Dockerfile and read it, then commit the files:

```bash
git add .devcontainer
git commit -m "Add course dev container configuration"
```

**What you should see.** `git commit` prints a line beginning `[main` with your message.

> - `curl: command not found` on native Windows means you are in Command Prompt; use PowerShell or the Ubuntu terminal.
> - If `git commit` asks who you are, run `git config user.name "Your Name"` and `git config user.email "you@example.com"` in this folder and commit again. A6 says why per-repository is the right scope.
> - Browsers sometimes save `Dockerfile` as `Dockerfile.txt`, and Docker will not find it under that name. Check the names.

## A4. Build and Enter the Container

Build and enter by either front door. Both use the same Dockerfile, and you can switch anytime.

| Front door | Pick it if | How you enter |
|---|---|---|
| **VS Code Dev Containers** | You already use VS Code | Install the **Dev Containers** extension, open the `cs357-work` folder, and run **Dev Containers: Reopen in Container** from the command palette |
| **Plain Docker Compose** | You use any other editor, or want to see every step | Run the three commands below from the `.devcontainer/` folder |

For the plain Docker Compose route:

```bash
cd ~/cs357-work/.devcontainer
docker compose build
docker compose run --rm cs357
```

**What you should see.** When the build finishes, a prompt like `student@a1b2c3d4e5f6:/workspace$`. You are the non-root user `student`, in `/workspace`, which is your `cs357-work` clone (`ls -la` shows `.git`, `.devcontainer` and `README.md`). Exit anytime with `exit` or Ctrl-D; `--rm` deletes the container but never your files.

> - A build that cannot find the Dockerfile is the `Dockerfile.txt` problem from A3, or you ran `docker compose` from somewhere other than `.devcontainer/`.
> - An empty `/workspace` on Windows means the clone lives somewhere Docker Desktop does not share.
> - A build that dies with a network error resumes from the failed step when you rerun `docker compose build`.
> - The container prompt never appears: run `docker compose ps`, then `docker compose logs` and read the last lines.

## A5. Verify the Tools Inside

Three commands, each proving one tool is in the image. The fourth thing the container must do, reach Ollama on your host, is the Overview's Step 3 Route A subsection.

| Check | Command | What you should see | What it proves |
|---|---|---|---|
| 1 | `promptfoo --version` | `0.x.x` | Node.js and promptfoo are wired correctly (the evaluation lab's harness) |
| 2 | `python3 -c "import spacy; nlp = spacy.load('en_core_web_sm'); print('spacy OK:', nlp('Agents plan and act.')[0].pos_)"` | `spacy OK: NOUN` | The NLP model the explainability directions use is loaded |
| 3 | `opencode --version` | `opencode x.x.x` | The coding agent is baked into the image |
| optional | `node --version` | `v24.21.0` | The image pins an exact Node release; run it first when promptfoo misbehaves. Not graded |
| optional | `omp --version` | a version string | Oh My Pi is in the image too. Not graded |
| optional | `herdr --version` | a version string | herdr is in the image too. Not graded |
| optional | `gh --version` | `gh version 2.x.x` | The GitHub CLI is in the image as well |

Run the three graded checks at the container prompt:

```bash
promptfoo --version
python3 -c "import spacy; nlp = spacy.load('en_core_web_sm'); print('spacy OK:', nlp('Agents plan and act.')[0].pos_)"
opencode --version
```

**What you should see.** All three print output, and the spacy line reads `spacy OK: NOUN`.

> - `ExperimentalWarning: DecompressInterceptor is experimental` above the promptfoo version is harmless noise; the version string underneath it is what counts.
> - `command not found` for any of the three means an older build of the course image. Rerun `docker compose build` from your `.devcontainer/` folder.
> - `permission denied` writing files in `/workspace` on a Linux host means the container's `student` user does not match your host UID. Run the container with `docker compose run --rm --user "$(id -u):$(id -g)" cs357`.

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

**What you should see.** `git config user.name` prints your name. `gh auth status` inside the container prints `✓ Logged in to github.com account YOURUSERNAME (GH_TOKEN)`.

> - Pushes ask for a password: `GH_TOKEN` was not exported on the host before `docker compose run`, or the credential cache timed out. Re-export it in a fresh host terminal.
> - `fatal: detected dubious ownership in repository at '/workspace'`: git noticed that the repository's owner (your host account) is not the user running the command (`student`). Run `git config --global --add safe.directory /workspace` inside the container and rerun the command that failed. The container's `~/.gitconfig` is recreated on every `docker compose run --rm`, so expect to run this once per session.
> - `gh auth setup-git` makes `git push` over HTTPS use the same token, which replaces the credential-cache line above. Inside the container, either works.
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

> - `docker compose build` fails: reopen Docker Desktop and retry once.
> - If you use VS Code Dev Containers, run **Dev Containers: Rebuild Container**; plain **Reopen in Container** reuses the old image.

## Further Reading

- [Docker tutorial]({{ site.baseurl }}/Tutorials/Docker): images, ports, volumes and isolation.
- [Setup and shell]({{ site.baseurl }}/Tutorials/Shell): week-1 terminal, Python, Git and direct installs.
