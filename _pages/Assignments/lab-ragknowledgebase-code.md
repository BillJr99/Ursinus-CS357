---
layout: assignment
permalink: /Assignments/RAGKnowledgeBaseCode
title: "CS357: Foundations of Artificial Intelligence - Lab: RAG Knowledge Base, Code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The code route through the RAG Knowledge Base lab: index a folder of your own documents in Chroma, then give a Pydantic AI agent a search tool and check its answers against your files."
  goals:
    - To split a set of documents into chunks and store them in a vector database that can search them by meaning
    - To connect a model to a retrieval step as an agent tool, so that it looks up evidence before it answers
    - To decide what a right answer is before you see any answers, and then check the agent against it
  readings:
    - rtitle: "RAG: Building and Measuring a Knowledge Base"
      rlink: "Activities/liascript-rag.md"
      liapage: true
    - rtitle: "RAG Worked Example: Build the Pipeline Together (this lab's steps, built end to end on both paths and measured)"
      rlink: "Activities/liascript-ragworkshop.md"
      liapage: true
    - rtitle: "Pydantic AI From the Loop Up: the agent, tools, and Ollama setup this lab uses"
      rlink: "../Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time"
    - rtitle: "Chroma Documentation"
      rlink: "https://docs.trychroma.com"

tags:
  - lab

---

# Lab: RAG Knowledge Base, Code Route

This is the **code route** through the [RAG Knowledge Base lab]({{ site.baseurl }}/Assignments/RAGKnowledgeBase): you write `index.py` to store your corpus in Chroma and `rag_agent.py` to give a Pydantic AI agent a search tool over it.  The purpose, the route choice, [Step 1: Gather a Small Corpus]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#step-1-gather-a-small-corpus), [Step 4]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#step-4-ask-your-three-golden-questions), the writeup, the deliverables, and the rubric are on the main page.  Do Step 1 there first, then work through Steps 2 and 3 below.  **The first draft** (a complete attempt at the whole lab) and **the final** are the two hand-ins; the [course schedule]({{ site.baseurl }}/) lists the date of each, and the main page's Two Deliverables section has the details. Troubleshooting for both routes is on the main page.

> **Time budget.** Plan on the two hours from the main page, plus up to half an hour for the virtual environment and the two packages.  That install is the step that can eat time: if `pip` refuses with `externally-managed-environment`, the virtual environment below is the fix.

---

## Before You Start

> **Python you will use.**  Lists and dictionaries, `pathlib`, `split` and `strip`, and virtual environments are all in [the Shell tutorial]({{ site.baseurl }}/Tutorials/Shell).

**Code path:** [Pydantic AI From the Loop Up]({{ site.baseurl }}/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time) sets up the same agent and model this lab uses.  You need two Python packages and Ollama running with a model that calls tools reliably.

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install "pydantic-ai-slim[openai]==2.54.0" "chromadb==1.5.9" "tokenizers==0.20.3"
python3 -c "import pydantic_ai, chromadb; print('packages ok')"
ollama pull qwen2.5:3b
```

> **You should see.** Both installs finish without an error, and the check prints `packages ok`.  `chromadb` is a vector database that runs on your own machine.  `pydantic-ai-slim` is the agent framework from the tutorial.  `tokenizers` is pinned because Chroma's embedding model breaks with a newer release.  `qwen2.5:3b` is the course's recommended model for tool calling.  Run the `source` line again in each new terminal.

> **If `pip` says `externally-managed-environment`.**  Your operating system manages its own Python (common on Ubuntu, Debian, WSL, and Homebrew), so it refuses packages installed directly into it, because they could break the tools that depend on it.  Nothing is wrong with your machine, and the virtual environment is the fix: run the first two lines, and then install again.  Do not use `--break-system-packages`.

> **If `python3 -m venv` says `ensurepip is not available`.**  On Ubuntu, Debian, and WSL, virtual environments come in a separate package.  Run `sudo apt install python3-venv`, delete the partial folder with `rm -rf .venv`, and then start again from the `venv` line.  If that package name is not found, use the version-specific name the error message gives you, such as `python3.14-venv`.

---

## Step 2: Index It

**Goal:** every document split into chunks and stored where the agent can search them by meaning.

**Contract.** `build_index()` reads every `.md` and `.txt` file in `corpus/` and stores one chunk per non-empty paragraph, each with a stable id, its text and its source file. It prints the chunk and file counts. Rerunning it must not store a chunk twice.

A model cannot read your whole folder for every question, so you cut each document into **chunks** (here, one paragraph each) and store them in **Chroma**.  When you add a chunk, Chroma turns it into an **embedding**: a list of numbers that places text with similar meaning close together.  As a result, a search for "when can I meet the professor" can find a paragraph about "office hours," even though the words differ.

Each chunk needs three things: an ID, its text, and the file it came from, because the agent has to name that file later.  Suppose `hours.md` holds this:

```text
Office Hours

I hold office hours on Mondays in Room 204.
```

The blank line separates two paragraphs, so this file becomes two chunks:

```text
id          text                                            source
hours-0     Office Hours                                    hours.md
hours-1     I hold office hours on Mondays in Room 204.     hours.md
```

The ID is the file's stem and the paragraph's number, so it stays the same every time you run the script.  That matters because `upsert` replaces a chunk that has the same ID, so rerunning the script does not store everything twice.

> **When blank lines are not enough.** Splitting on `\n\n` assumes blank lines mark paragraph boundaries. Text extracted from PDFs may have only single newlines, and very long paragraphs make oversized chunks. If your corpus needs another rule (fixed-size windows, for example), use it and say in your readme what you changed and why. Keep each chunk's source file and a distinct id.

Save this as `index.py`, and fill in the `TODO`s:

```python
# index.py: split every document in corpus/ into paragraphs and store them in a local Chroma collection.
import traceback
from pathlib import Path

import chromadb

CORPUS = Path("corpus")
client = chromadb.PersistentClient(path="chroma_db")      # a folder on disk; nothing leaves your machine


def build_index():
    collection = client.get_or_create_collection("notes")
    ids, chunks, sources = [], [], []
    for doc in sorted(CORPUS.glob("*.md")) + sorted(CORPUS.glob("*.txt")):
        # TODO: make paragraphs, a list of this file's non-empty paragraphs.
        for i, paragraph in enumerate(paragraphs):
            # TODO: append the chunk's id, text and source to the three lists.
    if not chunks:
        print("Indexed 0 chunks: no .md or .txt files in corpus/.")
        return
    try:
        # TODO: store the chunks, replacing any chunk with the same id.
    except Exception as e:
        print("[index:build_index]", e)
        traceback.print_exc()
        raise
    print(f"Indexed {len(chunks)} chunks from {len(set(s['source'] for s in sources))} files.")


if __name__ == "__main__":
    build_index()
```

Run it with `python index.py`.

> **You should see.** The first run downloads Chroma's small embedding model (about 80 MB) once.  Then the script prints one line, such as `Indexed 5 chunks from 2 files.`, with your own counts, and a new `chroma_db` folder appears next to the script.

> **If it fails.** `0 chunks` means the script found no `.md` or `.txt` files, so check that `corpus` is in the folder you ran the script from.

**Now check the retrieval by itself.**  Later, a wrong answer could come from the search or from the model.  If you test the search now, you will know which one to fix.  Save this as `check_retrieval.py`, a scratch file you do not submit, with one of your golden questions in it:

```python
import chromadb

collection = chromadb.PersistentClient(path="chroma_db").get_or_create_collection("notes")
question = "When are office hours?"     # use one of your golden questions

hits = collection.query(query_texts=[question], n_results=3)
for text, meta in zip(hits["documents"][0], hits["metadatas"][0]):
    print(f"[{meta['source']}] {text[:70]}")
```

> **You should see.** Three lines, and the file your readme expects for that question is among them.  If it is not, no model can give the right answer from these passages, so fix this first.  Reword the question, or look at how that file split into paragraphs.

A heading on its own line becomes a chunk with no information in it, and it can crowd out the paragraph you wanted.  If that happens in your index, fold each heading into the paragraphs under it, as Step 6 of the [RAG Worked Example](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-ragworkshop.md#11) does, and say in your readme what changed.

---

## Step 3: Give an Agent a Search Tool

**Goal:** an agent that looks up passages before it answers, and names where each fact came from.

**Contract.** `search_notes(query)` returns the three most relevant passages as one string, each prefixed with its source file in brackets. The instructions must make the model call it first, answer only from the passages, name the source file, and say `I could not find that in your notes.` when the passages do not contain the answer.

The search is a **tool**, as in the *Tool Use* session: a Python function the model can ask your code to run.  So the flow on each question is:

```text
question --> model --> asks for search_notes(query) --> your code queries Chroma
                                                              |
answer that names the file <-- model <-- passages with their file names
```

Two pieces of text steer the model.  The docstring tells it what the tool does.  The instructions tell it how to behave, and they are where you prevent made-up answers.  Save this as `rag_agent.py`, and fill in the `TODO`s:

```python
# rag_agent.py: a Pydantic AI agent that answers only from your notes, using a search tool over Chroma.
import os
import sys
import traceback

os.environ.setdefault("PYDANTIC_AI_NO_BANNER", "1")

import chromadb
from pydantic_ai import Agent, UsageLimits
from pydantic_ai.models.openai import OpenAIChatModel
from pydantic_ai.providers.ollama import OllamaProvider

collection = chromadb.PersistentClient(path="chroma_db").get_or_create_collection("notes")

model = OpenAIChatModel(
    os.environ.get("MODEL", "qwen2.5:3b"),
    provider=OllamaProvider(base_url=os.environ.get("BASE_URL", "http://localhost:11434/v1")),
)

agent = Agent(
    model,
    # TODO: write the instructions.  They must make the model search first, answer only from the
    #       passages, and name the source file for each fact.
    instructions="",
    model_settings={"temperature": 0.0, "seed": 42},
)


@agent.tool_plain
def search_notes(query: str) -> str:
    """Searches the user's notes and returns the three most relevant passages with their source files.

    Args:
        query: What to search for, in plain words.
    """
    try:
        # TODO: query the collection with the user's question.
    except Exception as e:
        print("[rag_agent:search_notes]", e)
        traceback.print_exc()
        raise
    # TODO: return the passages as one string, each prefixed with its source file.


if __name__ == "__main__":
    question = " ".join(sys.argv[1:]) or "When are office hours?"
    try:
        result = agent.run_sync(question, usage_limits=UsageLimits(request_limit=4))
    except Exception as e:
        print("[rag_agent:main]", e)
        traceback.print_exc()
        raise
    for message in result.all_messages():
        for part in message.parts:
            if part.part_kind == "tool-call":
                print(f"  [tool call] {part.tool_name}({part.args})")
            elif part.part_kind == "tool-return":
                print(f"  [tool result] {str(part.content)[:120]!r}")
    print(result.output)
```

Run it with a question your notes answer, for example `python rag_agent.py "When are office hours?"`.

> **You should see.** A `[tool call] search_notes(...)` line, a `[tool result]` line beginning with a source file in brackets, and an answer that names that file.  The wording depends on your model and your notes.

> **If it fails.** A connection error means Ollama is not running, so start it and retry.  If there is no `[tool call]` line, the model answered without searching, so confirm `MODEL` is `qwen2.5:3b`, since smaller or older models often skip the tool.

Then go on to [Step 4: Ask Your Three Golden Questions]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#step-4-ask-your-three-golden-questions) on the main page.
