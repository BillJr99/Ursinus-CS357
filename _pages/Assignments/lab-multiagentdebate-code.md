---
layout: assignment
permalink: /Assignments/MultiAgentDebateCode
title: "CS357: Foundations of Artificial Intelligence - Lab: Multi-Agent Patterns, Code Route"

info:
  coursenum: CS357
  points: 100
  purpose: "The code route through the Multi-Agent Patterns lab: finish and run the critique-and-refine loop, the debate, and the consensus pipeline in Python against Ollama, reading one config.json, then change one setting in each pattern and record what changed."
  goals:
    - To run a critique-and-refine loop, a multi-agent debate, and a sample, cluster, and synthesize consensus pipeline, and read what each one does round by round
    - To change one setting in each pattern and say what changed in its output
    - To try each pattern once on a task of your own and decide whether it beat a single call for what it cost in model calls
  readings:
    - rtitle: "Critique, Consensus, and the LLM Judge: One Loop, Three Uses"
      rlink: "Activities/liascript-critiqueconsensusjudge.md"
      liapage: true
    - rtitle: "Orchestration and Multi-Agent Patterns"
      rlink: "Activities/liascript-orchestrationworkshop.md"
      liapage: true
    - rtitle: "Measuring Multi-Agent Patterns (optional: calibration, reward hacking, the judge loop, the shootout, and the threshold sweep)"
      rlink: "../Tutorials/MultiAgentMeasurement"
    - rtitle: "The Local Agent Stack"
      rlink: "../Tutorials/AgentStack"

tags:
  - multi-agent
  - agents
  - evaluation

---

# Lab: Multi-Agent Patterns, Code Route

This is the **code route** through the [Multi-Agent Patterns lab]({{ site.baseurl }}/Assignments/MultiAgentDebate): you finish and run all three patterns in Python against Ollama, with every setting in one `config.json`.  The purpose, the route choice, the shared [Before You Start]({{ site.baseurl }}/Assignments/MultiAgentDebate#before-you-start) and its `config.json`, the troubleshooting table, the deliverables, the self-check, and the rubric are on the main page.  Work through the Parts below in order.

> **Time budget.** Plan on roughly an hour and a half for each Part plus an hour for the readme, from the main page.  Add up to half an hour for the virtual environment and the `requests`, `sentence-transformers`, scikit-learn, and numpy installs.  That install is the step that can eat time: if `pip` refuses with `externally-managed-environment`, the virtual environment is the fix.

---

## Before You Start

**Code path.**  `requests` is how your code talks to Ollama.  A virtual environment gives this lab its own Python and packages.  Inside the course container, `requests` is already installed, so you can skip to the `curl` line.

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install requests
python3 -c "import requests; print('requests ok')"
curl http://localhost:11434/api/tags
```

> **You should see.** The install finishes without an error, the check prints `requests ok`, and `curl` prints a JSON list that includes `llama3.2`.
>
> **If it fails.** "Connection refused" means Ollama is not running; start it with `ollama serve` in a separate terminal.  If `llama3.2` is missing, run `ollama pull llama3.2`.  Run the `source` line again in each new terminal.

> **If `pip` says `externally-managed-environment`.**  Your operating system manages its own Python (common on Ubuntu, Debian, WSL, and Homebrew), so it refuses packages installed directly into it, because they could break the tools that depend on it.  Nothing is wrong with your machine, and the virtual environment is the fix: run the first two lines, and then install again.  Do not use `--break-system-packages`.

> **If `python3 -m venv` says `ensurepip is not available`.**  On Ubuntu, Debian, and WSL, virtual environments come in a separate package.  Run `sudo apt install python3-venv`, delete the partial folder with `rm -rf .venv`, and then start again from the `venv` line.  If that package name is not found, use the version-specific name the error message gives you, such as `python3.14-venv`.

---

## Part A: Critique and Refine (30 points)

One call writes, a second call checks the draft against a written rubric, and a loop hands the second call's complaints back to the first.  Three rules keep the loop honest.  The critic runs at temperature 0 with a fixed seed, so the same draft gets the same verdict every time.  A critic reply that is not valid JSON **fails closed**: the loop treats it as "revise" and logs it, so it never accepts something it could not read.  When the round budget runs out, the loop returns the last draft with the outstanding critique attached, so whoever called it knows it did not finish.

`generate_draft` and `critique_draft` below are complete, so read them first.  You write the loop that connects them.  Here is what it does:

```text
loop(task):
    draft = nothing, critique = nothing
    for each round, up to the round budget:
        draft = generate(task, draft, critique)    # the first round writes; later rounds revise
        critique = critic(draft)
        if the verdict is accept:
            return the draft, marked accepted
    return the last draft with its outstanding critique, marked budget exhausted
```

The budget is what guarantees the loop ends.  A critic can keep finding issues forever, and every round costs two model calls.

### Practice

> **Code path: do this.**
> 1. Create `rubric.json` with the four docstring criteria below.
> 2. Create `critique_refine.py` and `run_a.py` with the code below, and replace each `# TODO` in `critique_refine_loop`.
> 3. Run `python3 run_a.py | tee practice_a.txt`.  `tee` shows the output and saves it to the file.  You need at least two loop rounds; if it accepts in round 1, run it again.

```json
{
  "task": "function_docstring",
  "criteria": [
    {"id": "C1", "name": "Purpose", "descriptor": "The docstring contains a one-sentence summary of what the function does, not how it does it."},
    {"id": "C2", "name": "Parameters", "descriptor": "Every parameter is listed with its name, type, and a brief description."},
    {"id": "C3", "name": "Return value", "descriptor": "The return value's type and meaning are explicitly described. If the function returns None, this is stated."},
    {"id": "C4", "name": "Example", "descriptor": "At least one usage example is provided in a doctest-compatible format (>>> function_call())."}
  ],
  "accept_threshold": "All four criteria must be met for a verdict of 'accept'."
}
```

```python
import requests
import json
import traceback

def load_config(path="config.json"):
    with open(path) as f:
        return json.load(f)

def load_rubric(config):
    with open(config["rubric_file"]) as f:
        return json.load(f)

def generate_draft(task_description, previous_draft=None, critique=None, config=None):
    """
    Generate a draft for the given task.
    If previous_draft and critique are provided, this is a revision call.
    """
    temperature = config["generator_temp_first"] if previous_draft is None else config["generator_temp_revise"]
    if previous_draft is None:
        user_message = f"Generate a draft for the following task:\n\n{task_description}"
    else:
        user_message = (
            f"Here is the task:\n\n{task_description}\n\n"
            f"Here is your previous draft:\n\n{previous_draft}\n\n"
            f"Here is the critique you must address:\n\n{json.dumps(critique, indent=2)}\n\n"
            f"Please revise the draft to address every issue listed. Return only the revised draft, no commentary."
        )
    messages = [{"role": "user", "content": user_message}]
    payload = {"model": config["model"], "messages": messages, "stream": False,
               "options": {"temperature": temperature}}
    try:
        response = requests.post(config["provider_url"], json=payload, headers=({"Authorization": f"Bearer {config['api_key']}"} if config.get("api_key") else {}), timeout=60)
        response.raise_for_status()
        return response.json()["message"]["content"]
    except Exception as e:
        print(f"[lab3:generate_draft] {e}")
        traceback.print_exc()
        raise

def critique_draft(draft, rubric, config):
    """
    Ask the critic to evaluate the draft against the rubric.
    Returns a dict: {"verdict": "accept"|"revise", "issues": [...]}
    On JSON parse failure, returns a "revise" verdict whose issue holds the raw output.
    """
    criteria_text = "\n".join(
        f"- {c['id']} ({c['name']}): {c['descriptor']}"
        for c in rubric["criteria"]
    )
    system_prompt = (
        "You are a strict quality critic. Evaluate the draft against every criterion below. "
        "Return ONLY valid JSON in this exact format, with no additional text:\n"
        '{"verdict": "accept" or "revise", "issues": ["issue 1", "issue 2", ...]}\n\n'
        "Use 'accept' only if ALL criteria are fully met. "
        "Use 'revise' if ANY criterion is not met. "
        "List every unmet criterion as a separate issue string.\n\n"
        f"CRITERIA:\n{criteria_text}\n\n"
        f"ACCEPT THRESHOLD: {rubric['accept_threshold']}"
    )
    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": f"DRAFT TO EVALUATE:\n\n{draft}"}
    ]
    payload = {"model": config["model"], "messages": messages, "stream": False,
               "options": {"temperature": config["critic_temp"], "seed": config["critic_seed"]}}
    try:
        response = requests.post(config["provider_url"], json=payload, headers=({"Authorization": f"Bearer {config['api_key']}"} if config.get("api_key") else {}), timeout=60)
        response.raise_for_status()
        raw = response.json()["message"]["content"]
    except Exception as e:
        print(f"[lab3:critique_draft:network] {e}")
        traceback.print_exc()
        raise
    # Try to parse JSON; fail closed on malformed output
    try:
        # Strip markdown code fences if present
        clean = raw.strip().removeprefix("```json").removeprefix("```").removesuffix("```").strip()
        critique = json.loads(clean)
        assert "verdict" in critique and "issues" in critique
        return critique
    except Exception as e:
        print(f"[lab3:critique_draft:json_parse] Malformed critic output, failing closed. Raw: {raw!r}")
        return {"verdict": "revise", "issues": [f"[JSON parse failure] Raw output: {raw[:200]}"]}

def critique_refine_loop(task_description, config, rubric, critic=critique_draft):
    """
    Run the generate/critique/refine loop.
    critic is any function (draft, rubric, config) -> {"verdict", "issues"}.
    Returns (final_draft, final_critique, rounds_used, termination_reason).
    """
    draft = None
    critique = None
    for round_num in range(1, config["round_budget"] + 1):
        print(f"\n=== Round {round_num} ===")
        # TODO: set draft with generate_draft.  Pass previous_draft=draft and critique=critique,
        #       which are both None on round 1, so that later rounds revise the last draft.
        print(f"[Generator] Draft (first 200 chars): {draft[:200]}...")
        # TODO: set critique by calling critic with the draft, the rubric, and config.
        print(f"[Critic] Verdict: {critique['verdict']}")
        if critique["issues"]:
            print(f"[Critic] Issues: {critique['issues']}")
        # TODO: if the verdict is "accept", return (draft, critique, round_num, "accepted").
    # Budget exhausted: return the last draft with the critique attached
    final_output = f"{draft}\n\n--- OUTSTANDING CRITIQUE (budget exhausted after {config['round_budget']} rounds) ---\n{json.dumps(critique, indent=2)}"
    return (final_output, critique, config["round_budget"], "budget_exhausted")
```

```python
# run_a.py: one single call, then the critique-and-refine loop, on the same task
from critique_refine import load_config, load_rubric, generate_draft, critique_refine_loop

TASK = "Write a Python docstring for a function called `merge_sorted_lists` that takes two sorted lists of integers and returns a single sorted list."
RUBRIC_FILE = "rubric.json"

config = load_config()
rubric = load_rubric({**config, "rubric_file": RUBRIC_FILE})

single = generate_draft(TASK, config=config)
print(f"=== SINGLE CALL (1 model call) ===\n{single}")

draft, critique, rounds, reason = critique_refine_loop(TASK, config, rubric)
print(f"\n=== LOOP: {reason} after {rounds} rounds ({2 * rounds} model calls) ===\n{draft}")
```

The `[lab3:generate_draft]` tag in each `except` block is a **located message**: it names the function that failed, and the traceback after it says why.  Keep these handlers, and give any model call you add one of its own.

> **You should see.** The single draft, then a banner, a draft preview, and a verdict per round, then `accepted` or an `OUTSTANDING CRITIQUE` block.  Abbreviated; your drafts and round count will differ.

```text
=== Round 1 ===
[Generator] Draft (first 200 chars): """Merge two sorted lists.
[Critic] Verdict: revise
[Critic] Issues: ['C4 (Example): No usage example in doctest format is provided.']

=== Round 2 ===
[Generator] Draft (first 200 chars): """Merge two sorted lists of integers into one sorted list.
[Critic] Verdict: accept

=== LOOP: accepted after 2 rounds (4 model calls) ===
```

**Predict:** if the critic wraps its JSON in a sentence such as "Here is my evaluation:", which branch of `critique_draft` runs, and what verdict does the loop receive?

### Try It

Pick one task of your own with criteria a reader can check by looking at the result: an email to a professor, a lab report abstract, a commit message, a set of instructions for a club event, or a piece of your team's project.

> **Do this.**
> 1. Copy `rubric.json` to `rubric_mytask.json` and rewrite the four descriptors for your task.  Keep the ids C1 to C4 and the `accept_threshold` line.  (No-code: make a second Critic preset with your criteria.)
> 2. Code path: in `run_a.py`, set `TASK` to your task and `RUBRIC_FILE` to `"rubric_mytask.json"`, then run `python3 run_a.py | tee tryit_a.txt`.   No-code: send your task to a Generator chat once and keep that draft as the single call, then run the Practice loop on the same task.
> 3. Read the two drafts against your own rubric and write one sentence in your readme: did the loop help, and what did it cost in model calls?  The single call is one model call; the loop is two per round.

---

## Part B: Debate (25 points)

Ask three copies of the same model "A backpack costs 10 dollars more than a water bottle.  Together they cost 30 dollars.  What does the water bottle cost?" and you may get two that say 15 and one that says 10.  (The answer is 10, since 10 + 20 = 30.)  Now show each one what the other two wrote and ask again.  Does the odd one out fix its arithmetic, does it talk the others into its answer, or does nobody move?

Round one is independent: each agent answers alone.  Later rounds are peer-informed: each agent reads the *other* agents' previous responses and may revise or hold its position.  Every response must end with an `ANSWER:` line, and the code reads the answer from that line only.  When the line is missing, the code prints a located warning and records no answer instead of guessing.  The final round is combined two ways: **majority vote**, which counts the answers, and a **judge agent**, which is one more model call that reads every agent's reasoning and picks the best-supported answer, even if only one agent gave it.

### Practice

> **Code path: do this.**
> 1. Add the `debate` block below to `config.json`, after `"rubric_file"`.  Add a comma after the `rubric_file` line.
> 2. Create `lab4.py` with the code below, and replace each `# TODO` in `extract_answer` and `majority_vote`.  Part C adds to this same file.
> 3. Create `run_b.py` below and run `python3 run_b.py | tee practice_b.txt`.  The saved output is your debate transcript.

```json
"debate": {"num_agents": 3, "num_rounds": 2, "temperature_schedule": [0.7, 0.4], "seed_base": 100}
```

Two pieces decide what the debate reports, and you write both.  `extract_answer` reads the final answer from a response.  It takes the last `ANSWER:` line, because a model sometimes repeats the template line earlier in its reply, and it warns when there is no such line.  A guess here would turn into a silent wrong vote.  `majority_vote` counts the answers exactly as written.

```python
import requests
import json
import re
import traceback
from collections import Counter

def load_config(path="config.json"):
    with open(path) as f:
        return json.load(f)

def agent_respond(question, agent_id, round_num, peer_answers, config):
    """
    Generate one agent's response for the given round.
    round_num: 1-indexed
    peer_answers: list of (agent_id, full_response) from the previous round (empty for round 1)
    Returns the full response text.
    """
    schedule = config["debate"]["temperature_schedule"]
    temp = schedule[min(round_num - 1, len(schedule) - 1)]
    seed = config["debate"]["seed_base"] + agent_id * 100 + round_num
    if round_num == 1:
        # Independent first round
        user_content = (
            f"Question: {question}\n\n"
            f"Think through this carefully and provide your answer. "
            f"End your response with a line in exactly this format:\n"
            f"ANSWER: <your answer here>"
        )
    else:
        # Peer-informed revision round
        peer_section = "\n\n".join(
            f"Agent {pid} said:\n{ans}" for pid, ans in peer_answers
        )
        user_content = (
            f"Question: {question}\n\n"
            f"Here are the answers from the other agents in the previous round:\n\n"
            f"{peer_section}\n\n"
            f"Review their reasoning. You may revise your answer if you find their arguments convincing, "
            f"or maintain your position with a rebuttal. "
            f"End your response with a line in exactly this format:\n"
            f"ANSWER: <your answer here>"
        )
    messages = [{"role": "user", "content": user_content}]
    payload = {"model": config["model"], "messages": messages, "stream": False,
               "options": {"temperature": temp, "seed": seed}}
    try:
        response = requests.post(config["provider_url"], json=payload, headers=({"Authorization": f"Bearer {config['api_key']}"} if config.get("api_key") else {}), timeout=60)
        response.raise_for_status()
        return response.json()["message"]["content"]
    except Exception as e:
        print(f"[lab4:agent_respond:agent{agent_id}:round{round_num}] {e}")
        traceback.print_exc()
        raise

def extract_answer(response_text, agent_id, round_num):
    """
    Extract the ANSWER: line from a response.
    Returns the answer string, or None if not found (with a located warning).
    """
    # TODO: find every ANSWER: line with re.findall(r"ANSWER:\s*(.+)", response_text, re.IGNORECASE).
    # TODO: if there is at least one, return the last one with .strip().
    # TODO: otherwise, print this warning and return None:
    #       [lab4:extract_answer] WARNING: Agent 2, round 1: no ANSWER: line found.

def run_debate(question, config):
    """
    Run a full multi-agent debate.
    Returns (final_answers_by_agent, all_round_transcripts, total_calls).
    """
    num_agents = config["debate"]["num_agents"]
    num_rounds = config["debate"]["num_rounds"]
    total_calls = 0
    # round_answers[round][agent_id] = (full_response, extracted_answer)
    round_answers = {}
    for round_num in range(1, num_rounds + 1):
        print(f"\n=== Debate Round {round_num} ===")
        round_answers[round_num] = {}
        for agent_id in range(num_agents):
            # Peer responses: all agents from the previous round except self
            if round_num == 1:
                peer_answers = []
            else:
                peer_answers = [
                    (pid, data[0])
                    for pid, data in round_answers[round_num - 1].items()
                    if pid != agent_id
                ]
            response = agent_respond(question, agent_id, round_num, peer_answers, config)
            answer = extract_answer(response, agent_id, round_num)
            round_answers[round_num][agent_id] = (response, answer)
            total_calls += 1
            print(f"  Agent {agent_id}: ANSWER = {answer}")
    # Final answers from last round
    final_answers = {
        agent_id: data[1]
        for agent_id, data in round_answers[num_rounds].items()
        if data[1] is not None
    }
    return final_answers, round_answers, total_calls

def majority_vote(final_answers):
    """
    Return the most common answer among the agents.
    In case of a tie, return the answer that reached the top count first.
    """
    if not final_answers:
        return None
    # TODO: count the answers with Counter(final_answers.values()), and return the most common
    #       one.  most_common(1) gives a list holding one (answer, count) pair.

def judge_aggregate(question, round_answers, config):
    """
    Send every agent's final-round response to a separate judge call.
    Returns (chosen_answer, judge_response_text); chosen_answer is None if the judge gave no ANSWER: line.
    """
    num_rounds = config["debate"]["num_rounds"]
    candidates = "\n\n".join(
        f"Agent {agent_id} (ANSWER: {answer or '(no answer)'}):\n{response}"
        for agent_id, (response, answer) in round_answers[num_rounds].items()
    )
    user_content = (
        f"Question: {question}\n\n"
        f"Several agents debated this question. Here is each agent's final response:\n\n"
        f"{candidates}\n\n"
        f"You are the judge. Do not count votes. Choose the answer that is best supported by correct reasoning, "
        f"even if only one agent gave it. Explain your choice in one or two sentences, then end with a line "
        f"in exactly this format:\n"
        f"ANSWER: <the answer you choose>"
    )
    payload = {"model": config["model"], "messages": [{"role": "user", "content": user_content}], "stream": False,
               "options": {"temperature": config["critic_temp"], "seed": config["critic_seed"]}}
    try:
        response = requests.post(config["provider_url"], json=payload, headers=({"Authorization": f"Bearer {config['api_key']}"} if config.get("api_key") else {}), timeout=60)
        response.raise_for_status()
        judge_text = response.json()["message"]["content"]
    except Exception as e:
        print(f"[lab4:judge_aggregate:network] {e}")
        traceback.print_exc()
        raise
    return extract_answer(judge_text, "judge", num_rounds), judge_text
```

```python
# run_b.py: one single call, then a full debate combined both ways, on the same question
from lab4 import load_config, agent_respond, extract_answer, run_debate, majority_vote, judge_aggregate

QUESTION = "A backpack costs 10 dollars more than a water bottle. Together they cost 30 dollars. What does the water bottle cost?"

config = load_config()
single = extract_answer(agent_respond(QUESTION, 0, 1, [], config), "single", 1)
print(f"=== SINGLE CALL (1 model call) ===\nANSWER = {single}")

final_answers, transcripts, calls = run_debate(QUESTION, config)
judge_choice, judge_text = judge_aggregate(QUESTION, transcripts, config)
print(f"\nFinal answers: {final_answers}")
print(f"Majority vote: {majority_vote(final_answers)}")
print(f"Judge agent: {judge_choice}")
print(f"Debate model calls: {calls + 1}")
```

The single call is agent 0's round-1 call made on its own, so the comparison asks whether the debate changed what one agent would have said alone.

> **You should see.** The single answer, two rounds of three agents, then both aggregates.  Your answers will differ, but the debate's call count is agents times rounds, plus one for the judge.

```text
=== SINGLE CALL (1 model call) ===
ANSWER = 15 dollars
=== Debate Round 1 ===
  Agent 0: ANSWER = 15 dollars
  Agent 1: ANSWER = 10 dollars
  Agent 2: ANSWER = 15 dollars
=== Debate Round 2 ===
  Agent 0: ANSWER = 10 dollars
  Agent 1: ANSWER = 10 dollars
  Agent 2: ANSWER = 15 dollars
Final answers: {0: '10 dollars', 1: '10 dollars', 2: '15 dollars'}
Majority vote: 10 dollars
Judge agent: 10 dollars
Debate model calls: 7
```

**Predict:** if the three final answers are `10`, `10.0`, and `$10`, what does `majority_vote` return, and is that the answer you wanted?

### Try It

Pick one question of your own with a short answer you can check: a calculation from another course, a scheduling puzzle, a factual question you can look up, or a decision your team has to make between named options.

> **Do this.**
> 1. Code path: set `QUESTION` in `run_b.py` to your question and run `python3 run_b.py | tee tryit_b.txt`.  No-code: send your question to one Debater R1 chat as the single call, then run the Practice debate on it.
> 2. Check the answers yourself and write one sentence in your readme: did the debate help, and what did it cost in model calls?

**Predict:** in a debate where two agents answer `15` and one answers `10` with correct working, which answer will `majority_vote` return, and which do you expect `judge_aggregate` to return?

---

## Part C: Consensus (25 points)

Ask the model "What makes a great study group, and what are the biggest pitfalls to avoid?" six times and you get six different paragraphs.  No two match word for word, so the vote from Part B has nothing to count.  Yet several of them clearly say the same thing in different words.

**Stochastic consensus** handles this.  At a temperature above zero, the model is a sampler: each call draws one answer from many plausible ones.  An **embedding** model turns each draft into a list of numbers, so that drafts with similar meaning get nearby lists.  We normalize those vectors to length 1 and group them by **cosine distance** (1 minus the cosine similarity).  Two drafts whose distance is under `distance_threshold` can share a group.  The size of each group is its **support count**.  A low-temperature **synthesizer** then gets one representative draft per group with its support count, never all six drafts.  It writes one answer that follows the majority, and when the split is close, it says so in one line.  That is six sampling calls and one synthesis call, seven in all.

> **Watch out.** Sampling helps only when the drafts' mistakes scatter.  If every draft shares the same bias, they land in one big group and look exactly like a strong consensus.

### Practice

**Code path.**  `sentence-transformers` and scikit-learn's `AgglomerativeClustering` do the embedding and the grouping.  Sampling and synthesis are provided.  You write one piece: choosing which draft speaks for each group.  The synthesizer sees only that draft, so a poor choice misrepresents the group.  We use the draft closest to the group's center:

```text
for each cluster:
    centroid = the average of the cluster's normalized vectors, scaled back to length 1
    representative = the draft whose vector has the largest dot product with the centroid
```

For vectors of length 1, the dot product is the cosine similarity, so the largest dot product is the closest draft.

> **Do this.**
> 1. Install the packages, and check that they load.  The first run downloads the embedding model, so give it a minute.  You should see `(3, 384)`.  An import error means the install went to a different Python than the one you ran, so activate your virtual environment first.
>
>    ```bash
>    python3 -m pip install sentence-transformers scikit-learn numpy
>    python3 -c "from sentence_transformers import SentenceTransformer as S; print(S('all-MiniLM-L6-v2').encode(['a', 'b', 'c']).shape)"
>    ```
>
> 2. Add the `consensus` block below to `config.json`, with a comma after the `debate` block.
> 3. Add the code below to the end of `lab4.py`, and replace each `# TODO` in `cluster_drafts`.
> 4. Create `run_c.py` below and run `python3 run_c.py | tee practice_c.txt`.  The saved output is your consensus transcript.

```json
"consensus": {"num_samples": 6, "sample_temperature": 0.8, "synthesizer_temperature": 0.1,
              "distance_threshold": 0.3, "embed_model": "all-MiniLM-L6-v2"}
```

```python
import numpy as np
from sentence_transformers import SentenceTransformer
from sklearn.cluster import AgglomerativeClustering

def sample_drafts(question, config):
    """
    Sample k independent drafts at high temperature.
    Returns list of draft strings.
    """
    k = config["consensus"]["num_samples"]
    temp = config["consensus"]["sample_temperature"]
    drafts = []
    for i in range(k):
        seed = config["debate"]["seed_base"] + i  # different seed per sample
        messages = [{"role": "user", "content": question}]
        payload = {"model": config["model"], "messages": messages, "stream": False,
                   "options": {"temperature": temp, "seed": seed}}
        try:
            response = requests.post(config["provider_url"], json=payload, headers=({"Authorization": f"Bearer {config['api_key']}"} if config.get("api_key") else {}), timeout=60)
            response.raise_for_status()
            draft = response.json()["message"]["content"]
            drafts.append(draft)
            print(f"  Sample {i+1}/{k}: {draft[:80]}...")
        except Exception as e:
            print(f"[lab4:sample_drafts:sample{i}] {e}")
            traceback.print_exc()
            raise
    return drafts

def cluster_drafts(drafts, config):
    """
    Embed drafts, normalize vectors, cluster by cosine distance.
    Returns (labels, normed, cluster_representatives).
    labels[i] = cluster ID for draft i.
    cluster_representatives: dict {cluster_id: (representative_draft, support_count)}
    """
    embed_model_name = config["consensus"]["embed_model"]
    threshold = config["consensus"]["distance_threshold"]
    try:
        embed_model = SentenceTransformer(embed_model_name)
        embeddings = embed_model.encode(drafts)
    except Exception as e:
        print(f"[lab4:cluster_drafts:embed] {e}")
        traceback.print_exc()
        raise
    # Normalize to unit vectors so cosine distance = 1 - dot product
    norms = np.linalg.norm(embeddings, axis=1, keepdims=True)
    normed = embeddings / norms
    # Merge groups while their average cosine distance stays under the threshold
    clustering = AgglomerativeClustering(
        n_clusters=None,
        distance_threshold=threshold,
        metric="cosine",
        linkage="average"
    )
    labels = clustering.fit_predict(normed)
    # For each cluster: the representative (the draft closest to its centroid) and its support count
    cluster_ids = set(labels)
    representatives = {}
    for cid in cluster_ids:
        indices = [i for i, l in enumerate(labels) if l == cid]
        support = len(indices)
        # TODO: set centroid to normed[indices].mean(axis=0), then divide it by np.linalg.norm(centroid).
        # TODO: make a list of normed[i] @ centroid for each i in indices.
        # TODO: set best_idx to the entry of indices at the position of the largest
        #       similarity.  int(np.argmax(similarities)) gives that position.
        representatives[cid] = (drafts[best_idx], support)
    print(f"\nClustering: {len(drafts)} drafts -> {len(cluster_ids)} clusters (threshold={threshold})")
    for cid, (rep, support) in sorted(representatives.items()):
        print(f"  Cluster {cid} (support={support}): {rep[:80]}...")
    return labels, normed, representatives

def synthesize(question, representatives, config):
    """
    Build a context from cluster representatives and synthesize a final answer.
    Returns the synthesized answer string.
    """
    # Sort by support (descending) so the synthesizer sees majority first
    sorted_clusters = sorted(representatives.items(), key=lambda x: -x[1][1])
    total_support = sum(s for _, (_, s) in sorted_clusters)
    context_parts = []
    for cid, (rep, support) in sorted_clusters:
        pct = support / total_support * 100
        context_parts.append(f"[Cluster {cid}, support={support}/{total_support} ({pct:.0f}%)]\n{rep}")
    context = "\n\n---\n\n".join(context_parts)
    majority_support = sorted_clusters[0][1][1]
    close_disagreement = len(sorted_clusters) > 1 and (majority_support / total_support) < 0.6
    system_prompt = (
        "You are a synthesizer. You receive several response clusters from independent samples. "
        "Each cluster is labeled with its support count. "
        "Your job:\n"
        "1. Follow the majority position on any factual conflicts.\n"
        "2. If there is a close disagreement (majority < 60% of samples), disclose it in one sentence at the end.\n"
        "3. Produce a single coherent, well-written response. Do not just concatenate the clusters.\n\n"
        + ("NOTE: There is a close disagreement among the samples. Disclose it." if close_disagreement else "")
    )
    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": f"Question: {question}\n\nClusters:\n\n{context}"}
    ]
    payload = {"model": config["model"], "messages": messages, "stream": False,
               "options": {"temperature": config["consensus"]["synthesizer_temperature"],
                           "seed": config["debate"]["seed_base"]}}
    try:
        response = requests.post(config["provider_url"], json=payload, headers=({"Authorization": f"Bearer {config['api_key']}"} if config.get("api_key") else {}), timeout=60)
        response.raise_for_status()
        return response.json()["message"]["content"]
    except Exception as e:
        print(f"[lab4:synthesize] {e}")
        traceback.print_exc()
        raise

def run_consensus(question, config):
    """Full sample-cluster-synthesize pipeline."""
    print(f"\n=== Sampling {config['consensus']['num_samples']} drafts ===")
    drafts = sample_drafts(question, config)
    print("\n=== Clustering ===")
    labels, embeddings, representatives = cluster_drafts(drafts, config)
    print("\n=== Synthesizing ===")
    synthesis = synthesize(question, representatives, config)
    total_calls = config["consensus"]["num_samples"] + 1  # samples + synthesizer
    return synthesis, drafts, labels, representatives, total_calls
```

```python
# run_c.py: one single call, then the consensus pipeline, on the same question
from lab4 import load_config, sample_drafts, run_consensus

QUESTION = "What makes a great study group, and what are the biggest pitfalls to avoid?"

config = load_config()
one_call = {**config, "consensus": {**config["consensus"], "num_samples": 1}}
single = sample_drafts(QUESTION, one_call)[0]
print(f"=== SINGLE CALL (1 model call) ===\n{single}")

synthesis, drafts, labels, reps, calls = run_consensus(QUESTION, config)
for i, (label, draft) in enumerate(zip(labels, drafts)):
    print(f"Draft {i + 1} -> cluster {label}: {draft[:80]}...")
print(f"\n=== SYNTHESIZED ANSWER ({calls} model calls) ===\n{synthesis}")
```

> **You should see.** The single answer, six sample previews, a clustering summary with support counts, each draft's cluster, and one synthesized answer, with a disclosure line when the split is close.  Abbreviated:

```text
=== Clustering ===
Clustering: 6 drafts -> 3 clusters (threshold=0.3)
  Cluster 0 (support=3): A great study group needs clear goals...
  Cluster 1 (support=2): The key ingredients are...
  Cluster 2 (support=1): Study groups work best when...

=== SYNTHESIZED ANSWER (7 model calls) ===
A great study group combines clear shared goals, consistent meeting times, and mutual accountability...
Note: there was minor disagreement about whether size or structure matters more.
```

**Predict:** look at the `close_disagreement` line in `synthesize`.  With six samples split 3, 2, and 1, does the synthesizer get the "disclose it" note?  What about a 4 and 2 split?

### Try It

Pick one open-ended question of your own, one with several reasonable answers: how to structure a project timeline, what to include in a lab safety briefing, which features a club website needs, or a design question your team is weighing.

> **Do this.**
> 1. Code path: set `QUESTION` in `run_c.py` to your question and run `python3 run_c.py | tee tryit_c.txt`.  No-code: one Sampler chat is the single call.  Then run the Practice pipeline on your question.
> 2. Read the single answer and the synthesis side by side, and write one sentence in your readme: did consensus help, and what did it cost in model calls?

Then go on to the [Self-Check Before You Submit]({{ site.baseurl }}/Assignments/MultiAgentDebate#self-check-before-you-submit) on the main page.
