---
layout: textbook
permalink: /Tutorials/Docker
redirect_from:
  - /Tutorials/ContainerIsolation
title: 'CS357: Foundations of Artificial Intelligence - Docker, Containers, and the Course Container'
info:
  coursenum: CS357
  purpose: "To explain images, containers, ports, volumes and isolation well enough to run the course's local AI stack, and to point at the page that builds and enters the course container."
  eyebrow: "Tutorial"
  numbering: false
tags:
- docker
- containers
- isolation
- setup
---

## About This Tutorial

Session 5 brings the single course container. This tutorial explains what a container is, how Docker's core verbs work, how ports and volumes behave, and what isolation does and does not protect. The six steps that build and enter the course container are in [The Course Container]({{ site.baseurl }}/Tutorials/CourseContainer). Work in order and run every block as you meet it. Each step says what to do, what you should see, and one line per failure.

You need Docker Desktop installed (A1 of the Course Container tutorial). Week 1 does not: the [setup and shell tutorial]({{ site.baseurl }}/Tutorials/Shell) covers the shell, Git and direct installs without any of this.

## 1. Images and Containers

An **image** is a packaged, read-only template. A **container** is a running instance of one. You build an image once with `docker build` and start as many containers from it as you need; each one starts from the same files and does not change the image.

The core verbs:

| Command | What it does |
|---|---|
| `docker pull IMAGE` | Downloads an image |
| `docker images` | Lists images on your machine |
| `docker run IMAGE` | Creates and starts a container |
| `docker ps` | Lists running containers (`-a` includes stopped ones) |
| `docker stop NAME` | Stops a container |
| `docker rm NAME` | Deletes a stopped container |
| `docker rmi IMAGE` | Deletes an image |
| `docker logs NAME` | Prints a container's output |

Run the check first:

```bash
docker run hello-world
```

You should see `Hello from Docker!` and a message that the installation works.

> - `docker: command not found`: Docker Desktop is not installed or not on `PATH`. Install it in A1 of the Course Container tutorial and reopen the terminal.
> - `Cannot connect to the Docker daemon`: Docker Desktop is not running. Open the application and wait for the whale icon to settle.
> - On Windows, the first start asks you to enable WSL2 or Hyper-V. Accept the prompt and restart when it asks.

**The disappearing file.** A container's filesystem is disposable. Anything a program writes inside a container vanishes when the container is removed unless it lives on a mounted volume (Section 4).

## 2. Ports: Letting the Outside In

A container has its own network. `-p HOST:CONTAINER` publishes a port so your browser can reach it.

```bash
docker run -d --name webui -p 3000:8080 ghcr.io/open-webui/open-webui:main
```

Open WebUI listens on 8080 inside the container; your browser visits `http://localhost:3000`. The `-d` flag detaches the container so your prompt returns.

> - `http://localhost:3000` refuses to connect: run `docker ps` and confirm the container is up; then run `docker logs webui` and read the last lines.
> - `port is already allocated`: another program owns 3000. Stop it, or publish on 3001 with `-p 3001:8080`.

## 3. Volumes: Letting Data Survive

A named volume survives restarts and removals:

```bash
docker run -d --name webui \
  -p 3000:8080 \
  -v "$HOME/agents/openwebui/data:/app/backend/data" \
  ghcr.io/open-webui/open-webui:main
```

Here `$HOME/agents/openwebui/data` is a folder on your real disk, mounted into the container. Because it is a bind mount to a host path, the data outlives the container, and you can read it from your normal file manager.

> - Create the host folder first: `mkdir -p "$HOME/agents/openwebui/data"`. Docker otherwise creates missing host paths as `root`, and later runs may not write to them.
> - Permissions errors inside the container: the container user's UID differs from yours. Give the folder group write access, or use a named volume managed by Docker.

## 4. Writing a Dockerfile

A `Dockerfile` describes an image layer by layer:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "server.py"]
```

Copy the dependency list first and install it, then copy the code. Docker caches layers, so rebuilds skip the slow install while `requirements.txt` is unchanged. Build and run:

```bash
docker build -t myagent:0.1 .
docker run -d -p 8000:8000 --name myagent myagent:0.1
curl http://localhost:8000/health
```

You should get a health response.

> - `docker build` fails on a `COPY` line: the file is outside the build context (the folder containing the Dockerfile). Move it there or adjust the path.
> - The app starts and immediately exits: read `docker logs myagent`; the default command is failing.

## 5. Docker Compose: Stacks as a File

`docker-compose.yml` describes several services at once. A small two-service example, a gateway and a web front end:

```yaml
services:
  gateway:
    image: ghcr.io/berriai/litellm:main-latest
    ports:
      - "4000:4000"
    volumes:
      - ./litellm_config.yaml:/app/config.yaml:ro
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped

  webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    volumes:
      - ./webui-data:/app/backend/data
    extra_hosts:
      - "host.docker.internal:host-gateway"
    depends_on:
      - gateway
```

```bash
docker compose up -d        # start the whole stack
docker compose ps           # status
docker compose logs -f      # all logs, interleaved and labeled
docker compose down         # stop and remove (volumes survive)
```

> - A service will not start: run `docker compose logs SERVICE` for that service before the others.
> - Ports clash between services: each published host port must be unique.

## 6. Talking to the Host

Inside a container, `localhost` means the container itself, not your laptop. To reach a server on your host (Ollama on port 11434, or anything else), add the host alias:

```bash
docker run --rm -it --add-host=host.docker.internal:host-gateway ubuntu bash
```

Then inside, `curl http://host.docker.internal:11434` reaches your host's Ollama. Verify the difference:

```bash
docker run --rm -it ubuntu bash
# inside:
apt-get update && apt-get install -y curl
curl http://localhost:8001              # should fail
curl http://host.docker.internal:8001  # should succeed, if the service is on your host
```

> - `host.docker.internal` does not resolve: the `--add-host` flag is missing (Linux needs it most), or Docker Desktop is not running.

## 7. Bind Mounts and One Writable Folder

Mount exactly the folders an agent needs, and mark everything else read-only:

```bash
-v "$HOME/agents/project:/work"           # read-write: the agent may create and edit files here
-v "$HOME/notes:/reference:ro"            # read-only: the agent may read, and cannot corrupt
```

Practice with the `alpine` image:

```bash
mkdir -p "$HOME/agents/work"
docker run --rm -v "$HOME/agents/work:/work" alpine sh -c 'ls -la /work && touch /work/hello && echo wrote'
ls "$HOME/agents/work"          # hello is on your real disk
```

You should see `hello` in the host folder after the container exits.

> - The write silently failed: the mount was `:ro`, or the container user lacks permission. Drop `:ro` deliberately, and create the host folder first.
> - The host folder appeared empty but the container reported success: you listed a different path than the one mounted. Check both sides of the `:` in `-v`.

## 8. Running a Coding Agent Inside a Container

Build a small agent image once:

```dockerfile
# Dockerfile.agent
FROM node:22-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
      git ripgrep ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*

RUN npm install -g opencode-ai
RUN curl -fsSL https://omp.sh/install | PI_INSTALL_DIR=/usr/local/bin sh -s -- --binary
```

```bash
docker build -f Dockerfile.agent -t course-agent .
```

Create both host folders first, so Docker does not create them as `root`:

```bash
mkdir -p "$HOME/agents/project" "$HOME/notes/vault"

docker run -it --rm \
  --name agent \
  -v "$HOME/agents/project:/work" \
  -v "$HOME/notes/vault:/reference:ro" \
  -e AGENT_API_KEY \
  course-agent
```

For a harder boundary, add the flags that do the work: `--network none`, `--cap-drop ALL`, `--security-opt no-new-privileges`, `--pids-limit 256` and `--memory 4g`.

A read-only root filesystem with writable scratch space:

```bash
docker run -it --rm \
  --read-only \
  --tmpfs /tmp:rw,size=256m \
  --tmpfs /home/agent:rw,exec,size=512m,uid=1000,gid=1000 \
  -v "$HOME/agents/project:/work" \
  -v "$HOME/notes/vault:/reference:ro" \
  course-agent
```

Verify the fence before trusting it:

```bash
# Should print "Read-only file system"
docker run --rm -v "$HOME/notes/vault:/reference:ro" course-agent \
  sh -c 'touch /reference/breakme || echo BLOCKED-as-expected'

# Should fail: no network
docker run --rm --network none course-agent \
  sh -c 'getent hosts api.anthropic.com || echo NO-NETWORK-as-expected'

# Should show only /work as a writable bind mount
docker run --rm -v "$HOME/agents/project:/work" course-agent mount | grep ' /work '
```

You should see `BLOCKED-as-expected`, `NO-NETWORK-as-expected`, and one `/work` line.

> - The read-only test printed nothing: the command wrote somewhere writable. Check that `/reference` is mounted `:ro` and the root is `--read-only`.
> - The network test still resolves: `--network none` was omitted or a proxy is configured inside the image.

## 9. What Isolation Actually Buys You

Two Linux mechanisms do the work. **Namespaces** give a container its own view of processes, network, users and filesystems, so it cannot see the host's process table or another container's files. **cgroups** cap CPU, memory and I/O, so one container cannot starve the machine.

What they do not do: they are not a security boundary against a determined attacker, and a container that runs as `root` inside maps to a powerful UID on the host unless you set `--user` or drop capabilities. Treat a container as *compartmentalization*, not *trust*. The safe posture is: run as a non-root user, drop capabilities, keep the root filesystem read-only, mount only what the job needs, and never place a long-lived secret inside.

For an AI agent the threat model is specific: the agent can read anything its container can read, write anywhere it can write, and reach any network the container can reach. A prompt injection that arrives in a document can therefore become file access, exfiltration, or spending. The flags above shrink each of those three.

The course's own container, which carries OpenCode, Oh My Pi and herdr together, has its own page: [The Course Container]({{ site.baseurl }}/Tutorials/CourseContainer) walks A1 through A6, from installing Docker Desktop to the first `docker compose run`.

## 10. Runbook Habits

Three procedures belong in every team runbook:

1. **Rotate a secret without restarting the whole stack.** Change the value at the source (GitHub, your provider), update the environment variable or secret, then recreate only the affected service with `docker compose up -d SERVICE`.
2. **Respond to a suspected compromise.** Revoke the credential immediately, issue a new one, and rotate everywhere it was used before any other step.
3. **Audit logs for strange behavior.** Read `docker compose logs` and the agent transcript together; note repeated unexpected tool calls or outbound requests.

Template wording and worked examples live in the course materials under the security sessions.

## 11. Further Reading

- [Docker documentation](https://docs.docker.com/): the official getting-started and Compose guides.
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html): the flags behind Section 8.
- The [setup tutorial]({{ site.baseurl }}/Tutorials/CourseContainer) for the week-1 shell, Git and Python work this builds on.
