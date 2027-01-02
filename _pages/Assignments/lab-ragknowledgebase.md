---
layout: assignment
permalink: /Assignments/RAGKnowledgeBase
title: "CS357: Foundations of Artificial Intelligence - Lab: RAG Knowledge Base"

info:
  coursenum: CS357
  purpose: "To give an agent you run a memory of documents you care about, so that it answers from your notes instead of from its training data, and says so when your notes do not have the answer."
  tilt:
    task: "Write three questions about a small folder of your own documents before you index anything.  Then index the folder in a local vector store, connect it to a model that searches it before it answers (a Pydantic AI agent with a search tool on the code path, or a Langflow flow on the no-code path), and check each answer against your files."
    criteria: "I assess a working index, an agent that retrieves before it answers and names its sources, your three questions with a check on each answer, and a short writeup.  The rubric below gives the full breakdown."
  points: 100
  goals:
    - To split a set of documents into chunks and store them in a vector database that can search them by meaning
    - To connect a model to a retrieval step, as an agent tool in code or as a node on a Langflow canvas, so that it looks up evidence before it answers
    - To decide what a right answer is before you see any answers, and then check the agent against it
  rubric:
    - weight: 25
      description: "Corpus and Index"
      preemerging: "No index is built."
      beginning: "An index is built, but from placeholder text instead of documents you chose, or the submitted script does not run (on the no-code path, the exported flow)."
      progressing: "At least five documents you chose are split into chunks and stored in a Chroma collection, and the indexing script reports how many chunks it stored."
      proficient: "As progressing, and the readme says what the corpus is, why you chose it, and one thing about how the documents are written that made chunking easier or harder.  On the no-code path, a File, Text Splitter, Ollama Embeddings, and Chroma flow over the same documents earns this row on equal terms, with the stored chunk count read from the Chroma node's inspection view."
    - weight: 25
      description: "Retrieval Agent"
      preemerging: "No agent, or an agent with no retrieval tool (on the no-code path, no flow, or a flow with no search step)."
      beginning: "An agent exists and a search tool is defined, but the agent answers without calling it, or the tool's result never reaches the answer.  On the no-code path: the flow runs, but the search results are not wired into the prompt."
      progressing: "A Pydantic AI agent calls a search tool over your collection, and its answers use the returned passages.  On the no-code path: a Langflow flow searches your Chroma collection and passes the results into the Prompt node, and its answers use them."
      proficient: "As progressing, and the answers name the source file for each fact, the agent says it could not find an answer when the passages do not contain one, and an exception handler wraps every call to Chroma or the model and prints a located message and a traceback.  On the no-code path, the same source naming and abstention earn this row on equal terms, with every node setting (models, Base URL, chunk size, number of results, temperature, prompt text) recorded in the readme in place of the exception handlers."
    - weight: 20
      description: "Golden Questions and Checks"
      preemerging: "No questions, or no saved runs."
      beginning: "Fewer than three questions, questions written after the index was built, or saved runs that do not show the tool calls (on the no-code path, the retrieved chunks)."
      progressing: "Three questions written in the readme before indexing, two that your files answer and one that they do not, each with a saved run that shows the tool call and the answer.  On the no-code path each run is a Playground conversation, with a screenshot or copy of the chunks the search step returned."
      proficient: "As progressing, and each answer has a one-line check: was it right, and does the file it named actually say that?  For the question your files do not answer, the agent says \"I could not find that\" instead of inventing an answer, or the check says plainly that it did not."
    - weight: 15
      description: "Writeup and Reproducibility"
      preemerging: "No writeup, or one that cannot be followed."
      beginning: "A writeup exists, but a reader could not rebuild the index and rerun the questions from it."
      progressing: "The model, package versions, commands, and corpus are recorded well enough to rerun.  On the no-code path: the exported flow JSON, the Langflow version, and the node settings."
      proficient: "Fully reproducible, with the two writeup questions answered and an AI-use disclosure."
    - weight: 10
      description: "Using the Draft Feedback"
      preemerging: "The final submission does not mention the draft feedback."
      beginning: "The feedback is named, but the final work does not show the changes it prompted."
      progressing: "The final work shows some of the feedback applied, with a note naming the changes."
      proficient: "The final submission names the draft feedback that changed the work and shows the change in the index, the agent, the checks, or the writeup."
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
  first_draft:
    description: "A complete attempt at the whole lab, scored 1 to 3 in each category. I return written feedback; use it in the final."
    rubric:
      - description: "Corpus and index"
        one: "No index is built."
        two: "An index is built from placeholder text, or the submitted script or flow does not run."
        three: "At least five chosen documents are chunked and stored, and the readme says what the corpus is and why."
      - description: "Retrieval agent"
        one: "No agent, or no retrieval tool."
        two: "An agent answers without calling the tool, or the results never reach the answer."
        three: "The agent retrieves before answering, names the source file, abstains when the passages lack an answer, and handles errors."
      - description: "Golden questions"
        one: "No questions or saved runs."
        two: "Fewer than three questions, written after indexing, or runs without visible tool calls."
        three: "Three questions written before indexing, two answerable and one not, each with a saved run and a one-line check."
      - description: "Writeup"
        one: "No writeup."
        two: "A writeup exists but cannot be rerun from it."
        three: "Model, versions, commands, and corpus are recorded well enough to rerun, with an AI-use disclosure."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
  readings:
    - rtitle: "RAG: Building and Measuring a Knowledge Base"
      rlink: "Activities/liascript-rag.md"
      liapage: true
    - rtitle: "RAG Worked Example: Build the Pipeline Together (this lab's steps, built end to end on both paths and measured)"
      rlink: "Activities/liascript-ragworkshop.md"
      liapage: true
    - rtitle: "Pydantic AI From the Loop Up: the agent, tools, and Ollama setup this lab uses"
      rlink: "../Tutorials/AgentFrameworks#part-ii-pydantic-ai-one-responsibility-at-a-time"
    - rtitle: "Visual Agents: Langflow setup and the RAG flow wiring the no-code path uses"
      rlink: "../Tutorials/VisualAgents"
    - rtitle: "Chroma Documentation"
      rlink: "https://docs.trychroma.com"

tags:
  - lab

---

# Lab: RAG Knowledge Base

Ask a local model when your office hours are, and it will answer.  It will sound sure of itself, and it will be making the answer up, because nothing about your course was in its training data.  **Retrieval-augmented generation (RAG)** fixes this in the simplest way: before the model answers, your code finds the passages in your own documents that match the question and gives them to the model as evidence.  The model then answers from those passages and can say where each fact came from.

In this lab you build a small, complete version of that.  You write three questions about a folder of documents you care about, index the folder, give a Pydantic AI agent one tool that searches it, and check its answers against your files.  When you finish, you have an agent that answers from your notes and says so when your notes do not have the answer.  The [RAG: Building and Measuring a Knowledge Base]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-rag.md) deck and the [RAG Worked Example]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-ragworkshop.md) build these steps end to end; the [Introduction to RAG]({{ site.baseurl }}/Tutorials/LocalAgentFromScratch#part-ii-introduction-to-rag-chunk-embed-retrieve-ground-measure) tutorial shows each step on its own, with a retrieval-off comparison.

## Two Deliverables

This lab has two hand-ins, and the lab is worth 115 points in all. The [course schedule]({{ site.baseurl }}/) lists the date of each one. Each hand-in has its own rubric: the first draft rubric below (15 points), and the rubric rows above for the final (100 points).

| Deliverable | What you hand in | Points | Rubric |
|---|---|---|---|
| First draft | A complete attempt at the whole lab: the corpus and index, the agent, the three golden questions with their checks, and the writeup | 15 | The first draft rubric below |
| Final | The revised lab, with a short note on how the draft feedback changed the work | 100 | The rubric rows above |

The first draft is scored 1 to 3 in five categories, for 15 points, and the usual late penalty of 10% per day applies to it as to all work. I return written feedback on it, and the final is graded partly on how you used that feedback.

**Project tie-in.** Use your team's stakeholder material (interview notes, your partner's public documents, your evidence folder) as the corpus, where your partner agreed to share it, and say in the writeup how the agent would help them. The lab is a first step toward the project, not a separate exercise. Leave out personal details about the people you interviewed.

> **Time budget.** Across the two hand-ins, about two hours: thirty minutes to gather a corpus and write your questions, an hour to index it and build the agent, and the rest for the runs and the writeup.

---

## Choose Your Path

Both paths build the same pipeline, reach the same learning objectives, and earn the same rubric.  Pick one before you start, and name it at the top of your readme.

| Path | What you build | What you need | Pick this if |
|------|----------------|---------------|--------------|
| [**Code**]({{ site.baseurl }}/Assignments/RAGKnowledgeBaseCode) | `index.py` and `rag_agent.py`: a Chroma index and a Pydantic AI agent with a search tool (Steps 2 and 3) | Python, `pydantic-ai-slim` and `chromadb`, and Ollama with `qwen2.5:3b` | You want to see the tool call in your own code and control every line of it |
| [**No-code**]({{ site.baseurl }}/Assignments/RAGKnowledgeBaseNocode) | The same index and query path as one Langflow flow (the [No-code Path]({{ site.baseurl }}/Assignments/RAGKnowledgeBaseNocode) page, in place of Steps 2 and 3) | Docker, which runs a pinned Langflow for you, and Ollama with `llama3.2` and `nomic-embed-text` | You would rather wire and inspect than write Python; you still choose the corpus, write the grounding prompt, and check every answer |

Steps 1 and 4, the writeup, and the deliverables apply to both paths.  On the no-code path, read "script" as "exported flow JSON", "tool call" as "the chunks the search step returned", and "run" as "one question in the Playground" wherever this page and the rubric use those words.

---

## Step 1: Gather a Small Corpus

**Goal:** a folder of five to twenty documents whose answers you can check yourself, and three questions about them written before anything is indexed.

Make a folder named `corpus` next to where your scripts will go.  Put in `.md` or `.txt` files you know well: your own course notes, the syllabus pages of a class you are taking, a club's handbook, the documentation for a tool you use.  You need to know the answers, because in Step 4 you check the agent against them.

> **Watch out.** Do not index anything private you would not want stored in a file on disk, such as passwords, health records, or other people's messages.  The index is an ordinary folder, and anyone with your laptop can read it.

Before you index anything, write three **golden questions** in your readme: two that your files answer (ideally worded differently from the files) and one that they do not.  Next to each answerable question, write the answer and the file it comes from.  Write them first.  A question written after you have seen the agent's answers measures how much you agree with the agent, not whether the agent is right.

> **You should have.** A `corpus` folder with at least five files, a sentence in your readme saying what they are and why you chose them, and your three golden questions with their expected answers.

---

## Step 4: Ask Your Three Golden Questions

**Goal:** a saved run for each of your three questions, and a check on each answer.

Run `rag_agent.py` once for each golden question and save the full output of every run.  On the no-code path, ask each question in a fresh Playground session and save the conversation together with the chunks the search step returned.

For each answer, write one line in your readme: was it right, and does the file it named actually say that?  For the question your files do not answer, the agent should say it could not find it.  If it answered anyway, say so in your check.  That is a finding, not a failure of your lab.

**Predict:** before you run the question your files do not answer, write down what you expect the agent to say.

> **You should have.** Three saved runs and three one-line checks in your readme.

---

## Writeup

Answer each in a short paragraph, pointing at your own runs:

1. Did the agent ever name a source that did not actually support its answer?  What does that tell you about trusting the source it names?
2. If your notes doubled in size tomorrow, what in `index.py` (or which node setting in your flow) would you change first, and why?

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `AttributeError: 'tokenizers.Tokenizer' object has no attribute 'enable_truncation'` while indexing | A newer `tokenizers` than Chroma 1.5.9 expects | Install `tokenizers==0.20.3` in the virtual environment |
| The answer ignores the passages | The model is not following the instructions, or never called the tool | Check for a `[tool call]` line; use `qwen2.5:3b` |
| Old documents still show up after you edit the corpus | The `chroma_db` folder still holds the previous chunks | Delete `chroma_db` and rerun `index.py` |
| (No-code) An Ollama node reports a refused connection | Its Base URL is `http://localhost:11434`, which inside the container is the container itself | Use `http://host.docker.internal:11434`; on Linux, see the Ollama note in Step N1 |
| (No-code) The answer ignores your notes | The search results are not wired into the Prompt's `{context}` | Open the Prompt node's inspection view and check that the passages arrived |
| (No-code) The answer names no source file | The chunks do not carry their file name | Check the search step's inspection view; re-upload through the File node rather than pasting text |

---

## Deliverables

| File or artifact | What it shows | Rubric row |
|---|---|---|
| The first draft (the corpus and index, the agent, the three golden questions with their checks, and the writeup) | A complete attempt at the whole lab, submitted on time | First Draft Rubric (15) |
| `corpus/`, `index.py`, and its output (no-code: the chunk count from the Chroma node) | Your documents, chunked and stored | Corpus and Index (25) |
| `rag_agent.py` (no-code: the exported flow JSON and your node settings) | An agent that searches before it answers and names its sources | Retrieval Agent (25) |
| Your three golden questions with expected answers, the three saved runs, and your one-line checks (no-code: Playground conversations with the retrieved chunks) | Whether the agent was right, question by question | Golden Questions and Checks (20) |
| A readme with your path, the corpus description, commands, model and package (or Langflow) versions (on Docker, the image tag in your `compose.yaml`), the two writeup answers, and an AI-use disclosure | A reader could rerun everything | Writeup and Reproducibility (15) |
| The draft-feedback note (final) | What the draft feedback changed in the index, the agent, the checks, or the writeup | Using the Draft Feedback (10) |

---

## Self-Check Before You Submit

- [ ] Your readme names your path, code or no-code.
- [ ] The first draft (a complete attempt at the whole lab) is submitted on time.
- [ ] The final is revised using the draft feedback, with a note naming the feedback that changed the work.
- [ ] At least five documents you chose are indexed, and `index.py` (or the Chroma node) reports the chunk count.
- [ ] Your three golden questions, with expected answers, were in the readme before you built the index.
- [ ] Every agent run shows a `[tool call]` line before the answer (no-code: the retrieved chunks).
- [ ] Answers name their source file, and the not-in-my-notes question gets "I could not find that".
- [ ] Code path: every call to Chroma or the model sits inside an exception handler with a located message and a traceback.  No-code path: every node setting is in the readme and the flow JSON is exported.
- [ ] Three saved runs, three one-line checks, and the two writeup answers are in the readme.
- [ ] Model name and package versions (or the Langflow version) are recorded.
