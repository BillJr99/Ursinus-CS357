<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-localai.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Running Your Own AI: Ollama, OpenWebUI, and Private Local Models

Every model you have used so far ran on someone else's server.  Today that stops.  Each team stands up a private AI stack: **Ollama** serves models, **OpenWebUI** is the chat interface, and the **REST API** is what your agents call all semester.  We move from why local, to installation, to the API.

> **Before class: the 10-minute pre-install checklist**
>
> 1.  Install Ollama: https://ollama.com/download
> 2.  Run `ollama pull llama3.2` (about 2 GB) on a good connection.
> 3.  Bring the output of `ollama list` to class.
>
> In class we verify installs and fix stragglers.  Docker/OpenWebUI is optional.

**Learning Goals:**
- Explain the case for running a model locally: cost, privacy, and control.
- Install Ollama, pull a model, and confirm the server answers.
- Call the local server's REST API from your own code.
- Read your hardware and set temperature in your own chatbot.

---

## Directions and Group Roles

Work in your POGIL team with rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  The Manager keeps the install moving, the Recorder logs every command and error, the Presenter demos your stack, and the Reflector notes friction points.  After class, respond to the reflective prompt.

---

## Key Concepts

| Term | Plain-English Definition | Example You'll See Today |
|------|--------------------------|--------------------------|
| Ollama | Downloads model files and serves them as a local web API, with no account or internet needed at use time | `ollama run llama3.2 "Say hello"` answers in seconds |
| OpenWebUI | A browser chat interface that connects to your local Ollama server | Chat at `http://localhost:3000`; nothing leaves your machine |
| REST API | A standard way for programs to talk over a network with URLs and JSON | `requests.post("http://localhost:11434/api/chat", json={...})` |
| Quantization | Stores each weight in fewer bits, trading a little accuracy for the ability to run on ordinary hardware | A 4-bit 8B model takes about 4 GB instead of 16 GB |
| Parameter count | The number of weights in a model, roughly tracking capability, memory, and speed | llama3.2 has about 3 billion; llama3:70b has 70 billion |
| Tokens per second | How fast a model writes; one token is roughly a word or word-piece | Time a 100-word generation to measure it |
| Temperature | A sampling setting you control.  Near 0 the model takes the top candidate every time; near 1 it reaches further down the list | The **Advanced Params** panel in OpenWebUI and the `options` block in Python |
| `host.docker.internal` | A hostname Docker resolves, from inside a container, to the machine the container runs on | An agent in a container reaches your laptop's Ollama at `http://host.docker.internal:11434` |
| API key (OpenWebUI) | A token from your own OpenWebUI server that identifies you to it.  Not a payment credential; Ollama needs none | `OPENWEBUI_API_KEY`, minted in Section 3b |
| Conversation history file | A file, here `history.json`, where your program saves the message list after each turn | Deleting `history.json` in Step 2 and watching the model forget your name |
| Permission gate | A check in your code, on the only path that runs a command, that a model's reply cannot skip | The `Type YES to allow it` prompt in Step 5 |

---

## Today's Plan

Anything marked self-paced is for outside class, and nothing graded assumes it.

1. Part I, why local at all
2. Section 3 and 3a: the install checklist and the `curl` probe
3. Part IIb, the five steps: prompt, remember, iterate, skill, command
4. Section 3c, the temperature dial
5. Reflection prompt, and what to post before next session

Sections 3b (API key), 3d (opencode wiring), and the two-model comparison are self-paced.

---
# Part I: Why Run Models Locally?

## 1.  The Case for Local

A cloud service sends prompts off the machine; a local model does not.  For student records, health information, FERPA or IRB work, local inference is often the only responsible choice.  It also has no per-token bill, no rate limits and no surprise deprecations, and you pin the version.  The tradeoff is capability: a laptop model handles formatting, extraction, drafting, classification and retrieval, while multi-step reasoning, broad knowledge and creative work may need a frontier model.

**A fallback for a weak laptop.**  Local models stay the main route for this course.  If your machine cannot run Ollama well, because of an old processor, less than about 8 GB of memory, or too little free disk, a free research cloud machine such as Jetstream2 can host the model instead.  Ask your instructor for the current fallback before you spend a class period on upgrades, and never put a credential in the repository.

## 2.  What a Model File Is

A model file is weights plus metadata.  Its size follows the parameter count $N$ and bits per weight:

$$
\text{size} \approx N_{\text{params}} \times \frac{\text{bits}}{8} \text{ bytes}
$$

An 8B model at 4-bit is about 4 GB.  Quantization trades some accuracy for running on commodity hardware.

A team wants to run a 70B-parameter model quantized to 4 bits on a laptop with 16 GB of RAM.  The approximate memory needed for weights alone is:

[( )] About 8 GB, so it fits comfortably
[(X)] About 35 GB, so it does not fit; choose a smaller model or a machine with more RAM
[( )] About 70 GB regardless of quantization
[( )] Quantization makes memory use independent of parameter count

> **Common Misconception:** "A 4-bit model is four times worse than a 16-bit one."  The loss is usually small.  The serious drop is at 2-bit and below; choose by what fits in RAM, not by fear.

---

# Part II: The Build

## 3.  Install Checklist

Follow the sequence as a team; the Recorder logs each step's exact error, hypothesis and test.

```
1. Install Ollama:        https://ollama.com/download
2. Pull a small model:    ollama pull llama3.2
3. Sanity check (CLI):    ollama run llama3.2 "Say hello in five words."
4. Confirm the API:       curl http://localhost:11434/api/tags
5. (Optional) OpenWebUI:  docker run -d -p 3000:8080 \
     -v open-webui:/app/backend/data \
     --name open-webui ghcr.io/open-webui/open-webui:main
6. Browse to http://localhost:3000 and connect it to Ollama.
7. (If you set up OpenWebUI) Mint an API key: Settings -> Account -> API Keys.
```

## 3a.  When It Says "Connection Refused"

Nearly every failure is one of three things; none means the install is broken.  Work in this order.

**One: wrong machine.**  `localhost` means the computer the program runs on.  Inside a container it means the container, where nothing listens.

| Where your code runs | The address for Ollama |
|---|---|
| Directly on your laptop | `http://localhost:11434` |
| Inside a Docker container | `http://host.docker.internal:11434` |

**Two: Ollama binds to itself.**  It defaults to `127.0.0.1`; restart it as:

```
OLLAMA_HOST=0.0.0.0 ollama serve
```

Any machine that can reach port 11434 can now use your models; think twice on shared wifi.

**Three: Linux lacks that hostname.**  Docker Desktop provides `host.docker.internal`; Linux Engine does not:

```
docker run --add-host=host.docker.internal:host-gateway ...
```

> **Prove where the problem is:** `curl http://localhost:11434/api/tags`.  JSON means the server is fine and the client is wrong; refusal means unreachable from where you ask.  The [Docker tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker) works the container case end to end.

## 3b.  Mint Your API Key Now (self-paced)

Do this today; later labs assume the key.  In OpenWebUI: **Settings -> Account -> API Keys -> Create new key.**  Store it as an environment variable, not in a notebook:

```
export OPENWEBUI_API_KEY="sk-your-key-here"      # macOS, Linux, WSL
setx OPENWEBUI_API_KEY "sk-your-key-here"        # Windows, native shell
```

- This key authenticates you to your own server; it is not a payment credential.
- Ollama needs no key at all.

> **You've succeeded when** `curl http://localhost:11434/api/tags` returns JSON and `[ -n "$OPENWEBUI_API_KEY" ] && echo set` prints `set`.  Check that way, never by echoing the key.

---

The cell below sends one message to your Ollama server with Python's `requests` library, then lists your downloaded models.

## Code Cell

> **Runs on your machine, not here.**  Copy it into your course container and run it there.

```python
import requests

def chat(prompt, model="llama3.2", temperature=0.7):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": temperature},
            "messages": [{"role": "user", "content": prompt}]}, timeout=120)
        return r.json()["message"]["content"]
    except Exception as e:
        print(f"[localai:chat] {e}")
        import traceback; traceback.print_exc()
        return ""

print(chat("In one sentence, confirm you are running locally."))

# List the models your server currently has
try:
    tags = requests.get("http://localhost:11434/api/tags", timeout=10).json()
    for m in tags.get("models", []):
        print(m["name"], round(m["size"] / 1e9, 2), "GB")
except Exception as e:
    print(f"[localai:tags] {e}")
    import traceback; traceback.print_exc()
```

---

## Model: Reading the Hardware

While a long generation runs, open your system monitor (Activity Monitor, Task Manager, or `htop`) and watch which resources spike.

### Critical Thinking Questions

1.  Which resource saturates during generation: CPU, GPU, memory, or disk?  What does that tell you about the bottleneck of local inference on your hardware?

   > *Hint: With a GPU, watch its memory; without one, the CPU pegs.*

2.  Disconnect from the network and repeat a prompt.  What data left your machine during the offline run, and why does that matter for the FERPA and IRB scenarios in Section 1?

   > *Hint: Offline, the only data path is CPU/GPU to RAM.*

## 3c.  Turn the Dial: Temperature in Your Own Chatbot

Temperature is the setting that matters most.  At each step the model ranks next words; near 0 it takes the top candidate, near 1 it reaches down.  Only the picking changes.  The math is in [Why Different Answers Every Time?](https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature).

### Where the dial lives

| Where | How to set it |
|-------|---------------|
| **OpenWebUI**, per conversation | Open a chat, click **controls**, expand **Advanced Params**, drag **Temperature** |
| **OpenWebUI**, per model | **Workspace &rarr; Models &rarr;** (your model) **&rarr; Advanced Params** |
| **The Ollama CLI** | In `ollama run llama3.2`, type `/set parameter temperature 0` |
| **Your Python code** | The `"options": {"temperature": ...}` block in the cell above |

The Python argument and the OpenWebUI slider are the same knob.

### Do this now

1.  Pick a prompt with room to vary, such as `"Write two sentences of advice for a first-year student."`
2.  At temperature **0**, send it **three times**, a fresh chat each time.  The Recorder logs all three.
3.  At temperature **1**, send it **three more times**, fresh chat each time.  Log those too.
4.  Compare: how much did the **wording** change, and how much did the **advice itself** change?

> **You've succeeded when** your log shows six answers, and your team can state in one sentence what changed and what stayed the same.

### Critical Thinking Questions

3.  At temperature 0, were your three answers identical, or merely very similar?  If they differed at all, what does that tell you about "deterministic" as a promise?

   > *Hint: Other things can move: which machine served the request, how numbers round on your hardware.  Temperature 0 buys repeatability, not a guarantee.*

> **Common Misconception:** "Low temperature makes the answers accurate."  At 0 the model states the same wrong fact every time; lower temperature makes it repeatable, not right.

## 3d.  Point opencode at Your Local Model (self-paced)

opencode reads `opencode.json` from the repository root (project) or your home directory (every project); the two merge.

| System | Project | Global |
|---|---|---|
| macOS, Linux, WSL2 Ubuntu | `opencode.json` at the repository root | `~/.config/opencode/opencode.json` |
| Windows | `opencode.json` at the repository root | `%USERPROFILE%\.config\opencode\opencode.json` |

```json
{
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "llama3.2": { "name": "llama3.2 (local)" }
      }
    }
  }
}
```

`npm` names the adapter; Ollama serves an OpenAI-compatible API.  `baseURL` is `localhost` here and `http://host.docker.internal:11434/v1` in the container.  There is **no API key**.  Provider and model keys join with a slash, so this defines `ollama/llama3.2` in `/models`.  Adding a provider is a file edit; restart opencode.  The full walkthrough is [End-to-End OpenCode Setup](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs#part-i-one-anatomy-many-tools).

## 4.  Multi-Turn Conversations: Managing the Message List

The server is stateless.  You remember by keeping a running `messages` list and resending it each call: append the user turn, send the list, append the reply.

## Code Cell

> **Runs on your machine, not here.**  Copy it into your course container and run it there.

```python
import requests

def chat(messages, model="llama3.2", temperature=0.7):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": temperature},
            "messages": messages}, timeout=120)
        return r.json()["message"]        # the whole assistant message dict
    except Exception as e:
        print(f"[localai:chat] {e}")
        import traceback; traceback.print_exc()
        return {"role": "assistant", "content": ""}

# The conversation state we manage by hand:
messages = [{"role": "system", "content": "You are a concise assistant."}]

def say(user_text):
    messages.append({"role": "user", "content": user_text})   # 1. append the user turn
    reply = chat(messages)                                     # 2. send the WHOLE history
    messages.append(reply)                                     # 3. append the reply back on
    print("USER:", user_text)
    print("ASSISTANT:", reply["content"], "\n")

say("My name is Sam and I am planning a trip to Iceland.")
say("What is one thing I should pack?")     # note: this turn never says 'Iceland'...
say("Remind me, what is my name?")         # ...yet the model still knows, from the resent history

print(f"[the message list now holds {len(messages)} entries]")
```

The last question never mentions Iceland or Sam; the history carries it.  Delete `messages.append(reply)` and the model goes amnesiac.

**OpenWebUI** accepts the same growing `messages` array; only the URL, an auth header and the response path change:

> **Runs on your machine, not here.**  Copy it into your course container and run it there.

```python
# r = requests.post("http://localhost:3000/api/chat/completions",
#                   headers={"Authorization": f"Bearer {API_KEY}"},
#                   json={"model": "llama3.2", "messages": messages})
# reply = r.json()["choices"][0]["message"]   # OpenWebUI/OpenAI nests it under choices[0]
```

Everything else stays the same.

## Model: The Growing Context

### Critical Thinking Questions

4.  Every turn resends the entire history, so a 20-turn chat re-sends turns 1-19 again on turn 20.  As the conversation grows, what happens to the tokens processed per turn?

   > *Hint: If each turn adds about the same number of tokens, the total sent by turn $N$ grows like $1 + 2 + \dots + N$.  Linear or quadratic?*

5.  Every model has a fixed **context window**.  What happens when your `messages` list exceeds it?  Name two strategies to stay under the limit without deleting the earliest turns.

   > *Hint: Drop old turns, or replace them with a short summary.  Which preserves more of what mattered?*

> **Common Misconception:** "The server remembers the conversation."  It keeps nothing between calls; memory is the list you resend.  Past the context window the oldest turns fall off the front, the problem *Memory and the Small Context Window* solves.

---

# Part IIb: Build It in Five Small Steps

Each step is its own file, adds one idea, and marks new lines `# NEW`.  Run each before opening the next.

| Step | File | The one new idea | What it looks like in opencode |
|---|---|---|---|
| 1 | `step1_prompt.py` | Send a prompt from code and read the reply | Typing a message in the TUI |
| 2 | `step2_remember.py` | Save the conversation to a file | `.ai/MEMORY.md` in the `instructions` list |
| 3 | `step3_iterate.py` | Loop: read, send, save, repeat | The chat session itself |
| 4 | `step4_skill.py` | Read a `SKILL.md` into the system prompt | `.agents/skills/` |
| 5 | `step5_command.py` | Let the model ask for a command, and ask the person first | `"bash": {"*": "ask"}` in `opencode.json` |

By the end you have written the core of every coding agent you have used.

> **Setup, once.**  Make a folder, `cd` into it, and check `curl http://localhost:11434/api/tags`; "connection refused" sends you back to Section 3a.

## 4a.  Step 1: Prompt

`chat()` sends messages and returns one; write it once.  It takes a *list*, which pays off in Step 2, and reads `OLLAMA_URL`, so one file works anywhere.

## Code Cell

> **Runs on your machine, not here.**  Copy it into a file in your course folder.  Inside a container, `export OLLAMA_URL=http://host.docker.internal:11434` first (Section 3a).

```python
import os, requests

# In a container, set OLLAMA_URL=http://host.docker.internal:11434 (Section 3a explains why)
OLLAMA_URL = os.environ.get("OLLAMA_URL", "http://localhost:11434")
MODEL = os.environ.get("OLLAMA_MODEL", "llama3.2")

def chat(messages, temperature=0.7):
    try:
        r = requests.post(f"{OLLAMA_URL}/api/chat", json={
            "model": MODEL, "stream": False,
            "options": {"temperature": temperature},
            "messages": messages}, timeout=120)
        r.raise_for_status()
        return r.json()["message"]        # {"role": "assistant", "content": "..."}
    except Exception as e:
        print(f"[step1:chat] {e}")
        import traceback; traceback.print_exc()
        return {"role": "assistant", "content": ""}

reply = chat([{"role": "user", "content": "In one sentence, what is a local model?"}])
print(reply["content"])
```

Run `python step1_prompt.py`; one sentence is success.  A `[step1:chat]` error means the server was not where the code looked.

## 4b.  Step 2: Remember, by Saving a File

The server keeps nothing, so write `messages` to `history.json` after each turn and read it back at startup.  The message comes from the command line; run it twice.

## Code Cell

> **Runs on your machine, not here.**  Copy it into a file in your course folder.  Inside a container, `export OLLAMA_URL=http://host.docker.internal:11434` first (Section 3a).

```python
import os, sys, json, requests

OLLAMA_URL = os.environ.get("OLLAMA_URL", "http://localhost:11434")
MODEL = os.environ.get("OLLAMA_MODEL", "llama3.2")
HISTORY = "history.json"                                   # NEW: the memory lives here

def chat(messages, temperature=0.7):
    try:
        r = requests.post(f"{OLLAMA_URL}/api/chat", json={
            "model": MODEL, "stream": False,
            "options": {"temperature": temperature},
            "messages": messages}, timeout=120)
        r.raise_for_status()
        return r.json()["message"]
    except Exception as e:
        print(f"[step2:chat] {e}")
        import traceback; traceback.print_exc()
        return {"role": "assistant", "content": ""}

def load_history():                                        # NEW
    try:
        with open(HISTORY, encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return [{"role": "system", "content": "You are a concise assistant."}]

def save_history(messages):                                # NEW
    with open(HISTORY, "w", encoding="utf-8") as f:
        json.dump(messages, f, indent=2)

messages = load_history()
messages.append({"role": "user", "content": " ".join(sys.argv[1:]) or "Hello!"})
reply = chat(messages)
messages.append(reply)
save_history(messages)                                     # NEW: write it down before we exit
print(reply["content"])
print(f"[{HISTORY} now holds {len(messages)} messages]")
```

Run it three times:

```bash
python step2_remember.py "My name is Sam.  Please remember it."
python step2_remember.py "What is my name?  One word."
rm history.json          # Windows PowerShell: Remove-Item history.json
python step2_remember.py "What is my name?  One word."
```

Open `history.json` between runs: it is the memory.  Success is "Sam" on the second run and silence after `rm`.

> **Common Misconception:** "The model remembered Sam."  Your program read a file.  Same mechanism as `.ai/MEMORY.md`.

## 4c.  Step 3: Iterate with a Loop

The loop repeats: read a line, append, send the whole list, append and save the reply.  `/forget` deletes the memory file; `/quit` exits.

## Code Cell

> **Runs on your machine, not here.**  Copy it into a file in your course folder.  Inside a container, `export OLLAMA_URL=http://host.docker.internal:11434` first (Section 3a).

```python
import os, json, requests

OLLAMA_URL = os.environ.get("OLLAMA_URL", "http://localhost:11434")
MODEL = os.environ.get("OLLAMA_MODEL", "llama3.2")
HISTORY = "history.json"

def chat(messages, temperature=0.7):
    try:
        r = requests.post(f"{OLLAMA_URL}/api/chat", json={
            "model": MODEL, "stream": False,
            "options": {"temperature": temperature},
            "messages": messages}, timeout=120)
        r.raise_for_status()
        return r.json()["message"]
    except Exception as e:
        print(f"[step3:chat] {e}")
        import traceback; traceback.print_exc()
        return {"role": "assistant", "content": ""}

def load_history():
    try:
        with open(HISTORY, encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return [{"role": "system", "content": "You are a concise assistant."}]

def save_history(messages):
    with open(HISTORY, "w", encoding="utf-8") as f:
        json.dump(messages, f, indent=2)

messages = load_history()
print("Type a message.  /forget erases the memory file, /quit exits.")
while True:                                                # NEW: the loop
    user_text = input("you> ").strip()
    if user_text == "/quit":
        break
    if user_text == "/forget":
        if os.path.exists(HISTORY):
            os.remove(HISTORY)
        messages = load_history()
        print("[memory erased]")
        continue
    messages.append({"role": "user", "content": user_text})
    reply = chat(messages)
    messages.append(reply)                                 # delete this line to see amnesia
    save_history(messages)
    print("model>", reply["content"])
```

Tell the model your color, ask it back, then `/forget` and ask again.  Comment out the marked line and talk three turns: success is recall before `/forget` and none after.

> **Watch out.**  A small model can miss a fact in its history; if the fact is in `history.json`, your code worked.

## 4d.  Step 4: Use a Skill

A skill is a Markdown file.  Step 4 reads it, strips front matter, and puts the body in the system prompt (Route 3 from *Skills*).

Create the skill:

```bash
mkdir -p .agents/skills/terse-helper
cat > .agents/skills/terse-helper/SKILL.md <<'EOF'
---
name: terse-helper
description: Answer in at most two sentences, and end every answer with a "Next step:" line.
---
# Terse Helper

1.  Answer in at most two sentences.
2.  End every answer with one line that starts with "Next step:".
3.  If you do not know, say "I don't know" rather than guessing.
EOF
ls .agents/skills/terse-helper/SKILL.md
```

## Code Cell

> **Runs on your machine, not here.**  Copy it into a file in your course folder.  Inside a container, `export OLLAMA_URL=http://host.docker.internal:11434` first (Section 3a).

```python
import os, json, requests

OLLAMA_URL = os.environ.get("OLLAMA_URL", "http://localhost:11434")
MODEL = os.environ.get("OLLAMA_MODEL", "llama3.2")
HISTORY = "history.json"
SKILL = os.path.join(".agents", "skills", "terse-helper", "SKILL.md")   # NEW

def chat(messages, temperature=0.7):
    try:
        r = requests.post(f"{OLLAMA_URL}/api/chat", json={
            "model": MODEL, "stream": False,
            "options": {"temperature": temperature},
            "messages": messages}, timeout=120)
        r.raise_for_status()
        return r.json()["message"]
    except Exception as e:
        print(f"[step4:chat] {e}")
        import traceback; traceback.print_exc()
        return {"role": "assistant", "content": ""}

def strip_front_matter(text):                              # NEW: same helper as the Persona Pipeline
    lines = text.splitlines()
    if not lines or lines[0].strip() != "---":
        return text.strip()
    for i in range(1, len(lines)):
        if lines[i].strip() == "---":
            return "\n".join(lines[i + 1:]).strip()
    return text.strip()

def load_skill(path):                                      # NEW: a skill is a file we read
    try:
        with open(path, encoding="utf-8") as f:
            return strip_front_matter(f.read())
    except FileNotFoundError as e:
        print(f"[step4:load_skill] no skill at {path}: {e}")
        return ""

def load_history():
    try:
        with open(HISTORY, encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return [{"role": "system", "content": ""}]

def save_history(messages):
    with open(HISTORY, "w", encoding="utf-8") as f:
        json.dump(messages, f, indent=2)

messages = load_history()
system = "You are a concise assistant."
skill = load_skill(SKILL)
if skill:
    system += "\n\nFollow these rules exactly:\n\n" + skill  # NEW: the skill joins the system prompt
messages[0] = {"role": "system", "content": system}        # re-read on every start
print(f"[skill loaded: {bool(skill)}]  /quit exits.")
while True:
    user_text = input("you> ").strip()
    if user_text == "/quit":
        break
    messages.append({"role": "user", "content": user_text})
    reply = chat(messages)
    messages.append(reply)
    save_history(messages)
    print("model>", reply["content"])
```

`strip_front_matter` matches the Persona Pipeline helper, and the prompt is rebuilt each start, so edits apply next run.  Success is `[skill loaded: True]` and every answer ending `Next step:`.

> **Common Misconception:** "opencode loads skills the same way."  Here the body goes into every prompt; opencode reads the `description` first and loads the body only on a match.

## 4e.  Step 5: Execute a Command, With Permission

In Step 5 the model can act.  The protocol is `RUN: <command>`; the code prints it and runs it only after the person types `YES`, returning the output as an Observation.  `shlex.split` plus `subprocess.run` without a shell means nothing interprets `|`, `;`, `&&` or `>`, so a model cannot chain a second command.

## Code Cell

> **Runs on your machine, not here.**  Copy it into a file in your course folder.  Inside a container, `export OLLAMA_URL=http://host.docker.internal:11434` first (Section 3a).

```python
import os, re, json, shlex, subprocess, requests

OLLAMA_URL = os.environ.get("OLLAMA_URL", "http://localhost:11434")
MODEL = os.environ.get("OLLAMA_MODEL", "llama3.2")
HISTORY = "history.json"
SKILL = os.path.join(".agents", "skills", "terse-helper", "SKILL.md")
TOOL_RULE = ("You can ask to run one shell command.  To do that, reply with exactly one line: "
             "RUN: <command>.  You will then receive its output as an Observation.  "
             "Otherwise, answer normally.")                # NEW: tell the model the protocol

def chat(messages, temperature=0.7):
    try:
        r = requests.post(f"{OLLAMA_URL}/api/chat", json={
            "model": MODEL, "stream": False,
            "options": {"temperature": temperature},
            "messages": messages}, timeout=120)
        r.raise_for_status()
        return r.json()["message"]
    except Exception as e:
        print(f"[step5:chat] {e}")
        import traceback; traceback.print_exc()
        return {"role": "assistant", "content": ""}

def strip_front_matter(text):
    lines = text.splitlines()
    if not lines or lines[0].strip() != "---":
        return text.strip()
    for i in range(1, len(lines)):
        if lines[i].strip() == "---":
            return "\n".join(lines[i + 1:]).strip()
    return text.strip()

def load_skill(path):
    try:
        with open(path, encoding="utf-8") as f:
            return strip_front_matter(f.read())
    except FileNotFoundError as e:
        print(f"[step5:load_skill] no skill at {path}: {e}")
        return ""

def load_history():
    try:
        with open(HISTORY, encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return [{"role": "system", "content": ""}]

def save_history(messages):
    with open(HISTORY, "w", encoding="utf-8") as f:
        json.dump(messages, f, indent=2)

def run_command(cmd):                                      # NEW: the one place a command runs
    try:
        done = subprocess.run(shlex.split(cmd), capture_output=True, text=True, timeout=20)
        return f"exit code {done.returncode}\n{done.stdout}{done.stderr}"[:2000]
    except Exception as e:
        print(f"[step5:run_command] {e}")
        import traceback; traceback.print_exc()
        return f"the command failed to start: {e}"

messages = load_history()
system = "You are a concise assistant.\n\n" + TOOL_RULE
skill = load_skill(SKILL)
if skill:
    system += "\n\nFollow these rules exactly:\n\n" + skill
messages[0] = {"role": "system", "content": system}
print(f"[skill loaded: {bool(skill)}]  /quit exits.")
while True:
    user_text = input("you> ").strip()
    if user_text == "/quit":
        break
    messages.append({"role": "user", "content": user_text})
    reply = chat(messages)
    messages.append(reply)
    match = re.search(r"^\s*RUN:\s*(.+)$", reply["content"], re.MULTILINE)
    if match:                                              # NEW: the permission gate
        cmd = match.group(1).strip().strip("`")
        print(f"[the model wants to run]  {cmd}")
        if input("Type YES to allow it: ").strip() == "YES":
            observation = run_command(cmd)
        else:
            observation = "The user declined to run that command."
        print(f"[observation]  {observation}")
        messages.append({"role": "user", "content": f"Observation: {observation}"})
        reply = chat(messages)                             # let the model use what it saw
        messages.append(reply)
    save_history(messages)
    print("model>", reply["content"])
```

Run it twice: ask for a command and approve it, then ask again and decline.  You should see the proposed command, then either its output or `[the user declined to run that command]`.

With `llama3.2` the first proposal is often `ls | grep python`; without a shell the pipe is never interpreted.  That failure is the design working.

> **Common Misconception:** "Telling the model to ask first is enough."  A prompt instruction is a request.  The `input("Type YES...")` line is the gate in the only code path that can run a command.

> **Windows note.**  `dir` and `type` are shell built-ins; run this step in the container or WSL, or ask for real programs.

## Model: Five Steps, One Agent

### Critical Thinking Questions

6.  Step 1's `chat()` never changed in Steps 2 through 5.  What changed in each step?  Name the one data structure every step reads or writes.

   > *Hint: What flows into `chat()` each time?*

7.  In Step 2 you deleted `history.json` and the model forgot your name.  Where did the model's "memory" live, and who controls it?  What does that tell you about a hosted chatbot that "remembers" you?

   > *Hint: Whose disk holds the file?*

8.  In Step 5, find the one line that makes the permission gate a gate rather than a request.  What would change if you deleted it and added "Always ask the user before running a command" to `TOOL_RULE` instead?

   > *Hint: Who reads the rule, and who runs the `if`?*

9.  `run_command` uses `shlex.split` with no shell.  Give one command a model could propose that is dangerous even without a pipe or a semicolon, and name a second gate that would stop it without asking the person every time.

   > *Hint: `rm -rf ~` needs no shell; compare an allowlist with a request to be careful.*

> **Put it together.**  *Building a Local Agent From Scratch* composes all five steps into `tiny_agent.py`, with an allowlist in front of the `YES` prompt and a limit on commands per turn: https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch.  Part 0 of the Local Agent lab asks for your five step files.

---

# Part III: Synthesis and Practice

## 5.  Exercises

1.  *Capability map.*  Test five task types (summarize, extract JSON, arithmetic, recent events, creative).  Build a pass/partial/fail table with one sentence per cell, naming the failure type: knowledge cutoff, format compliance or reasoning.

2.  *Quantization estimate.*  Compute weight-only size for 1B, 8B and 70B at 4-bit and 16-bit; mark what fits your RAM in a 3-by-2 table.

## Reflection Prompt

*Personal*: What mental model did you have about "where AI lives," and how has it changed?

*Technical*: What project becomes possible now, and what obstacle remains?

*Societal*: Name two benefits and two risks of a full language model in any individual's hands.

*Reflection Question:* What changed once the model ran on your own machine?

---

-> Coming Up Next: *Skills: Design One, Then Measure It* measures how the instructions change output.

## 6.  Further Reading

- [Local Models](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalModels): the landscape, hardware and quantization.
- [End-to-End OpenCode Setup](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs#part-i-one-anatomy-many-tools).
- [Building a Local Agent From Scratch](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch).
- Ollama docs: https://ollama.com and https://github.com/ollama/ollama/blob/main/docs/api.md; OpenWebUI: https://docs.openwebui.com.
- Melanie Mitchell.  *AI: A Guide for Thinking Humans*, Chapter 3.
- Python `subprocess` security note: https://docs.python.org/3/library/subprocess.html#security-considerations

---

The self-paced extension (running the agent in a container, the flags that matter, and the skill it insists on) now lives in [The Course Container tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/CourseContainer#part-vi-the-agent-in-a-box).
