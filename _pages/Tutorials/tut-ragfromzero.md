---
layout: textbook
permalink: /Tutorials/IntroductionToRAG
redirect_from:
  - /Tutorials/RAGFromZero
title: 'CS357: Foundations of Artificial Intelligence - Introduction to RAG: Chunk, Embed, Retrieve, Ground, and Measure'
info:
  coursenum: CS357
  purpose: "To build a retrieval-augmented generation (RAG) pipeline one step at a time in plain Python, and to measure it with a test you write before you index anything. The RAG Knowledge Base lab builds the same pipeline with real models."
  eyebrow: "Tutorial"
  numbering: false
tags:
- rag
- retrieval
- evaluation
---

{% include mathjax.html %}

## About This Tutorial

A language model only knows what it saw in training. Retrieval-augmented generation (RAG) lets it answer from your documents instead: find the few passages that match a question, hand them to the model, and ask it to answer only from those passages. In this tutorial you build each piece in plain Python, see what it prints, and then measure whether the whole thing works.
{: .tb-lede}

You need only Python 3, with no extra packages. Paste the five cells in order into one file, such as `rag_zero.py`, and run `python3 rag_zero.py`. Plan on about an hour. Nothing here is graded: the [RAG Knowledge Base lab](https://www.billmongan.com/Ursinus-CS357-Fall2026/Assignments/RAGKnowledgeBase) is where you use it.

To keep everything on one machine, two pieces are stand-ins, and they are labeled as such: a word-count "embedding" in place of a real embedding model, and a sentence-copying "model" in place of a language model. The lab swaps in the real ones.

| Term | What it means |
|---|---|
| **Chunk** | A piece of a document that is stored and searched on its own. Here, one paragraph. |
| **Embedding** | A list of numbers that places text with similar meaning close together, so a search can match meaning and not just exact words |
| **Retrieve (top $$k$$)** | Return the $$k$$ chunks closest to the question, best first, each labeled with its file |
| **Grounded answer** | An answer whose claims all appear in a retrieved passage from the file it names |
| **Golden set** | A fixed list of test questions, each with the phrase that only the right passage contains, written before you index anything |
| **Recall@k** | The share of answerable golden questions whose evidence is somewhere in the top $$k$$ chunks |
{: .tb-full}

## Step 1: Write the Test First

Our corpus is four short files about an invented bicycle co-op. Before any code touches them, we write six test questions. Each one has an **evidence phrase** that only the right passage contains and the fact a right answer must state. One question has no answer in the notes, so we can tell whether the system knows when to stop.

<!-- run: id=cs357-tut-ragfromzero-1 viz=env -->
```python
# Cell 1: the corpus, and the golden set written before anything is indexed.
CORPUS = {   # four invented files about a bicycle co-op; every fact in them is synthetic
    "hours.md": """# Hours

The co-op workshop is open Tuesday and Thursday from 4pm to 8pm, and Saturday from 10am to 2pm.

The workshop is closed on college holidays. Volunteers post closures on the front door.""",
    "membership.md": """# Membership

A semester membership costs $15 and includes unlimited stand time. Students with a college ID pay $10.

Every member completes a 30-minute orientation before using a repair stand.""",
    "tools.md": """# Tools

Truing stands and wheel tools stay in the workshop. Members may borrow a pump or a tire lever overnight for a $5 deposit.

The parts washer uses citrus degreaser only. Never pour solvent into the parts washer.""",
    "safety.md": """# Safety

Safety glasses are required whenever anyone is cutting a cable or a chain.

Report any injury to the shift volunteer, who records it in the incident binder before the shift ends.""",
}

GOLDEN = [   # (question, a phrase only the right passage contains, the fact a right answer states)
    ("How much does a membership cost for a student?", "pay $10",               "$10"),
    ("When is the workshop open on Saturday?",          "Saturday from 10am",    "10am to 2pm"),
    ("Can I take a pump home overnight?",                "borrow a pump",         "$5"),
    ("What do I need before using a repair stand?",     "30-minute orientation", "orientation"),
    ("Who do I tell if I get hurt?",                     "Report any injury",     "shift volunteer"),
    ("Does the co-op sell new bikes?",                   None,                    None),
]
print(f"{len(CORPUS)} files, {len(GOLDEN)} golden questions, "
      f"{sum(1 for _, ev, _ in GOLDEN if ev is None)} the notes cannot answer")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-tut-ragfromzero-1) <!-- code-viz link -->

You should see `4 files, 6 golden questions, 1 the notes cannot answer`.

**Notice:** the questions use different words from the notes ("hurt" and "injury," "take home" and "borrow"). Real users do not word their questions the way the documents are written, so a good test does not either.

## Step 2: Chunk

Split each file on blank lines, so each paragraph becomes one chunk with an ID like `membership-1`. Keep the file name beside the text, because the answer has to name its source. The last loop checks that each evidence phrase lands in exactly one chunk.

```python
# Cell 2: chunk the way the lab's index.py does, one chunk per blank-line paragraph.
def paragraph_chunks(corpus):
    rows = []
    for name in sorted(corpus):
        paragraphs = [p.strip() for p in corpus[name].split("\n\n") if p.strip()]
        for i, p in enumerate(paragraphs):
            rows.append({"id": f"{name.rsplit('.', 1)[0]}-{i}", "source": name, "text": p})
    return rows

chunks = paragraph_chunks(CORPUS)
print(f"Indexed {len(chunks)} chunks from {len(CORPUS)} files.")
for c in chunks[:4]:
    print(f"  {c['id']:<13} {c['text'][:55]!r}")
for question, evidence, fact in GOLDEN:   # each evidence phrase should be in exactly one chunk
    if evidence:
        print(f"  {evidence!r:<24} is in {[c['id'] for c in chunks if evidence in c['text']]}")
```

You should see:

```text
Indexed 12 chunks from 4 files.
  hours-0       '# Hours'
  hours-1       'The co-op workshop is open Tuesday and Thursday from 4p'
  hours-2       'The workshop is closed on college holidays. Volunteers '
  membership-0  '# Membership'
  'pay $10'                is in ['membership-1']
  'Saturday from 10am'     is in ['hours-1']
  'borrow a pump'          is in ['tools-1']
  '30-minute orientation'  is in ['membership-2']
  'Report any injury'      is in ['safety-2']
```

**Notice:** each heading line became its own chunk. `hours-0` is just `# Hours`. Keep an eye on that in Step 5.

## Step 3: Embed and Retrieve

A real system turns each chunk into an embedding when it stores it, and turns the question into one when it searches. Here `toy_embed` stands in: it drops common words and counts the rest. `cosine` scores how similar two counts are, from 0.0 (no shared words) to 1.0 (the same words in the same proportions).

```python
# Cell 3: a stand-in embedding, cosine similarity, and a top-k search.
import math
import re

STOP = {"a", "an", "the", "to", "on", "of", "is", "are", "and", "or", "for", "from", "with",
        "in", "it", "do", "does", "i", "my", "can", "what", "when", "how", "who", "before",
        "any", "anyone", "every", "much", "may", "must", "whenever", "only", "stay"}

def toy_embed(text):
    """A word-count stand-in for a real embedding: same text in, same vector out."""
    words = [w for w in re.findall(r"[a-z0-9$-]+", text.lower()) if w not in STOP]
    words = [w[:-1] if len(w) > 4 and w.endswith("s") and not w.endswith("ss") else w
             for w in words]          # a crude plural rule: "costs" and "cost" match
    vec = {}
    for w in words:
        vec[w] = vec.get(w, 0) + 1
    return vec

def cosine(u, v):
    dot = sum(u[w] * v.get(w, 0) for w in u)
    nu = math.sqrt(sum(x * x for x in u.values()))
    nv = math.sqrt(sum(x * x for x in v.values()))
    return dot / (nu * nv) if nu and nv else 0.0

def build_index(rows):
    return [dict(row, vec=toy_embed(row["text"])) for row in rows]

def search_notes(index, query, k=3):
    """The k closest chunks to the query, best first, as (id, score, row)."""
    q = toy_embed(query)
    ranked = sorted(index, key=lambda row: (-cosine(q, row["vec"]), row["id"]))
    return [(row["id"], round(cosine(q, row["vec"]), 3), row) for row in ranked[:k]]

index = build_index(chunks)
question = "When is the workshop open on Saturday?"
print("Q:", question, "->", toy_embed(question))
for cid, score, row in search_notes(index, question):
    print(f"  {cid:<13} {score:.3f}  [{row['source']}] {row['text'][:45]!r}")
```

You should see:

```text
Q: When is the workshop open on Saturday? -> {'workshop': 1, 'open': 1, 'saturday': 1}
  hours-1       0.548  [hours.md] 'The co-op workshop is open Tuesday and Thursd'
  hours-2       0.192  [hours.md] 'The workshop is closed on college holidays. V'
  tools-1       0.160  [tools.md] 'Truing stands and wheel tools stay in the wor'
```

**Predict, then check:** the right chunk is first, but why did the other two come back at all? They share only the word "workshop." A search always returns $$k$$ chunks, whether or not they are relevant.

## Step 4: Ground the Answer

The prompt tells the model three things: answer only from the passages, name the file for each fact, and say a fixed sentence when the passages do not hold the answer. `ask` can switch retrieval off, so you can see what retrieval adds.

```python
# Cell 4: the grounding prompt, a stand-in model, and the same question with retrieval off and on.
PROMPT = """Answer questions about the user's notes, using ONLY the passages below.
Name the source file for each fact.
If the passages do not contain the answer, say: I could not find that in your notes.

Passages:
{context}

Question: {question}"""

def build_prompt(question, hits):
    context = "\n\n".join(f"[{row['source']}] {row['text']}" for _, _, row in hits)
    return PROMPT.format(context=context, question=question)

def stand_in_model(question, hits, min_score=0.2):
    """Not a language model: it copies the best-matching sentence of the top passage and
    names its file, or abstains.  It can only copy, so with no passages it must abstain."""
    if not hits or hits[0][1] < min_score:
        return "I could not find that in your notes."
    q = toy_embed(question)
    best_row = hits[0][2]
    sentences = re.split(r"(?<=[.!?])\s+", best_row["text"])
    sentence = max(sentences, key=lambda s: cosine(q, toy_embed(s)))
    return f"{sentence} [{best_row['source']}]"

def ask(question, retrieval=True, k=3):
    hits = search_notes(index, question, k) if retrieval else []
    return build_prompt(question, hits), stand_in_model(question, hits)

question, evidence, _ = GOLDEN[1]
for retrieval in (False, True):
    prompt, answer = ask(question, retrieval)
    print(f"=== retrieval {'on' if retrieval else 'off'}: {len(prompt)} characters, "
          f"evidence in prompt: {evidence in prompt} ===")
    print(prompt)
    print("ANSWER:", answer, "\n")
```

With retrieval off, the prompt has an empty `Passages:` section, and the answer is `I could not find that in your notes.` With retrieval on, you should see:

```text
ANSWER: The co-op workshop is open Tuesday and Thursday from 4pm to 8pm, and Saturday from 10am to 2pm. [hours.md]
```

**Watch out:** the stand-in abstained with retrieval off only because it can copy and there was nothing to copy. A real language model can still write an answer from training, and it may sound just as sure. You will see that in the lab.

## Step 5: Measure

Three checks, each owned by a different part of the pipeline:

- **Recall@k** checks the retriever: is the evidence phrase somewhere in the top $$k$$ chunks?
- **Right** checks the answer against the fact in the golden set.
- **Grounded** checks that every content word of the answer appears in a retrieved passage from the file it names.

The unanswerable question gets its own check: did the system abstain?

```python
# Cell 5: measure the retriever (recall@k), the answer (right, grounded), and abstention.
def recall_at_k(index, k):
    """The share of answerable questions whose evidence is somewhere in the top k chunks."""
    answerable = [(q, ev) for q, ev, _ in GOLDEN if ev]
    found = [any(ev in row["text"] for _, _, row in search_notes(index, q, k)) for q, ev in answerable]
    return sum(found) / len(found)

def grounded(answer, hits):
    """Every content word of the answer appears in a retrieved passage from the file it names."""
    named = [row for _, _, row in hits if f"[{row['source']}]" in answer]
    if not named:
        return False
    claim = toy_embed(answer.split(" [")[0])
    passages = toy_embed(" ".join(row["text"] for row in named))
    return all(w in passages for w in claim)

def report(index, label):
    print(f"== {label}: {len(index)} chunks ==")
    print("  recall@1 = %.2f   recall@3 = %.2f" % (recall_at_k(index, 1), recall_at_k(index, 3)))
    for q, ev, fact in GOLDEN:
        hits = search_notes(index, q)
        answer = stand_in_model(q, hits)
        if ev is None:
            verdict = "abstained" if answer.startswith("I could not") else "ANSWERED (should abstain)"
        elif answer.startswith("I could not"):
            verdict = "abstained (should answer)"
        else:
            right = fact.lower() in answer.lower()
            verdict = ("right" if right else "WRONG") + (", grounded" if grounded(answer, hits) else ", NOT grounded")
        print(f"  {q[:46]:<46} {verdict}")

report(index, "paragraph chunks")

# Grounding checks the answer against the file it names, not against the truth.
hits = search_notes(index, GOLDEN[0][0])
for reply in ["Students with a college ID pay $10. [membership.md]",
              "Students pay $8 per semester. [membership.md]",
              "Students with a college ID pay $10. [tools.md]"]:
    print(f"  grounded={str(grounded(reply, hits)):<5}  {reply}")
```

You should see:

```text
== paragraph chunks: 12 chunks ==
  recall@1 = 0.60   recall@3 = 0.80
  How much does a membership cost for a student? WRONG, grounded
  When is the workshop open on Saturday?         right, grounded
  Can I take a pump home overnight?              right, grounded
  What do I need before using a repair stand?    right, grounded
  Who do I tell if I get hurt?                   abstained (should answer)
  Does the co-op sell new bikes?                 abstained
  grounded=True   Students with a college ID pay $10. [membership.md]
  grounded=False  Students pay $8 per semester. [membership.md]
  grounded=False  Students with a college ID pay $10. [tools.md]
```

Read it one row at a time. The membership answer is grounded and wrong: the bare heading `membership-0` won on the single word "membership," and the stand-in copied it faithfully. The injury question is a retrieval miss, because "tell" and "hurt" share no words with "Report any injury." A real embedding model places "hurt" near "injury," so that miss belongs to the stand-in. The last three lines show what grounding catches: a made-up amount, and a right fact credited to the wrong file.

## Check Your Understanding

1. For the membership question, which part owns the failure: the chunker, the retriever or the model? Point at the line of output that tells you.
2. **Predict:** if you fold each heading into the paragraphs under it, so no chunk is a bare heading, will recall@1 go up, down or stay the same? Write it down, then try it: when a paragraph starts with `#`, save the heading and prefix it to the paragraphs below it instead of storing it.
3. Why can a score threshold (`min_score`) not be the whole abstention policy? Try `search_notes(index, "Does the co-op sell new bikes?")` and look at the top score.

## Next: The RAG Knowledge Base Lab

The [RAG Knowledge Base lab](https://www.billmongan.com/Ursinus-CS357-Fall2026/Assignments/RAGKnowledgeBase) has you build the same pipeline with a real embedding model and a real language model, on the code path (Chroma and Pydantic AI) or the no-code path (Langflow), and check it with your own golden questions.

## Further Reading

- [RAG: Building and Measuring a Knowledge Base](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-rag.md), for chunking strategies and rerankers.
- [RAG Worked Example: Build the Pipeline Together](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-ragworkshop.md), the in-class build of the same co-op corpus.
- [Offline RAG and LoRA, End to End](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/OfflineRAGFineTuning), for a persistent index and a comparison of RAG with fine-tuning.
- Patrick Lewis et al. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." *NeurIPS* (2020).
