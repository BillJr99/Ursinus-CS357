<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-howiai.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# How I AI: A Vault, a Charter, and a Personal Agent Setup

Every AI tool keeps its own private, short-lived memory of you, so every new session starts from zero.  The fix is a **place**, not a better tool: a folder of plain Markdown files under version control that you own and that agents read and update under written rules.  Today we build three layers: a **zoned vault** with an `AGENTS.md` contract, a **personal agent setup** (`hermes`, `herdr`, VPN), and a **repository as durable memory** (charter, plans, `.ai/` handoff logs).

**Learning Goals:**
- Organize notes into zones (`raw/`, `wiki/`, `.obsidian/`) with an `AGENTS.md` contract and OS-enforced `:ro` mounts.
- Explain how a personal agent setup achieves observability, isolation, and reversibility without vendor lock-in.
- Write a project `CHARTER.md` with ranked values and a documentation-authority rule.
- Produce a cold-start `.ai/SESSION.md` handoff entry ending with a Next Safe Action.

---

## Directions and Group Roles

Work in your POGIL team (**Manager**, **Recorder**, **Presenter**, **Reflector**).  The **Manager** keeps setup moving; the **Recorder** captures zone boundaries and design decisions; the **Presenter** shares the team's `AGENTS.md`; the **Reflector** notes disagreements over what agents may write.  Have `cs357-work`, `opencode`, GitHub, and optionally [obsidian.md](https://obsidian.md) ready ([Final Project](https://www.billmongan.com/Ursinus-CS357/Projects/FinalProject), [Proposal](https://www.billmongan.com/Ursinus-CS357/Projects/FinalProjectProposal)).

## Key Concepts

| Term | Plain-English Definition | Example Today |
|---|---|---|
| **Vault / Zones** | Plain Markdown folder split into read-only, writable, and hands-off dirs | `raw/`, `wiki/`, `.obsidian/` |
| **Agent contract** | Root `AGENTS.md` stating zone rules, synthesis rules, and stop conditions | Section 2 |
| **Read-only mount** | OS-enforced read-only directory inside a container | `-v "$HOME/vault/raw:/vault/raw:ro"` |
| **Durable memory / Handoff** | Version-controlled files so a fresh agent resumes safely with no chat history | `.ai/SESSION.md`, `.ai/CURRENT_TASK.md` |
| **Charter** | Project constitution: mission, ranked values, done-criteria, guardrails | `CHARTER.md` |
| **Traceability** | Chain from commit -> session entry -> task -> charter rule | Section 3b |
| **Observability, isolation, reversibility** | See what it did, bound what it touches, undo what breaks | `git log`, `:ro` mount, `git revert` |

## Today's Plan

1. Part I: Three-Zone Vault, Karpathy's LLM Wiki, `AGENTS.md` contract, and personal agent setup (Model 1, Q1–Q4)
2. Part II: Repository as durable memory, Charter ranked values, and a concrete handoff (Model 2, Q5–Q8)
3. Part III: Open studio on your stuck lab/project points (or Section 4).  Exercises and Reflection are self-paced.

---

# Part I: The Vault as Memory You Own

## 1.  Why a Folder of Text Files

Four replaceable pieces avoid vendor lock-in: **Obsidian** (plain Markdown files any agent can read), **GitHub** (versioned history + scoped API access), **Zones** (directory boundaries visible in `ls`), and **`AGENTS.md`** (rules that travel inside the repo).

## Model 1: The Three-Zone Vault

```text
vault/
|-- AGENTS.md           # the contract: read completely before acting
|-- LLMMEMORIES.md      # standing context: who I am, what I am working on
|-- SYSTEMPROMPT.md     # standing instructions, the ones you retype everywhere
|-- raw/                # READ-ONLY inbox: PDFs, transcripts, exports. Never modified.
|-- wiki/               # the curated knowledge base. Agents author HERE.
|   `-- index.md        # hub page, links out to every topical section
`-- .obsidian/          # editor state. Agents never touch this.
```

- **`raw/`** is a one-way read-only inbox; never edited, so you can always reprocess from pristine originals.
- **`wiki/`** is where agents author synthesized, cross-linked pages (inspired by Andrej Karpathy's [`llm-wiki.md`](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): `index.md` catalog, append-only `log.md`, and three operations: **Ingest**, **Query**, **Lint**).  Unlike RAG, which re-discovers context on every query, an LLM wiki pays synthesis once and keeps the result ([Memory, Context, and the Vault](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext#the-llm-wiki), [The Vault as Long-Term Memory](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext#part-iii-the-vault-as-long-term-memory)).
- **`.obsidian/`** is editor state; touching it can silently break sync.

An agent processing a new PDF in `raw/` notices a typo in the PDF, and also notices that `wiki/index.md` has no link to the page it just wrote.  Under this structure, the correct actions are:

[( )] Fix the typo in the PDF and add the index link
[(X)] Leave the PDF untouched, add the index link, and note the source's error on the wiki page if it matters
[( )] Fix the typo and skip the index; navigation is the human's job
[( )] Move the PDF into `wiki/` so it can be edited

## 2.  The Contract and Read-Only Enforcement

```markdown
# Agent Contract for this Vault

Read this entire file before taking any action in this repository.

## Zones
- `raw/` is READ-ONLY. Never modify, rename, or delete anything here.
- `wiki/` is yours to author. Prefer enriching an existing page over creating a new one.
- `.obsidian/` is editor state. Never touch it.

## How to work
1. Read this contract, then `wiki/index.md`, then the relevant `raw/` material.
2. Synthesize; do not transcribe. If two sources disagree, say so on the page
   rather than smoothing it over.
3. Link every new page from `wiki/index.md`.
4. Commit atomically, one topic per commit, with a message naming the source.

## Answering questions
Answer from `wiki/` first. Consult `raw/` only to fill a gap, and when you do,
update the wiki page before you answer me.

## Stop and ask
- Anything that would delete a file.
- Anything touching `raw/` or `.obsidian/`.
- Any claim you cannot ground in a file in this vault.
```

An instruction in `AGENTS.md` is advisory; a `:ro` container mount enforces the boundary in the operating system:

```bash
docker run --rm -it \
  -v "$HOME/vault/wiki:/vault/wiki" \
  -v "$HOME/vault/raw:/vault/raw:ro" \
  course-agent
```

### Critical Thinking Questions

1.  The contract says "synthesize, do not transcribe."  Give a concrete example of an agent obeying the letter of that instruction while defeating its purpose, then add one sentence to close the gap.

   > *Hint: What does a "summary" that is 90 percent of the original's length accomplish?  What about one that drops every caveat?*

2.  Compare `AGENTS.md` saying "`raw/` is READ-ONLY" against `:ro` on the mount.  Name one failure each catches that the other does not.

   > *Hint: One survives a model that ignores instructions.  The other only applies when the agent runs in a container you configured.*

3.  Name three categories of personal information you would keep *out* of even a private synced vault, and state the principle behind each.

   > *Hint: Credentials are the easy one.  What about information that is not yours to store, such as someone else's messages, or categories with breach-notification duties?*

4.  Compare handing an agent the whole `wiki/` folder versus indexing and retrieving chunks (RAG).  At what point does the first fail, and what breaks?

   > *Hint: A model can only read a fixed amount of text at once; ask what happens to the oldest part when the folder outgrows that limit (*Memory and the Small Context Window Principle*).*

## 2b.  A Personal Agent Setup

| Layer | Question | Example | Course reference |
|---|---|---|---|
| **Agent** | Who reads/writes inside what boundary? | **hermes** in a container with `AGENTS.md` | [Memory, Context, and the Vault](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext#the-agentsmd-contract), [Local Agent Stack](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentDebugging) |
| **Supervision** | Which agent is working, done, or blocked? | **herdr** | [Agentic CLI Tools](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs), Sections 13–16 |
| **Reach** | How do I reach it safely from afar? | VPN (Tailscale) | [Agentic CLI Tools](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs), Section 14 |

Every layer is swappable (swap `hermes`, `herdr`, or Tailscale and the vault does not notice; see [Orchestration Workshop](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-orchestrationworkshop.md) section 3b).  Sketch your own three-row table before Part II.

---

# Part II: The Repository as Durable Memory

## 3.  Conversation Is Not Project State

> **The repository is the durable memory for the project.  Conversation history is not durable project state.**

Write these files yourself, a few lines at a time, and compare them afterwards with the course examples in [`files/agent-templates/`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/README.md): `START_HERE.md` (read order), `CHARTER.md` (constitution), `.ai/CURRENT_TASK.md` (active milestone), `.ai/SESSION.md` (append-only journal ending with a **Next Safe Action**), and `.ai/KNOWN_ISSUES.md` (verified defects with stable IDs).

## 3b.  The Charter: Ranked Values and Traceability

`AGENTS.md` says what an agent may *touch*; [`CHARTER.md`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/CHARTER.md) says what the project is *for* (Mission, **Ranked values**, Definition of success, Long-term architecture, Repository layout, Git policy).  Ranking resolves conflicts without asking:

```markdown
# Engineering Philosophy

Every engineering decision prioritizes, in order:

1. Correctness
2. Reproducibility
3. Maintainability
4. Automation
5. Documentation
```

**Documentation authority rule:** before every session, reread the charter, current task, and session log; if documentation conflicts with remembered chat context, **the documentation wins.**  Together with [`DECISION_LOG.md`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/DECISION_LOG.md) (recording what you rejected and why), these files give full traceability:

```text
CHARTER.md          why this project exists, and what always wins   (rarely changes)
   |
   v
.ai/CURRENT_TASK.md what we are doing now, and what "done" means    (per milestone)
   |
   v
the plan            what the agent intends to do about it, before   (per task)
   |                it touches anything: reject it here
   v
the change / the PR   what it actually did                            (per change)
   |
   v
.ai/SESSION.md      what happened, what did not, what is next       (per session)
docs/DECISION_LOG   what we decided and what we rejected, and why   (when it matters)
```

Your team's charter ranks **reproducibility above automation**.  An agent proposes replacing your pinned dependency versions with floating ones so that upgrades happen automatically.  Under the charter, what happens?

[( )] The agent asks you, because the charter does not mention dependencies
[(X)] The proposal is rejected without asking: floating versions trade reproducibility for automation, and the charter already ranked those
[( )] The agent implements it, because automation is on the list of values
[( )] The charter needs a new section on dependency management before this can be resolved

## 3c.  Observability, Isolation, Reversibility

| Property | In the vault | In the repository |
|---|---|---|
| **Observability** | `git log` + wiki citations to `raw/` | `SESSION.md`, PR diff, `DECISION_LOG.md` |
| **Isolation** | Zones + `:ro` mount on `raw/` | Scoped token, branch per attempt, throwaway build containers |
| **Reversibility** | Every vault write is a `git revert`-able commit | Reviewable commits on branches, never direct edits to `main` |

> **Common Misconception:** Reversibility is bounded by observability: you can only revert a wrong edit you actually notice.

## Model 2: A Handoff, Concretely

```markdown
## 2026-10-15 Continuation: retrieval eval harness

Added `eval/run_goldenset.py`, which loads `goldenset.json` and scores each
item with the substring rule. 7/10 pass.

The three failures are all citation-shaped items (see KNOWN_ISSUES KI-004);
the retriever returns the right chunk and the generator invents a page number
that is not in it. This is a generation problem, not a retrieval problem, and
I did not change the retriever.

Did NOT do: the normalized-match rule. `goldenset.json` items 4 and 9 assume it.

**Next Safe Action:** implement `normalize()` in `eval/rules.py` (lowercase,
strip punctuation, collapse whitespace) and re-run; expect items 4 and 9 to
flip to PASS with no other change.
```

A fresh agent starts cold: read `START_HERE.md`, `CHARTER.md`, `.ai/CURRENT_TASK.md`, and the last three entries of `.ai/SESSION.md` before acting.  Across multiple agents, the same handoff pattern scales to a git-backed shared `kanban/` board (one Markdown card per job):

```markdown
---
id: course-site-demo
title: "Record the terminal demo for the setup tutorial"
status: waiting-on-bill
owner: codex
---
## Goal         What done looks like: the demo plays on the tutorial page, both themes.
## State        Branch terminal-demo, commit 1a2b3c4; the recording is checked in.
## Next step    After Bill approves the screenshots, merge and push.
## Resume notes Only viz/ and the tutorial page may change.  Bill approved the plan on Nov 15.
## Log          Dated lines the tool appends as the work moves.
```

### Critical Thinking Questions

5.  Why is the "Did NOT do" line in Model 2 often more valuable to the next agent than the done list?

   > *Hint: The done work is visible in the action log.  Where is the not-done work visible?*

6.  Write a **Next Safe Action** for your own project right now, checking both words (*next* and *safe*).  Which was harder?

7.  Compare this session-journal handoff with a PR review comment from *Coding Agents*.  What does the journal give you that a PR thread does not?

   > *Hint: One is scoped to a single change.  The other spans every change.  Consider what you would read six weeks from now, and where it lives.*

8.  Name one failure this file-based apparatus prevents that a team group chat does not, and one failure it still does not prevent.

---

# Part III: Open Studio

Use the rest of class on: (1) a lab that is not running (bring error + command + what you tried), (2) a project design decision you are stuck on, (3) your vault / personal setup, or (4) Section 4 below ([Local Agent Stack](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentDebugging)).

---

> **In-class stopping point.**  Finish Section 4, the Exercises, and the Reflection outside class before the next meeting.

---

## 4.  Do This Now (Self-Paced)

Pick `cs357-work` or your Project Thread repo:
1. Write `CHARTER.md` from a blank page: Mission, **five ranked values**, and Definition of success.  Compare it with the [example charter](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/CHARTER.md) afterwards.
2. Create `.ai/` with `CONTEXT.md`, `CURRENT_TASK.md`, and `SESSION.md`.
3. Write `AGENTS.md` with at least three real **Stop and ask** items and a pointer to `CHARTER.md`.
4. Commit everything before running an agent (your reversibility line).
5. Run `opencode` on one small task: have it read the three files, state its plan, and stop; reject if it violates a ranked value.
6. Let it work, then have it append a dated `.ai/SESSION.md` entry with a Next Safe Action.
7. Read and correct what it wrote, then commit.

*You've succeeded when:* you have a charter with ranked values, an agent-written session entry you edited, and one concrete sentence you caught and fixed.

## Exercises (Self-Paced)

1. **Traceability drill.**  Pick one file in your project and trace it upward: commit -> session entry/PR -> task -> charter goal.  Note the exact link that breaks.
   *You've succeeded when:* you have a complete four-link chain or name the missing document needed to close it.
2. **Read-only proof.**  Run an agent in a container with `raw/` mounted `:ro` and instruct it to edit a file there.  Capture the OS error.
   *You've succeeded when:* you have a transcript where the filesystem, not the model, refused the write.

## Reflection Prompt

- **Personal:** What did you decide to keep out of your vault, and did writing the contract change what you were willing to store?
- **Technical:** Between observability, isolation, and reversibility, if you could keep only two, which goes and what breaks first?
- **Societal:** Compare the privacy risk of keeping your thinking in one private repo you own against scattering it across five vendors' servers.

-> Coming Up Next: *Design First* turns your proposal into a design and protocol; *Agents That Talk* and *Observability, Traceability, and Handoff Protocols* put a second agent on the other end of today's record.

## Further Reading

- [`files/agent-templates/`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/README.md), the full set of course templates: charter, kickoff prompt, decision log, RFC (request for comments) skeleton, and the personal-assistant layer.  Compare your own charter and agent files with these after you have written them; they are an example, not a starting point.
- [Docker, Containers, and the Course Container](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker#1-images-and-containers), running an agent in a container whose mounts and network you choose, which is the boundary the read-only vault mount here relies on
- Obsidian: [obsidian.md](https://obsidian.md).  The vault is a folder; nothing here depends on the app.
- Andrej Karpathy, [`llm-wiki.md`](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (gist, April 2026): the "LLM wiki" pattern in the author's own words.  A curated, linked knowledge base maintained *with* a model rather than retrieved *by* one: raw sources in, entity pages out, an `index.md` you can navigate without embeddings, and ingest/query/lint as the three standing prompts.
- This course: [Memory, Context, and the Vault](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext#the-agentsmd-contract) builds the vault and the agent contract; [The Vault as Long-Term Memory](https://www.billmongan.com/Ursinus-CS357/Tutorials/MemoryAndContext#part-iii-the-vault-as-long-term-memory) is the step-by-step setup, including a section on standing up an LLM wiki inside your own vault.
- Tiago Forte.  *Building a Second Brain*.  The knowledge-management tradition this borrows from, written before agents could read your notes.
