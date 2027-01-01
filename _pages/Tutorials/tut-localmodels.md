---
layout: textbook
permalink: /Tutorials/LocalModels
redirect_from:
  - /Tutorials/Hardware
title: 'CS357: Foundations of Artificial Intelligence - Running Models Locally: Families, Quantization, and Hardware'
info:
  coursenum: CS357
  purpose: "To choose a local model you can actually run: the major open-weight families, what quantization does to size and quality, and the hardware that fits each one."
  eyebrow: "Tutorial"
  numbering: false
tags:
- local-ai
- models
- hardware
- quantization
- ollama
---

## About This Tutorial

Useful AI no longer requires an API call.  A modern laptop can run a capable model offline, and a mid-range workstation can run models that outperform GPT-3.  This tutorial maps **why you would run locally, the major model families, quantization as the hardware equalizer, and how to match a model to your hardware and your task**.
{: .tb-lede}

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|---|---|---|
| Open-weight model | A model whose trained weights are publicly downloadable; anyone can run it without paying per call.  "Open-weight" does not mean open-source; licenses vary. | Llama 3.1 8B, Mistral 7B, and Phi-4 are all open-weight models available through Ollama. |
| Quantization | Storing each weight with fewer bits (4 instead of 32), shrinking the model at a small cost in quality. | A 7B model at full precision needs 28 GB; the same model at Q4 fits in 4 GB. |
| GGUF | The file format llama.cpp and Ollama use to store quantized weights and their metadata in one file. | `ollama pull llama3.2:3b` downloads a GGUF file. |
| Ollama | A free tool (install from https://ollama.com) that downloads, runs, and serves local models through a CLI and a REST API compatible with the OpenAI format. | `ollama run phi4` downloads Phi-4 and starts a chat in your terminal. |
| Mixture of Experts (MoE) | An architecture where each token is routed to a subset of "expert" networks, giving large-model quality at lower per-token cost. | Mixtral 8x7B has 46.7B parameters but activates only about 12.9B per token. |
| Function calling | A model that produces structured JSON naming a tool and its arguments, which an agent needs. | Hermes-3 outputs `{"tool_call": {"name": "get_weather", "arguments": {"city": "Philadelphia"}}}`. |
{: .tb-full}

### Before You Start

**What you need:** Ollama installed.  Disk space is the real constraint: budget 2-5 GB per model you pull.

**What you will have at the end:** a considered choice of local model for your own machine, defended against alternatives.

---

## Why Run Locally?

Running AI on your own hardware is like owning versus renting: you pay more up front, but you control what runs, who sees your data, and what it costs at scale.  Sending text to a commercial API means your text leaves your machine and may be logged; for medical notes, legal work product, or protected student records (FERPA) that can be a blocking problem.  Local deployment keeps the data inside your machine or network.  The same control helps with regulatory compliance (HIPAA, the EU AI Act) and with cost at scale: API pricing is per token, so a high-volume application often becomes cheaper on leased GPU hardware within weeks.  Local models also run with no network at all, which embedded devices, field equipment, and air-gapped systems need, and they can be fine-tuned, quantized, and modified in ways a closed API cannot be.

## The Major Model Families

"Open-weight" means the weights are downloadable; the training code and data may not be.  Licensing varies: Llama 3 permits commercial use with restrictions, Mistral uses Apache 2.0, and Phi-4 uses MIT.  Always check the license for your use.

| Family | Creator | Size Range | License | Strength | Install |
|---|---|---|---|---|---|
| Llama 3.x | Meta | 1B-405B | Meta Llama 3 Community (commercial with restrictions) | Best general-purpose balance; huge ecosystem; strong instruction-following at every size | `ollama pull llama3.2:3b` |
| Mistral 7B / Mixtral | Mistral AI | 7B; 8x7B MoE | Apache 2.0 | 7B punches above its weight; Mixtral's sparse MoE gives large-model quality at smaller cost | `ollama pull mistral:7b` |
| Phi-3 / Phi-4 | Microsoft | 3.8B-14B | MIT | Exceptional reasoning per parameter; trained on "textbook-like" synthetic data; strongest small model for math and logic | `ollama pull phi4` |
| Gemma 3 | Google DeepMind | 1B-27B | Gemma Terms (free, attribution) | Strong multilingual; vision variants; 128K context | `ollama pull gemma3:4b` |
| Qwen 2.5 | Alibaba | 0.5B-72B | Apache 2.0 | Strongest multilingual coverage; specialized Coder and Math variants | `ollama pull qwen2.5:7b` |
| DeepSeek-R1 | DeepSeek AI | 1.5B-671B (distilled 7B, 14B, 70B) | MIT | Explicit chain-of-thought in the output; good at multi-step math | `ollama pull deepseek-r1:7b` |
| Hermes | Nous Research | Built on Llama/Mistral | Inherits base | Fine-tuned for function calling and reliable JSON | `ollama pull hermes3:8b` |
{: .tb-full}

Mixtral routes each token through only 2 of 8 expert networks: 46.7B parameters in memory, about 12.9B used per token.  That is large-model quality at small-model inference cost, but all 46.7B still have to be loaded.

## Quantization: Fitting Large Models

A model in 32-bit (F32) floating point uses 4 bytes per parameter; a 7B model needs 28 GB, more than most GPUs hold.  **Quantization** compresses the weights to 4 or 8-bit integers, trading a small accuracy loss for dramatic memory savings.  It is like a JPEG next to a RAW photo: nearly identical for most purposes, far smaller.

- **F16 / BF16:** 16 bits.  Half the memory of F32, negligible quality loss; 14 GB for a 7B model.
- **Q8:** 8 bits.  About 7 GB for a 7B model; minimal quality loss.
- **Q5 / Q5_K_M:** 5 bits.  About 4.5 GB; small but measurable loss on hard reasoning.
- **Q4 / Q4_K_M:** 4 bits.  About 4 GB; perceptible loss on multi-step reasoning, fine for chat, Q&A, and summarization.  The most common laptop format.
- **Q2 / Q3:** 2-3 bits.  Significant degradation; only under severe memory pressure.

The `_K_M` suffix means mixed precision: attention and other sensitive layers stay at higher precision while feed-forward layers are quantized harder, recovering quality at the same average bit count.  **Perplexity** (how surprised the model is on held-out text; lower is better) is the standard measure of quantization loss.  Post-training quantization (PTQ), which is what Ollama does to the models you pull, quantizes an already-trained model; quantization-aware training (QAT) simulates the loss during training and does better at very low bit depths.  For most course work, Q4_K_M is the right start: about 1.5% higher perplexity than FP16 for a 7B model, a difference usually invisible in conversation.

## Hardware: What Fits and What Is Fast

Every transformer forward pass is a long chain of matrix multiplications, so a GPU's thousands of simple cores beat a CPU's few.  Two different limits matter:

- **VRAM capacity** decides whether the model loads at all.  A model with P parameters at FP16 needs 2 x P bytes, plus 10-20% for the KV cache and runtime buffers.
- **Memory bandwidth** decides how fast tokens come out.  During generation the GPU streams all the weights for every token, so a card rated at 312 TFLOPS can sit at 5-15% utilization while it waits for memory.  Batching many requests raises that utilization; a single-user local model almost never reaches it.

| Model size | Min RAM (CPU) | Min VRAM (GPU) | Approx. speed (CPU) | Q4 file size | Who can run it |
|---|---|---|---|---|---|
| 1-3B | 4 GB | 2-3 GB | 20-60 tok/s | 1-2 GB | Any laptop from 2018 on |
| 7-8B | 8 GB | 5-6 GB | 8-20 tok/s | 4-5 GB | Most laptops; M-series Macs run this well |
| 13-14B | 16 GB | 8-10 GB | 4-10 tok/s | 8-9 GB | Higher-end laptops and desktops with a GPU |
| 30-34B | 32 GB | 20-24 GB | 1-4 tok/s | 18-20 GB | Workstations with an RTX 3090/4090 |
| 70B | 64 GB | 40-48 GB | 0.5-2 tok/s | 38-42 GB | Servers, or large unified-memory Macs |

**Unified memory.**  Apple Silicon shares one memory pool across the CPU, GPU, and Neural Engine, so a Mac Studio with 192 GB can load a 70B model at Q4 that no single consumer NVIDIA card could hold.  Its per-model throughput is lower than a data-center GPU, but for one user at a time it is often the practical choice.

Ollama manages download, quantization, and CPU/GPU layer splitting for you:

```bash
# Install Ollama from https://ollama.com (macOS/Linux/Windows supported)
ollama pull phi4                  # Phi-4, default Q4, about 9 GB
ollama pull llama3.2:3b           # Llama 3.2 3B, fast, about 2 GB
ollama run qwen2.5-coder:7b       # download and start an interactive session
ollama list                       # locally cached models and their sizes
ollama ps                         # models currently running
```

To call the same server from Python, point the OpenAI SDK at it:

<!-- run: id=cs357-tut-localmodels-3 viz=show -->
```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
response = client.chat.completions.create(
    model="llama3.2:3b",
    messages=[{"role": "user", "content": "What year did the Berlin Wall fall, and what caused it?"}],
)
print(response.choices[0].message.content)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-localmodels-3) <!-- code-viz link -->

## Matching a Model to a Task

Choosing a model is an engineering decision, not only a capability question: a smaller specialized model often beats a larger general one on a specific task while using far less hardware.  Use this table as a starting point, then run two models on your actual task.

| Task | Model to try first | Why |
|---|---|---|
| Factual Q&A on a known domain | Llama 3.2 3B with RAG | 30-60 tok/s on a laptop; RAG supplies what the small model does not know |
| Code generation | Qwen2.5-Coder 7B | Specialized code training; top benchmarks at 7B; fits in 8 GB |
| Multi-step math | DeepSeek-R1 distill (7B or 14B) | Shows its reasoning trace; beats same-size general models |
| Function calling for agents | Hermes-3-Llama-3.1-8B | Fine-tuned for reliable JSON tool calls |
| Long documents | Gemma 3 12B | 128K context handles long input; strong multilingual |
| Multilingual | Qwen 2.5 7B | Best non-English coverage across many scripts |
{: .tb-full}

**Generic versus function-calling models.**  The difference is not intelligence; it is format training.  An agent framework needs the model to emit parseable JSON, not prose about a call.  The same question to two models:

<!-- run: id=cs357-tut-localmodels-1 viz=show -->
```python
# Tool definition (this is what the agent framework sends to the model)
def get_weather(city: str) -> dict:
    """
    Fetches current weather for a city.
    Returns: {"city": str, "temp_c": float, "condition": str}
    """
    ...
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-localmodels-1) <!-- code-viz link -->

**Generic model output:** "To check the weather in Philadelphia, I would call the get_weather function with the city parameter set to \"Philadelphia\"..."  That is prose describing a call; a parser must guess.

<!-- run: id=cs357-tut-localmodels-2 viz=show -->
```json
{
  "tool_call": {
    "name": "get_weather",
    "arguments": {
      "city": "Philadelphia"
    }
  }
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-localmodels-2) <!-- code-viz link -->

A function-calling fine-tune emits that JSON directly.  In practice a 7B model tuned for tool calls often beats a 70B general model on structured tool tasks; the larger model is smarter but may not produce the right shape every time.

> Many beginners assume a bigger general model will be better at function calling than a smaller specialized one.  For structured tool calls it is the format training that decides, not the parameter count.
{: .tb-pitfall data-title="Common Misconception"}

## Practice

**Model selection audit.**  Using `ollama list` and `ollama pull`, download two models you can run on your available hardware.  For the same five prompts (one factual, one creative, one code, one reasoning, one multilingual), run both models and rate the outputs on a 1-5 scale.  Report which model wins each task.

*Starter hint:*
<!-- run: id=cs357-tut-localmodels-4 viz=show -->
```bash
# Pull two models that fit your hardware
ollama pull llama3.2:3b        # ~2 GB, runs on any laptop
ollama pull phi4               # ~9 GB, needs 16 GB RAM

# Run each model interactively
ollama run llama3.2:3b
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-localmodels-4) <!-- code-viz link -->

Or send all five prompts from Python (`pip install openai`):

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

prompts = [
    "What year did the Berlin Wall fall, and what caused it?",  # factual
    "Write the opening paragraph of a short story set in a lighthouse.",  # creative
    "Write a Python function that checks if a string is a palindrome.",  # code
    "If a train leaves Philadelphia at 9 AM at 60 mph heading to NYC (95 miles away), and another leaves NYC at 9:30 AM at 80 mph, when do they meet?",  # reasoning
    "Translate 'Good morning, I hope you have a wonderful day' into Spanish, French, and Japanese.",  # multilingual
]
for prompt in prompts:
    response = client.chat.completions.create(
        model="llama3.2:3b",
        messages=[{"role": "user", "content": prompt}]
    )
    print(response.choices[0].message.content)
```

*You've succeeded when:* You have a 5x2 comparison table with a 1-5 rating and a one-sentence justification for each cell.

**Quantization comparison.**  Pull the same base model at two quantization levels (for example `qwen2.5:7b-instruct-q4_K_M` and `qwen2.5:7b-instruct-q8_0`), ask a multi-step arithmetic problem, and report the answer, any reasoning errors, and the tokens per second for each.  *You've succeeded when:* you can say whether the quality difference justifies the memory difference for that task.

**VRAM arithmetic.**  Estimate memory with `VRAM ~= parameters x bytes per weight x 1.15` for the KV cache and runtime.  A 7B model at FP16 is 14 GB x 1.15 = 16.1 GB, tight on a 16 GB card; at Q4 it is 3.5 GB x 1.15 = 4 GB, comfortable.  A 13B model at Q4 is 6.5 GB x 1.15 = 7.5 GB, which fits an 8 GB card.

<!-- run: id=cs357-tut-hardware-practice-viz viz=env -->
```python
parameters = 1_000_000
for bits_per_weight in [16, 4]:
    weight_bytes = parameters * bits_per_weight // 8
    print(bits_per_weight, "bits per weight:", weight_bytes, "bytes")
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-hardware-practice-viz) <!-- code-viz link -->

## Reflection

*Personal:* Have you used a tool that processed your health, finances, or messages on a remote server without your realizing it?  How does the option to run locally change your relationship to it?

*Technical:* Open-weight models make capable AI available without ongoing API costs or data sharing, but also without the safety interventions a provider applies.  Name one use case local models enable that a commercial API makes hard, and one risk local deployment introduces.

*Societal:* What does it mean for governance when a capable model can be downloaded by anyone with a laptop?  Identify one policy lever, and who should implement it.

## Where This Goes Next

You now know which model fits your machine.  The next question is how to serve it and call it: time to first response, cost per request, and how many requests you can handle at once.  [Serving and Calling Models]({{ site.baseurl }}/Tutorials/LLMServing) covers that.

## Further Reading

- Touvron et al. "Llama 2: Open Foundation and Fine-Tuned Chat Models." arXiv:2307.09288 (2023).
- Jiang et al. "Mistral 7B." arXiv:2310.06825 (2023).
- Microsoft Research. "Phi-3 Technical Report." arXiv:2404.14219 (2024).
- Dettmers et al. "QLoRA: Efficient Finetuning of Quantized LLMs." arXiv:2305.14314 (2023).
- Ollama model library: https://ollama.com/library
- GGUF format: https://github.com/ggml-org/ggml/blob/master/docs/gguf.md

## Terminal Walkthrough

The download requires network access and disk space.  Names, sizes, and progress depend on the installation.

[Watch: Inspect the models Ollama can run]({{ site.baseurl }}/viz/?mode=terminal#cs357-localmodels-terminal-walkthrough)
