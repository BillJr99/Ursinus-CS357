---
layout: textbook
permalink: /Tutorials/LLMServing
redirect_from:
  - /Tutorials/RESTLLMAPI
  - /Tutorials/AgenticOpenWebUI
title: 'CS357: Foundations of Artificial Intelligence - Serving and Calling Models: Latency, Cost, and the HTTP API'
info:
  coursenum: CS357
  purpose: "To serve a model well (time to first response, cost, throughput) and to call any OpenAI-compatible endpoint over HTTP, including tool calls and structured output."
  eyebrow: "Tutorial"
  numbering: false
tags:
- serving
- latency
- api
- rest
- http
---

## About This Tutorial

Once a model is running, three things fight each other: how fast the first response arrives, what each request costs, and how many requests you can serve at once.  This tutorial covers that trade-off and then the protocol every provider-agnostic AI library uses under the hood: talking to a model over HTTP.
{: .tb-lede}

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|------|--------------------------|--------------------------|
| **TTFT (time to first token)** | Time from the request until the first output token; the blank screen a user waits through | A streaming chat with TTFT under 500 ms feels interactive |
| **TPOT (time per output token)** | Average time between tokens once generation starts; the pace of the text | At 40 ms/token the text appears faster than a person reads |
| **Prefill phase** | The model reads all input tokens in one parallel pass; its wall-clock time scales with prompt length | A 2,000-token prompt prefills about 4x slower than a 500-token one |
| **Decode phase** | Tokens are generated one at a time, each fed back as the next input | Generating 200 tokens is 200 sequential forward passes |
| **KV cache** | The stored key and value tensors for previous tokens, so they are not recomputed | Without it, token 200 would re-read the previous 199 tokens |
| **Continuous batching** | New requests join a running batch as soon as a slot opens | A finished request frees its slot immediately |
| **Static batching** | A fixed group runs to completion before the next group starts | A 1-token request waits for the slowest request in its batch |
| **Throughput** | Total tokens per second across all requests | Eight concurrent requests can beat one request's rate |
| **PagedAttention** | The KV cache stored in small blocks that can live anywhere in GPU memory, like virtual memory | A request reserves blocks instead of one long contiguous buffer |
| **OpenAI-compatible** | A server that accepts the `/v1/chat/completions` request shape, whatever model it runs | Ollama, LiteLLM, vLLM, and LocalAI all accept the same body |
| **Tool call** | Structured JSON the model returns instead of prose when it wants a function run | `{"tool_calls": [{"function": {"name": "get_weather", "arguments": "{...}"}}]}` |
{: .tb-full}

---

## Part I: Latency, and What Users Feel

Not all latency is equal.  A streaming chat user notices the wait for the first word far more than the pace after it.  An overnight batch job does not care about TTFT at all; it cares about throughput and total completion time.

| Use case | Primary metric | Why | Acceptable target |
|---|---|---|---|
| Streaming chat | TTFT | A blank screen reads as broken | TTFT under 500 ms |
| Code autocomplete | TTFT and TPOT | The suggestion must arrive before the developer moves on | Under 200 ms end to end |
| Overnight batch | Throughput | No human is watching | TTFT irrelevant |
| Voice assistant | TTFT (strict) | Speech cannot start until the first sentence | Under 300 ms to first sentence |
| Document Q&A (RAG) | TTFT and total | Retrieval already adds latency | Under 1 s to first token, under 5 s total |
{: .tb-full}

**Prefill dominates TTFT.**  During prefill the model reads every input token in one parallel pass, so its wall-clock time is proportional to prompt length.  During decode, each token is fast but sequential.  To improve TTFT, shorten prompts or use a smaller model; to improve TPOT, use faster hardware or quantize further.  The levers are mostly independent, so measure both separately.

## Part II: KV Cache and Batching

During decode, attention needs the key and value tensors for every previous token.  Without a cache, generating token *t* would recompute them for tokens 1 through *t*-1, so a 200-token response would process 1 + 2 + ... + 200 token positions instead of 200.  The **KV cache** stores them after prefill and appends one token's tensors per step.  The cost: the cache grows with context length, layers, and head dimension, and that memory is unavailable for weights or other requests.  Batch size and context length are therefore in tension.

**Static batching** runs a fixed group together.  A 10-token response and a 500-token response in the same batch finish together, so the short request's slot idles.  **Continuous batching** treats each forward pass as a scheduling opportunity: as soon as one request finishes, the next waiting request takes its slot.  The simulation below models both and shows the throughput difference.

<!-- run: id=cs357-tut-llmserving-1 viz=env -->
```python
import math
import random

# --------------------------------------------------------------

# Simulation parameters, adjust these to model your hardware

# --------------------------------------------------------------

# Empirical estimates for a mid-range GPU (e.g., RTX 3090) with a ~7B model at 4-bit
PREFILL_MS_PER_TOKEN = 0.25    # ms per input token during prefill (parallel, fast)
DECODE_MS_PER_TOKEN  = 12.0    # ms per output token during decode (sequential, slower)

# Batching reduces effective per-token decode time because the GPU is better utilized:
BATCH_SPEEDUP = {1: 1.0, 4: 0.45, 8: 0.28}  # multiplier on DECODE_MS_PER_TOKEN

random.seed(42)

# Generate a realistic queue of 32 requests with varied prompt/response lengths
requests = []
for i in range(32):
    prompt_tokens  = random.randint(50, 800)   # short chat to long RAG prompt
    output_tokens  = random.randint(30, 300)   # brief answer to detailed response
    requests.append({"id": i, "prompt": prompt_tokens, "output": output_tokens})

total_output_tokens = sum(r["output"] for r in requests)

# --------------------------------------------------------------

# Static batching: process requests in fixed-size batches.

# Each batch runs until the *slowest* request finishes.

# --------------------------------------------------------------
def static_batching(requests, batch_size, decode_speedup):
    total_ms = 0.0
    for batch_start in range(0, len(requests), batch_size):
        batch = requests[batch_start : batch_start + batch_size]
        # Prefill: the batch's slowest (longest) prompt sets the wall-clock prefill time
        max_prefill_tokens = max(r["prompt"] for r in batch)
        prefill_ms = max_prefill_tokens * PREFILL_MS_PER_TOKEN
        # Decode: the batch runs until the longest output finishes
        max_output_tokens = max(r["output"] for r in batch)
        decode_ms = max_output_tokens * DECODE_MS_PER_TOKEN * decode_speedup
        total_ms += prefill_ms + decode_ms
    return total_ms

# --------------------------------------------------------------

# Continuous batching: model each forward pass as a scheduling

# event. Finished requests free their slot immediately.

# This is a simplified token-step simulation.

# --------------------------------------------------------------
def continuous_batching(requests, batch_size, decode_speedup):
    queue = list(requests)          # waiting to start
    active = []                     # currently in a batch slot
    completed_tokens = {}           # tokens generated so far per request id
    total_ms = 0.0

    # Seed initial batch
    while len(active) < batch_size and queue:
        r = queue.pop(0)
        # Prefill this request immediately
        total_ms += r["prompt"] * PREFILL_MS_PER_TOKEN
        completed_tokens[r["id"]] = 0
        active.append(r)

    # Simulate token-by-token decode steps
    while active:
        step_ms = DECODE_MS_PER_TOKEN * decode_speedup
        total_ms += step_ms
        finished = []
        for r in active:
            completed_tokens[r["id"]] += 1
            if completed_tokens[r["id"]] >= r["output"]:
                finished.append(r)
        for r in finished:
            active.remove(r)
            # Immediately slot in next waiting request (continuous batching)
            if queue:
                new_r = queue.pop(0)
                total_ms += new_r["prompt"] * PREFILL_MS_PER_TOKEN
                completed_tokens[new_r["id"]] = 0
                active.append(new_r)

    return total_ms

# --------------------------------------------------------------

# Run and report

# --------------------------------------------------------------
print(f"{'Strategy':<25} {'Batch':>5} {'Time (s)':>10} {'Throughput (tok/s)':>20}")
print("-" * 65)

for bs in [1, 4, 8]:
    speedup = BATCH_SPEEDUP[bs]

    static_ms = static_batching(requests, bs, speedup)
    static_tps = total_output_tokens / (static_ms / 1000.0)
    print(f"{'Static batching':<25} {bs:>5} {static_ms/1000:>10.2f} {static_tps:>20.1f}")

    cont_ms = continuous_batching(requests, bs, speedup)
    cont_tps = total_output_tokens / (cont_ms / 1000.0)
    print(f"{'Continuous batching':<25} {bs:>5} {cont_ms/1000:>10.2f} {cont_tps:>20.1f}")

print()
print(f"Total output tokens across all 32 requests: {total_output_tokens}")
print()
print("Observation: Larger batch sizes improve throughput but do NOT")
print("directly improve any individual request's TTFT or TPOT.")
```

> Throughput is not latency.  A larger batch raises total tokens per second but does not make any one request start sooner.
{: .tb-pitfall data-title="Common Misconception"}

**PagedAttention and friends.**  A naive server reserves one long contiguous buffer per request, so a request that reserves 2,048 tokens but uses 500 strands the rest.  PagedAttention stores the cache in fixed-size blocks mapped through a block table, allocating only as the sequence grows.  Prefix caching goes further: ten requests that share a 400-token system prompt compute that prefix once and point to it, instead of ten times.

## Part III: Cost

Local inference trades hardware and electricity for per-token price; an API trades money for no hardware and no maintenance.  The decision is usually about volume: a high-volume application often becomes cheaper on leased GPUs within weeks, while a low-volume one stays cheaper on an API.  Routing is the middle path: send easy requests to a small local model and hard ones to a large one, and keep the expensive model for the cases that need it.

---

## Part IV: Calling a Model Over HTTP

Every local inference server (Ollama, vLLM, llama.cpp) exposes the same two ideas: a `GET` to list models and a `POST` to generate.

| Endpoint | Method | Purpose |
|---|---|---|
| `/v1/models` | GET | List loaded models |
| `/v1/chat/completions` | POST | Send a conversation, get a reply |
{: .tb-full}

Ollama also serves a **native API** on `/api/...` with Ollama-specific field names, and an **OpenAI-compatible API** on `/v1/...`.  The request fields are mostly the same; the reply shape is not:

| | Native `/api/chat` | OpenAI-compatible `/v1/chat/completions` |
|---|---|---|
| Reply text path | `message.content` | `choices[0].message.content` |
| Streams by default | Yes | No |
{: .tb-full}

Code that reads `response["message"]["content"]` fails against the OpenAI-compatible endpoint, which wraps the reply in a `choices` array.  That is the source of most "empty response" bugs.  The OpenAI Python SDK is only a wrapper around this HTTP: it takes a `base_url`, so pointing it at `http://localhost:11434/v1` with any `api_key` (the server ignores it) is enough.

### The Request, Field by Field

The `messages` array is an ordered list of turns, each with a `role` (`system`, `user`, or `assistant`) and `content`.  The model reads the whole array before replying.

| Field | Required | Effect |
|---|---|---|
| `model` | yes | Which loaded model handles the request |
| `messages` | yes | The full conversation history |
| `temperature` | no (default 1.0) | Randomness: 0.0 deterministic, 2.0 very random |
| `max_tokens` | no | Hard cap on reply length |
| `stream` | no | Server-sent events instead of one JSON body |
| `tools` | no | Function definitions the model may invoke |
| `tool_choice` | no | `auto`, or force a named function |
| `format` | no | A JSON schema that constrains the output (Ollama) |
{: .tb-full}

### Tool Calling

The model does not run anything.  It returns a `tool_calls` array with a function name and a JSON argument string; your program runs the function and sends the result back as a message with `role: "tool"` and the matching `tool_call_id`.  The loop repeats until the model returns plain text.  The `tool_call_id` matters when the model asks for two calls at once: it matches each result to the call that produced it.

<!-- run: id=cs357-tut-restllmapi-practice-viz viz=env -->
```python
answer = {"choices": [{"message": {"role": "assistant", "content": "A sample reply."}}]}
message = answer["choices"][0]["message"]
print(message["role"])
print(message["content"])
```

**Structured output.**  Ollama's `format` parameter takes a JSON schema and *enforces* it, so the reply parses or the call fails.  A prompt that asks for JSON only *encourages* it.  The Local Agent lab's `PARSE_FAIL` row is the difference between the two.

### Provider Portability

LiteLLM accepts an OpenAI-format request and translates it for 100+ providers, so the same code can target Ollama, a cloud API, or a self-hosted vLLM cluster by changing `base_url` and `model`.  The portability has limits: model names, context windows, and optional fields such as `logprobs`, `response_format`, and streaming tool calls are implemented inconsistently.  Test a new provider with the features your agent actually uses.

### Templates, Consensus, and Chaining

A real system rarely hand-writes `content`; it fills a template.  `"Context:\n{context}\n\nQuestion: {question}".format(...)` is the single mechanism behind memory (a `{history}` blank), RAG (a `{context}` blank), and few-shot prompting (an `{examples}` blank).  Three moves build on it:

- **Consensus (self-consistency).**  Sample the same filled template several times at nonzero temperature and take a majority vote for a discrete answer, or pass the candidates to an aggregator prompt for open text.  The disagreement rate is a rough sign of how sure the model is; a model can also agree with itself and be wrong.
- **Chaining.**  Feed one prompt's structured JSON output into the next prompt's blanks, so a program can branch on fields the first stage emitted.
- **Injection caution.**  User text can carry instructions of its own, so keep it in its own entry of the `messages` array, where the roles stay distinct.  Never paste it into the template *before* you call `.format()`: a stray `{` or `}` then raises an error or reads another field.

> Templating is stateless.  The injected text lives only in this one request; if the model must still "know" it next turn, you fill the blank again.
{: .tb-pitfall data-title="Common Misconception"}

## Part V: OpenWebUI as an Agent Frontend

OpenWebUI is usually a chat window, but it is also a server that registers tools, holds uploaded knowledge, manages models, and exposes an OpenAI-compatible API your Python can drive.  The Local Agent lab's no-code path configures a persona as a custom Model with two Tools and a second JSON-forcing Model, then audits a five-query evaluation from exported transcripts.

That API also supports a small multi-agent workflow.  Your Python makes one call as a **planner** (split the goal into steps), one call per step as a **worker**, and one call as a **critic** (judge the results against the goal).  Each call gets its own system prompt, your program stores the results in between, and a "revise" verdict sends the work back to the worker.

<!-- run: id=cs357-tut-agenticopenwebui-practice-viz viz=env -->
```python
def current_unit():
    return "tool schemas"

tool = {"name": "current_unit", "arguments": {}}
if tool["name"] == "current_unit":
    result = current_unit()
    print({"role": "tool", "content": result})
```

## Optional: The No-Code Route, Microsoft Power Automate

Most organizations also connect services without code.  In **Power Automate** (Zapier, Make, and IFTTT are close cousins) you build a **flow** from ready-made **connectors**:

- **Trigger:** the event that starts the flow, such as a new email or a submitted form.  A trigger responds only to the event its connector watches.
- **Connector actions:** the steps that follow, such as creating a calendar event.  You sign in once with OAuth 2.0 and the platform stores the token, so the flow holds no password or key.
- **HTTP action** *(premium)*: a call to any REST endpoint, including `/v1/chat/completions` with the request body from Part IV.

To build one, sign in at **make.powerautomate.com**, choose **Create -> Automated cloud flow**, pick a trigger, add an action, and map the trigger's fields into it with the **dynamic content** picker.  Test it before you turn it on.  Compared with your own server or an MCP server, you trade control for speed.

## Practice

1.  A voice assistant has TTFT of 800 ms and TPOT of 30 ms/token.  Which metric should it optimize first, and what would you change?  What about an overnight batch summarizer?
2.  A 4,000-token RAG prompt prefills in about 800 ms on your GPU.  Estimate the prefill for a 500-token chat turn, and the total latency for a 150-token reply at 25 ms/token.
3.  Trace the `messages` list for one tool call: how many elements enter the second request, and what are their roles?  Why does the tool result need a `tool_call_id`?
4.  A provider returns a non-standard response with no `choices` key.  Write the defensive read that logs the raw body instead of raising a bare `KeyError`.

## Reflection

*Personal:* Have you ever waited on a model and wondered whether it was thinking or stuck?  Which of TTFT and TPOT were you feeling?

*Technical:* A batch can be made faster without making any single request faster.  When is that the right trade, and when is it not?

*Societal:* If capable models can run on a laptop, what does that change about who can build AI products and who can afford to?

## Where This Goes Next

You can run, choose, and call a model.  The next tutorials put several agents together and measure whether the assembly works.

## Further Reading

- vLLM project and the PagedAttention paper, arXiv:2309.06180.  Block-managed KV cache.
- Holtzman et al. "The Curious Case of Neural Text Degeneration." arXiv:1904.09751 (2019).  Nucleus sampling.
- Wang et al. "Self-Consistency Improves Chain of Thought Reasoning." arXiv:2203.11171 (2022).
- OpenAI. "OpenAI API reference."  The `/v1/chat/completions` request and response shape.
- Ollama API documentation: https://github.com/ollama/ollama/blob/main/docs/api.md
