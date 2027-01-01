<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-rag.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# RAG: Building and Measuring a Knowledge Base

Ask a local model about your college's parking rules and it will answer confidently, whether or not it knows.  **Retrieval-augmented generation (RAG)** finds the passages in your own documents that match the question and puts them in the prompt, so the model reads instead of guessing.  Handing the model a whole folder of notes stops working as the folder grows, and retrieval is what replaces it.

By the end of this activity, you can:

1. Trace a question through a RAG pipeline, and say which facts came from the model and which from your documents
2. Build that pipeline in Python with Chroma and Ollama, and make it say so when the answer is not there
3. Choose where to cut documents into chunks
4. Score a retriever with recall@k, and use the score to find which part failed

You will need all four in the [RAG Knowledge Base lab](https://www.billmongan.com/Ursinus-CS357/Assignments/RAGKnowledgeBase).  If embeddings are new to you, read [*Tokens, Embeddings, and Attention*](https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature#part-iv-tokens-embeddings-and-attention) first.

---

## Directions and Group Roles

Work in your POGIL team with your rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Think each model and question through on your own first, then talk it over with your group.  The Recorder posts your answers to the Class Activity Questions discussion board, and the Presenter reports out wherever you disagreed or found another approach.  After class, respond to the reflective prompt on your own in your notebook.

---

## Key Concepts

| Term | What it means |
|------|---------------|
| **Parametric memory** | Facts baked into the model's weights during training: vast, fuzzy, and frozen, like a memorized textbook |
| **Contextual memory** | The text in the prompt right now: small, precise, and current, like the open book beside you |
| **Chunk** | A piece of a document that is embedded, stored, and retrieved on its own |
| **Overlap** | Text repeated between neighboring chunks, so that a fact at a boundary survives whole in one of them |
| **Vector database** | A store that finds the embeddings closest to a query; ours is Chroma |
| **Golden set** | Test questions, each with the chunk that answers it, written before you tune anything |
| **Recall@k** | The fraction of golden questions whose correct chunk appears in the top $k$ results |

---

## Today's Plan

1. Part I: trace the pipeline on paper (Model 1)
2. Part II: build it, and test a question it cannot answer (Model 2)
3. Part III: cut a document into chunks (Model 3)
4. Part IV: score a retriever by hand and in code (Model 4)
5. Reflection, on your own

We take this in three meetings: Parts I and II, then Part III, then Part IV with the first Extension, which checks whether an answer's citations hold up.  The second Extension is self-paced.  Nothing graded assumes either one.

---

# Part I: The Open-Book Exam

## 1.  Parameters Versus Context

A model hallucinates when we ask its parametric memory for precision that it does not have.  RAG turns that closed-book exam into an open-book one:

$$
\text{answer} = \text{LLM}(\text{query} + \text{retrieve}(\text{query}, \mathcal{D}))
$$

Here $\mathcal{D}$ is your document collection, and $\text{retrieve}$ returns the $k$ chunks whose embeddings are closest to the question's embedding.  The work happens in two phases:

| Phase | When | Steps |
|---|---|---|
| **Indexing** | Once, and again when documents change | Split documents into chunks → embed each chunk → store the vectors |
| **Query** | For every question | Embed the question → find the nearest chunks → paste them into the prompt → generate an answer that cites them |

> **Two different `k`s.**  Retrieval `k` is how many *chunks* go into the prompt.  The sampling `top_k` from [*Sampling, Temperature, and Generation*](https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature) limits the choices for the *next token*.  They are unrelated.

---

## Model 1: Trace the Pipeline

A student asks a campus RAG system, "Can first-year students bring cars?"  The system retrieves a parking policy chunk and a housing FAQ chunk, and then answers with a citation to the parking chunk.

### Critical Thinking Questions

1.  Sort these steps into indexing time and query time, and put each group in order: embed the parking policy, embed the user's question, search by cosine similarity, paste chunks into a prompt, split the handbook, generate the answer.

2.  Did this answer come from parametric or contextual memory?  How does the citation help you tell?

3.  Suppose the policy changed last week, but nobody rebuilt the index.  Where does the wrong answer enter the pipeline: the model, the retriever, or the index?

   > *Hint: The retriever found the closest chunk, and the model repeated it faithfully.*

---

# Part II: Building It

## 2.  A Complete Local RAG System

Two models work here, and they do different jobs.  The **embedding model** (`nomic-embed-text`) only searches, and the **generator** (`llama3.2`) only writes.  Install Chroma and pull both models:

```bash
python3 -m pip install chromadb requests
ollama pull nomic-embed-text
ollama pull llama3.2
```

If `pip` answers `externally-managed-environment`, use a virtual environment, as the lab's [Before You Start](https://www.billmongan.com/Ursinus-CS357/Assignments/RAGKnowledgeBaseCode#before-you-start) section shows.

---

## Code Cell

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page has no route to.  Copy it into your course container and run it there.

```python
import requests
import chromadb

def embed(text):
    try:
        r = requests.post("http://localhost:11434/api/embeddings",
                          json={"model": "nomic-embed-text", "prompt": text}, timeout=120)
        return r.json()["embedding"]
    except Exception as e:
        print(f"[rag:embed] {e}")
        import traceback; traceback.print_exc()
        return []

def chat(prompt):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": "llama3.2", "stream": False,
            "options": {"temperature": 0.0, "seed": 42},
            "messages": [{"role": "user", "content": prompt}]}, timeout=120)
        return r.json()["message"]["content"]
    except Exception as e:
        print(f"[rag:chat] {e}")
        import traceback; traceback.print_exc()
        return ""

# --- Indexing phase (run once) ---
docs = [
    "Parking: First-year resident students may not bring vehicles to campus without a hardship waiver.",
    "Library: The Myrin Library is open 8am to midnight Monday through Thursday during the semester.",
    "Dining: Wismer Center serves continuous dining from 7am to 8pm on weekdays.",
    "Advising: Each student is assigned a faculty advisor; registration requires advisor approval.",
    "Athletics: The Floy Lewis Bakes Center is open to all students with a valid ID.",
]

client = chromadb.Client()
col = client.create_collection("campus")
col.add(documents=docs,
        embeddings=[embed(d) for d in docs],
        ids=[f"doc{i}" for i in range(len(docs))])

# --- Query phase (run per question) ---
def rag_answer(question, k=2):
    hits = col.query(query_embeddings=[embed(question)], n_results=k)
    context = "\n".join(f"[{i}] {d}" for i, d in enumerate(hits["documents"][0]))
    prompt = (f"Answer using ONLY the context below. Cite the bracketed source number. "
              f"If the context does not contain the answer, say 'not in my documents'.\n\n"
              f"Context:\n{context}\n\nQuestion: {question}")
    return chat(prompt), context

answer, ctx = rag_answer("Can a first-year student keep a car on campus?")
print("RETRIEVED:\n", ctx, "\n\nANSWER:\n", answer)

answer, ctx = rag_answer("What time does the bookstore close?")
print("\nRETRIEVED:\n", ctx, "\n\nANSWER:\n", answer)
```

---

## Model 2: Grounding in Action

The bookstore is in none of our five documents, but the search still returns two chunks, because it always returns the closest $k$.  Only the prompt tells the model that it may decline to answer.

### Critical Thinking Questions

4.  Call `chat("What time does the bookstore close?")` with no context, and compare the reply with the one from `rag_answer`.  Then find the sentence in the prompt that produces the abstention, delete it, and run the question again.  What changed?

5.  Set `k=1` and ask, "Can I get food after working out at the gym?"  What goes wrong, and what does that suggest about choosing $k$?

   > *Hint: Count how many of the five documents the answer needs.*

6.  Your documents contain an error.  What will a well-behaved RAG system do with it?

---

### RAG Does Not Change the Model

People often confuse three ways to change an answer:

| | Prompt only | RAG | Fine-tuning (LoRA) |
|---|---|---|---|
| What changes | The words you send | The text a search places in the prompt | The model's weights, through a small trained adapter |
| When a fact changes | Edit the prompt | Re-index one document | Collect data and train again |
| Good at | Instructions and examples | Specific, current, citable facts | Format, tone, and when to refuse |
| Guarantees a true answer? | No | No: the model can misread a correct passage | No: it can state a trained "fact" confidently and wrongly |

The single most important reason RAG reduces factual hallucination is that it:

[( )] Increases the model's parameter count at query time
[(X)] Moves the burden of factual precision from parametric memory to text supplied in the context
[( )] Lowers the sampling temperature automatically
[( )] Fine-tunes the model on your documents

---

### The No-Code Route

The lab can also be built on a Langflow canvas, for the same credit.  The decisions are the same; they become node settings instead of variables:

| Stage on the canvas | Code it replaces | Setting you choose |
|---|---|---|
| **Index**: File → Text Splitter → Ollama Embeddings → Chroma | `docs`, `embed()`, `col.add(...)` | Chunk size and overlap |
| **Retrieve**: Chat Input → Chroma search | `col.query(...)` | Number of results, our `k` |
| **Generate**: Prompt → Ollama → Chat Output | the prompt string and `chat()` | The grounding and abstention instructions |

The [*Visual Agents*](https://www.billmongan.com/Ursinus-CS357/Tutorials/VisualAgents) tutorial shows the wiring.  We build both of the lab's routes, this one and a Pydantic AI agent, in *RAG Worked Example: Build the Pipeline Together*.

---

# Part III: Chunking

## 3.  Where to Cut

Our five "documents" were single tidy sentences.  Real documents are long, and where you cut them determines what you can find.

- **Too large:** one vector must represent many topics, so it matches none of them well, and the chunk fills the prompt.
- **Too small:** the meaning is lost.  "He approved the request" does not say who, or what.

| Strategy | How it cuts | Watch out for |
|----------|-------------|-----------|
| **Fixed-size** | Every N tokens, usually with overlap | Cuts through sentences and rules |
| **Structural** | At headings, paragraphs, or list items | Very uneven chunk sizes |
| **Semantic** | Where the meaning shifts between neighboring sentences | Must embed every sentence first |

Overlap repairs some boundary damage, at a cost: 200-token chunks with a 50-token overlap make the index about a third larger.  The lab's `index.py` cuts at blank lines, so each paragraph is one chunk.  Its no-code route uses a fixed-size splitter that prefers to break at paragraphs and sentences.

---

## Model 3: Cut This Document

This handbook page is invented.  Before you run the cell, mark where *you* would cut it.  The sizes here are in characters, to keep the code short.

```python
handbook = """PARKING

First-year resident students may not bring vehicles to campus.

Exceptions to the above: a medical need or an off-campus internship, with a waiver.

QUIET HOURS

Quiet hours begin at 10pm on weeknights."""

def fixed(text, size, overlap):
    return [text[i:i + size] for i in range(0, len(text), size - overlap)]

def paragraphs(text):
    return [p.strip() for p in text.split("\n\n") if p.strip()]

for name, chunks in [("fixed, 80 with overlap 20", fixed(handbook, 80, 20)),
                     ("paragraphs", paragraphs(handbook))]:
    print(f"--- {name}: {len(chunks)} chunks ---")
    for c in chunks:
        print("  ", repr(c))
```
@Pyodide.eval

### Critical Thinking Questions

7.  A student asks, "Are there exceptions to the parking rule?"  For each strategy, choose the chunk that the search would probably return.  What would the model still not know, and what might it make up?

8.  Neither strategy keeps the rule with its exceptions.  Describe a cut that does.

9.  In the full handbook, the "Conduct" section is 3,000 tokens long.  If it becomes one chunk, what goes wrong when it is embedded, and what goes wrong when it is pasted into the prompt?

10.  Write a **hybrid chunking policy** for the handbook, in numbered rules that a teammate could turn into code: where to cut first, what to do with a section that is too long, and what to do with a heading that stands alone.  Keep it for the worked example session.

---

# Part IV: Measuring Retrieval

## 4.  Recall@k and the Golden Set

If the right chunk never reaches the prompt, no model can answer from it.  So measure the retriever first, and by itself.

Write a **golden set** of questions, and mark the chunk that answers each one.  Write it before you tune anything, and do not let the model that you are testing write it, because a model tends to do better on its own questions.  For each question, score 1 if the right chunk is in the top $k$, and 0 if it is not.  Recall@k is the average:

$$
\text{recall@}k = \frac{1}{|Q|} \sum_{q \in Q} \mathbb{1}\left[\text{gold}(q) \in \text{top}_k(q)\right]
$$

Recall@k does not tell you whether the *answer* was right.  It tells you whether the model was given the evidence.

---

## Model 4: Score This Retrieval

A retriever over the five campus documents from Part II returned the three chunks below for each of five golden-set questions, best match first.  The last column is the chunk a person marked as the one that answers the question.

| Question | Retrieved (rank 1, 2, 3) | Gold chunk |
|---|---|---|
| Q1. Can a first-year student keep a car on campus? | doc0, doc3, doc4 | doc0 |
| Q2. When does the library close on a Tuesday? | doc1, doc2, doc0 | doc1 |
| Q3. Who has to sign off before I register for classes? | doc0, doc3, doc1 | doc3 |
| Q4. Can I eat dinner at 7:30 on a Wednesday? | doc1, doc4, doc2 | doc2 |
| Q5. Do I need my ID card to use the gym? | doc0, doc1, doc3 | doc4 |

Score recall@1, recall@2, and recall@3 by hand before you run the cell.  Then run it and check your arithmetic.

<!-- run: id=cs357-liascript-rag-1 viz=env -->
```python
retrieved = {
    "Q1": ["doc0", "doc3", "doc4"],
    "Q2": ["doc1", "doc2", "doc0"],
    "Q3": ["doc0", "doc3", "doc1"],
    "Q4": ["doc1", "doc4", "doc2"],
    "Q5": ["doc0", "doc1", "doc3"],
}
gold = {"Q1": "doc0", "Q2": "doc1", "Q3": "doc3", "Q4": "doc2", "Q5": "doc4"}

def recall_at_k(retrieved, gold, k):
    """The share of questions whose gold chunk appears in the top k."""
    hits = [gold[q] in retrieved[q][:k] for q in gold]
    return sum(hits) / len(hits)

for k in (1, 2, 3):
    misses = [q for q in gold if gold[q] not in retrieved[q][:k]]
    print(f"recall@{k} = {recall_at_k(retrieved, gold, k):.2f}   missed: {misses}")
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-rag-1) <!-- code-viz link -->

You should see recall@1 = 0.40, recall@2 = 0.60, and recall@3 = 0.80, with Q5 missed at every $k$.

### Critical Thinking Questions

11.  Q5 asks about "the gym," but its chunk says "the Floy Lewis Bakes Center."  Why does this question miss at every $k$?  Name one change to the *chunk* that would probably fix it.

12.  Raising $k$ from 2 to 3 lifts recall from 0.60 to 0.80.  What does the third chunk cost when the model generates its answer, and what would you measure to decide whether it is worth it?

---

### Which Part Failed?

When an answer is wrong, **print the retrieved chunks before you blame the model.**

| What you see | What failed | What to try |
|---|---|---|
| The right chunk exists but was not retrieved | Retrieval: the question and the chunk use different words | Better chunks, or **hybrid search**, which adds keyword matching to embeddings |
| The right chunk ranks 10th, and only 3 fit | Ranking | A **reranker**: retrieve about 20 chunks quickly, score each against the question with a slower model, and keep the best 3 |
| The source changed, but the answer is old | A stale index | Re-index the documents that changed |
| The right chunk was in the prompt, and the answer contradicts it or invents a detail | Generation | A stricter prompt, fewer chunks, or a stronger model |

The last row is a **grounding** failure: the answer says something that its cited chunk does not.  Recall@k cannot see it, so you check it separately, by reading the cited chunk.

A system has recall@20 of 0.95 but recall@3 of 0.50, and the prompt only fits 3 chunks.  The highest-leverage fix is:

[( )] A larger generation model
[( )] Smaller chunks with more overlap
[(X)] A reranking stage between retrieval and prompt assembly
[( )] Raising the temperature of the generator

---

# Practice and Reflection

## 5.  Try It on Your Own Documents

Do these after class, in Python or in Langflow.  Both prepare you for the lab.

1. *Find both kinds of failure.*  Replace the five documents with ten self-contained sentences from a syllabus, a club constitution, or a campus page.  Ask five questions, including two that your sentences cannot answer, and print `ctx` and `answer` for each.  Find one retrieval failure and one generation failure, or explain how you tried to cause them.

   - *You've succeeded when:* You can show one correct cited answer and one abstention, and you can say which part owns each failure and how you would fix it.

2. *Chunking shootout.*  Index one real page three ways: fixed-size without overlap, fixed-size with overlap, and by paragraph.  Use the functions from Model 3 and a separate Chroma collection for each.  Write five golden questions first, each with the exact phrase that answers it, and then compare recall@2.

   - *Starter hint:* `recall_at_k` in Model 4 compares chunk ids, but here each strategy makes different chunks.  Count a hit when one of the top two chunks contains the phrase.
   - *You've succeeded when:* You have three recall@2 scores and one sentence on why the winner suits this document.

---

## Reflection Prompt

*Personal:* Name one collection of documents in your life that you would index, and one that you would refuse to index even on your own machine.  What distinguishes them?

*Technical:* `rag_answer` says "not in my documents" rather than guess.  Design a fallback that is more helpful than that, but less dangerous than a hallucination.

*Societal:* A law firm runs RAG over 10,000 court opinions, and its chunks sometimes separate a decision from the reasoning behind it.  Who is harmed when only the decision is retrieved?  What audit would you require before the firm relies on this system, how often, and by whom?

---

## -> Coming Up Next

In *RAG Worked Example: Build the Pipeline Together*, we build the lab's whole pipeline on a small corpus, by both routes, and measure its recall and grounding.  Have `recall_at_k` and your chunking policy from Question 10 ready.

---

## 6.  Further Reading

- [*Introduction to RAG*](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch#part-ii-introduction-to-rag-chunk-embed-retrieve-ground-measure): every step in plain Python, with nothing to install.
- [*Offline RAG and LoRA, End to End*](https://www.billmongan.com/Ursinus-CS357/Tutorials/OfflineRAGFineTuning): an index that survives a restart, the same search as a Pydantic AI tool, and a measured comparison of RAG and fine-tuning.
- Melanie Mitchell.  *AI: A Guide for Thinking Humans*, Chapter 4.
- Patrick Lewis et al. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks."  *NeurIPS* (2020).  The original RAG paper.
- Liu et al. "Lost in the Middle."  *TACL* (2024).  Why a chunk's position in the prompt matters.
- Nils Reimers.  "Retrieve and Re-Rank" (Sentence-Transformers documentation, online).
- Chroma documentation: https://docs.trychroma.com

---

# Extension: RAG Records With Pydantic: Valid Is Not Faithful

An answer can have the right format and still cite a source it was never given.  This cell checks both.  Two Pydantic records describe what was retrieved and what was answered, and a separate function compares them.  A word count stands in for the embedding, so you need only `pip install pydantic`.

## Code Cell: Retrieval, Answer, Citation Check

```python
# P9: the RAG deck's pipeline with a toy embedding, and Pydantic records for what was
# retrieved and what the model answered.
import math
import re
import traceback
from pydantic import BaseModel, Field, ValidationError, model_validator

DOCS = [   # the RAG deck's five campus documents
    "Parking: First-year resident students may not bring vehicles to campus without a hardship waiver.",
    "Library: The Myrin Library is open 8am to midnight Monday through Thursday during the semester.",
    "Dining: Wismer Center serves continuous dining from 7am to 8pm on weekdays.",
    "Advising: Each student is assigned a faculty advisor; registration requires advisor approval.",
    "Athletics: The Floy Lewis Bakes Center is open to all students with a valid ID.",
]
STOP = {"a", "an", "the", "to", "on", "of", "is", "can", "may", "with", "and", "from", "all", "keep", "bring", "what", "does", "time"}
SYN = {"car": "vehicles", "cars": "vehicles"}   # the kind of thing a real embedding learns

def toy_embed(text):
    """Bag of words: a stand-in for a real embedding.  Same text in, same vector out."""
    words = [SYN.get(w, w) for w in re.findall(r"[a-z0-9-]+", text.lower()) if w not in STOP]
    v = {}
    for w in words:
        v[w] = v.get(w, 0) + 1
    return v

def cosine(u, v):
    dot = sum(u[w] * v.get(w, 0) for w in u)
    nu = math.sqrt(sum(x * x for x in u.values()))
    nv = math.sqrt(sum(x * x for x in v.values()))
    return dot / (nu * nv) if nu and nv else 0.0

class RetrievedChunk(BaseModel):
    id: str
    score: float = Field(ge=0.0, le=1.0)
    text: str

class RAGAnswer(BaseModel):
    answer: str
    citations: list[str]        # chunk ids, such as ["doc0"]
    abstained: bool

    @model_validator(mode="after")
    def abstain_or_cite(self):
        if not self.abstained and not self.citations:
            raise ValueError("an answer that does not abstain must cite at least one chunk")
        return self

# --- Indexing phase (once) ---
INDEX = [(f"doc{i}", toy_embed(d), d) for i, d in enumerate(DOCS)]

# --- Query phase (per question) ---
def retrieve(question, k=2):
    q = toy_embed(question)
    ranked = sorted(INDEX, key=lambda row: -cosine(q, row[1]))[:k]
    return [RetrievedChunk(id=i, score=round(cosine(q, v), 3), text=t) for i, v, t in ranked]

def check_citations(ans, hits):
    """The model may cite only chunks it was actually given."""
    given = {h.id for h in hits}
    bad = [c for c in ans.citations if c not in given]
    return "citations OK" if not bad else f"UNFAITHFUL: cited {bad}, was given {sorted(given)}"

# Three replies a model might give, written by hand so the checks are visible.
for question, model_reply in [
    ("Can a first-year student keep a car on campus?",
     '{"answer": "No, not without a hardship waiver [doc0].", "citations": ["doc0"], "abstained": false}'),
    ("What time does the bookstore close?",
     '{"answer": "not in my documents", "citations": [], "abstained": true}'),
    ("What time does the bookstore close?",
     '{"answer": "The bookstore closes at 5pm.", "citations": ["doc3"], "abstained": false}'),
]:
    hits = retrieve(question)
    print("Q:", question)
    for h in hits:
        print(f"   {h.id}  {h.score:.3f}  {h.text[:60]}")
    try:
        ans = RAGAnswer.model_validate_json(model_reply)
        print("   ->", ans.answer, "|", check_citations(ans, hits))
    except ValidationError as e:
        print(f"[pydantic_tut:p9] {e.errors()[0]['msg']}")
        traceback.print_exc()
```

You should see three questions, each with its two retrieved chunks and a verdict:

```text
Q: Can a first-year student keep a car on campus?
   doc0  0.474  Parking: First-year resident students may not bring vehicles
   doc3  0.144  Advising: Each student is assigned a faculty advisor; regist
   -> No, not without a hardship waiver [doc0]. | citations OK
Q: What time does the bookstore close?
   doc0  0.000  Parking: First-year resident students may not bring vehicles
   doc1  0.000  Library: The Myrin Library is open 8am to midnight Monday th
   -> not in my documents | citations OK
Q: What time does the bookstore close?
   doc0  0.000  Parking: First-year resident students may not bring vehicles
   doc1  0.000  Library: The Myrin Library is open 8am to midnight Monday th
   -> The bookstore closes at 5pm. | UNFAITHFUL: cited ['doc3'], was given ['doc0', 'doc1']
```

The third reply passes validation, because it is well formed and cites a chunk.  It is still unfaithful: the retriever never returned `doc3`.  A schema cannot catch that, but comparing the answer with the retrieval can.

### Questions to Work Through

1.  The car question finds `doc0` with the help of one synonym entry, `car` to `vehicles`.  Remove it and predict the scores.  What does a real embedding do that this stand-in cannot?

2.  Add a rule to `RAGAnswer` or to `retrieve` that would make the bookstore question abstain on its own.  Which is the right place for it, and why?

   > *Hint: Only one of the two knows the scores.*

---

# Extension: Fine-Tuning, RAG, and Prompting (self-paced)

Your project may not need retrieval at all.  Start with the cheapest option, and move on only when you can show that it fails: **prompting, then RAG, then fine-tuning**.

| Ask | If yes |
|---|---|
| Can the model already do this with good instructions and a few examples? | Prompt |
| Do the facts change, or live in documents that the model never saw? | RAG |
| Must users be able to check a source? | RAG |
| Must thousands of outputs follow one exact format or style, and do you have hundreds of labeled examples? | Fine-tune |

For a company policy assistant, RAG usually beats fine-tuning: policies change, and employees need the citation.

## LoRA: Fine-Tuning at Low Cost

Full fine-tuning updates every weight in the model.  **LoRA (Low-Rank Adaptation)** freezes them all, and trains two small matrices beside each large one that you choose.  For a frozen weight matrix $W \in \mathbb{R}^{d \times k}$, it trains $A \in \mathbb{R}^{d \times r}$ and $B \in \mathbb{R}^{r \times k}$ with a small rank $r$, and the layer computes

$$
Wx + \frac{\alpha}{r}ABx
$$

where $\alpha$ is a scaling constant that you choose.  For example, a $4096 \times 4096$ matrix holds 16,777,216 weights.  At rank 16, LoRA trains $2 \times 4096 \times 16 = 131{,}072$, or about 0.78% as many.  **QLoRA** saves more memory by storing the frozen weights in 4 bits.

The result is an **adapter**: a few megabytes of files that work only with the exact base model they were trained on, and only while they are loaded or merged into the weights.  An adapter learns format more readily than facts, so a wrong answer can come back looking more trustworthy.

A team wants a 7B model to always reply in one JSON format.  They have 800 labeled examples and one 40 GB GPU.  Which approach fits best?

[( )] Full fine-tuning of all 7B parameters
[(X)] LoRA or QLoRA: freeze the base weights and train a small adapter
[( )] RAG that retrieves the JSON schema for each call
[( )] Pre-training from scratch on JSON text

### Questions to Work Through

1.  A startup's support bot answers from product documentation that changes every two weeks.  Work through the table and defend your choice.

2.  A legal firm wants every summary in the same seven-section structure, and has 2,000 examples.  Does your answer change if it has only 50?

3.  When would you combine RAG with fine-tuning?  Say what each one contributes.

To train an adapter on your own laptop and compare it with RAG, work through [*Offline RAG and LoRA, End to End*](https://www.billmongan.com/Ursinus-CS357/Tutorials/OfflineRAGFineTuning).
