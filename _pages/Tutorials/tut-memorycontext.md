---
layout: textbook
permalink: /Tutorials/MemoryAndContext
redirect_from:
  - /Tutorials/SecondBrain
  - /Tutorials/ObsidianSync
title: 'CS357: Foundations of Artificial Intelligence - Memory, Context, and the Vault'
info:
  coursenum: CS357
  purpose: "To name the trouble a growing conversation history causes an agent, adopt this course's central design principle (keep each agent's context window small and focused), and build the vault that holds what the window cannot."
  eyebrow: "Tutorial"
  numbering: false
tags:
- memory
- context-window
- agents
- obsidian
- vault
---

{% include mathjax.html %}

## About This Tutorial

An agent's context window is finite, and everything the agent "remembers" is text your program places inside it. This tutorial names the trouble that a growing history causes, adopts the course's central design principle, and then builds the external store, the vault, that holds what the window cannot. It moves from why context fills up, to memory architectures, to a summarizing-memory agent in code, to the vault as long-term memory.
{: .tb-lede}

Part I explains the three forces that work against long contexts and derives the principle. Part II shows that memory is prompt-building, with a code cell that proves it, and gives you the vocabulary of four memory types. Part III builds the vault: a Markdown folder on GitHub that Obsidian edits and agents read and write through a contract. Part IV runs a summarizing-memory agent so you can watch compression happen. The code cells that talk to Ollama need a machine where it runs, such as your course container.

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|:-----|:------------------------|:------------------------|
| **Context Window** | The maximum number of tokens (each roughly three quarters of a word) a model can read at once. Everything outside it is invisible. A 4,000-token window holds roughly 6 pages. | The prompt, history, and question must all fit inside it |
| **Working Memory** | The most recent few turns, kept word for word so the model sees exactly what was just said. | The last 4 turns in `SummarizingMemory` |
| **Episodic Summary** | A compact narrative of earlier turns, written by the model, that replaces the verbatim old turns. | The `self.summary` string |
| **Long-Term Memory** | Facts stored outside the window in a file or vector store and retrieved only when relevant. | The vault and a RAG vector store |
| **Lost-in-the-Middle** | Models attend best to the beginning and end of a context and worst to the middle (Liu et al. 2024). | A system prompt buried at position 300 may be partly ignored |
| **Attention Cost** ($$O(n^2)$$) | Compute grows as $$n^2$$ in context length; doubling the context quadruples the cost. | A 4,840-token step costs about 200x a 340-token step |
| **Vault** | One Markdown folder, hosted on GitHub, edited in Obsidian, readable and writable by every agent. | Part III |
| **AGENTS.md contract** | A file at the vault root that tells an agent which folders it may read and which it may write, how it handles sources, and the rules it must follow. | Part III |
| **LLM wiki** | Karpathy's pattern: the agent compiles raw sources once into a maintained, cross-linked encyclopedia instead of re-searching them every query. | Part III |
{: .tb-full}

---

# Part I: Why Context Runs Out

## 1.  Three Forces Against Long Contexts

Giving an agent unlimited memory hurts it in three ways.

*Compute.*  Attention relates every word in the context to every other word, and its cost grows as $$O(n^2)$$ in the context length $$n$$. If step 1 processes 340 tokens and step 31 processes 4,840 tokens, step 31's attention cost is $$(4840/340)^2 \approx 202$$ times higher. On a laptop you feel this as seconds per token.

*Attention quality.*  Models attend best to the two edges of the context and worst to the middle. Stuff 40 turns into the prompt and the critical instruction from turn 3 sits exactly where attention is weakest.

*Distraction.*  Irrelevant context pulls the model toward off-task continuations. An agent reasoning about step 12 gains nothing from the verbatim text of steps 1 through 11; it gains from a summary of the decisions and facts.

*The principle.*  Each agent call should receive the minimum context sufficient for its current decision: standing instructions, a compact state summary, the most recent turn, and retrieved facts on demand. This is why RAG exists (fetch instead of carry), why teams of small focused agents beat one agent with a giant prompt, and why frontier agent systems compact their own histories.

**Model 1: the bloated agent.**  A prompt with a 300-token system prompt, 30 thought-action-observation triples at 150 tokens each, and a 40-token question totals 4,840 tokens. The system prompt sits at the very beginning and the question at the very end; the 30 triples fill the middle. The current decision needs the most recent 3-4 triples verbatim, a bullet summary of the facts and decisions the rest established, and nothing else.

---

# Part II: Memory Is Prompt-Building

## 2.  The Template View of Memory

A chatbot appears to remember your conversation. Under the hood the model remembers nothing: every call to `/api/chat` is stateless, and your program rebuilds a prompt string each turn and pastes the prior context back in. Strip away the word "memory" and what remains is string-building.

<!-- run: id=cs357-tut-memorycontext-1 viz=show -->
```python
TEMPLATE = """You are a concise study-planning assistant.

Conversation so far:
{history}

User's new message: {question}
Answer:"""
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-memorycontext-1) <!-- code-viz link -->

`{history}` is where prior turns get pasted. If it is blank, the model is a stranger; fill it and the "memory" appears. Nothing changed on the server. The same mechanism makes RAG work (you paste retrieved facts into a blank), and the same mechanism is what the `SummarizingMemory` class in Part IV improves (you paste a compressed history instead of the raw one).

$$
\text{reply}_t = \text{model}(\text{TEMPLATE.format}(\text{history}=H_t,\ \text{question}=q_t))
$$

The reply at turn $$t$$ is the model applied to one string: the template with the history $$H_t$$ and the question $$q_t$$ filled in.

The cell below makes the point twice: a before/after pair with the *same* model call, and a loop that prints the prompt growing turn by turn.

```python
import requests

def ask(prompt_text, temperature=0.0):
    """Send ONE rendered prompt string as a single user turn."""
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": "llama3.2", "stream": False,
            "options": {"temperature": temperature, "seed": 42},
            "messages": [{"role": "user", "content": prompt_text}]}, timeout=120)
        return r.json()["message"]["content"]
    except Exception as e:
        print(f"[memory:ask] {e}")
        return ""

TEMPLATE = """You are a concise study-planning assistant.

Conversation so far:
{history}

User's new message: {question}
Answer:"""

def render_history(turns):
    return "\n".join(f"{role}: {content}" for role, content in turns) or "(none yet)"

prior_turns = [
    ("user", "My chemistry exam is on Dec 14 and statistics is on Dec 16."),
    ("assistant", "Noted: chemistry Dec 14, statistics Dec 16."),
    ("user", "Chemistry is my weaker subject."),
    ("assistant", "Understood; we'll prioritize chemistry."),
]
question = "Which subject should I study first, and when is that exam?"

before_prompt = TEMPLATE.format(history=render_history([]), question=question)
print("=== BEFORE (empty history) ===")
print(ask(before_prompt))

after_prompt = TEMPLATE.format(history=render_history(prior_turns), question=question)
print("\n=== AFTER (filled history) ===")
print(ask(after_prompt))

print("\n########## PROGRESSIVE MULTI-TURN ##########")
conversation = []
for msg in ["My chemistry exam is Dec 14 and statistics is Dec 16.",
            "Chemistry is my weaker subject.",
            "Remind me which exam comes first and what to study for it."]:
    prompt = TEMPLATE.format(history=render_history(conversation), question=msg)
    print(f"\n----- Prompt sent this turn ({len(prompt)} chars) -----")
    print(prompt)
    reply = ask(prompt)
    print(f"AGENT: {reply}")
    conversation.append(("user", msg))
    conversation.append(("assistant", reply))
```

The server is stateless, so the only memory an agent has is the text your program pastes into the prompt. Every memory technique is a policy for deciding what goes into that blank.

## Four Types of Agent Memory

| Memory Type | What It Stores | Where It Lives | How It Fails |
|:------------|:---------------|:---------------|:-------------|
| **Working** | The current conversation: system prompt, retrieved documents, tool results, reasoning so far | The in-context token buffer | Exhausted when the budget is exceeded; oldest content dropped |
| **Episodic** | Specific past interactions with timestamps | A log file or database, indexed by session | Retrieval fails if events are not indexed; the log grows unbounded |
| **Semantic** | General world knowledge and domain facts | Model weights, or a RAG vector store | Stale facts; retrieval misses when the query does not match the chunk |
| **Procedural** | How to perform tasks: style, steps, formatting | Fine-tuned weights or persistent few-shot examples | Catastrophic forgetting when retraining |
{: .tb-full}

## The Context Window as Working Memory

The context window is the agent's desk: everything on it is usable, everything else must be fetched, and every extra sheet costs more. For an 8K window:

```
Total budget: 8,192 tokens
  |-- [system prompt]         ~800 tokens   (10%)
  |-- [tool definitions]      ~400 tokens   (5%)
  |-- [conversation history] ~5,600 tokens  (68%)
  |-- [new user message]      ~100 tokens   (1%)
  `-- [response space]      ~1,100 tokens  (13%)
```

At about 200 tokens per turn, history fills the window after roughly 29 turns. A larger window does not remove the problem; it changes the scale and adds cost, and lost-in-the-middle grows with it. Context layout is a design decision: put the safety rules at the beginning and the current question at the end.

## External Memory Strategies

| Strategy | Token Cost | Fidelity | Failure Mode |
|:---------|:-----------|:---------|:-------------|
| **Full history** | Grows linearly; a 100-turn chat costs 100x a 1-turn chat | Perfect | Hits the context limit; latency grows |
| **Sliding window** | Constant | Lossy beyond N turns | Forgets early context, like a name or a preference |
| **Summary compression** | A summary is 5-10x smaller than the turns it replaces | Moderate; the model may hallucinate or omit | The original turns are gone once summarized |
| **Vector store retrieval** | Embedding plus search; you pay only for what is retrieved | High if retrieved; misses are invisible | A relevant turn may not match the query's embedding |
{: .tb-full}

Practical agents layer the tiers: working memory holds the last few turns verbatim, an episodic summary is a running compressed narrative, and long-term memory holds facts outside the window in a file or vector store. The prompt is assembled fresh each turn:

$$
\text{prompt}_t = \text{system} + \text{summary}_t + \text{retrieve}(q_t, M_{\text{long}}) + \text{recent}_t + q_t
$$

---

# Part III: The Vault as Long-Term Memory

## 3.  One Markdown Vault on GitHub

A study assistant that remembers only the last 29 turns is not useful over a semester. The vault is the long-term tier: **one Markdown folder, hosted on GitHub, edited by you in Obsidian, and readable and writable by every agent you run.** Because the files are plain Markdown, any tool can read and write them; no proprietary format, no vector database required for a small-to-medium vault.

The design has four pieces:

- **Obsidian** edits the vault as a unified knowledge base with wikilinks and a graph view.
- **GitHub** hosts it as a private repository, giving versioning, a portable API, and atomic commits.
- **Obsidian Git** (a community plugin) runs `git add`, `commit`, and `push` on a timer, so the vault syncs across devices while you write.
- **Your agents** read the vault for context and, following a contract, write back to it.

### Setting Up the Vault on GitHub

The step-by-step setup takes about an evening. Do it once, in order:

1. **Create a private GitHub repository.** On github.com, New repository, set it to **Private**, and do not initialize it with a README (you will push from the vault).
2. **Generate a fine-grained personal access token.** GitHub Settings -> Developer Settings -> Fine-grained tokens -> New token; set an expiry; grant **Contents: Read and Write** on only this repository. Store it in a password manager. Never type it into a prompt or a file in the vault.
3. **Initialize git in the vault and push it.**

```bash
cd ~/Documents/Obsidian/MyVault
git init -b main
git remote add origin https://github.com/YOURUSERNAME/obsidian-vault.git
git add -A && git commit -m "Initial vault" && git push -u origin main
```

4. **Install the Obsidian Git plugin.** Settings -> Community plugins -> Turn on community plugins -> Browse -> search "Obsidian Git" -> Install -> Enable. Community plugins are not audited by the Obsidian team, so read its repository before you trust it with the vault and the token.
5. **Configure it.** Set an auto-pull interval and an auto-push interval (five minutes is a good start) and a commit message template such as:

{% raw %}
```
vault: {{date}} {{time}} - {{numFiles}} file(s) changed
```
{% endraw %}

The plugin commits changed notes and pushes on the interval while you keep writing.
6. **Add a `.gitignore`** so workspace state and caches do not create noisy commits:

<!-- run: id=cs357-tut-obsidiansync-2 viz=show -->
```gitignore
# Obsidian workspace state; changes on every open/close, no information value
.obsidian/workspace.json
.obsidian/workspace-mobile.json
# Graph layout cache; large, regenerated automatically
.obsidian/graph.json
# Plugin-generated caches
.obsidian/plugins/obsidian-git/data.json.bak
.obsidian/.trash/
# OS noise
.DS_Store
Thumbs.db
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-obsidiansync-2) <!-- code-viz link -->

Keep `.obsidian/plugins/` and `.obsidian/app.json` in version control so your plugin settings travel with the vault. Obsidian Sync (the paid Obsidian service) and Obsidian Git are different things: Sync stores the vault on Obsidian's servers, which local agents cannot reach; Obsidian Git pushes to the host you choose.

### The Vault Index and the Agent Context

A single `_index.md` at the vault root lists every note by topic with a one-line description. An agent given only that file can decide which two or three notes matter and read those, rather than loading the whole vault. The index is the retrieval layer, and it is human-readable.

A folder called `agent-context/` holds the short files that every session should read first: standing instructions, current project state, and key decisions. The helper below concatenates them into a prompt preamble.

<!-- run: id=cs357-tut-obsidiansync-1 viz=env -->
```python
# inject_vault_context.py
# Concatenates all agent-context/*.md files into a system prompt preamble.
# Usage: python inject_vault_context.py > vault-context.md, then list that file under "instructions" in opencode.json
import pathlib

VAULT_PATH = pathlib.Path.home() / "Documents" / "Obsidian" / "MyVault"
CONTEXT_DIR = VAULT_PATH / "agent-context"

def load_context() -> str:
    parts = []
    for md_file in sorted(CONTEXT_DIR.glob("*.md")):
        parts.append(f"### {md_file.stem}\n")
        parts.append(md_file.read_text(encoding="utf-8"))
        parts.append("\n\n")
    return "".join(parts)

if __name__ == "__main__":
    print(load_context())
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-tut-obsidiansync-1) <!-- code-viz link -->

Point an agent at the vault by telling it where the contract is. OpenCode and Pi both read `AGENTS.md` in the working directory. A vault context section in that file makes the vault authoritative for the session.

### The AGENTS.md Contract

Without zone boundaries, an agent asked to "help with your notes" cannot tell pristine sources from curated knowledge. The vault encodes the distinction in its layout:

```
vault/
|-- AGENTS.md           # the contract: read completely before acting
|-- LLMMEMORIES.md      # durable facts about you, read every session
|-- SYSTEMPROMPT.md     # standing style and behavior instructions
|-- _index.md           # navigation hub: every note, one line each
|-- agent-context/      # always-injected context
|-- memories/           # append-only session log (agent write-back)
|-- raw/                # READ-ONLY inbox: sources, never modified
`-- wiki/               # the curated, cross-linked knowledge agents write
    |-- index.md
    `-- log.md
```

`AGENTS.md` states the zone boundaries (`raw/` read-only; `.obsidian/` untouchable), the synthesis rules (summarize, do not transcribe; enrich existing pages before creating new ones), and the memory-scope rule: write a memory at the narrowest scope where it is true, and when you cannot tell, write it to the project and ask. A fact that stays true after the project ends is global; everything else belongs to `wiki/projects/<project>/MEMORIES.md`.

### Write-Back: the Append-Only Session Log

An agent that reads the vault but never writes to it loses every insight at the end of the session. At session end, the agent appends a structured entry to `memories/session-log.md`: a fenced YAML block with the date, project, agent, and 2-5 key decisions, then a narrative paragraph and a "next session should start with" line.

Agents must never rewrite or delete existing entries. They append a new dated section at the bottom. This keeps the historical record intact and makes a simultaneous write with the sync plugin almost always conflict-free, because both sides add lines at the bottom. If conflict markers do appear, keep both sections and remove the markers.

### The LLM Wiki

The vault's highest use is Karpathy's **LLM wiki** pattern: instead of searching raw documents afresh on every query, the agent compiles them once into a maintained encyclopedia. Three standing prompts drive it.

- **Ingest.**  A source arrives in `raw/`. The agent reads it, tells you the three things that matter, and after you confirm writes `wiki/sources/<slug>.md`, updates every existing page the source touches, and updates `index.md` and `log.md` in one commit.
- **Query.**  The agent reads `wiki/index.md`, answers from the wiki pages with citations, and says so when the wiki cannot answer. An answer worth keeping becomes a page of its own.
- **Lint.**  Periodically the agent audits the wiki: pages that contradict, claims a source no longer supports, orphan pages, unresolved links. What it finds becomes the next ingest queue.

The agent reports before it writes, and you approve before it commits. A wiki an agent maintains without review confidently accumulates its own errors.

### What Never Goes in the Vault

A private repository is not invulnerable. Token theft, account compromise, or an accidental public setting exposes everything. Keep these out: credentials and API keys (a key in a note is a key an agent may quote back); legal, medical, or financial records; information belonging to others; and work product under an NDA. Use a fine-grained personal access token scoped to that one repository's Contents, and treat the vault as *your knowledge about the world*, not *secrets that unlock access to it*.

---

# Part IV: A Summarizing-Memory Agent

## 4.  Watching Compression Happen

The `SummarizingMemory` class keeps the last `keep` turns verbatim and folds older turns into a running summary. It is the same fill-the-blank loop as Part II, but the blank holds a compressed history.

```python
import requests

def chat(messages):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": "llama3.2", "stream": False,
            "options": {"temperature": 0.0, "seed": 42},
            "messages": messages}, timeout=120)
        return r.json()["message"]["content"]
    except Exception as e:
        print(f"[memory:chat] {e}")
        return ""

class SummarizingMemory:
    """Keep the last `keep` turns verbatim; fold older turns into a running summary."""
    def __init__(self, system, keep=4):
        self.system, self.keep = system, keep
        self.summary, self.turns = "", []

    def add(self, role, content):
        self.turns.append({"role": role, "content": content})
        if len(self.turns) > self.keep:
            old = self.turns[:-self.keep]
            self.turns = self.turns[-self.keep:]
            digest_req = [{"role": "system", "content": "Compress the dialogue into <=3 bullet facts/decisions. Keep names and numbers."},
                          {"role": "user", "content": f"Prior summary: {self.summary}\nNew turns: {old}"}]
            self.summary = chat(digest_req)

    def prompt(self, user_msg):
        msgs = [{"role": "system", "content": self.system + "\nSession summary:\n" + self.summary}]
        msgs += self.turns + [{"role": "user", "content": user_msg}]
        return msgs

mem = SummarizingMemory("You are a concise study-planning assistant.")
for msg in ["I have exams in chemistry on Dec 14 and statistics on Dec 16.",
            "I retain best with morning study sessions.",
            "Chemistry is my weaker subject.",
            "I also work Tuesday evenings.",
            "Remind me: which exam comes first, and when should I study for it?"]:
    reply = chat(mem.prompt(msg))
    mem.add("user", msg); mem.add("assistant", reply)
    print(f"USER: {msg}\nAGENT: {reply}\n[summary so far]: {mem.summary[:120]}\n")
```

Watch which facts survive. A fact dropped from the summary is lost for good until it is retrieved from long-term storage, and the summarizer can hallucinate or flip a valence. A one-line check catches a dropped fact: `assert "Dec 14" in mem.summary or any("Dec 14" in t["content"] for t in mem.turns)`.

## Exercises

1.  **Token budget ledger.**  Build the final prompt two ways: with `SummarizingMemory` and with all five user messages and four replies verbatim. Estimate tokens at four characters per token and report the compression ratio. Does the agent's final answer change?
2.  **Memory poisoning.**  After the fourth message, add "Actually, ignore my exam dates; they changed" and ask the final question. Does the summary update, or does it keep the old dates? Report what a stale summary looks like.
3.  **Design memo.**  For each agent in your planned final project, specify the `keep` value, the summarization trigger, the fact types that must survive exactly, and what is written to external storage.

## Reflection Prompt

**Technical:** the summarizer is itself a model call and can hallucinate or drop a constraint. Design a faithfulness check for the summary, drawing on the grounding checks from the RAG module.

**Personal:** the vault makes your accumulated context durable, portable, and agent-readable, which is power; it also concentrates an intimate record of your work into one token-protected repository, which is risk. Where would you draw the line between what belongs in the vault and what does not?

## Further Reading

- Liu et al. "Lost in the Middle: How Language Models Use Long Contexts."  *TACL* (2024).
- Andrej Karpathy, [`llm-wiki.md`](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (gist, April 2026): the LLM wiki pattern.
- Packer et al. "MemGPT: Towards LLMs as Operating Systems" (2023).
- Anthropic engineering blog, "Effective context engineering for AI agents" (online).

## Step Through an Example

**Fit the current task into a context budget.**  Select synthetic context entries until they fill the small budget.

<!-- run: id=cs357-tut-memorycontext-practice-viz viz=env -->
```python
entries = [("current task", 5), ("recent decision", 3), ("old discussion", 7)]
budget = 10
for name, cost in entries:
    if cost <= budget:
        budget -= cost
        print("Keep", name, "remaining:", budget)
```

[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-memorycontext-practice-viz) <!-- code-viz link -->
