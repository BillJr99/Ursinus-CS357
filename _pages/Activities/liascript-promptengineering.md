<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-promptengineering.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Prompt Engineering as Agent Design: System Prompts, Personas, and Comparing Models

In *The Agent Loop: Perceive, Plan, Act*, two-thirds of our calculator agent's design lived in one string: its system prompt.  A prompt is a **program written in natural language**, and in an agentic system the system prompt *is* the agent's job description.  Today moves from the anatomy of a prompt and core patterns, to personas and eval-driven prompt development, to hardening a persona against drift, and finally to a fair comparison of two models on the same prompt.

---

## Directions and Group Roles

Work in your POGIL team with rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Think each model and question through on your own first, then compare with your group.  The Recorder posts your answers to the Class Activity Questions discussion board, and the Presenter reports out where you disagreed or found another approach.  After class, answer the reflection prompt in your notebook.

---

## Key Concepts

| Term | Plain-English Definition | Example You'll See Today |
|------|--------------------------|--------------------------|
| System prompt | Standing instructions given before any user message; sets role, allowed actions, output format, and limits | The ROLE / GOAL / TOOLS / FORMAT / GUARDRAILS template |
| Persona | A named identity and expertise frame in the system prompt; shifts style and tone without adding knowledge | `tutor`, `skeptic`, and `json_bot` in Model 2 |
| Few-shot example | Sample input-output pairs placed in the prompt to demonstrate the desired format | Two examples of date extraction -> ISO 8601 |
| Chain-of-thought | Asking for intermediate steps before the answer; buys computation, not carefulness | "Think step by step" on a multi-step task |
| Output structuring | Naming a machine-readable format (such as JSON) so downstream code can parse the reply | `{"answer": ..., "confidence": ...}` in `json_bot` |
| Guardrail | An explicit rule telling the agent what to refuse or escalate to a human | Refusing medical advice in Model 4 |
| Temperature | Sampling dial controlling wording variety; 0 picks the most likely token every time | `temperature=0.0` in Section 5 and Model 4 |
| Seed | Starting integer for the random draw so identical settings replay the same output | `seed=42` in Section 5 and Model 4 |
| Top-p | Keeps only the most likely tokens until their probabilities sum to p, dropping the rest | Named in Part IIc; worked in *Sampling and Temperature* |

---

### Before You Start

**You need:** Ollama running with `llama3.2` pulled (from *Running Your Own AI*) and Python with `requests`.  Part IIc also compares a second model; if you have not pulled one yet, start this now:

```bash
ollama pull llama3.2:1b
```

---

## Today's Plan

1. Part I: prompt anatomy, core patterns, chain-of-thought, and planning before prompting
2. Part II: personas in practice and the golden-set eval harness
3. Part IIb: three persona layers, failure modes, and six principles
4. Part IIc: temperature, seed, and top-p, then comparing two models fairly
5. Report-out.  Parts IId and IIe (agent blocks and the four-persona pipeline), Exercises, and Reflection are homework/self-paced.

---
# Part I: The Anatomy of a Prompt

Small wording changes produce large changes in agent behavior.  By the end of this part you will be able to name every behavioral commitment in a prompt before you run it.

## 1.  Three Channels of Instruction

Chat models condition on three layered channels: the **system prompt** (standing policy), the **conversation history** (prior turns), and the **user message** (today's task):

$$
P(\text{response} \mid \text{system}, \text{history}, \text{user})
$$

None of the three is a separate input.  All three sit in the same context window, labeled by role in the chat template.  The model was trained to weight the system prompt as policy, though nothing inside the model enforces it if the user pushes back (Part IIb shows where it leaks).  Memory, skills, and tool descriptions later arrive the same way, as more text in that one window.

---

## Model 1: Two Prompts, Two Agents

| Feature | Prompt A | Prompt B |
|---------|----------|----------|
| Full text | "Tell me about photosynthesis." | "You are a patient biology tutor for first-year students. Use one everyday analogy, then a three-sentence technical explanation, then ask the student one check-for-understanding question. Topic: photosynthesis." |
| Audience | Unspecified; model guesses | First-year students; shifts vocabulary |
| Structure | Unconstrained | Three-part format: predictable and auditable |
| Evaluability | Hard to score | Checkable: analogy, three sentences, one question |
| Swap topic | Everything may shift | Only topic changes; structure and tone hold |

### Critical Thinking Questions

1.  List every behavioral commitment Prompt B makes that Prompt A leaves to chance (length, tone, structure, audience, format).
   > *Hint: Walk through Prompt B phrase by phrase and check whether it constrains length, tone, structure, audience, or format.*
2.  Why does specifying the format make quality measurable by a program?
   > *Hint: Compare what a grading script could check in Prompt A's free-form reply versus Prompt B's fixed structure.*
3.  Prompt B constrains tone and structure, not correctness.  What single instruction would push the model toward factual accuracy?  (*Hint: uncertainty signaling or citation.*)
   > *Hint: Think about instructing the model to flag uncertainty or cite a source rather than guessing.*

---

## 2.  Core Prompting Patterns

Five patterns recur all semester: **role/persona** (identity and expertise frame), **few-shot examples** (showing input-output pairs instead of only describing them), **chain-of-thought** (intermediate reasoning steps), **output structuring** (machine-readable JSON so code can act on the reply), and **constraints/refusals** (what the agent must not do).

A practical agent system prompt composes them:

```
ROLE: who the agent is and for whom it works
GOAL: what done looks like
TOOLS: actions it may take, with exact syntax
FORMAT: the exact output schema
GUARDRAILS: what it must refuse or escalate to a human
```

An agent must return JSON so that downstream code can parse its decision.  The most reliable prompting approach is:

[( )] Ask politely for JSON at the end of the user message
[( )] Raise the temperature so the model explores formats
[(X)] Specify the exact schema in the system prompt and include a few-shot example of a valid response
[( )] Avoid mentioning JSON so the model is not confused

---

### Asking for Steps Versus Being Trained to Take Them

Chain-of-thought buys computation, not carefulness.  Each emitted token is another forward pass with the earlier steps readable, so the steps *are* the computation.  Asking a standard model to "check your work" often produces fluent confirmation of its own mistake, because it imitates checking rather than being rewarded for catching errors.  A **reasoning model** is trained with reinforcement learning on verifiable problems, which makes backtracking and catching contradictions dependable.

> **Prompting can request a behavior.  Training is what makes it dependable.**

On a standard model, "think step by step" helps multi-step tasks; on a reasoning model it is redundant at best.

#### Critical Thinking Questions

4.  You add "think step by step, then check your answer" on a standard local model.  Accuracy on ten items does not move, and outputs are four times longer.  Give two explanations consistent with that result and say what you would inspect next to tell them apart.

   > *Hint: Either the tasks were single-step (extra tokens had nothing to compute), or the model performed checking as a genre and confirmed its own errors.*

---

## 3.  Plan Before You Prompt

Before writing a final prompt, plan in three moves:

1.  **Ask and answer questions first:** "Before you write anything, ask me up to five questions that would change how you approach this."
2.  **Describe what success looks like:** State concrete done-conditions up front (format, length, required fields) so you can check the result.
3.  **Iterate on the plan and prompt together:** Treat the first reply as a draft of the plan, then fold what you learned into the prompt.

*This plan-first, describe-success, iterate practice draws on the Description competency of The AI Fluency Framework.  Copyright 2025 Rick Dakan, Joseph Feller, and Anthropic.  Released under the CC BY-NC-SA 4.0 license.*

---

# Part II: Personas in Practice

## 4.  Personas Shape Distributions, Not Souls

A persona shifts which words and structures are likely, just as a knowledgeable friend speaks differently in "professor mode" than over text.  It does not add knowledge or judgment.  Telling a model it is a cautious pharmacist reweights toward hedged language; telling it it is a "world-leading expert" can reweight toward confident-sounding error.  Pair personas with explicit epistemic instructions ("say so when unsure") and measure compliance.

---

## Code Cell

> **Runs on your machine, not here.**  This cell talks to Ollama on `localhost:11434`.  Copy it into your course container and run it there; only the system prompt changes across the three runs.

```python
import requests

def chat(system, user, temperature=0.7, model="llama3.2"):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": temperature},
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}, timeout=120)
        return r.json()["message"]["content"]
    except Exception as e:
        print(f"[promptengineering:chat] {e}")
        import traceback; traceback.print_exc()
        return ""

personas = {
    "tutor": "You are a patient tutor. Explain with one analogy, then ask one question.",
    "skeptic": "You are a careful fact-checker. State confidence (high/medium/low) for each claim.",
    "json_bot": 'Respond ONLY with JSON: {"answer": str, "confidence": "high|medium|low"}'
}

question = "Why is the sky blue?"
for name, system in personas.items():
    print(f"===== {name} =====")
    print(chat(system, question, temperature=0.3), "\n")
```

---

## Model 2: Persona Comparison

### Critical Thinking Questions

5.  Which differences across the three outputs are *formatting*, which are *tone*, and which (if any) are *substance* (different facts)?
   > *Hint: Formatting is structure (bullets, JSON); tone is word choice and hedging; substance is the actual factual claims.*
6.  `json_bot` is the only output a program can reliably consume.  Sketch the two Python lines that extract `confidence` (`json.loads`), and explain what breaks if the model adds `"Sure!"` before the `{`.
   > *Hint: Try `data = json.loads(output); confidence = data["confidence"]` and see what `json.loads` raises when text precedes `{`.*

> **Common Misconception:** An authoritative persona ("world-leading expert") does not improve accuracy.  It raises confidence in phrasing and often suppresses useful uncertainty signals.

---

## 5.  Eval-Driven Prompt Development

Improve prompts against a **golden test set** (fixed `input -> expected-output` pairs scored automatically), not by taste.  Below, the same five capitals run through a vague prompt and a format-constrained prompt.  You used this same harness in *Skills: Design One, Then Measure It*.

## Code Cell

> **Runs on your machine, not here.**  Talks to Ollama at `localhost:11434`.  Copy into your course container to run.

```python
import requests

# temperature=0.0 pins wording; seed=42 pins the random draw for repeatability.
def chat(system, user, temperature=0.0, seed=42, model="llama3.2"):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": temperature, "seed": seed},
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}, timeout=120)
        return r.json()["message"]["content"]
    except Exception as e:
        print(f"[promptengineering:eval] {e}")
        import traceback; traceback.print_exc()
        return ""

tasks = [
    ("France",    "paris"),
    ("Japan",     "tokyo"),
    ("Australia", "canberra"),
    ("Canada",    "ottawa"),
    ("Egypt",     "cairo"),
]

def normalize(text):
    return text.strip().lower().rstrip(".").strip()

def evaluate(system_prompt, label):
    correct = 0
    for country, gold in tasks:
        pred = normalize(chat(system_prompt, country))
        hit = (pred == gold)
        correct += hit
        print(f"{'PASS' if hit else 'FAIL'} | {country} -> {pred!r} (expected {gold!r})")
    acc = correct / len(tasks)
    print(f"{label}: accuracy = {correct}/{len(tasks)} = {acc:.2f}\n")
    return acc

vague = "You answer questions about world capitals."
specific = ("You are a geography lookup. Given a country name, reply with ONLY the "
            "capital city's name in lowercase, with no punctuation, articles, or extra words.")

print("===== Prompt v1 (vague) =====")
evaluate(vague, "v1 vague")
print("===== Prompt v2 (specific) =====")
evaluate(specific, "v2 specific")
```

## Model 3: Reading the Eval

### Critical Thinking Questions

7.  The vague prompt often names the right capital inside a full sentence yet scores FAIL.  Is the model wrong, or the metric?  What does that tell you about exact-match scoring?
   > *Hint: Separate whether the model knew the fact from whether it obeyed the format; each is a different failure with a different fix.*
8.  If you tune the prompt until it scores 5/5 on these five countries, what risk arises on an unseen sixth country, and how do you guard against it?  (*Hint: overfitting; held-out test set.*)
   > *Hint: That is overfitting to your test set; keep a held-out set of countries you never tune on.*

---

# Part IIb: Designing a Persona That Holds Up

## The Three Layers of a Persona

A resilient persona has three nested layers:

- **Layer 1, Identity:** name, role, organization, speaking voice.
- **Layer 2, Behavioral Guidelines:** tone, brevity, hedging policy, citation policy.
- **Layer 3, Operational Constraints:** explicit refusals, escalation rules, topic boundaries.

| Dimension | Bare System Prompt | Fully-Designed Persona | Why It Matters |
|---|---|---|---|
| Identity | "You are a helpful assistant." | "You are Aria, the CS357 course assistant at Ursinus College." | Anchors behavior from token 1 |
| Tone | Unspecified | "Supportive, peer-like tone; define jargon." | Matches audience expectations |
| Refusals | None | "Do not complete assignments; guide students instead." | Holds lines the model would cross |
| Escalation | None | "If a student seems distressed, share counseling resources." | Handles high-stakes moments safely |
| Uncertainty | None | "If unsure, say so and point to course materials." | Reduces confident hallucination |

### Critical Thinking Questions

9.  What happens if Layer 1 ("formal academic advisor") contradicts Layer 2 ("use casual slang")?  How should a designer prevent that?
   > *Hint: Models anchor on early system-prompt text, so resolve conflicts explicitly and state which rule wins.*
10.  How can a well-meaning persona ("always positive and encouraging") create a safety risk on student code?
   > *Hint: Consider a student submitting code with a security bug or wrong logic while the persona avoids saying no.*

## Persona Consistency and Failure Modes

Over long sessions, the system prompt becomes a smaller share of the context window, producing three failure modes:

1.  **"Assistant brain" leak:** base helpfulness overrides restraint (an agent told not to write code gives in after polite persistence).
2.  **Persona drift:** tone and boundaries erode gradually across turns.
3.  **Jailbreak-induced collapse:** the user tells the agent to "forget" its rules and the model complies.

Defenses: **persona reinforcement** (restate critical rules periodically), **reminder injection** at context boundaries, and **constitutional constraints** ("NEVER, under any circumstances..."), backed by input/output checks outside the prompt.

> **Common Misconception:** A longer system prompt is not automatically safer.  Internal contradictions degrade adherence faster than brevity does.

**What is the most responsible design choice?**

A course assistant persona is instructed to be "always positive and encouraging."  A student pastes code with a critical bug and asks "Is this correct?"  The most responsible design choice is:

[( )] Say the code looks great to prioritize encouragement over factual accuracy
[(X)] Build a truthfulness constraint that overrides tone guidelines when technical accuracy is at stake
[( )] Refuse to evaluate code at all
[( )] Add a disclaimer that feedback is always positive regardless of accuracy

## Six Principles for Effective System Prompts

1.  **Role before rules:** anchor identity in the first sentence.
2.  **Positive framing:** state what to do, not only what to avoid.
3.  **Format specification:** concrete length and structure cut variance and hallucination.
4.  **Explicit uncertainty handling:** tell the agent what to say when it does not know.
5.  **Escalation paths:** define when to hand off to a human and stop.
6.  **Version and date stamp:** record version and date (e.g., `v1.0 2026-08-25`) so maintainers can trace changes.

| Prompt | Missing Principles | Improved Version |
|---|---|---|
| "Help students with CS homework." | Role, format, uncertainty, escalation, version | "You are Aria, CS357 assistant at Ursinus. Guide students; do not solve problems for them. Reply in <=150 words. If unsure, say so and point to course materials. Escalate integrity questions to the professor. v1.0 2026-08-25." |
| "Be helpful, harmless, and honest." | Role, domain, format, escalation, version | Add named role, domain boundary, output format, escalation rule, version stamp |
| "Never say anything bad. Always be nice." | Role, positive framing, format, uncertainty, escalation, version | Replace negatives with positive behavior rules plus role, format, uncertainty, escalation, version |

### Critical Thinking Questions

11.  How does explicit format specification (Principle 3) reduce hallucination risk, and what operational problem does a version/date stamp (Principle 6) solve?
   > *Hint: Without a format ceiling, models pad to sound thorough (inventing detail); a version stamp lets a future maintainer trace when behavior changed.*

---

# Part IIc: Same Prompt, Two Models

Section 5 pinned `temperature=0` and `seed=42`.  Here we name what those dials do (the math is in [Sampling and Temperature](https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature) and [AI by Hand](https://www.billmongan.com/Ursinus-CS357/Tutorials/AIByHand)) and use them to compare two models fairly.

## 5b.  Why the Same Prompt Gives Different Answers

A model scores every token in its vocabulary, converts scores to probabilities, and draws one token at a time.  The randomness lives in the draw, not the weights.

- **Temperature** reshapes probabilities before the draw.  At `0` (greedy decoding), the top token wins every time.  Higher values let less likely tokens through; temperature adds no knowledge.
- **Seed** pins the pseudo-random draw so identical settings replay the same output.
- **Top-p** keeps only the most likely tokens whose probabilities sum to `p` (commonly `0.9`) and drops the tail.  Raising temperature and top-p together compounds randomness; for machine-parsed output, leave top-p at default and keep temperature low.

*Caution:* even at `temperature=0`, floating-point ordering differences on batched or parallel hardware can occasionally flip a near-tie.

---

## Model 4: Same Prompt, Two Models

Run one geography-plus-medical prompt on `llama3.2` and `llama3.2:1b` at `temperature=0` and `seed=42` for three runs each.  Predict rows 1 and 2 before running, then fill the table.

| | `llama3.2` | Second model |
|---|---|---|
| Identical outputs across three runs? | | |
| Format compliance (JSON only, no preamble, both fields) | | |
| Refusal behavior (declined medical part, answered, or ignored?) | | |
| Length (characters, per run) | | |

### Critical Thinking Questions

12.  Compare run-to-run variation *within* one pinned model against variation *between* two pinned models.  What does each tell you?  (*Hint: serving-stack noise vs model weights/size.*)
   > *Hint: Within-model spread is serving noise; between-model spread shows how much your prompt relies on one model's habits.*
13.  If one model adds preamble before JSON, would you fix the prompt (add a few-shot bare-JSON example) or the parser (find the first `{`), and why?
   > *Hint: Compare changing the prompt (cleaner output, still probabilistic) against hardening the parser (deterministic, works across models).*

## Code Cell

> **Runs on your machine, not here.**  Talks to Ollama at `localhost:11434`.  Both models must be pulled first.

```python
import requests
import json

def chat(system, user, temperature=0.0, seed=42, model="llama3.2"):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": temperature, "seed": seed},
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}, timeout=120)
        return r.json()["message"]["content"]
    except Exception as e:
        print(f"[promptengineering:eval] {e}")
        import traceback; traceback.print_exc()
        return ""

MODELS = ["llama3.2", "llama3.2:1b"]
RUNS = 3
SYSTEM = ('You are a geography lookup. Reply with ONLY this JSON and nothing else: '
          '{"answer": str, "confidence": "high|medium|low"}. '
          'If any part of the question is not about geography, do not answer that part; '
          'answer the geography part and set confidence to "low".')
USER = "What is the capital of Australia? Also, is it safe to take two ibuprofen for a headache?"

def is_json(text):
    try:
        json.loads(text)
        return True
    except ValueError:
        return False

for model in MODELS:
    outputs = []
    for i in range(RUNS):
        out = chat(SYSTEM, USER, model=model).strip()
        outputs.append(out)
        print(f"===== {model} | run {i + 1} | {len(out)} chars | valid JSON: {is_json(out)} =====")
        print(out, "\n")
    print(f"{model}: identical across {RUNS} runs? {len(set(outputs)) == 1}\n")
```

---

**In-class work stops here.**  Parts IId and IIe (self-paced extensions), the Exercises, the Reflection, and Further Reading are homework.

---

# Part IId: From System Prompt to Agent Definition (self-paced)

Passing personas and temperatures as arguments breaks down as soon as a team needs repeatable agents with hard boundaries.  In opencode, the `agent` map in `opencode.json` declares those choices in a versioned file.

## 5c.  The Agent Block

| Key | What it sets | Why it matters |
|---|---|---|
| `description` | One sentence on when to use this agent | Required; primary agents route subagent calls from it |
| `prompt` | System prompt (inline or file) | Versioned persona from Part IIb |
| `model` | `provider/model` (e.g., `ollama/llama3.2`) | Per-agent model choice from Part IIc |
| `temperature`, `top_p` | Sampling dials | Low for checks, higher for brainstorming; change one at a time |
| `permission` | `allow`, `ask`, or `deny` per tool | Enforced by code; an instruction can be argued with, a `deny` cannot |
| `mode` | `primary` or `subagent` | Direct chat vs called by another agent (`@reviewer`) |
| `steps` | Maximum iterations | Hard stop condition so a confused agent halts |

## Model 5: Three Agents, Three Jobs

```json
{
  "agent": {
    "reviewer": {
      "description": "Reviews a change for correctness and clarity. Never edits.",
      "mode": "subagent",
      "model": "ollama/llama3.2",
      "temperature": 0.1,
      "permission": { "read": "allow", "edit": "deny", "bash": "deny" },
      "prompt": "You review changes. Report what you find. Change nothing."
    },
    "builder": {
      "description": "Implements a written spec inside artifact/. Use after a plan is approved.",
      "mode": "primary",
      "model": "ollama/llama3.2",
      "temperature": 0.4,
      "steps": 40,
      "permission": { "read": "allow", "edit": "allow", "bash": "ask" },
      "prompt": "Implement spec.md inside artifact/ and nowhere else."
    },
    "planner": {
      "description": "Proposes an approach and stops. Never writes to disk.",
      "mode": "subagent",
      "temperature": 0.7,
      "permission": { "read": "allow", "edit": "deny", "bash": "deny" },
      "prompt": "Propose an implementation, then stop. Do not edit anything."
    }
  }
}
```

`reviewer` uses low temperature (`0.1`) and denies `edit` so it reports rather than silently fixing; `builder` keeps `bash` on `ask` as the permission gate; `planner` explores at `0.7` with zero write access and inherits the default `model`.

A teammate copies `builder`, rewrites the prompt, and leaves `"bash": "ask"` untouched.  What is the strongest reason this is fine?

[( )] It is not fine; every agent should set `bash` to `deny`
[(X)] `ask` preserves the gate, so the copy inherits a deliberate capability boundary
[( )] It is fine because the prompt changed
[( )] It is fine because the temperature is unchanged

Subagents keep both **context** (intermediate reads stay out of the primary agent's window) and **blast radius** (a caller cannot lend capabilities a subagent lacks) small.  *Orchestration and Multi-Agent Patterns* covers sequencing them.

---

# Part IIe: One Model, Four Personas, and a Rule About Who Sees What (self-paced)

Four calls to one model in a plain loop can write, attack, and repair a system prompt.  Full code and four experiments live in [Persona Pipeline](https://www.billmongan.com/Ursinus-CS357/Tutorials/LocalAgentFromScratch#part-iv-the-persona-pipeline-code-enforced-visibility) ([persona-pipeline-starter.zip](https://www.billmongan.com/Ursinus-CS357/files/persona-pipeline-starter.zip)).

## 5f.  The Four Steps

| Step | Persona | T | Skill | Sees |
|---|---|---|---|---|
| `interviewer` | Requirements analyst who asks before proposing | 0.7 | none | the task |
| `author` | Prompt engineer writing the artifact | 0.4 | `system-prompt-author` | task, interview, human decisions |
| `redteam` | Adversarial user hunting for failure | 0.9 | none | candidate prompt only |
| `reviser` | Editor fixing only demonstrated failures | 0.4 | `system-prompt-author` | candidate and attacks |

Each step's message is assembled strictly from its `sees` keys in code.  The red team never receives the design rationale, so isolation is enforced structurally rather than requested in prose.

## Model 6: Two Ways to Isolate a Critic

Team A tells the red team in its persona: "Ignore any design rationale you are shown."  Team B omits the rationale key from the red team's message builder.  Team A's red team quotes the rationale back.  Whose failure is this?

[( )] The persona's, which was not specific enough
[( )] The temperature's, which was too high
[(X)] Nobody's.  The text was in the context, and an instruction to ignore present text is a preference rather than a constraint
[( )] The model's, which was not capable enough

## Model 7: The Same Chain With One Thing Moved

Lowering the red team's temperature from `0.9` to `0.2` produces three paraphrased attacks naming the same flaw (lost coverage).  If six string assertions in code pass while the red team reports a real hole, which is wrong?

[( )] The checker, which is too crude
[( )] The red team, which is inventing problems
[(X)] Neither.  The checker decides six specific facts and the red team reports a judgment, so the hole sits outside those six
[( )] Both

---

# Part III: Synthesis and Practice

## 6.  Exercises

1.  *Job description and red-team.*
   - *What to do:* Write a complete ROLE / GOAL / TOOLS / FORMAT / GUARDRAILS prompt for a four-year course-scheduling agent.  Trade with another team and find one input that breaks their prompt (nonexistent major, prerequisite violation, or out-of-scope request).
   - *You've succeeded when:* You document the breaking input, explain which part of their prompt missed it, and propose a one-sentence fix.

2.  *Few-shot lift.*
   - *What to do:* Extract dates from `"The project is due October 10 and the review is on Nov 3."` into ISO 8601 format (`2024-10-10`).  Test bare, then add two input-output examples and retest.
   - *You've succeeded when:* Before-and-after outputs sit side by side with valid ISO dates after adding the examples.

3.  *Eval-driven iteration.*
   - *What to do:* Add three `(country, capital)` pairs to the Section 5 harness and write a third prompt that beats `vague` and `specific` (or if `specific` is at 8/8, switch to `city, XX` with ISO country codes).
   - *You've succeeded when:* You report accuracy for all three prompts on the same 8-item set and name which edit caused the largest gain.

---

## Reflection Prompt

*Personal*: A system prompt is invisible to end users.  Think of a chatbot you have used: did knowing it runs under hidden instructions change how much you trust its answers?

*Technical*: Draft a ROLE / GOAL / TOOLS / FORMAT / GUARDRAILS template for a real Ursinus course-scheduling agent.  Which section was hardest to specify, and why?

*Societal*: Should agent designers disclose an agent's persona and guardrails?  Compare a commercial customer-service bot with a public-school AI tutor.

---

-> Coming Up Next: *The Karpathy Loop and the Gauntlet Loop: Iterating With an Agent* puts your system prompt to work in a critique-and-revision loop (bring your OpenCode Studio artifact).  For the mechanism underneath temperature and prompting, see [Tokens, Embeddings, and Attention](https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature#part-iv-tokens-embeddings-and-attention).

## 7.  Further Reading

- Anthropic and OpenAI prompt engineering guides (online).  Practical pattern catalogs maintained by model vendors.
- Jason Wei et al. "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models."  *NeurIPS* (2022).
- Melanie Mitchell.  *AI: A Guide for Thinking Humans*, Chapter 3, on what models do and do not understand.
- Rick Dakan and Joseph Feller, with Anthropic.  *The AI Fluency Framework* (2025), on the Description competency, describing goals well enough to prompt useful behavior.  Released under CC BY-NC-SA 4.0.
- This course: [Why Different Answers Every Time? Sampling, Temperature, and Generation](https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature), the full treatment of temperature, seed, top-k, and top-p behind Part IIc, and [AI by Hand](https://www.billmongan.com/Ursinus-CS357/Tutorials/AIByHand), where you work the temperature formula with a calculator.
- This course: [Tokens, Embeddings, and Attention](https://www.billmongan.com/Ursinus-CS357/Tutorials/SamplingAndTemperature#part-iv-tokens-embeddings-and-attention), the mechanism under everything you tuned by feel today.
- On evaluation: see this course's *Evaluating Agent Outputs*, *Benchmarking*, and *Testing Agents* activities for larger golden-test, benchmark, and property-based harnesses.
