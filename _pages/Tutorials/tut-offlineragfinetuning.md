---
layout: textbook
permalink: /Tutorials/OfflineRAGFineTuning
title: "CS357: Foundations of Artificial Intelligence - Offline RAG: Build, Reopen, and Query on Your Own Machine"
info:
  coursenum: CS357
  purpose: "To build a retrieval-augmented system that runs with the network unplugged: index a small handbook into a persistent vector store, answer with citations or an honest abstention, and put the same retrieval behind a Pydantic AI agent. The model weights never change."
  eyebrow: "Tutorial"
  numbering: false
tags:
- rag
- offline
- ollama
- chroma
---

## About This Tutorial

The [RAG deck]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-rag.md) built retrieval in memory and measured it. This tutorial does it for real, on one machine, with no network after setup. You will index a small handbook into a vector store that survives a restart, answer questions with citations or an honest abstention, and put the same retrieval behind a [Pydantic AI]({{ site.baseurl }}/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time) agent.
{: .tb-lede}

One sentence carries the whole tutorial: **RAG changes what the model reads; it never changes the model.** Everything below is a way of watching that sentence hold, and of watching it fail in the two places it usually fails, retrieval and generation.

| You will need | CPU track (everything here) |
|---|---|
| Disk | about 5 GB: 0.8 GB Python packages, 4.2 GB of Ollama models |
| Memory | 8 GB RAM minimum; indexing seconds, one answer 5 to 45 s |
| Time | measured on a 4-core CPU with no GPU |
{: .tb-full}

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|---|---|---|
| **RAG** | Retrieval-augmented generation: retrieve passages, put them in the prompt, then generate. The weights never change. | Sections B and C |
| **Embedding model** | A model that turns text into a vector for searching. It never writes the answer. | `nomic-embed-text` |
| **Generator** | The model that writes the answer | `llama3.2`, `qwen2.5:3b` |
| **Online stage / offline stage** | Downloading everything once, then running with the network unavailable | Section A |
| **Stable chunk ID** | A chunk's ID derives from its source and position, so re-ingesting the same text makes no duplicates | `ingest.py` |
| **Distance cutoff** | A coarse filter on retrieval: a passage farther than the cutoff is not shown to the model | `max_distance` in `config.json` |
| **Abstention** | The model saying `not in my documents` when the sources do not answer | `ask.py` |
| **Supporting citation** | A citation is *valid* if the ID was retrieved; it is *supporting* only if the cited chunk actually contains the answer | Section C |
{: .tb-full}

---

## Section A: An Honest Offline Setup

"Offline" means two separate stages, and mixing them up is the most common way an "offline" system quietly phones home.

### Stage 1, online, once

Make a project folder and run these with the network available:

<!-- run: id=cs357-tut-offlineragfinetuning-2 viz=show -->
```bash
mkdir offline-rag && cd offline-rag
python -m venv .venv && source .venv/bin/activate
pip install "chromadb==1.5.9" "ollama==0.6.3" "requests" \
            "pydantic-ai-slim[openai,mcp]==2.54.0"

ollama pull nomic-embed-text      # embeddings, 274 MB, Apache-2.0
ollama pull llama3.2              # generator, 2.0 GB, Llama 3.2 Community License
ollama pull qwen2.5:3b            # tool-calling generator for Section C, 1.9 GB, Qwen Research License (check its terms before any commercial use)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-offlineragfinetuning-2) <!-- code-viz link -->

Read each model's license on its model page before you use it outside class.

### Stage 2, offline, every time after

```bash
export OLLAMA_NO_CLOUD=1           # set before `ollama serve`; disables Ollama's cloud features
```

Chroma is opened with `anonymized_telemetry=False`. Nothing downloads in this stage; a missing asset fails with a message that names it.

### Configuration and a preflight check

All settings live in `config.json`, so changing a model or a path never means editing code:

<!-- run: id=cs357-tut-offlineragfinetuning-3 viz=show -->
```json
{
  "ollama_url": "http://localhost:11434",
  "embed_model": "nomic-embed-text",
  "chat_model": "llama3.2",
  "tool_model": "qwen2.5:3b",
  "chroma_path": "./chroma_db",
  "collection": "makerspace",
  "corpus_dir": "./corpus",
  "chunk_chars": 400,
  "top_k": 3,
  "max_distance": 0.55,
  "log_level": "INFO"
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-offlineragfinetuning-3) <!-- code-viz link -->

`preflight.py` checks the pinned packages, that Ollama is answering on `localhost`, and that all three models are present. It never downloads anything; it tells you what to fetch during the online stage.

<!-- run: id=cs357-tut-offlineragfinetuning-4 viz=show -->
```python
# preflight.py: check every local asset before the offline stage. It never downloads anything.
import importlib.metadata as md
import sys

import requests

from rag_common import CFG

PINNED = {"chromadb": "1.5.9", "ollama": "0.6.3", "pydantic-ai-slim": "2.54.0"}
problems = []

for pkg, want in PINNED.items():
    try:
        have = md.version(pkg)
        if have != want:
            problems.append(f"{pkg} is {have}, the tutorial was tested with {want}")
    except md.PackageNotFoundError:
        problems.append(f"{pkg} is not installed; install it during the online stage")

try:
    tags = requests.get(f"{CFG['ollama_url']}/api/tags", timeout=5).json()
    have = {m["name"].split(":")[0] for m in tags["models"]} | {m["name"] for m in tags["models"]}
    for model in (CFG["embed_model"], CFG["chat_model"], CFG["tool_model"]):
        if model not in have:
            problems.append(f"Ollama has no {model}; run `ollama pull {model}` during the online stage")
except Exception as e:
    problems.append(f"cannot reach Ollama at {CFG['ollama_url']} ({type(e).__name__}); start `ollama serve`")

if problems:
    print("PREFLIGHT FAILED:\n  " + "\n  ".join(problems))
    sys.exit(1)
print("preflight ok: packages pinned, Ollama local, all three models present")
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-offlineragfinetuning-4) <!-- code-viz link -->

To verify offline for yourself, run the whole stage inside a network namespace with no external interface (`unshare -rn`), or turn off Wi-Fi and unplug the cable. Google Colab is not an offline fallback; it is someone else's computer on the internet.

---

## Section B: Local RAG, From Files to a Cited Answer

### The corpus

Four short Markdown files describe the invented Skippack Creek Makerspace. Every fact in them is synthetic, so you can share, change, and test against them freely. Never build a tutorial corpus, or a training set, from student records or private notes.

```text
corpus/
  hours.md        open hours, key fobs, guests
  equipment.md    laser cutter training and materials, 3D printer filament and reservations
  membership.md   prices, pausing, orientation
  safety.md       glasses, shoes, injury reports, first aid
```

Here is `corpus/equipment.md`:

```markdown
# Equipment

The laser cutter requires a 90-minute safety training before first use. Training is offered on Wednesdays at 6pm.

The laser cutter may cut wood, acrylic, cardboard, and leather. It must never cut PVC or vinyl, because they release chlorine gas.

The 3D printers use PLA and PETG filament. Members bring their own filament or buy it at the front desk for $0.05 per gram.

Each member may reserve a 3D printer for at most four hours per day.
```

The other three files are just as short: `hours.md` (open Mon-Fri 10am-9pm, Sat 9am-5pm, closed Sun; key fob $15; two guests), `membership.md` ($45/month, students $20, pause up to three months, orientation), and `safety.md` (glasses and closed-toe shoes, report injuries, first aid kit in the hallway). Save them beside it so your runs match the ones below.

### One shared module

The embedding function is named explicitly, in one place. A collection must be queried with the same embedding model that built it, so the model's name is also stored in the collection's metadata. The store lives on disk at `./chroma_db`.

<!-- run: id=cs357-tut-offlineragfinetuning-5 viz=show -->
```python
# rag_common.py: configuration, the embedding function, and the persistent store, in one place.
import json
import logging
import traceback
from pathlib import Path

import chromadb
from chromadb.config import Settings
from chromadb.utils.embedding_functions import OllamaEmbeddingFunction

CFG = json.loads(Path("config.json").read_text())
logging.basicConfig(level=CFG["log_level"], format="%(levelname)s %(message)s")
log = logging.getLogger("rag")
logging.getLogger("httpx").setLevel(logging.WARNING)


def open_collection():
    """Open (or create) the on-disk collection, with the embedding model named explicitly."""
    try:
        client = chromadb.PersistentClient(path=CFG["chroma_path"],
                                           settings=Settings(anonymized_telemetry=False))
        embed = OllamaEmbeddingFunction(url=CFG["ollama_url"], model_name=CFG["embed_model"])
        return client.get_or_create_collection(
            CFG["collection"], embedding_function=embed,
            metadata={"hnsw:space": "cosine", "embed_model": CFG["embed_model"]})
    except Exception as e:
        print(f"[rag_common:open_collection] {e}")
        traceback.print_exc()
        raise
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-offlineragfinetuning-5) <!-- code-viz link -->

### Ingest: chunk, label, embed, store, and rerun safely

<!-- run: id=cs357-tut-offlineragfinetuning-6 viz=show -->
```python
# ingest.py: load, chunk, embed, and store. Safe to rerun: same text, same ID, no duplicates.
import hashlib
import sys
import traceback
from pathlib import Path

from rag_common import CFG, log, open_collection


def chunks(text: str, size: int):
    """Paragraph chunks, merged until they reach about `size` characters."""
    out, buf = [], ""
    for para in [p.strip() for p in text.split("\n\n") if p.strip()]:
        if buf and len(buf) + len(para) > size:
            out.append(buf)
            buf = ""
        buf = f"{buf}\n\n{para}".strip()
    if buf:
        out.append(buf)
    return out


def ingest():
    col = open_collection()
    for path in sorted(Path(CFG["corpus_dir"]).glob("*.md")):
        doc = path.stem
        pieces = chunks(path.read_text(), CFG["chunk_chars"])
        ids = [f"{doc}-{i}" for i in range(len(pieces))]                 # stable source IDs
        hashes = [hashlib.sha256(p.encode()).hexdigest()[:12] for p in pieces]

        existing = col.get(where={"source": doc}, include=["metadatas"])
        old = dict(zip(existing["ids"], (m["sha"] for m in existing["metadatas"])))
        stale = [i for i in old if i not in ids]
        if stale:
            col.delete(ids=stale)                                         # the document got shorter
        changed = [k for k, (i, h) in enumerate(zip(ids, hashes)) if old.get(i) != h]
        if changed:
            col.upsert(ids=[ids[k] for k in changed],
                       documents=[pieces[k] for k in changed],
                       metadatas=[{"source": doc, "chunk": k, "sha": hashes[k], "path": path.name}
                                  for k in changed])
        log.info("%s: %d chunks, %d embedded, %d unchanged, %d removed",
                 doc, len(ids), len(changed), len(ids) - len(changed), len(stale))
    print(f"collection {CFG['collection']!r} now holds {col.count()} chunks")


if __name__ == "__main__":
    try:
        ingest()
    except Exception as e:
        print(f"[ingest:main] {e}")
        traceback.print_exc()
        sys.exit(1)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-offlineragfinetuning-6) <!-- code-viz link -->

Each chunk gets a **stable source ID** (`equipment-0`) and a hash of its text. Rerunning compares hashes, so unchanged chunks are skipped and changed ones are re-embedded with `upsert`, which replaces rather than duplicates. If a document gets shorter, its leftover chunk IDs are deleted. Two runs leave five chunks, not ten. Close the terminal, reboot, and run `ask.py` without ingesting again; it reopens the same files on disk. If you change `embed_model`, delete `chroma_db` and ingest from scratch, because vectors from two embedding models are not comparable.

### Ask: show the evidence, then answer or abstain

<!-- run: id=cs357-tut-offlineragfinetuning-7 viz=show -->
```python
# ask.py: retrieve, show the evidence, then answer with citations or abstain.
import sys
import traceback

import requests

from rag_common import CFG, open_collection

PROMPT = """Answer the question using only the sources below. Cite the source ID in square
brackets after each fact, like [equipment-0]. If the sources do not contain the answer,
reply exactly: not in my documents.

Sources:
{sources}

Question: {question}"""


def retrieve(question: str):
    col = open_collection()
    hits = col.query(query_texts=[question], n_results=CFG["top_k"])   # the query is embedded too
    rows = zip(hits["ids"][0], hits["documents"][0], hits["distances"][0])
    return [(i, d, dist) for i, d, dist in rows]


def generate(question: str, evidence):
    sources = "\n\n".join(f"[{i}] {doc}" for i, doc, _ in evidence)
    r = requests.post(f"{CFG['ollama_url']}/api/chat", timeout=300, json={
        "model": CFG["chat_model"], "stream": False,
        "options": {"temperature": 0.0, "seed": 42},
        "messages": [{"role": "user", "content": PROMPT.format(sources=sources, question=question)}]})
    r.raise_for_status()
    return r.json()["message"]["content"]


def ask(question: str) -> str:
    evidence = retrieve(question)
    print("Retrieved evidence (smaller distance = closer):")
    for i, doc, dist in evidence:
        print(f"  [{i}] d={dist:.3f}  {doc[:90]!r}")
    kept = [e for e in evidence if e[2] <= CFG["max_distance"]]
    if not kept:
        return "not in my documents (nothing retrieved was close enough)"
    return generate(question, kept)


if __name__ == "__main__":
    try:
        print("\nAnswer:", ask(" ".join(sys.argv[1:]) or "When is laser cutter training?"))
    except Exception as e:
        print(f"[ask:main] {e}")
        traceback.print_exc()
        sys.exit(1)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-offlineragfinetuning-7) <!-- code-viz link -->

The script prints the retrieved evidence **before** the model sees it, so you can always tell a retrieval failure from a generation failure. Three runs with `llama3.2`:

```text
$ python ask.py "When is laser cutter training?"
Retrieved evidence (smaller distance = closer):
  [equipment-0] d=0.202  '# Equipment\n\nThe laser cutter requires a 90-minute safety training before first use. Train'
  [safety-0] d=0.462  '# Safety\n\nSafety glasses are required in the wood shop at all times. Closed-toe shoes are '
  [hours-0] d=0.479  '# Hours and Access\n\nThe Skippack Creek Makerspace is open Monday through Friday from 10am '

Answer: The laser cutter requires a 90-minute safety training before first use, which is offered on Wednesdays at 6pm. [equipment-0]

$ python ask.py "Can I cut PVC on the laser cutter?"
  [equipment-0] d=0.289  ...
Answer: Not in my documents.

$ python ask.py "Does the makerspace have a welding station?"
  [equipment-0] d=0.396  ...
Answer: not in my documents.
```

The first answer is right and cited. The third is a correct abstention. The second is the interesting one: retrieval found the right chunk at a small distance, the sentence "It must never cut PVC" was in the prompt, and the model still abstained. **That is a generation failure, and no amount of retrieval tuning would fix it.** The welding question's best match (0.396) was well inside the 0.55 cutoff, so the distance threshold did not catch it; the prompt's abstention instruction did. A distance cutoff is a coarse filter, not an abstention policy.

### Updating a fact

Edit `corpus/equipment.md` so training is on **Thursdays** and ingest again. One chunk re-embeds, the answer changes, and no model is retrained. That is the main practical argument for RAG when facts change.

---

## Section C: The Same RAG System Through Pydantic AI

This section reuses `common.py` from the [Pydantic AI tutorial]({{ site.baseurl }}/Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time). Its default model is `qwen2.5:3b`, because Path 2 depends on tool calling and `qwen2.5:3b` calls tools far more reliably than `llama3.2`. **Path 1** keeps retrieval in your code, before the model is called, so it works with any model. **Path 2** offers retrieval as a typed tool and lets the model decide when to search, which only works with a model that calls tools reliably.

<!-- run: id=cs357-tut-offlineragfinetuning-8 viz=show -->
```python
# rag_agent.py: the same RAG system through Pydantic AI, first explicit, then as a typed tool.
import sys
import traceback
from dataclasses import dataclass

from pydantic import BaseModel, Field
from pydantic_ai import Agent, ModelRetry, NativeOutput, RunContext, UsageLimits

sys.path.insert(0, "../pai")
from common import make_model, show_trace  # noqa: E402
from ask import retrieve  # noqa: E402


class RAGAnswer(BaseModel):
    answer: str = Field(description="One or two sentences, or 'not in my documents'")
    citations: list[str] = Field(description="Source IDs such as equipment-0 that support the answer")


@dataclass
class Evidence:
    ids: set[str]


# Path 1: retrieval happens in your code, before the model is called. No tool calling needed.
explicit = Agent(make_model(), output_type=NativeOutput(RAGAnswer), deps_type=Evidence, retries=2,
                 instructions="Answer only from the sources in the prompt. Cite their IDs. "
                              "If they do not contain the answer, answer 'not in my documents' with no citations.",
                 model_settings={"temperature": 0.0, "seed": 42})


@explicit.output_validator
def citations_were_retrieved(ctx: RunContext[Evidence], out: RAGAnswer) -> RAGAnswer:
    unknown = [c for c in out.citations if c not in ctx.deps.ids]
    if unknown:
        raise ModelRetry(f"You cited {unknown}, which were not retrieved. Cite only: {sorted(ctx.deps.ids)}")
    abstained = out.answer.lower().startswith("not in my documents")
    if abstained and out.citations:
        raise ModelRetry("An abstention cites nothing. Remove the citations or answer the question.")
    if not abstained and not out.citations:
        raise ModelRetry("An answer needs at least one citation, or say 'not in my documents'.")
    return out   # structurally sound. Whether the cited text SUPPORTS the answer is still unchecked.


def ask_explicit(question: str) -> RAGAnswer:
    evidence = retrieve(question)
    for i, doc, dist in evidence:
        print(f"  evidence [{i}] d={dist:.3f} {doc[:70]!r}")
    sources = "\n\n".join(f"[{i}] {doc}" for i, doc, _ in evidence)
    result = explicit.run_sync(f"Sources:\n{sources}\n\nQuestion: {question}",
                               deps=Evidence({i for i, _, _ in evidence}),
                               usage_limits=UsageLimits(request_limit=3))
    return result.output


# Path 2: retrieval as a tool the model decides to call. Needs a model that calls tools reliably.
@dataclass
class Library:
    seen: set[str]


tooled = Agent(make_model(), deps_type=Library,
               instructions="Call search before answering any question about the makerspace. "
                            "Answer from what search returns and cite the IDs in square brackets. "
                            "If search finds nothing relevant, say 'not in my documents'.",
               model_settings={"temperature": 0.0, "seed": 42})


@tooled.tool
def search(ctx: RunContext[Library], query: str) -> str:
    """Searches the makerspace handbook and returns the closest passages with their IDs."""
    hits = retrieve(query)
    ctx.deps.seen.update(i for i, _, _ in hits)
    return "\n\n".join(f"[{i}] {doc}" for i, doc, _ in hits)


if __name__ == "__main__":
    q = " ".join(sys.argv[1:]) or "Can the laser cutter cut PVC?"
    try:
        print("Path 1, explicit retrieval:")
        print(" ", ask_explicit(q))
        print("Path 2, retrieval as a tool:")
        lib = Library(seen=set())
        result = tooled.run_sync(q, deps=lib, usage_limits=UsageLimits(request_limit=4, tool_calls_limit=2))
        print(" ", result.output)
        print("  IDs the tool actually returned:", sorted(lib.seen))
        show_trace(result.all_messages())
    except Exception as e:
        print(f"[rag_agent:main] {e}")
        traceback.print_exc()
        sys.exit(1)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-offlineragfinetuning-8) <!-- code-viz link -->

The output validator in Path 1 checks two structural rules: every cited ID was actually retrieved, and an abstention cites nothing. What it cannot check is whether the cited text **supports** the answer. Ask `"How much does filament cost?"` and the answer is correct, the citation was retrieved, and it is still wrong: the filament sentence is in `equipment-0`, and the answer cited `equipment-1`, which is about reservations. **A valid citation is not a supporting citation.** Checking support takes a second step: a person, a string match against the cited chunk, or an LLM judge from the *Critique, Consensus, and the LLM Judge* session, each with its own error rate.

The two models also split on the PVC question. `llama3.2` gets Path 1 wrong (a wrong abstention); `qwen2.5:3b` answers correctly. Path 2 makes the model's search visible in the trace, bounded by `request_limit=4` and `tool_calls_limit=2`, but a free-text answer can lose the citations. If your model will not call the tool at all, use Path 1. Do not quietly switch to a hosted model to make Path 2 work; that ends the offline guarantee.

---

## Exercises

1.  *Break retrieval on purpose.*  Set `chunk_chars` to 80, delete `chroma_db`, re-ingest, and rerun Section B's three questions. Point to one answer that changed because of retrieval, not generation.
2.  *Check support, not just validity.*  Add a check to `rag_agent.py` that each cited chunk contains at least one content word of the answer. The filament answer above should be flagged; name one correct answer your check would wrongly flag.
3.  *Measure a change.*  Change a fact in the corpus, re-ingest, and record the answer before and after. Then change `top_k` and `max_distance` and record which questions change.

## Reflection

*Technical*: a distance cutoff is a coarse filter, not an abstention policy. Name one question where the right chunk was retrieved and the model still got it wrong, and say which half of the system, retrieval or generation, you would change.

*Personal*: you have probably kept a note that went stale. What made you notice, and what would have made the update easier? Connect that to where the fact lives and who updates it.

*Societal*: a model that cites sources in the right format looks trustworthy even when the source does not exist. Who is harmed when a format is mistaken for evidence, and whose job is it to check?

## Where This Goes Next

The [RAG Knowledge Base lab]({{ site.baseurl }}/Assignments/RAGKnowledgeBase) asks you to index your own corpus and query it through a Pydantic AI agent with a retrieval tool. This tutorial goes further, into a persistent offline index. The [RAG deck]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-rag.md) has the in-class build-along and the measurement exercises.

## What a Real Embedding Changes {#what-a-real-embedding-changes}

The *RAG Worked Example* deck uses a bag-of-words stand-in so every intermediate value stays readable.  This is what a real embedding model changes.

The bag-of-words stand-in shares a weakness with any keyword search: "Who do I tell if I get hurt?" scores zero against the injury passage, which never says "hurt."  With a real embedding model (`nomic-embed-text:v1.5` through Ollama, on the same four files), that question finds the right passage first:

| Question | Top passage | Score |
|---|---|---|
| Who do I tell if I get hurt? | `safety-1`, "Report any injury to the shift volunteer..." | 0.625 |
| Does the co-op sell new bikes? | `hours-0`, the opening hours, which do not answer it | 0.642 |

No file answers the bikes question, and it scored higher than the right answer did.  So no score threshold separates them: any cutoff that rejects bikes also rejects the injury passage.  The grounding instruction is what is supposed to catch it, and your golden set, run more than once, is how you find out whether it did.

With `llama3.2:1b`, retrieval was right every time and the answers were not: over seven runs of each question, the model wrongly refused the injury question once, and on the bikes question it invented an answer once and contradicted itself once.  Retrieval working does not mean the answer is right.

[cs357-rag-demo-docker.sh](https://www.billmongan.com/Ursinus-CS357/files/docker-demos/cs357-rag-demo-docker.sh) runs this comparison with nothing but Docker and removes everything afterward.

## Fine-Tuning, RAG, and Prompting {#fine-tuning-rag-and-prompting}

The *RAG: Building and Measuring a Knowledge Base* deck closes with this decision.

Your project may not need retrieval at all.  Start with the cheapest option, and move on only when you can show that it fails: **prompting, then RAG, then fine-tuning**.

| Ask | If yes |
|---|---|
| Can the model already do this with good instructions and a few examples? | Prompt |
| Do the facts change, or live in documents that the model never saw? | RAG |
| Must users be able to check a source? | RAG |
| Must thousands of outputs follow one exact format or style, and do you have hundreds of labeled examples? | Fine-tune |

For a company policy assistant, RAG usually beats fine-tuning: policies change, and employees need the citation.

## LoRA: Fine-Tuning at Low Cost

Full fine-tuning updates every weight in the model.  **LoRA (Low-Rank Adaptation)** freezes them all, and trains two small matrices beside each large one that you choose.  For a frozen weight matrix $$W \in \mathbb{R}^{d \times k}$$, it trains $$A \in \mathbb{R}^{d \times r}$$ and $$B \in \mathbb{R}^{r \times k}$$ with a small rank $$r$$, and the layer computes

$$
Wx + \frac{\alpha}{r}ABx
$$

where $$\alpha$$ is a scaling constant that you choose.  For example, a $$4096 \times 4096$$ matrix holds 16,777,216 weights.  At rank 16, LoRA trains $$2 \times 4096 \times 16 = 131{,}072$$, or about 0.78% as many.  **QLoRA** saves more memory by storing the frozen weights in 4 bits.

The result is an **adapter**: a few megabytes of files that work only with the exact base model they were trained on, and only while they are loaded or merged into the weights.  An adapter learns format more readily than facts, so a wrong answer can come back looking more trustworthy.

A team wants a 7B model to always reply in one JSON format.  They have 800 labeled examples and one 40 GB GPU.  Which approach fits best?

a)  Full fine-tuning of all 7B parameters
b)  LoRA or QLoRA: freeze the base weights and train a small adapter
c)  RAG that retrieves the JSON schema for each call
d)  Pre-training from scratch on JSON text

<details markdown="1"><summary>Answer</summary>

**b)** LoRA or QLoRA: freeze the base weights and train a small adapter.  The task is a consistent format, the labeled set is small, and an adapter learns format more readily than facts.

</details>

### Questions to Work Through

1.  A startup's support bot answers from product documentation that changes every two weeks.  Work through the table and defend your choice.

2.  A legal firm wants every summary in the same seven-section structure, and has 2,000 examples.  Does your answer change if it has only 50?

3.  When would you combine RAG with fine-tuning?  Say what each one contributes.

## Further Reading

- Chroma: [clients and persistence](https://docs.trychroma.com/docs/run-chroma/clients), [embedding functions](https://docs.trychroma.com/docs/embeddings/embedding-functions), [Ollama embeddings](https://docs.trychroma.com/integrations/embedding-models/ollama), [updating data](https://docs.trychroma.com/docs/collections/update-data)
- Ollama: [OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility)

## Terminal Walkthrough

The tutorial uses one model to generate text and another to make embeddings. Download these while you still have a network connection.

[Watch: Prepare the generator and embedding models]({{ site.baseurl }}/viz/?mode=terminal#cs357-offlineragfinetuning-terminal-walkthrough)
