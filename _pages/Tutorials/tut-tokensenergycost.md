---
layout: textbook
permalink: /Tutorials/TokensEnergyCost
title: 'CS357: Foundations of Artificial Intelligence - Training a Language Model and Measuring Its Cost'
info:
  coursenum: CS357
  purpose: "Compare prediction with preference learning and estimate the cost of a complete agent run."
  eyebrow: "Tutorial"
  numbering: false
tags:
- tokens
- observability
- responsible-ai
- cost
redirect_from:
  - /Tutorials/LLMPretraining
  - /Tutorials/RLHF
---

## What changes when a model learns?

Trace three records.  A training example tells you which token came next.  A preference pair tells you which answer a reviewer preferred.  A usage record tells you how much work the model did.  Keep those distinctions when you judge a model for your project.

Run the Python examples in order in a practice folder.  The accounting examples write `response.json`, `trace.jsonl` and `practice_trace.jsonl`.  Keep your own logs separate.

## Predict the next token

A word vocabulary struggles with unfamiliar names.  A character vocabulary can spell them but needs many positions.  Byte-pair encoding starts with small units and repeatedly merges frequent neighbors.  Try the [hand calculation]({{ site.baseurl }}/Tutorials/AIByHand) with a familiar word and a technical term.  More pieces leave less room for retrieved text and the reply in a fixed context window.

In masked language modeling, BERT predicts hidden tokens from both sides.  In “The [MASK] sat on the mat”, the words after the blank provide clues.  In causal language modeling, hide the future and use the next token in the text as the target.  For “the cat sat”, the context “the cat” precedes “sat”.  Training assigns a penalty to the probability the model gave the actual next token.  Average these penalties across positions to get **cross-entropy loss**.

| Quantity | How to read it |
|---|---|
| Probability p of the actual token | Find its entry in the distribution over the vocabulary. |
| Loss at that position | Take the negative natural logarithm of p. A confident mistake costs more than a hesitant one. |
| Perplexity | Exponentiate the average loss. Lower values mean the model assigned the observed text higher probability. |

The next experiment uses characters.  Compare a uniform guess with one based on how often each character appears.  Predict which gives a space more probability.

<!-- run: id=cs357-tut-llmpretraining-1 viz=env -->
```python

# Character-level CLM cross-entropy loss, manual implementation

# This shows exactly what a language model's training objective computes

# No neural network needed: we use random "model probabilities" to illustrate

import math
import random

random.seed(42)

# -----------------------------------------------------------------------

# Step 1: Build a character-level vocabulary from a small corpus

# -----------------------------------------------------------------------
corpus = "the cat sat on the mat the cat napped"
chars = sorted(set(corpus))
vocab = {ch: i for i, ch in enumerate(chars)}
vocab_size = len(vocab)
id_to_char = {i: ch for ch, i in vocab.items()}

print(f"Corpus: '{corpus}'")
print(f"Vocabulary ({vocab_size} characters): {chars}\n")

# -----------------------------------------------------------------------

# Step 2: Tokenize the corpus into a sequence of integer token IDs

# -----------------------------------------------------------------------
tokens = [vocab[ch] for ch in corpus]
print(f"Token sequence (first 20): {tokens[:20]}")
print(f"Decoded: {''.join(id_to_char[t] for t in tokens[:20])}\n")

# -----------------------------------------------------------------------

# Step 3: Compute CLM cross-entropy loss manually

# For each position t, we need P(true_token | context).

# Instead of a real model, we simulate two "models":

#   - random_model: assigns uniform probability to all vocab entries

#   - better_model: assigns higher probability to more frequent tokens

# -----------------------------------------------------------------------

# Compute token frequencies for the "better model"
from collections import Counter
freq = Counter(tokens)
total = sum(freq.values())
better_probs = {tok: (freq[tok] / total) for tok in range(vocab_size)}

# Uniform probabilities for the random model
uniform_prob = 1.0 / vocab_size

def clm_loss(token_sequence, model_type="uniform"):
    """Compute average cross-entropy loss for a token sequence under CLM."""
    total_loss = 0.0
    n = 0
    for t in range(1, len(token_sequence)):  # start at t=1 (first "next token")
        true_token = token_sequence[t]
        if model_type == "uniform":
            p = uniform_prob
        elif model_type == "frequency":
            p = better_probs[true_token]
        else:
            raise ValueError("Unknown model type")
        # Cross-entropy for this position: -log(P(true_token))
        loss_t = -math.log(p + 1e-10)  # add small epsilon to avoid log(0)
        total_loss += loss_t
        n += 1
    avg_loss = total_loss / n
    perplexity = math.exp(avg_loss)
    return avg_loss, perplexity

loss_uniform, ppl_uniform = clm_loss(tokens, model_type="uniform")
loss_freq,    ppl_freq    = clm_loss(tokens, model_type="frequency")

print("=== CLM Cross-Entropy Loss Comparison ===\n")
print(f"Uniform model (random guessing among {vocab_size} chars):")
print(f"  Average loss: {loss_uniform:.4f}   Perplexity: {ppl_uniform:.2f}")
print()
print(f"Frequency model (always assigns P = token_frequency):")
print(f"  Average loss: {loss_freq:.4f}   Perplexity: {ppl_freq:.2f}")
print()
print(f"Theoretical minimum loss for uniform model: log({vocab_size}) = {math.log(vocab_size):.4f}")
print()

# -----------------------------------------------------------------------

# Step 4: Show a few positions in detail

# -----------------------------------------------------------------------
print("=== Per-position loss (first 10 positions, frequency model) ===\n")
print(f"{'t':>4}  {'Context (last 5 chars)':25}  {'True next':>10}  {'P(true)':>8}  {'-log P':>8}")
print("-" * 65)
context_len = 5
for t in range(1, min(11, len(tokens))):
    ctx_tokens = tokens[max(0, t - context_len):t]
    ctx_str = ''.join(id_to_char[tok] for tok in ctx_tokens)
    true_tok = tokens[t]
    true_char = id_to_char[true_tok]
    p = better_probs[true_tok]
    loss_t = -math.log(p + 1e-10)
    print(f"{t:>4}  {repr(ctx_str):25}  {repr(true_char):>10}  {p:>8.4f}  {loss_t:>8.4f}")

print()
print("=== STUDENT EXERCISES ===")
print("1. The frequency model does NOT use the context; it just uses global token frequency.")
print("   A real LM would use context. How would 'the' in 'on the' vs 'sat the' differ?")
print()
print("2. Modify the corpus string above and re-run. How does a repeated pattern")
print("   (e.g., 'the cat the cat the cat') change the perplexity?")
print()
print("3. Compute the perplexity of a PERFECT model that assigns P=1.0 to every")
print("   correct token. What is -log(1.0)? What is e^0? What does perfect perplexity look like?")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-llmpretraining-1) <!-- code-viz link -->
{% include pyrun.html %}

Look for a lower average loss from the frequency model.  Check a row with a rare character against a row with a common one.  The printed context lets you inspect the prediction, but the frequency model never consults it.  A trained network uses context and adjusts its weights to reduce loss.  Change the corpus as suggested in the cell.  What could a context-sensitive model learn that a frequency table misses?

## Teach a preference

In reinforcement learning an agent observes a state, takes an action and receives a reward.  Its **policy** guides the choice.  A Q-value estimates the future reward of taking an action in a state.  To update it, combine the immediate reward with the discounted best value in the next state.  Move the old estimate toward that target by a fraction set by the learning rate.  Exploitation takes the best known option.  Exploration tries another to learn what it offers.

A likely continuation can still be unhelpful.  In reinforcement learning from human feedback (RLHF), start with supervised examples of desired replies.  Ask people to compare two replies to the same prompt.  Keep the prompt, preferred reply and rejected reply together.

<!-- run: id=cs357-tut-rlhf-1 viz=env -->
```python

# Simulating RLHF preference data collection

# Run this cell to see preference data structure and naive reward scoring

import random

random.seed(42)

# Three prompts, each with two candidate responses (A and B)

# Imagine these were generated by two slightly different model versions
preference_pairs = [
    {
        "prompt": "Explain what a neural network is.",
        "response_A": "A neural network is a computational system loosely inspired by biological neurons. It consists of layers of interconnected nodes that transform input data through weighted sums and nonlinear activation functions, learning those weights from examples via backpropagation.",
        "response_B": "Neural networks are amazing! They basically think like a brain and can do anything. You just give them data and they learn. Super powerful stuff.",
    },
    {
        "prompt": "What should I do if my Python code raises a KeyError?",
        "response_A": "A KeyError means you tried to access a dictionary key that does not exist. Check your key spelling, use .get(key, default) to provide a fallback, or check membership with 'if key in my_dict' before accessing it.",
        "response_B": "Just wrap everything in a try/except block. That way errors won't crash your program.",
    },
    {
        "prompt": "Is reinforcement learning the same as supervised learning?",
        "response_A": "No. Supervised learning requires labeled examples of correct outputs. Reinforcement learning requires only a reward signal after taking actions; there is no labeled 'correct' answer, only feedback on what worked.",
        "response_B": "They are both machine learning, so yes, kind of the same. Both use data to train models.",
    },
]

# --- SIMULATE ANNOTATION ---

# In real RLHF, humans see both responses and choose the better one.

# Here we hardcode "ground truth" preferences to simulate a labeled dataset.

# 1 = A is better, 0 = B is better

ground_truth_preferred = [1, 1, 1]  # A is better in all three (inspect the text above!)

# Compute naive reward scores: count how many times each response was preferred
reward_scores = {}
for i, pair in enumerate(preference_pairs):
    preferred = "A" if ground_truth_preferred[i] == 1 else "B"
    rejected  = "B" if ground_truth_preferred[i] == 1 else "A"
    reward_scores[f"Pair {i+1} Response {preferred}"] = reward_scores.get(
        f"Pair {i+1} Response {preferred}", 0) + 1
    reward_scores[f"Pair {i+1} Response {rejected}"] = reward_scores.get(
        f"Pair {i+1} Response {rejected}", 0)

print("=== Preference Data Summary ===\n")
for i, pair in enumerate(preference_pairs):
    preferred_label = "A" if ground_truth_preferred[i] == 1 else "B"
    rejected_label  = "B" if ground_truth_preferred[i] == 1 else "A"
    print(f"Prompt {i+1}: {pair['prompt'][:60]}...")
    print(f"  Preferred: Response {preferred_label}")
    print(f"  Rejected:  Response {rejected_label}")
    print()

print("=== Naive Reward Scores (fraction of times preferred) ===\n")

# Compute win rate per response (out of 1 comparison each)
total = len(preference_pairs)
wins_A = sum(ground_truth_preferred)
wins_B = total - wins_A
print(f"  Response A total wins: {wins_A}/{total}  (naive reward score: {wins_A/total:.2f})")
print(f"  Response B total wins: {wins_B}/{total}  (naive reward score: {wins_B/total:.2f})")

print()
print("=== What a real reward model would do ===")
print("  A reward model (RM) is trained on thousands of these (prompt, chosen, rejected) triples.")
print("  It learns to assign a scalar score to any (prompt, response) pair.")
print("  PPO then updates the language model to generate responses the RM scores highly.")
print()

# --- STUDENT EXERCISE: change ground_truth_preferred to disagree with one pair ---
print("=== STUDENT EXERCISE ===")
print("Edit ground_truth_preferred to flip one judgment (e.g., [1, 0, 1])")
print("Then re-run. What does this mean for the training signal the reward model receives?")
print("Which response in pair 2 is actually better? Do you agree with the annotation?")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-rlhf-1) <!-- code-viz link -->
{% include pyrun.html %}

The initial labels favor A in all three pairs.  Inspect the second pair before changing its label.  Which quality did your judgment reward?  A win count describes these labels.  It cannot score a new response.

A reward model learns to score new prompt and response pairs.  Proximal Policy Optimization (PPO) nudges the policy toward higher scores.  A KL divergence penalty limits how far it moves from the reference distribution.  Watch for reward hacking, where a response earns a high score without meeting the user’s need.

Direct Preference Optimization (DPO) updates the model from pairs without a separate reward model and PPO loop.  Constitutional AI uses written principles to critique and revise replies and generate preferences.  Compare who chose the examples, who judged them and who wrote the principles.  Which decision would you audit first?

## Choose a model that fits

Training consumes compute to change weights.  Inference uses those weights each time you ask for a reply.  The Chinchilla study gives a training budget rule of thumb of roughly 20 training tokens per parameter.  An 8-billion-parameter model would have about 160 billion tokens at that ratio.  A smaller model trained longer can be attractive when you expect many calls.

Estimate storage by multiplying the parameter count by the bits per weight and dividing by eight.  Float32 uses 32 bits, float16 uses 16, int8 uses eight and int4 uses four.  Quantization saves memory at the risk of losing accuracy.  Compare a 13-billion-parameter model at each precision with a laptop’s 16 GB.  Check quality on the same tasks before choosing a smaller representation.

### Choose a precision

Start with the same seven billion weights in each row. Which representation leaves room on your machine? Use decimal GB for this comparison.

| Format | Weight storage | When to try it |
|---|---|---|
| Float32 | 28 GB | Use full precision as a reference when it fits. |
| Float16 | 14 GB | Try half the storage and compare the outputs with the reference. |
| Int8 | 7 GB | Try eight bits if the floating-point weights take too much memory. |
| Int4 | 3.5 GB | If memory is still tight, test whether four bits preserve the quality you need. |

These figures count weights alone. A model that just fits on paper may run out of memory during generation.

## Read one usage record

The server counts tokens.  In OpenCode open the sidebar with `ctrl+x b` to see context use.  A local price of $0.00 tells you about billing.  You still used electricity.  In an exported session, distinguish input, cache reads and output.  Add input and cache reads to reconstruct how much prompt the model saw.

In Ollama, use the final response.  With streaming, only the last chunk carries counts.  If you see only text, keep the usage fields from that chunk.  The following cell supplies a recorded one so you can work offline.

```python
import json

# A recorded Ollama /api/chat response, trimmed to the usage fields.  Every duration is in nanoseconds.
# Writing it to a file stands in for the `curl ... > response.json` you would run on your own machine.
RECORDED = """{"model": "hermes-3", "done": true, "done_reason": "stop",
 "total_duration": 2773000000, "load_duration": 12000000,
 "prompt_eval_count": 412, "prompt_eval_duration": 610000000,
 "eval_count": 41, "eval_duration": 2100000000}"""
with open("response.json", "w") as f:
    f.write(RECORDED)

with open("response.json") as f:
    resp = json.load(f)

NS = 1e9
in_tok = resp["prompt_eval_count"]       # input (prompt) tokens
out_tok = resp["eval_count"]             # output (completion) tokens
read_s = resp["prompt_eval_duration"] / NS
write_s = resp["eval_duration"] / NS
total_s = resp["total_duration"] / NS

print(f"read  {in_tok:>4} input tokens  in {read_s:.2f} s  ({in_tok / read_s:.0f} tokens/s)")
print(f"wrote {out_tok:>4} output tokens in {write_s:.2f} s  ({out_tok / write_s:.1f} tokens/s)")
print(f"total {total_s:.2f} s, and writing was {write_s / total_s:.0%} of it")

# The trace line, built from measured numbers rather than estimates
measured = "prompt_eval_count" in resp and "eval_count" in resp
line = {"run_id": "t-77b0", "task": "T1", "agent": "planner", "model": resp["model"],
        "prompt_tokens": in_tok, "completion_tokens": out_tok,
        "latency_ms": int(total_s * 1000), "finish_reason": resp["done_reason"],
        "measured": measured}
with open("trace.jsonl", "a") as f:
    f.write(json.dumps(line) + "\n")
print(json.dumps(line))
```

Check for 412 input tokens and 41 output tokens.  The total time is 2.773 seconds.  If your spreadsheet gives billions of seconds, divide the durations by one billion.  Reading and generating have separate durations.  Account for loading before comparing their sum with total elapsed time.

### Count a complete run

Give every call a row.  Keep run ID, task, agent, model, input, output, elapsed time and whether the counts were measured.  Include retries and calls that repeat history.  Group by run ID before comparing tasks.

<!-- run: id=cs357-tut-tokensenergycost-1 viz=env -->
```python
import json
from collections import defaultdict

# Practice trace: one run, two tasks, two agents.  The planner rows are Model 4's two
# plan steps from the Observability session; the critic rows are made up for practice.
TRACE = """\
{"run_id": "t-77b0", "task": "T1", "agent": "planner", "model": "hermes-3", "prompt_tokens": 412, "completion_tokens": 41, "latency_ms": 2773, "measured": true}
{"run_id": "t-77b0", "task": "T1", "agent": "critic", "model": "hermes-3", "prompt_tokens": 980, "completion_tokens": 60, "latency_ms": 1900, "measured": true}
{"run_id": "t-77b0", "task": "T2", "agent": "planner", "model": "hermes-3", "prompt_tokens": 3690, "completion_tokens": 512, "latency_ms": 8422, "measured": true}
{"run_id": "t-77b0", "task": "T2", "agent": "critic", "model": "hermes-3", "prompt_tokens": 4310, "completion_tokens": 88, "latency_ms": 4600, "measured": true}
"""
with open("practice_trace.jsonl", "w") as f:
    f.write(TRACE)

with open("practice_trace.jsonl") as f:
    rows = [json.loads(line) for line in f if line.strip()]

unmeasured = [r for r in rows if not r.get("measured")]
if unmeasured:
    print(f"WARNING: {len(unmeasured)} rows are estimates, not measurements")

def total_by(key):
    sums = defaultdict(lambda: {"calls": 0, "in": 0, "out": 0, "s": 0.0})
    for r in rows:
        t = sums[r[key]]
        t["calls"] += 1
        t["in"] += r["prompt_tokens"]
        t["out"] += r["completion_tokens"]
        t["s"] += r["latency_ms"] / 1000
    return sums

for key in ["run_id", "task", "agent"]:
    print(f"\nper {key}")
    print(f"{key:<8} {'calls':>5} {'input':>7} {'output':>7} {'seconds':>8}")
    for name, t in total_by(key).items():
        print(f"{name:<8} {t['calls']:>5} {t['in']:>7} {t['out']:>7} {t['s']:>8.1f}")

tasks = total_by("task")
avg_in = sum(t["in"] for t in tasks.values()) / len(tasks)
avg_out = sum(t["out"] for t in tasks.values()) / len(tasks)
print(f"\naverage per task: {avg_in:.0f} input, {avg_out:.0f} output tokens")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-tokensenergycost-1) <!-- code-viz link -->

For `t-77b0` look for 9,392 input tokens, 701 output tokens and 17.695 seconds.  If you counted only the final reply, check which agents share the run ID.

**Spreadsheet route.** Copy the usage fields into columns, one row per call.  Filter to the run ID, sum each token column separately and convert milliseconds to seconds by dividing by 1,000.  Check your totals against the practice run.  Keep the assumptions in a separate tab so you can change a rate without editing the observations.

## Estimate energy, carbon and cost

| Estimate | Calculation | Evidence to save |
|---|---|---|
| Machine energy in kWh | Watts × seconds ÷ 3,600 ÷ 1,000 | How you measured power and which interval you timed |
| Carbon from energy | kWh × grams of CO2e per kWh | Region, grid rate and source |
| Carbon from tokens | Input count × input rate plus output count × output rate | Profile and units for each rate |
| Hosted price | Multiply each token count by its own price per million, add and divide by a million. | Model, price page and date |
| Local electricity | kWh × price per kWh | Your electricity rate |

<!-- run: id=cs357-tut-tokensenergycost-2 viz=env -->
```python
# Run t-77b0, totaled in the previous cell
input_tokens = 9392
output_tokens = 701
generation_seconds = 17.695

# ---- Parameters: every assumption has a name, a unit, and a source.  Replace them. ----
LB_TO_G = 453.592
P = {
    # MEASURE: no source in the course gives your machine's draw.  Use a plug-in meter,
    # nvidia-smi, or powermetrics on a Mac, and write down which.
    "machine_watts": None,
    # SOURCE: EPA eGRID2023 U.S. total output rate, 770.9 lb CO2e/MWh, as cited in Part VII
    # of the Cost of Inference session.  Replace with your region (epa.gov/egrid/power-profiler).
    "grid_g_per_kwh": 770.9 * LB_TO_G / 1000,
    # SOURCE: energy-profiles.json, offline profile (0.0005 g per local query midpoint).
    "g_per_input_token": 5.3e-7,
    "g_per_output_token": 1.6e-6,
    # LOOK UP: a comparable hosted model's published price, in dollars per million tokens.
    # Write down the model, the page, and the date you read it.
    "price_in_per_million": None,
    "price_out_per_million": None,
    # LOOK UP: the rate on your electricity bill, in dollars per kWh.
    "dollars_per_kwh": None,
}

missing = [name for name, value in P.items() if value is None]

def need(*names):
    """True only when every named parameter has a value."""
    return all(P[n] is not None for n in names)

kwh = None
if need("machine_watts"):
    kwh = P["machine_watts"] * generation_seconds / 3600 / 1000
    print(f"Energy: {kwh * 1000:.3f} Wh")
    print(f"Carbon from measured time: {kwh * P['grid_g_per_kwh']:.4f} g CO2e")

carbon_tokens = input_tokens * P["g_per_input_token"] + output_tokens * P["g_per_output_token"]
print(f"Carbon from per-token rates: {carbon_tokens:.4f} g CO2e")

if need("price_in_per_million", "price_out_per_million"):
    hosted = (input_tokens / 1e6) * P["price_in_per_million"] + (output_tokens / 1e6) * P["price_out_per_million"]
    print(f"Hosted price avoided: ${hosted:.4f}")
if kwh is not None and need("dollars_per_kwh"):
    print(f"Electricity: ${kwh * P['dollars_per_kwh']:.6f}")

print(f"grid intensity in use: {P['grid_g_per_kwh']:.1f} g CO2e per kWh")
print("still to fill and source:", ", ".join(missing) if missing else "nothing")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-tokensenergycost-2) <!-- code-viz link -->

The first run reports token-based carbon and lists missing assumptions.  Leave unknowns blank until you have evidence.  Replacing them with zero would claim the run was free.  Use your meter reading and regional grid figure to compare the two carbon estimates.  Report both methods separately.  Adding them counts the same work twice.

### Check the scale before reporting

For 3,000 queries a day over 30 days, a rate of 0.24 Wh per query gives 21.6 kWh.  At 3 Wh it gives 270 kWh.  These published estimates cover different systems and assumptions.  A training total such as the 1,287 MWh Patterson and colleagues reported for GPT-3 covers a different activity again.  Industry electricity and cooling-water totals cannot tell you the impact of your particular request.  Ask whether a figure includes cooling, the electricity supply, hardware production or only the machine during inference.

### What each estimate gets wrong

- **Training and use.** A training total misses every later reply. A per-prompt estimate misses how often people call the service. Long inputs and reasoning can also change the cost of a call.
- **Energy.** Counting active chips leaves out idle capacity, cooling and power loss. Google reported 0.10 Wh for a narrow count and 0.24 Wh for a broader one. Check the boundary before comparing services.
- **Water.** Counting water at the data center leaves out water used to produce electricity. Li et al. estimated that a bottle could cover 10.5 to 70.4 requests depending on location.
- **Carbon.** The same electricity use can produce different emissions on different grids. A market-based figure of zero can reflect renewable purchases. The equipment still draws power, and manufacturing it also produces emissions.

Label a provider’s estimate as such. When you cannot find reliable life-cycle data for the hardware, say what you left out.

## What to save for Area 1

Start measuring in Sprint 1.  A report assembled at the end from a single run cannot score above beginning.  In the [Responsible AI Report]({{ site.baseurl }}/Projects/FinalProject#the-responsible-ai-report-required-in-every-direction), include the token table above for every evaluation run.  Total by run, task and agent.  Give averages per task.  Include energy, carbon and cost estimates with every assumption and source.  An order-of-magnitude estimate is acceptable.

Compare one alternative, such as fewer agents or shorter context.  Does the quality difference justify the cost?  In each report area, name a change you made or deliberately declined because of the measurements.

- **A.** Compare the monolith and the team on the same frozen 10-task evaluation set.
- **B.** Count your own research tools and probes.  Exclude the audited system.
- **C.** Measure the published examples and property-test inputs or your contributed feature.  Publish counts in the README or the known limitations in GOVERNANCE.md.

## Reflection Prompt

The practice exercises and reflections here are optional.  You do not submit them for a grade.

### Energy and cost

**Personal level:** In your notebook: before this tutorial, how much did you think one evening of agent work cost in energy?  What number would you now put in its place, and which assumption are you least sure of?

**Technical level:** Your estimate has two carbon figures that may disagree.  Which one would you defend to an auditor, and what one measurement would change your mind?

**Societal level:** A local model has no invoice, so its cost is easy to leave out of a report.  Who pays the cost of a run that no one bills for, and who should be told about it?

### Pretraining

**Personal:** Think about a text you have written in a language other than English, or a domain with unusual vocabulary (chemistry, legal language, music notation, code).  Based on what you now know about BPE and vocabulary building from web text, predict how a standard English-trained LLM would likely tokenize a sentence from that domain.  Would the tokenization be efficient (few tokens per word) or inefficient (many tokens per word)?  What does this predict about that LLM's performance on tasks in that domain?

**Technical:** The cross-entropy loss function treats every token position equally: predicting "the" correctly at position 47 earns the same reward as predicting a rare technical term correctly at position 48.  Some researchers argue that LLMs should be trained with higher loss weights on informative tokens (named entities, numbers, domain terms) and lower weights on common function words.  In your notebook: design a simple re-weighting scheme: how would you decide which tokens are "more important," and what training challenges would your scheme introduce?

**Societal:** The Chinchilla scaling laws imply that models trained on more data are more capable.  Most of that data comes from the internet: disproportionately English, disproportionately from wealthy countries, and disproportionately from text-producing activities (social media, news, academia) rather than from oral traditions, local languages, or under-resourced communities.  Who benefits most from the capabilities unlocked by Chinchilla-scale training, and who is most likely to receive worse model performance due to being underrepresented in the training corpus?  What would a training data collection strategy that took equity seriously look like?

### Learning from feedback

**Personal:** Think about a time a person (a tutor, a mentor, a parent) gave you feedback that felt harsh in the moment but was actually helpful in hindsight.  Then think of a time feedback was technically positive (encouraging, agreeable) but ultimately unhelpful or misleading.  Which of these failure modes, reward hacking (optimizing for approval rather than accuracy) or specification gaming (satisfying the letter of a rule but not the spirit), best describes the unhelpful feedback you received?  What would a "better reward function" for that human relationship have looked like?

**Technical:** RLHF encodes values through annotator choices; Constitutional AI encodes them through written principles.  Both reflect the values of whoever designs the system.  In your notebook: identify one value you personally hold that you think would be hard to encode in either approach, and explain specifically why (too contextual? too culturally specific? depends on information the model cannot access? requires long-term reasoning the annotation process cannot capture?).

**Societal:** Constitutional AI's principles are written by teams at AI companies, currently Anthropic, primarily.  These principles affect billions of people who had no input into the document.  Is this fundamentally different from values encoded in laws, professional codes of ethics, or platform content policies?  Who should have standing to participate in writing a model's constitution, and what process (democratic vote, expert committee, multistakeholder negotiation, or regulatory approval) would make that participation legitimate?

## Further Reading

1. Patterson et al., "Carbon Emissions and Large Neural Network Training," arXiv:2104.10350 (2021). 2. Luccioni, Viguier, Ligozat, "Estimating the Carbon Footprint of BLOOM, a 176B Parameter Language Model," arXiv:2211.02001 (2022). 3. Li, Yang, Islam, Ren, "Making AI Less 'Thirsty'," arXiv:2304.03271 (2023, v5 2025), *Communications of the ACM*. 4. Meta, Llama 3.1 model card, Hugging Face (2024). 5. Mistral AI, "Our contribution to a global environmental standard for AI" (July 2025). 6. Google, "Measuring the environmental impact of AI inference," Google Cloud Blog (August 21, 2025). 7. Sam Altman, "The Gentle Singularity" (June 2025). 8. Epoch AI, "How much energy does ChatGPT use?" (February 2025). 9. Shehabi et al., *2024 United States Data Center Energy Usage Report*, LBNL-2001637 (December 2024). 10. International Energy Agency, *Energy and AI* (April 2025). 11. U.S. Energy Information Administration, average monthly residential electricity consumption, 2023 (861 kWh). 12. Strubell, Ganesh, McCallum, ACL 2019, already cited in the course deck. The course deck states GPT-3 training at "roughly 500 tonnes"; the source table (Patterson et al., Table 4) gives 552.1 tCO2e, so say 552 in class.

- This course: [Agent Observability and Tracing]({{ site.baseurl }}/Tutorials/MultiAgentMeasurement#token-accounting-counting-what-every-call-spends), especially its [token accounting section]({{ site.baseurl }}/Tutorials/MultiAgentMeasurement#token-accounting-counting-what-every-call-spends), with `token_usage.py`, the `metered` decorator, and the `opencode export` script.
- This course: [Agents That Talk, Observability, and Handoff Protocols](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-observability.md), whose Extension "Counting Tokens, the Number Under Every Cost" is where the recorded response comes from.
- This course: [Training Data, Bias, IP, Privacy, Governance, and the Cost of Inference](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-biasdata.md), Part VII, for the method and the orders of magnitude behind it.
- This course: [The Responsible AI Report](https://www.billmongan.com/Ursinus-CS357/Projects/FinalProject#the-responsible-ai-report-required-in-every-direction) on the Final Project page, and the Responsible AI measurement plan on the [Final Project Proposal](https://www.billmongan.com/Ursinus-CS357/Projects/FinalProjectProposal) page.
- This course: [Memory and the Small Context Window Principle](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext), for why input tokens grow as an agent resends its history.
- This course: the deliberation harness's [`energy-profiles.json`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/deliberation-harness/config/energy-profiles.json) and [`token_meter.py`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/deliberation-harness/tools/token_meter.py).
- Ollama API, usage fields: https://docs.ollama.com/api/usage
- opencode CLI reference, including `stats`, `export`, and `session list`: https://opencode.ai/docs/cli/
- Patterson, D. et al. "Carbon Emissions and Large Neural Network Training."  *arXiv* 2104.10350 (2021).
- Strubell, E., Ganesh, A., and McCallum, A. "Energy and Policy Considerations for Deep Learning in NLP." *ACL* (2019).
- Sennrich, Haddow, and Birch.  "Neural Machine Translation of Rare Words with Subword Units."  *ACL* (2016).  The original BPE tokenization paper.
- Hoffmann et al. "Training Compute-Optimal Large Language Models."  DeepMind (2022).  The Chinchilla scaling laws paper.
- Dettmers et al. "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale."  *NeurIPS* (2022).  The foundational int8 quantization paper for LLMs.
- Radford et al. "Language Models are Unsupervised Multitask Learners."  OpenAI (2019).  The GPT-2 paper, which clearly describes the CLM pre-training objective.
- Devlin et al. "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding."  *NAACL* (2019).  The MLM pre-training paper.
- Christiano et al. "Deep Reinforcement Learning from Human Preferences."  *NeurIPS* (2017).  The foundational RLHF paper.
- Bai et al. "Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback."  Anthropic (2022).
- Bai et al. "Constitutional AI: Harmlessness from AI Feedback."  Anthropic (2022).
- Rafailov et al. "Direct Preference Optimization: Your Language Model is Secretly a Reward Model."  *NeurIPS* (2023).  The DPO paper.
- Sutton and Barto.  *Reinforcement Learning: An Introduction* (2nd ed., 2018).  Chapters 1-6 cover MDP, Q-learning, and the exploration-exploitation tradeoff.
