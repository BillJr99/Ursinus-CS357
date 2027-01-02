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

Imagine a doctor drafting a clinical summary from patient records, or a researcher analyzing confidential surveys.  A cloud service means the data leaves the institution; a local model never lets it leave the machine.

**Privacy.**  Prompts to a hosted service leave your machine; prompts to a local model do not.  For student records, health information, or anything under FERPA or an IRB protocol, local inference is often the only responsible choice.

**Cost and control.**  A local model has no per-token bill, no rate limits, and no surprise deprecations.  You choose the model, pin the version, and reproduce results.

The tradeoff is capability.  A laptop model is far smaller than a frontier cloud model.  A core skill is knowing which tasks small models do well (formatting, extraction, drafting, classification, retrieval) and which demand frontier capability (multi-step reasoning, broad knowledge, creative work).

**A fallback for a weak laptop.**  Local models stay the main route for this course.  If your machine cannot run Ollama well, because of an old processor, less than about 8 GB of memory, or too little free disk, a free research cloud machine such as Jetstream2 can host the model instead.  Ask your instructor for the current fallback before you spend a class period on upgrades, and never put a credential in the repository.

## 2.  What a Model File Is

A model file is a tensor (a large array of learned weights) plus metadata that tells Ollama how to run it.  Its size follows the parameter count $N$ and the quantization level (bits per weight):

$$
\text{size} \approx N_{\text{params}} \times \frac{\text{bits}}{8} \text{ bytes}
$$

An 8-billion-parameter model at 4-bit quantization takes roughly $8\text{B} \times 0.5 = 4$ GB.  Quantization trades a little accuracy for running on commodity hardware; it is why local AI is practical.

A team wants to run a 70B-parameter model quantized to 4 bits on a laptop with 16 GB of RAM.  The approximate memory needed for weights alone is:

[( )] About 8 GB, so it fits comfortably
[(X)] About 35 GB, so it does not fit; choose a smaller model or a machine with more RAM
[( )] About 70 GB regardless of quantization
[( )] Quantization makes memory use independent of parameter count

> **Common Misconception:** A "4-bit" model is not four times worse than a "16-bit" one.  The quality difference is often small for everyday tasks; the real impact is speed and memory.  The serious drop happens at 2-bit or below.  Choose quantization by what fits in your RAM, not by fear of lower quality.

---

# Part II: The Build

## 3.  Install Checklist

Follow this sequence as a team; the Recorder logs each step's outcome, including the exact error if a step fails.  Record the error verbatim, form a hypothesis, and test it before asking for help.  That protocol is a course outcome.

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

Nearly every failure is one of three things, and none means your install is broken.  Work them in this order.

**One: you are asking the wrong machine.**  `localhost` means "the computer this program is running on."  If Python and Ollama are both on your laptop, it is right.  Once either side moves into a container, `localhost` inside it means *the container*, where nothing listens.

| Where your code runs | The address for Ollama |
|---|---|
| Directly on your laptop | `http://localhost:11434` |
| Inside a Docker container | `http://host.docker.internal:11434` |

**Two: Ollama is listening only to itself.**  By default it binds to `127.0.0.1`, which accepts connections from your own machine and nothing else.  Restart it as:

```
OLLAMA_HOST=0.0.0.0 ollama serve
```

Any machine that can reach yours on port 11434 can now use your models; think twice on shared campus wifi.

**Three: on Linux, that hostname does not exist yet.**  Docker Desktop provides `host.docker.internal`; Linux Docker Engine does not:

```
docker run --add-host=host.docker.internal:host-gateway ...
```

> **Prove where the problem is:**
>
> ```
> curl http://localhost:11434/api/tags
> ```
>
> JSON back means the server is fine and the problem is client-side; a refused connection means it is not reachable from where you ask.  Run it from inside your container.

The containerized case is worked end to end in the [Docker tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/Docker).

## 3b.  Mint Your API Key Now (self-paced)

Do this today; the later labs assume you have the key.

In OpenWebUI: **Settings -> Account -> API Keys -> Create new key.**  Store it as an environment variable, not in a notebook you might share:

```
export OPENWEBUI_API_KEY="sk-your-key-here"      # macOS, Linux, WSL
setx OPENWEBUI_API_KEY "sk-your-key-here"        # Windows, native shell
```

- **This key is yours, from your own server.**  It authenticates you to software on your own machine.  It is not a payment credential, and nothing leaves your network.
- **Ollama takes no key at all.**  Port 11434 needs no authentication.

> **You've succeeded when** `curl http://localhost:11434/api/tags` returns JSON and, if you set up OpenWebUI, `[ -n "$OPENWEBUI_API_KEY" ] && echo set` prints `set`.  Check a key that way rather than echoing it: a printed key lives in your scrollback and screenshots.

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

   > *Hint: With a GPU, watch GPU memory.  Without one, the model falls back to CPU.  Something pegs near 100%; that is your bottleneck.*

2.  Disconnect from the network and repeat a prompt.  What data left your machine during the offline run, and why does that matter for the FERPA and IRB scenarios in Section 1?

   > *Hint: With the network disconnected, the only data path is between your CPU/GPU and RAM.  Nothing leaves the machine.*

## 3c.  Turn the Dial: Temperature in Your Own Chatbot

You have run a model that is *yours*, so its settings are yours too.  The most consequential is **temperature**.

At each step the model ranks candidate next words, and temperature decides whether it takes the top one or reaches further down.  **Near 0 it takes the top candidate**; **near 1 it reaches down**.  The model does not change; only how its output is picked.  The mathematics is in *Why Different Answers Every Time?* (https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature).

### Where the dial lives

| Where | How to set it |
|-------|---------------|
| **OpenWebUI**, per conversation | Open a chat, click **controls**, expand **Advanced Params**, drag **Temperature** |
| **OpenWebUI**, per model | **Workspace &rarr; Models &rarr;** (your model) **&rarr; Advanced Params** |
| **The Ollama CLI** | In `ollama run llama3.2`, type `/set parameter temperature 0` |
| **Your Python code** | The `"options": {"temperature": ...}` block in the cell above |

The last row is the point: the `temperature=0.7` your Python helper passes and the OpenWebUI slider are the same knob.  The chatbot is a friendlier front end onto the same API call.

### Do this now

1.  Pick a prompt with room to vary, such as `"Write two sentences of advice for a first-year student."`
2.  At temperature **0**, send it **three times**, a fresh chat each time.  The Recorder logs all three.
3.  At temperature **1**, send it **three more times**, fresh chat each time.  Log those too.
4.  Compare: how much did the **wording** change, and how much did the **advice itself** change?

> **You've succeeded when** your log shows six answers, and your team can state in one sentence what changed and what stayed the same.

### Critical Thinking Questions

3.  At temperature 0, were your three answers identical, or merely very similar?  If they differed at all, what does that tell you about "deterministic" as a promise?

   > *Hint: Other things can move: which machine served the request, how numbers round on your hardware.  Temperature 0 buys repeatability, not a guarantee.*

> **Common Misconception:** Temperature is not a creativity slider or an accuracy slider.  A model at temperature 0 states a wrong fact as confidently as one at temperature 1; it states the *same* wrong fact every time.  Lower temperature makes a system **repeatable**, which makes it testable.  It does not make it right.

## 3d.  Point opencode at Your Local Model (self-paced)

opencode reads one file, `opencode.json`, from a repository root (that project) or your home directory (every project).  The two merge.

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

`npm` names the adapter for the endpoint's dialect; Ollama serves an OpenAI-compatible API, so the generic adapter works.  `baseURL` is `localhost` here and `http://host.docker.internal:11434/v1` in the container.  There is **no API key**.  A provider key and a model key join with a slash, so this block defines `ollama/llama3.2`, the identifier `/models` lists.

Adding a provider is a file edit; neither the desktop app nor the TUI offers a form.  Restart opencode and type `/models`.  The full walkthrough is End-to-End OpenCode Setup at https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs#part-i-one-anatomy-many-tools.

## 4.  Multi-Turn Conversations: Managing the Message List

The call above sends one message and forgets it.  A real conversation remembers, but **the Ollama server is stateless.**  *You* remember, by keeping a running `messages` list and re-sending it every call: append the user turn, send the list, append the reply.  The list *is* the memory.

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

The last question never mentions Iceland or Sam, yet the model answers: the prior exchange rode along in `messages`.  Delete `messages.append(reply)` and the model goes amnesiac.

**The same pattern through OpenWebUI.** Its OpenAI-compatible endpoint accepts the identical growing `messages` array; only the URL, an `Authorization: Bearer <key>` header, and the response path change:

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

> **Common Misconception:** The model does not "remember" your conversation the way a person does.  Between calls the server keeps nothing; the illusion of memory comes from resending the full `messages` list.  When it outgrows the context window, memory silently falls off the front, the problem *Memory and the Small Context Window* solves.

---

# Part IIb: Build It in Five Small Steps

Each step is its own file.  Each runs by itself, adds one idea to the file before it, and marks the new lines with `# NEW`.  Run each file before you open the next.

| Step | File | The one new idea | What it looks like in opencode |
|---|---|---|---|
| 1 | `step1_prompt.py` | Send a prompt from code and read the reply | Typing a message in the TUI |
| 2 | `step2_remember.py` | Save the conversation to a file | `.ai/MEMORY.md` in the `instructions` list |
| 3 | `step3_iterate.py` | Loop: read, send, save, repeat | The chat session itself |
| 4 | `step4_skill.py` | Read a `SKILL.md` into the system prompt | `.agents/skills/` |
| 5 | `step5_command.py` | Let the model ask for a command, and ask the person first | `"bash": {"*": "ask"}` in `opencode.json` |

By the end you have written the core of every coding agent you have used.

> **Setup, once.**  Make a folder for today, `cd` into it, and check that Ollama answers: `curl http://localhost:11434/api/tags`.  If it prints "connection refused," go back to Section 3a.

## 4a.  Step 1: Prompt

Every agent starts with one function: send messages, get a message back.  We write `chat()` once and it never changes.  It takes a *list*, not a string, which pays off in Step 2.  The server address comes from `OLLAMA_URL`, so one file works anywhere.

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

Run it with `python step1_prompt.py`.  *You've succeeded when* one sentence prints.  A `[step1:chat]` error means the server is not where the code looked; Section 3a tells you why.

## 4b.  Step 2: Remember, by Saving a File

The server remembers nothing, and `messages` lives in your program.  When the program exits, the memory is gone.  The fix is file I/O: write the list to `history.json` after each turn and read it back at startup.  This file takes its message from the command line, so run it twice and watch the second remember.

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

Open `history.json` between runs; it is the model's memory of you.  *You've succeeded when* the second run answers "Sam," and the run after the `rm` does not.

> **Common Misconception:** "The model remembered me."  It did not.  Your program read a file and sent its contents back.  This is the same mechanism as the `.ai/MEMORY.md` file in `opencode.json`.

## 4c.  Step 3: Iterate with a Loop

A loop does the same four moves over and over: read a line, append it, send the whole list, append and save the reply.  We add two commands: `/forget` deletes the memory file, and `/quit` exits.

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

Try it: tell the model your favorite color, ask it back, type `/forget`, and ask again.  Then comment out the line marked `delete this line to see amnesia` and hold a three-turn conversation.  *You've succeeded when* it recalls your color before `/forget` and cannot after it.  With the line removed, it loses track.

> **Watch out.**  A small model can miss a fact that is plainly in its history.  In our testing, a 0.5B model answered "What is my favorite color?" with a lecture about colors after being told the answer.  That is a capability limit, not a bug.  If the fact is in `history.json`, your code worked.

## 4d.  Step 4: Use a Skill

A skill is a Markdown file of instructions.  Step 4 reads one from disk, strips its front matter, and puts its body into the system prompt.  This is Route 3 from *Skills*.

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

`strip_front_matter` is the same helper the Persona Pipeline uses.  The program rebuilds the system prompt on every start, so an edit to `SKILL.md` takes effect next run.  *You've succeeded when* it prints `[skill loaded: True]` and every answer ends with `Next step:`.  Rename the skill folder and watch it disappear.

> **Common Misconception:** "The skill decides when it applies."  Not here.  In opencode, the `description` is the trigger and the body loads only when a request matches it.  Our program pastes the body into the system prompt, so it applies to every turn.

## 4e.  Step 5: Execute a Command, With Permission

Until now the model could only talk.  In Step 5 it can act.  We give it a protocol, "reply `RUN: <command>`," and our code watches for that line.  When it appears, the code shows the command and runs it only if the person types `YES`.  The output returns as an Observation.

Two lines in `run_command` carry the safety: `shlex.split` turns the string into a list of arguments, and `subprocess.run` gets that list with no shell, so nothing interprets `|`, `;`, `&&`, or `>` and a model cannot chain a second command.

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

Run it twice:

1.  Ask "How many Python files are in this folder?  Use a command."  Read the proposed command before you type `YES`.  *You should see* the command printed as `[the model wants to run]`, then its output as `[observation]`.
2.  Ask "What is in this folder?  Use a command."  This time, type `no`.  *You should see* `[the user declined to run that command]` as the observation, and the command never runs.

With `llama3.2`, the first proposal was `ls | grep python`.  With no shell, `ls` received `|`, `grep`, and `python` as file names and failed; the model read the error and explained it.  The pipe was never interpreted, which is the design working.

> **Common Misconception:** "I told the model to ask before running anything, so it will."  An instruction in the prompt is a request.  The `input("Type YES...")` line is a gate in the only code path that can run a command.  The rule lives in the prompt; the gate lives in the tool path.

> **Windows note.**  `dir` and `type` are built into the Windows shell, so with no shell they fail to start.  Run this step in your course container or WSL, or ask for real programs such as `python --version`.

## Model: Five Steps, One Agent

### Critical Thinking Questions

6.  Step 1's `chat()` never changed in Steps 2 through 5.  What changed in each step?  Name the one data structure every step reads or writes.

   > *Hint: Look at what flows into `chat()` each time.*

7.  In Step 2 you deleted `history.json` and the model forgot your name.  Where did the model's "memory" live, and who controls it?  What does that tell you about a hosted chatbot that "remembers" you?

   > *Hint: Somebody's program is saving a file like yours.  Whose disk is it on?*

8.  In Step 5, find the one line that makes the permission gate a gate rather than a request.  What would change if you deleted it and added "Always ask the user before running a command" to `TOOL_RULE` instead?

   > *Hint: Who reads `TOOL_RULE`, and who runs the `if`?*

9.  `run_command` uses `shlex.split` with no shell.  Give one command a model could propose that is dangerous even without a pipe or a semicolon, and name a second gate that would stop it without asking the person every time.

   > *Hint: `rm -rf ~` needs no shell.  Compare an allowlist of programs with a prompt that says "be careful."*

> **Put it together.**  *Building a Local Agent From Scratch* composes all five steps into `tiny_agent.py`, with an allowlist in front of the `YES` prompt and a limit on commands per turn: https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch.  Part 0 of the Local Agent lab asks for your five step files.

---

# Part III: Synthesis and Practice

## 5.  Exercises

1.  *Capability map.*  Test your model on five task types: summarize a paragraph, extract facts into JSON, solve an arithmetic word problem, answer a recent-event question, and write a short creative passage.  Build a pass / partial / fail table with one sentence of evidence per cell.  *You've succeeded when* you can name the failure type (knowledge cutoff, format compliance, reasoning) for each failing cell.

2.  *Quantization estimate.*  Using the formula from Section 2, compute the weight-only size for 1B, 8B, and 70B parameters at 4-bit and 16-bit.  Mark which fit in your RAM.  *You've succeeded when* you have a 3-by-2 table with sizes in GB.

## Reflection Prompt

*Personal*: Did the installation surprise you?  What mental model did you have about "where AI lives," and how has it changed?

*Technical*: Name one project that becomes possible now that privacy and cost are no longer barriers.  What would you build, and what obstacle remains?

*Societal*: Local AI puts a full language model in any individual's hands, with no oversight or terms of service.  Name two benefits and two risks.

*Reflection Question:* What changed once the model ran on your own machine?

---

-> Coming Up Next: In *Skills: Design One, Then Measure It*, you work on the instructions the agent reads and measure whether they changed the output.  Keep this stack running for the OpenCode Studio lab.  (*Why* the dial behaves as it does is in *Why Different Answers Every Time?*.)

## 6.  Further Reading

- [The Local Model Landscape: Llama, Mistral, Phi, Gemma, and their relatives](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalModels)
- [The Hardware Behind AI: GPUs, quantization, and the edge](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalModels#hardware-what-fits-and-what-is-fast)
- [End-to-End OpenCode Setup: install, providers, permissions, and GitHub](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCLIs#part-i-one-anatomy-many-tools)
- [Building a Local Agent From Scratch: Prompt, Remember, Iterate, Skill, Command](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch)
- Ollama documentation: https://ollama.com and https://github.com/ollama/ollama/blob/main/docs/api.md
- OpenWebUI documentation: https://docs.openwebui.com
- Melanie Mitchell.  *AI: A Guide for Thinking Humans*, Chapter 3.
- Python `subprocess` documentation, on why no shell is the safe default: https://docs.python.org/3/library/subprocess.html#security-considerations

---

# Extension: Putting the Agent in a Box (self-paced)

Optional, and nothing above assumes it.  The obvious next step is to let something *use* your model without supervision, and that changes the question from "can it?" to "what is it allowed to touch?"

A coding agent reads your files, writes new ones, and runs commands on its own judgment.  The usual answer is to watch it and approve each step, which works until you get tired.  The better answer is to change what is reachable: put the agent in a container and decide two things in advance.

1.  **Which folder it can see.**  One project directory, and nothing above it.  Files never handed to the box do not exist as far as the agent is concerned.
2.  **Which model it can talk to.**  Ollama on your laptop, on the other side of a single address.  No API key, no request leaving your machine.

Then the question becomes "what is the worst thing that can happen inside this box?"  That has an actual answer, and you chose it yourself.

> **Why this is different from just being careful.**  Care is a thing you keep supplying.  A boundary is a thing you set once, and it holds while you are tired, distracted, or asleep.

## What it looks like to run

```bash
docker build -t course-pi-ollama .
docker run --rm -it --user "$(id -u):$(id -g)" \
  --add-host=host.docker.internal:host-gateway \
  -v "$PWD:/workspace" -w /workspace \
  -e PI_OLLAMA_MODEL=llama3.2 course-pi-ollama
```

Or ask opencode to do it, from the folder holding the Dockerfile:

```text
Build the image in this folder as course-pi-ollama, then run it with --rm, my own
uid and gid, host.docker.internal mapped to the host gateway, this folder mounted
at /workspace as the working directory, and PI_OLLAMA_MODEL set to llama3.2.  Show
me the command before you run it.
```

Ask for the command before the run.  A container invocation is mostly flags, and the flags are the whole lesson.  `--rm` throws the container away when you exit; the work stays, because it is in your project folder.

## One thing that will trip you up

Inside a container, `localhost` means *the container*, not your laptop, so an agent that dials `localhost:11434` is calling the wrong building.  Ollama also has to accept the call:

```bash
OLLAMA_CONTEXT_LENGTH=8192 OLLAMA_HOST=0.0.0.0 ollama serve
```

Or ask opencode:

```text
Restart Ollama so it listens on all interfaces and serves an 8192-token context:
OLLAMA_HOST=0.0.0.0 and OLLAMA_CONTEXT_LENGTH=8192.  Tell me first whether an
ollama process is already running, because the old one has to stop first.
```

The agent setup refuses to start if the model has less than 8192 tokens of working memory, and Ollama hands out 4096 by default.  That refusal is deliberate.

## The other thing it insists on

The setup also will not start without a *skill* in your project, which the next session is about.  Download it and unzip it into `.agents/skills/` at the top of whatever project you point the agent at:

```bash
mkdir -p .agents/skills
curl -fsSL -o smo.skill https://www.billmongan.com/Ursinus-CS357/files/small-model-orchestrator.skill
unzip -q smo.skill -d .agents/skills/ && rm smo.skill
ls .agents/skills/small-model-orchestrator/SKILL.md
```

Or ask opencode:

```text
Create a .agents/skills folder here, download
https://www.billmongan.com/Ursinus-CS357/files/small-model-orchestrator.skill,
unzip it into .agents/skills, delete the archive, and then confirm that
.agents/skills/small-model-orchestrator/SKILL.md exists.  Tell me the exact path you find.
```

Make it report the path rather than say it succeeded.  You are looking for `SKILL.md` exactly one folder deep.  Some unzip tools add an extra folder named after the archive; if yours did, move the inner folder up one level.  On Windows, download it as `smo.zip` and use `Expand-Archive -Path smo.zip -DestinationPath .agents\skills`, because `Expand-Archive` refuses any other extension.

## Where to go next

The full build, every flag explained, and the honest accounting of what running as root costs you:

- [One Script Instead of an Image, and What That Convenience Costs](https://www.billmongan.com/Ursinus-CS357/Tutorials/Shell)

The files, ready to download:

- [run-pi-ollama.sh](https://www.billmongan.com/Ursinus-CS357/files/pi-ollama/run-pi-ollama.sh), for macOS, Linux, and WSL
- [run-pi-ollama.ps1](https://www.billmongan.com/Ursinus-CS357/files/pi-ollama/run-pi-ollama.ps1), for Windows PowerShell
- [Dockerfile](https://www.billmongan.com/Ursinus-CS357/files/pi-ollama/Dockerfile), the version that never runs as root
- [README.md](https://www.billmongan.com/Ursinus-CS357/files/pi-ollama/README.md), the quickstart with a troubleshooting table
