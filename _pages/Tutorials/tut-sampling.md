---
layout: textbook
permalink: /Tutorials/SamplingAndTemperature
redirect_from:
  - /Tutorials/TokensEmbeddingsAttention
  - /Tutorials/ModelTypes
title: 'CS357: Foundations of Artificial Intelligence - How Models Generate: Sampling, Temperature, Tokens, and Model Types'
info:
  coursenum: CS357
  purpose: "To explain why the same prompt gives different answers, how to choose the generation settings and the model type for a task, and how text becomes numbers that carry meaning."
  eyebrow: "Tutorial"
  numbering: false
tags:
- sampling
- temperature
- tokenization
- embeddings
- reasoning-models
---

{% include mathjax.html %}

## About This Tutorial

You have already turned the temperature dial.  This tutorial explains what it is, then opens the rest of the model: how text becomes tokens and vectors, and how *base*, *instruct*, *reasoning*, and *vision* are labels for where a model stopped in training.
{: .tb-lede}

A language model computes a **probability distribution over the next token**, and the system samples from it, rolling a weighted die at each step.  Temperature is the number that reshapes the die before the roll.  Nothing about the weights changes; only how the output is picked.

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|------|--------------------------|--------------------------|
| **Token** | A unit of text (roughly a word, a word-part, or a punctuation mark) that the model reads and writes one at a time | "The cat sat." is four tokens |
| **Softmax** | A function that turns the model's raw scores (logits) into probabilities that add to 1.0 | Logits (5, 2, -1) become about (0.95, 0.05, 0.002) |
| **Temperature** | A number that sets how peaked or flat the distribution is.  Low makes the likely token nearly certain; high lets unlikely tokens compete | The `temperature` in Ollama's `options` |
| **Top-k sampling** | Keep only the k highest-probability tokens before sampling | With k=5, only the five most probable next words are considered |
| **Top-p (nucleus) sampling** | Keep the smallest group of tokens whose combined probability reaches p | With p=0.9, a token at 0.92 alone is kept; ten tokens at 0.09 each are all kept |
| **Greedy decoding** | Always pick the single most probable token; equivalent to temperature 0 | An agent that always takes the same action |
| **Test-time compute** | Computation spent while answering.  A fixed-depth model can spend more only by emitting more tokens | A model that writes two hundred words of steps runs two hundred more forward passes |
| **Reasoning model** | A model also trained with reinforcement learning against checkable outcomes, so it writes a long intermediate stream and learns to backtrack | `deepseek-r1` emitting its work between `<think>` tags |
{: .tb-full}

---

## Part I: Generation as Repeated Prediction

### One Token at a Time

Autocomplete on your phone suggests the next word from what you typed.  A language model does the same thing with two differences: it assigns a probability to every token in its vocabulary (often 50,000 or more), and it repeats the pick for every token in its response.  One early wrong pick can send the whole response in a surprising direction.

Given the tokens so far, the model outputs a raw score for every token $$i$$, called a *logit* $$z_i$$.  **Softmax** converts the scores to probabilities:

$$
P(i) = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}
$$

The system samples one token, appends it, and repeats until a stop token appears.  The randomness lives in the sampling step, not in the weights, which stay fixed.  Temperature $$T$$ reshapes the distribution: as $$T \to 0$$ the top token dominates (greedy decoding); as $$T$$ grows the distribution flattens.  Temperature adds no knowledge; it redistributes confidence.

Two small programs show the difference this makes.  One is deterministic:

<!-- run: id=cs357-tut-sampling-1 viz=env -->
```python
def add(a, b):
    return a + b

# Always returns 5, no exceptions, no surprises.
print(add(2, 3))
```

The other is probabilistic by design:

<!-- run: id=cs357-tut-sampling-2 viz=env -->
```python
import random

def flip_coin():
    return random.choice(["heads", "tails"])

# Could return either, by design.
print(flip_coin())
```

### Truncation: Top-k and Top-p

Temperature reshapes the whole distribution; **truncation** removes options entirely.  Top-k keeps only the $$k$$ highest-probability tokens and renormalizes.  Top-p keeps the smallest group whose combined probability reaches $$p$$:

$$
V_p = \text{smallest } V' \text{ such that } \sum_{i \in V'} P(i) \ge p
$$

Top-p adapts to the model's confidence: when one word has probability 0.95 the nucleus is that word; when ten words share 0.9 the nucleus widens to all ten.  In practice, creative writing uses higher temperature (0.7-1.0) with top-p near 0.9, while an agent step that must emit an exact tool call uses temperature near 0.0.

### Other Generation Parameters

| Parameter (Ollama) | OpenAI-API name | What it does | Reach for it when |
|--------------------|-----------------|--------------|-------------------|
| `num_predict` | `max_tokens` | Caps how many tokens the model may generate | You want to bound length, latency, or cost |
| `repeat_penalty` | `frequency_penalty` / `presence_penalty` | Down-weights tokens already produced | The model loops on a word, especially at low temperature |
| `stop` | `stop` | Strings that end the response when generated | The model should halt at a delimiter |
| `seed` | `seed` | Fixes the random draw for a prompt plus settings | You need a reproducible experiment |
{: .tb-full}

The `top_k` here is a **sampling** parameter: it limits which next tokens the model may choose.  It is a different knob from the `top_k` (often `k` or `n_results`) in retrieval, which means how many document chunks to retrieve.  Same name, different layer.

---

## Part II: Measure Variability, Then Set the Dials

Sample the same prompt several times and count how many distinct outputs appear.  That turns "it seems to vary" into a number.  The code below asks for one animal eight times at each of three temperatures; a temperature of 0.0 should give the same answer every time, and higher temperatures should spread.

> This cell talks to Ollama at `localhost:11434`.  Run it in your course container.
{: .tb-warning data-title="Runs on your machine, not here"}

{% raw %}
```python
import requests
from collections import Counter

def chat(prompt, temperature, model="llama3.2", top_p=0.9):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": temperature, "top_p": top_p, "seed": -1},
            "messages": [{"role": "user", "content": prompt}]}, timeout=120)
        return r.json()["message"]["content"].strip()
    except Exception as e:
        print(f"[sampling:chat] {e}")
        return ""

prompt = "Name one animal. Respond with a single word."
for T in [0.0, 0.7, 1.5]:
    answers = Counter(chat(prompt, T) for _ in range(8))
    print(f"T={T}: {dict(answers)}")
```
{% endraw %}

Now sweep four task types across four temperatures and record what you see.  There is no universally correct temperature; the right setting depends on how much variation the task can tolerate and how much it benefits from.

| Task | Temperature | top_p | top_k | Reasoning |
|------|-------------|-------|-------|-----------|
| Legal document summarization | 0.1-0.2 | 0.85 | 20 | Faithfulness to source is paramount; variation is a liability |
| Marketing taglines (10 options) | 1.0-1.3 | 0.95 | 50 | You *want* diverse output and will pick the best |
| Extracting JSON fields from a form | 0.0-0.1 | 0.80 | 10 | The output must parse; a wrong field name breaks the program |
| Writing a first-draft blog intro | 0.7-0.9 | 0.90 | 40 | Some surprise is welcome; you will edit it |
{: .tb-full}

Write the policy down with a reason for each number.  Two failure modes of "temperature 0 everywhere" are repetition loops (the top token never changes) and an inability to rephrase when the most likely wording does not fit the context.

---

## Part III: When the Model Thinks Before It Answers

A standard model runs its input through a fixed stack of layers and produces one distribution.  It does the same amount of work for "what is 2+2" and for a hard proof.  The only way it can spend more computation on a hard problem is to write more tokens, because each token it emits is read back on the next pass: the context becomes a scratchpad.

> **Attention decides what a fixed amount of computation looks at.  Generated tokens decide how much computation happens at all.**

A **reasoning model** builds that scratchpad into the model.  It emits a separate reasoning segment before its answer, and it was trained with reinforcement learning against outcomes that can be checked automatically (a right answer, code that passes its tests), not against human-written text.  Because the reward is the outcome, it learns moves imitation rarely teaches: noticing a contradiction, backtracking, discarding an approach, re-checking against the question.  A new dial appears, a *thinking budget*, and it is an amount dial, not a shape dial like temperature.

The honest limits matter as much as the capability:

- It is still next-token prediction, and it can be confidently wrong.  More chances to catch itself is not a different relationship with truth.  A model can state a detailed, plausible answer to a question it has no information for:

<!-- run: id=cs357-tut-sampling-3 viz=show -->
```yaml
User: What is the boiling point of water at sea level?
AI:   The boiling point of water at sea level is 100°C (212°F).

User: Who won the 1987 Ursinus College intramural chess tournament?
AI:   The 1987 Ursinus College intramural chess tournament was won by
      Michael Chen, a junior majoring in mathematics.
```
- The visible thinking is generated text, not a guaranteed transcript of the computation.  Treat it as evidence about the process, not a log of it.
- Thinking cannot supply information the model does not have.  Problems gated on *evidence* need retrieval; problems gated on *steps* are the ones extra computation helps.
- It costs latency and tokens.  For classification, extraction, formatting, and routing, that spend buys nothing.

---

## Part IV: Tokens, Embeddings, and Attention

### From Characters to Tokens

A tokenizer splits text into the units the model actually reads.  It is trained to make common words one token and rare words several, so "lowest" and "internationalization" cost more than "the".  A tokenizer can encode a word it has never seen by breaking it into sub-words, which is why models handle new vocabulary at all.

<!-- run: id=cs357-tut-tokensembeddings-2 viz=show -->
```python
# pip install tiktoken
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")

for word in ["lowest", "strawberry", "Collegeville", "CS357", "internationalization"]:
    ids = enc.encode(word)
    pieces = [enc.decode([i]) for i in ids]
    print(f"{word:22s} -> {len(ids)} tokens  {pieces}")
```

### Embeddings: Meaning as Geometry

An **embedding** maps a token (or a whole chunk of text) to a vector of numbers such that similar meanings sit close together.  That is what lets a search engine match "car" to "automobile" without a keyword list, and it is the index a RAG system searches.  Two vectors are compared with **cosine similarity**, the cosine of the angle between them: 1.0 for identical directions, 0 for unrelated.

### Attention in One Paragraph

Attention lets each token weigh every other token when it builds its representation: in "the cat sat on the mat because it was warm", the "it" attends more to "mat" than to "cat".  Each token is projected to a **query**, a **key**, and a **value**; a query dotted with the keys gives scores, softmax turns the scores into weights, and the weighted sum of values is the output.  The cell below builds that arithmetic by hand for two tokens.

<!-- run: id=cs357-tut-tokensembeddings-1 viz=env -->
```python
import numpy as np
np.set_printoptions(precision=4, suppress=True)
vocab = ["the", "cat", "sat", "ran", "mat"]

# --- Part I: embeddings + positions ---
E = {"the":[1,0], "cat":[0,1], "sat":[1,1], "ran":[-1,1], "mat":[1,-1]}
pos = {0:np.array([0.,0]), 1:np.array([1.,0])}
x_the = np.array(E["the"], float) + pos[0]     # (1,0)
x_cat = np.array(E["cat"], float) + pos[1]     # (1,1)
X = np.stack([x_the, x_cat])
print("x_the =", x_the, "  x_cat =", x_cat)

# --- Part II: Q/K/V projections (row-vector convention q = x @ W) ---
W_Q = np.array([[0.,1],[1,0]])   # swap
W_K = np.array([[1.,1],[0,1]])   # shear
W_V = np.array([[0.,1],[1,0]])   # swap
q, k, v = X @ W_Q, X @ W_K, X @ W_V
print("q =", q.tolist(), " k =", k.tolist(), " v =", v.tolist())

# attention for the last token "cat"
q_cat = q[1]
scores = k @ q_cat
scaled = scores / np.sqrt(2)
ex = np.exp(scaled); alpha = ex / ex.sum()
print("alpha =", alpha.tolist())
print("context =", (alpha[:,None] * v).sum(axis=0).tolist())
```

**Semantic search** follows from this: embed every chunk, embed the query, rank by cosine similarity, and paste the top few into the prompt.  The RAG tutorial and the RAG Knowledge Base lab build that pipeline and measure it.

---

## Part V: Model Types and the Lifecycle

Every model begins as the same thing: a next-token predictor trained on text.  The label tells you which extra stages were applied after that.

| Type | What it is | Use it for | Do not use it for |
|---|---|---|---|
| **Base** | Trained only to predict the next token | A starting point for fine-tuning; completing text in the training style | A chat or instruction task; it will not follow directions |
| **Instruct / chat** | Fine-tuned on demonstrations and preference data so it follows instructions | Most agent steps, summaries, Q&A | A task that needs a long visible reasoning trace |
| **Reasoning** | Also trained with RL on checkable outcomes | Multi-step math, code with tests, hard analysis | Classification, extraction, routing (the spend buys nothing) |
| **Vision** | Trained on image-text pairs so images become tokens | Screenshots, diagrams, receipts | Text-only work at a higher cost |

The stages run in order: pretraining, supervised fine-tuning, preference alignment, then (for reasoning and vision models) the extra training that adds the capability.  Read a model picker as a position on that pipeline, not a quality ranking.

## Practice

1.  Run the variability cell at 0.0, 0.7, and 1.5.  Where is the knee for your model?  A classmate's model may knee at a different temperature, so measure rather than assume.
2.  Fill in the parameter policy table for three personas you actually build: a creative helper, a coding helper, and a factual Q&A bot.  For each, name one case where you would move toward the low end and one toward the high end.
3.  Take a question that needs evidence, not steps, and one that needs steps.  Which would a reasoning model help, and which needs retrieval?  Say why in one sentence each.

## Reflection

*Personal:* Have you received two different answers from the same model to the same question?  What did you assume the cause was, and what does the sampling view say?

*Technical:* A parameter policy is a set of defensible numbers, not a universal truth.  What would make you change a number: a new model, a new task, or a new failure?

*Societal:* If a model can write its own scratchpad, does that change what "understanding" would mean?  Where would you draw a line between a tool that computes and a tool that reasons?

## Where This Goes Next

You can now predict and control how a model answers.  The next step is serving it to more than one user at a time: [Serving and Calling Models]({{ site.baseurl }}/Tutorials/LLMServing).

## Further Reading

- Ari Holtzman et al. "The Curious Case of Neural Text Degeneration."  *ICLR* (2020).  The paper that introduced nucleus sampling.
- Tom Yeh.  *AI by Hand*, softmax worksheets.
- Melanie Mitchell.  *AI: A Guide for Thinking Humans*, Chapter 3.
- Ollama parameter reference (the `options` block: `temperature`, `top_k`, `top_p`, `repeat_penalty`, `num_predict`, `seed`, `stop`): https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx#valid-parameters-and-values and the API docs at https://github.com/ollama/ollama/blob/main/docs/api.md
