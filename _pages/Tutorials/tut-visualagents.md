---
layout: textbook
permalink: /Tutorials/VisualAgents
redirect_from:
  - /Tutorials/MultimodalAgents
  - /Tutorials/AIMaker
  - /Tutorials/ChessAICoach
title: 'CS357: Foundations of Artificial Intelligence - Visual and Multimodal Agents'
info:
  coursenum: CS357
  purpose: "To build visual agent flows in Langflow, understand multimodal inputs and grounding limits, and apply verification-first and backend-proxy architecture to interactive AI applications."
  eyebrow: "Tutorial"
tags:
- vision
- agents
- multimodal
- langflow
---

## About This Tutorial

Every agent pattern you code by hand (persona chat, RAG, routing, structured extraction) also exists as a **dataflow graph** in visual builders such as **Langflow**, and real-world agents increasingly take images, PDFs, and UI screenshots as inputs.  This tutorial pairs three practical topics: rebuilding your RAG pipeline visually for the [RAG Knowledge Base No-code Route]({{ site.baseurl }}/Assignments/RAGKnowledgeBaseNocode), handling multimodal inputs and grounding errors, and structuring interactive AI apps around verification and safe key handling.
{: .tb-lede}

---

## Part I: Visual Flows in Langflow

A Langflow canvas is a dataflow graph: nodes are components (prompt templates, model calls, retrievers) and edges carry typed data between them.  The concepts are identical to your Python labs; only the medium changes.

| Python Code Artifact | Langflow Component / Pattern | What Stays the Same |
|---|---|---|
| System-prompt string | **Prompt** node | Exact grounding and citation instructions |
| `chat()` wrapper for Ollama | **Ollama** node (`http://localhost:11434` or `http://host.docker.internal:11434` in Docker) | Model name (`llama3.2`), temperature, base URL |
| Text chunker (`paragraph_chunks`) | **Text Splitter** node | Chunk size and overlap |
| `embed(text)` function | **Ollama Embeddings** node (`nomic-embed-text`) | Embedding model and vector dimensions |
| ChromaDB vector store | **Chroma** node (separate ingest and query paths) | Collection name and persist directory |
| Critique-refine loop | Graph cycle (often cleaner in code) | Same check-and-revise logic |
{: .tb-full}

### Three Progressive Builds

Start Langflow via Docker (recommended in the [RAG No-code Route]({{ site.baseurl }}/Assignments/RAGKnowledgeBaseNocode), pinned to `langflowai/langflow:1.13.1` on `http://127.0.0.1:7860`) or in a virtual environment with `pip install "langflow==1.13.1" && langflow run`.

1. **Simple Persona Chat:** Connect `Chat Input -> Prompt -> Ollama -> Chat Output`.  Run three exchanges in the playground to confirm the persona holds.
2. **Visual RAG Pipeline:** Wire two paths sharing one Chroma collection:
   - *Ingest path:* `File -> Text Splitter -> Ollama Embeddings -> Chroma (ingest)`
   - *Query path:* `Chat Input -> Chroma (query) -> Prompt (grounding + citations) -> Ollama -> Chat Output`
3. **Export and Call From Code:** Export the flow as JSON (searchable for chunk size and prompt text) and call its local REST API from your Python evaluation harness:

> Runs on your machine against a running Langflow server, not in the page sandbox.
{: .tb-warning data-title="Runs on your machine, not here"}

```python
import requests
response = requests.post("http://localhost:7860/api/v1/run/<your-flow-id>",
                         json={"input_value": "What is the main argument in chapter 3?"})
print(response.json()["outputs"][0]["outputs"][0]["results"]["message"]["text"])
```

**When each medium wins:** Visual builders excel at rapid wiring and explaining architecture to non-programmers.  Python excels at version control (clean diffs), automated tests, security audits, and loops.  Easier to assemble does not mean easier to audit: inspect the exported JSON before trusting a flow.

---

## Part II: Multimodal Agents and Grounding

Multimodal models map non-text inputs (images, PDFs, audio) into the same token space as text.  A **Vision-Language Model (VLM)** slices an image into patches, projects each patch into an embedding vector, and feeds those visual tokens alongside your text prompt.  Audio pipelines (such as [Whisper](https://github.com/openai/whisper)) transcribe speech to text before handing it to an agent.

### Document and UI Tradeoffs

- **Text extraction / OCR first:** Cheap, fast, and auditable for clean text PDFs, but loses layout, multi-column tables, checkboxes, and figures.
- **Native VLM vision:** Preserves layout, diagrams, and handwritten annotations, but costs more tokens and still misreads small digits or dense tables.
- **Modality bottleneck:** An agent cannot fix a perception error downstream.  If the vision encoder misreads a form field or a disabled button, every subsequent reasoning step builds on a false premise.

### Grounding Mitigations

1. **Structured extraction:** Require JSON fields with explicit `"uncertain"` or `null` values instead of prose summaries, and validate types in code.
2. **Dual-channel verification:** For UI or document tasks, cross-check visual guesses against deterministic state (DOM attributes, accessibility trees, or raw PDF text) whenever available.
3. **Human review on high-stakes forms:** Never auto-submit extracted medical, financial, or grading data without surfacing the source crop beside each extracted field.

---

## Part III: Verification-First Maker and App Architecture

Building an interactive AI app (whether you code it or assemble it with an agent) follows two durable rules:

### 1. Generation Is Cheap; Verification Is the Product

- **For software engineers:** Write the failing test or contract before asking an agent to generate code, and run checks in Continuous Integration (CI) on every push.
- **For makers who do not code:** Write an explicit **acceptance checklist** (concrete inputs, expected outputs, edge cases, and failure modes) before generating the artifact.  Specifying and verifying *is* engineering.

### 2. Separate Three Layers and Protect Your Keys

Interactive apps such as an AI coaching tool stay maintainable and safe when split into three layers:

1. **Domain / rules layer:** Deterministic game or business rules (valid moves, state transitions, schemas) that never depend on an LLM.
2. **Provider-agnostic AI layer:** One function that normalizes requests and responses across Anthropic, OpenAI, and local Ollama/Open WebUI, returning structured JSON and degrading gracefully when the model is offline or returns invalid JSON.
3. **UI layer:** Renders state and calls your backend, never holding provider credentials.

> **Never put an API key in client-side JavaScript or commit it to git.**  Browser code is public to every visitor.  In production, keep `PROVIDER_API_KEY` in a server environment variable behind a small backend proxy that authenticates the user, enforces rate limits, and forwards requests to the model provider.
{: .tb-warning data-title="Security rule"}

---

## Exercises

1. **Compare visual vs. code RAG.**  Run your RAG Knowledge Base Lab golden questions against both your Python script and your Langflow REST endpoint.  *You've succeeded when* you report any score delta and identify the exact setting (chunk size, $k$, or prompt wording) that caused it.
2. **Audit one multimodal failure.**  Feed a dense table or screenshot with a subtle UI bug to a vision model and record one perception error it makes.  *You've succeeded when* you write one deterministic check (schema constraint, DOM lookup, or human crop check) that catches that error.

## Reflection

- **Personal:** Name one component you wired on a canvas whose internals you did not read, and state how you would verify its behavior before relying on it.
- **Technical:** What security or correctness bug is harder to spot in a visual flow or browser-side AI app than in a tested backend service?
- **Societal:** Low-code tools widen who can assemble AI systems without reading code.  Where does that democratization help, and where does it create unacceptable risk?

## Further Reading

- [Langflow documentation](https://docs.langflow.org) (and Ollama component reference)
- [Whisper model card and documentation](https://github.com/openai/whisper)
- Victor, Bret.  "Learnable Programming" (2012, online essay)
- [Testing, SDLC, and Shipping Agents]({{ site.baseurl }}/Tutorials/TestingAgents)

### Step Through an Example

**Follow one value through the nodes of a toy workflow.** Step through a prompt node, a sample model result and the output node.

<!-- run: id=cs357-tut-visualagents-practice-viz viz=env -->
```python
nodes = {"prompt": "Summarize the notes."}
nodes["model"] = "Sample summary"
nodes["output"] = nodes["model"]
for name, value in nodes.items():
    print(name, value)
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-visualagents-practice-viz) <!-- code-viz link -->
