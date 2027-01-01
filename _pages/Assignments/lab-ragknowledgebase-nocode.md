---
layout: assignment
permalink: /Assignments/RAGKnowledgeBaseNocode
title: "CS357: Foundations of Artificial Intelligence - Lab: RAG Knowledge Base, No-code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The no-code route through the RAG Knowledge Base lab: build the same index and query path as one Langflow flow, and check its answers against your files."
  goals:
    - To split a set of documents into chunks and store them in a vector database that can search them by meaning
    - To connect a model to a retrieval step as a node on a Langflow canvas, so that it looks up evidence before it answers
    - To decide what a right answer is before you see any answers, and then check the flow against it
  readings:
    - rtitle: "RAG: Building and Measuring a Knowledge Base"
      rlink: "Activities/liascript-rag.md"
      liapage: true
    - rtitle: "RAG Worked Example: Build the Pipeline Together (this lab's steps, built end to end on both paths and measured)"
      rlink: "Activities/liascript-ragworkshop.md"
      liapage: true
    - rtitle: "Visual Agents: Langflow setup and the RAG flow wiring the no-code path uses"
      rlink: "../Tutorials/VisualAgents"
    - rtitle: "Chroma Documentation"
      rlink: "https://docs.trychroma.com"

tags:
  - lab

---

# Lab: RAG Knowledge Base, No-code Route

This is the **no-code route** through the [RAG Knowledge Base lab]({{ site.baseurl }}/Assignments/RAGKnowledgeBase): you build the same index and query path as one Langflow flow, and check its answers against your files.  The purpose, the route choice, [Step 1: Gather a Small Corpus]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#step-1-gather-a-small-corpus), [Step 4]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#step-4-ask-your-three-golden-questions), the writeup, the deliverables, and the rubric are on the main page.  Do Step 1 there first, then work through the No-code Path below.  **The first draft** (a complete attempt at the whole lab) and **the final** are the two hand-ins; the [course schedule]({{ site.baseurl }}/) lists the date of each, and the main page's Two Deliverables section has the details. Troubleshooting for both routes is on the main page.

> **Time budget.** Plan on the two hours from the main page, plus up to half an hour for Docker and the two Ollama models.  The first `docker compose up` downloads the Langflow image once, which can take a few minutes.

---

## Before You Start

**No-code path:** install [Docker Desktop](https://docs.docker.com/get-started/get-docker/) (or Docker Engine on Linux) and Ollama.  Do Step 1 on the [main page]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#step-1-gather-a-small-corpus), then work through the [No-code Path](#no-code-path) below in place of Steps 2 and 3.  Step N1 starts Langflow in Docker, so you do not install Langflow with `pip`.

---

## No-code Path

If you chose the no-code path, follow this section in place of Steps 2 and 3.  You build the same two phases on a Langflow canvas: an **index path** that chunks, embeds, and stores your `corpus` once, and a **query path** that runs for every question.  The [Visual Agents]({{ site.baseurl }}/Tutorials/VisualAgents) tutorial walks through the same wiring.  Node names change a little between Langflow versions, but the dataflow stays the same:

```text
index path:  File --> Text Splitter --> Chroma (with Ollama Embeddings)
query path:  Chat Input --> Chroma search --> Prompt --> Ollama --> Chat Output
```

### Step N1: Start Langflow in Docker

**Goal:** the Langflow canvas open in your browser, with your project folder and both Ollama models available to it.

Langflow depends on a long list of Python libraries, and `pip install langflow` has to find a version of every one of them that installs on your machine's Python.  On a Python as new as 3.14, that install can fail on some computers.  Rather than chase a working combination by hand, we will run Langflow in **Docker**.  The official `langflowai/langflow` image comes with Langflow, its own Python, and every library it needs already installed at versions that were built and tested together, so there is nothing to `pip install`.  The image tag pins all of them at once: this page uses `1.13.1`, which runs Python 3.14.8 inside the container, so everyone in the class runs exactly the same versions.

Langflow runs inside the container, and Ollama stays on your computer, installed as usual.  Save this as `compose.yaml` in your project folder, next to your `corpus` folder:

```yaml
services:
  langflow:
    image: langflowai/langflow:1.13.1      # pins Langflow and its Python; do not change this to latest
    ports:
      - "127.0.0.1:7860:7860"              # only your own computer can open the canvas
    extra_hosts:
      - "host.docker.internal:host-gateway"   # lets the container reach Ollama on your computer
    environment:
      LANGFLOW_CONFIG_DIR: /app/langflow
      LANGFLOW_SAVE_DB_IN_CONFIG_DIR: "true"
      LANGFLOW_AUTO_LOGIN: "true"
    volumes:
      - ./:/workspace                      # your project folder, seen from inside the container
      - langflow-data:/app/langflow        # your flows and settings, kept between runs

volumes:
  langflow-data:
```

Then, from your project folder:

```bash
ollama pull llama3.2
ollama pull nomic-embed-text
docker compose up -d        # start Langflow in the background
docker compose logs -f      # watch it start; Ctrl+C stops watching, and Langflow keeps running
```

> **You should see.** The first `up` downloads the image once, which can take a few minutes.  After that, the canvas opens at `http://localhost:7860` with no login screen, and `ollama list` shows `llama3.2` and `nomic-embed-text`.

Here is what each part of `compose.yaml` does:

- **The image tag** pins the Langflow release and the Python under it.  Leave it at `1.13.1` for the whole lab: node names and settings change between Langflow versions, and `latest` would quietly move you to a new one partway through.  Write this tag in your readme as your Langflow version.
- **`./:/workspace`** makes your project folder appear inside the container as `/workspace`, so your corpus is at `/workspace/corpus`.  Anything Langflow saves under `/workspace` shows up in your project folder.
- **`langflow-data`** is a Docker volume that holds your flows and settings (the `LANGFLOW_CONFIG_DIR` and `LANGFLOW_SAVE_DB_IN_CONFIG_DIR` lines tell Langflow to keep its database there), so your flows are still there after you stop and start the container.
- **`127.0.0.1:7860`** publishes the canvas only to your own computer.  Keep it that way, because `LANGFLOW_AUTO_LOGIN` skips the login screen: that is fine for one person on their own laptop, but not for a canvas that anyone on the network could open.
- **`host.docker.internal`** is the name the container uses for your computer, which is how Langflow reaches Ollama.

When you are done for the day, run `docker compose down` from the same folder.  It stops and removes the container, but your flows stay in the volume and your files stay in your project folder.  Next time, `docker compose up -d` brings everything back.

> **Where is Ollama?**  Inside the container, `localhost` means the container itself, not your computer, so a Base URL of `http://localhost:11434` cannot reach Ollama.  Every Ollama node on this path uses `http://host.docker.internal:11434` instead.

> **On Linux without Docker Desktop.**  Ollama listens only on `127.0.0.1` by default, and the container cannot reach that address.  If an Ollama node reports a refused connection, have Ollama listen on all interfaces: run `sudo systemctl edit ollama`, add `Environment="OLLAMA_HOST=0.0.0.0:11434"` under `[Service]`, and then run `sudo systemctl restart ollama`.  This also opens Ollama to other computers on your network, so make sure your firewall blocks port 11434 from outside, especially on campus or public Wi-Fi.

If you would rather not use Compose, or your Docker does not have the `docker compose` command, this one command starts the same container with the same pin and settings.  Run it from your project folder (in PowerShell on Windows):

```bash
docker run -d --name langflow -p 127.0.0.1:7860:7860 --add-host=host.docker.internal:host-gateway -v "${PWD}:/workspace" -v langflow-data:/app/langflow -e LANGFLOW_CONFIG_DIR=/app/langflow -e LANGFLOW_SAVE_DB_IN_CONFIG_DIR=true -e LANGFLOW_AUTO_LOGIN=true langflowai/langflow:1.13.1
```

Watch it start with `docker logs -f langflow`, stop it with `docker stop langflow`, and start it again later with `docker start langflow`.

> **If it fails.** If `docker` says it cannot connect to the Docker daemon, Docker Desktop is not running, so start it and retry.  If it says the port is already allocated, something else is using port 7860 (perhaps a Langflow you installed earlier), so stop that, or change the published port to `127.0.0.1:7861:7860` and open `http://localhost:7861`.  If `localhost:7860` refuses to connect, the server is still starting, so watch the logs and wait.

> **Already running Langflow without Docker?**  That works too, as long as you pin it with `python3 -m pip install "langflow==1.13.1"` in a virtual environment and record the version.  Use `http://localhost:11434` wherever this page says `http://host.docker.internal:11434`, and use your own folder in place of `/workspace`.  If that `pip install` fails on your Python, switch to Docker rather than trying older or newer Pythons by hand.  The [code route's Before You Start]({{ site.baseurl }}/Assignments/RAGKnowledgeBaseCode#before-you-start) notes explain the `externally-managed-environment` and `ensurepip is not available` errors.

### Step N2: Build the Index Path, and Check the Search

**Goal:** your `corpus` stored in Chroma, and a search that finds the right file before any model is involved.

Create a **New Flow** from a **Blank Canvas**, and wire the index path:

1.  **File** (upload every file in your `corpus` folder) to **Text Splitter** (the recursive character splitter; start with a chunk size of 1000 and an overlap of 100) to **Chroma** (collection name `notes`, persist directory `/workspace/chroma_db`, so the index is saved in your project folder).
2.  Wire an **Ollama Embeddings** node (model `nomic-embed-text`, Base URL `http://host.docker.internal:11434`) into Chroma's embedding input.  Chroma uses it to turn each chunk into numbers that place similar meanings close together.
3.  Write every node setting in your readme as you go: the model, the Base URL, chunk size, overlap, and the persist directory.  On this path, that list takes the place of the code.

> **You should see.** The Chroma node's inspection view lists the chunks it stored.  Write that count in your readme, as `index.py` would have printed it.

Now check the search by itself.  Later, a wrong answer could come from the search or from the model, and if you test the search now, you will know which one to fix.  Wire **Chat Input** to the same **Chroma** node's search input, with the number of results set to 3, and type one of your golden questions.

> **You should see.** In the Chroma node's inspection view, three chunks, including one from the file your readme expects for that question.  If it is not there, no model can give the right answer from these chunks, so change the chunk size or reword the question first, and record what you changed.

> **If it fails.** A connection refusal at run time means a node's Base URL is wrong or Ollama is not running.  A Base URL of `http://localhost:11434` points at the container, not your computer, so use `http://host.docker.internal:11434` (and, on Linux, see the Ollama note in Step N1).  If old documents still show up after you change the corpus, give the Chroma collection a new name and run the index path again.

### Step N3: Ground the Answers and Name the Source

**Goal:** answers that come only from your notes, name the file each fact came from, and say so when the notes do not have the answer.

Finish the query path.  Wire the search results to a **Prompt** node, then to **Ollama** (model `llama3.2`, temperature 0, Base URL `http://host.docker.internal:11434`), then to **Chat Output**, and add these settings to your readme.  Paste this into the Prompt node, then wire the search results into `{context}` and the Chat Input into `{question}`:

```text
Answer questions about the user's notes, using ONLY the passages below.
Name the source file for each fact.
If the passages do not contain the answer, say: I could not find that in your notes.

Passages:
{context}

Question: {question}
```

The first line is what stops the model from using what it remembers, and the last rule gives it something to say when the search comes up empty.  Ask one in-corpus question in the **Playground**.

> **You should see.** An answer that names a file from your `corpus`, and, in the search step's inspection view, the chunks that file came from.

> **If it fails.** If the answer never names a file, check that the search results carry the file name.  The File node usually stores it with each chunk, and the inspection view shows whether it is there.

Then go on to [Step 4: Ask Your Three Golden Questions]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#step-4-ask-your-three-golden-questions) on the main page.  When you are done, export the flow (the flow menu's **Export**) and save the JSON file next to your readme.
