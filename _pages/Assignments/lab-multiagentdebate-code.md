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
      rlink: "../Tutorials/AgentDebugging"

tags:
  - multi-agent
  - agents
  - evaluation

---

This is the **code route** of the [Multi-Agent Patterns lab]({{ site.baseurl }}/Assignments/MultiAgentDebate).  The hand-ins, the workbench, the patterns, the settings to change, the Try It tasks, the troubleshooting table, the deliverables, and the rubric are on the main page.  Here you get the code the Parts call and a contract for each function you write.  You write five functions and your own tests, and you plan the order of work.

**Plan first.**  Before you write code, put a short plan in your readme: the order you will build the five functions in, and the first test you will write for each.

---

## Setup

Run everything in the course container ([Course Container]({{ site.baseurl }}/Tutorials/CourseContainer)), which already has `requests`, `sentence-transformers`, and scikit-learn.  The container is deleted when you exit, so the embedding model downloads again each session.

```bash
docker compose run --rm cs357          # from your .devcontainer/ folder
cd multiagent
python3 -c "import requests, sklearn, numpy, sentence_transformers; print('imports ok')"
curl http://host.docker.internal:11434/api/tags
```

> **You should see.** `imports ok`, then a JSON object whose `models` list includes `llama3.2`.  "Connection refused" means Ollama is not running on your computer.  A missing `llama3.2` means `ollama pull llama3.2` on your computer.

Outside the container, make a virtual environment and install the packages into it, never into the system Python and never with `--break-system-packages`.

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python3 -m pip install requests sentence-transformers scikit-learn numpy
```

`externally-managed-environment` means you installed outside a virtual environment.  `ensurepip is not available` means your system needs its separate venv package, such as `python3-venv` on Ubuntu, Debian, and WSL.

---

## Part A: Critique and Refine

`critique_refine.py` is complete except for the loop.  Save it, and write `critique_refine_loop`.  Every model call below already has a located exception handler: keep them, and give any call you add its own.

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
        print(f"[critique_refine:generate_draft] {e}")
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
        print(f"[critique_refine:critique_draft:network] {e}")
        traceback.print_exc()
        raise
    # Try to parse JSON; fail closed on malformed output
    try:
        # Strip markdown code fences if present
        fence = "`" * 3
        clean = raw.strip().removeprefix(fence + "json").removeprefix(fence).removesuffix(fence).strip()
        critique = json.loads(clean)
        assert "verdict" in critique and "issues" in critique
        return critique
    except Exception as e:
        print(f"[critique_refine:critique_draft:json_parse] Malformed critic output, failing closed. Raw: {raw!r}")
        return {"verdict": "revise", "issues": [f"[JSON parse failure] Raw output: {raw[:200]}"]}
```

| You write | Returns | Contract |
|---|---|---|
| `critique_refine_loop(task_description, config, rubric, critic=critique_draft)` | `(final_draft, final_critique, rounds_used, reason)` | At most `config["round_budget"]` rounds.  Round 1 writes a draft, and each later round revises the previous draft against the previous critique.  `critic` is any function `(draft, rubric, config)` that returns `{"verdict", "issues"}`.  A verdict of `"accept"` ends the loop with reason `"accepted"`.  When the budget runs out, the reason is `"budget_exhausted"` and the draft is followed by a blank line, `--- OUTSTANDING CRITIQUE (budget exhausted after N rounds) ---`, and the last critique as indented JSON. |

The loop prints `=== Round N ===` before each round, then `[Generator] Draft (first 200 chars): ...`, `[Critic] Verdict: ...`, and `[Critic] Issues: [...]` when the critic listed any.  A `round_budget` of 1 never revises.  A critic reply that is not valid JSON must reach your loop as "revise".

Run it with this script.  It makes one single call and then the loop on the same task, so the call counts compare.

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

Run `python3 run_a.py | tee practice_a.txt`.  You need at least two rounds, so run it again if the critic accepts in round 1.  Abbreviated, and your drafts and round count will differ:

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

**Try It.**  Set `TASK` and `RUBRIC_FILE` (`"rubric_mytask.json"`) in `run_a.py`, and run `python3 run_a.py | tee tryit_a.txt`.

---

## Part B: Debate

Add the block below to `config.json` after `"rubric_file"`, with a comma after that line.

```json
"debate": {"num_agents": 3, "num_rounds": 2, "temperature_schedule": [0.7, 0.4], "seed_base": 100}
```

`lab4.py` starts with the code below, which holds the two model calls.  You write three functions in it: `extract_answer`, `majority_vote`, and `run_debate`.  Part C adds to this same file.

```python
import requests
import json
import traceback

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

| You write | Returns | Contract |
|---|---|---|
| `extract_answer(response_text, agent_id, round_num)` | the answer string, or `None` | The text after the **last** `ANSWER:` line, case-insensitive and stripped, because a reply may repeat the template line earlier.  With no such line, print `[lab4:extract_answer] WARNING: Agent {agent_id}, round {round_num}: no ANSWER: line found.` and return `None`. |
| `majority_vote(final_answers)` | the most common answer, or `None` for an empty dict | Counts the answers exactly as written, so `10`, `10.0`, and `$10` are three answers.  A tie goes to the answer that reached the top count first. |
| `run_debate(question, config)` | `(final_answers, round_answers, total_calls)` | Round 1 is independent.  In each later round an agent gets the *other* agents' full responses from the round before.  `round_answers[r][agent_id]` is `(full_response, answer)` for every round `r` from 1 to `num_rounds`, which `judge_aggregate` reads.  `final_answers` maps agent to answer for the last round and leaves out agents with no answer.  `total_calls` counts agent calls only.  It prints `=== Debate Round N ===` and then `  Agent i: ANSWER = ...` for each agent. |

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

The single call is agent 0's round-1 call on its own, so the comparison asks whether the debate changed what one agent would have said alone.  Run `python3 run_b.py | tee practice_b.txt`.  Your answers will differ, but the debate's call count is agents times rounds, plus one for the judge.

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

**Try It.**  Set `QUESTION` in `run_b.py` to your question, and run `python3 run_b.py | tee tryit_b.txt`.

---

## Part C: Consensus

Add the block below to `config.json`, with a comma after the `debate` block.  Then add the code below it to the end of `lab4.py`, and write `cluster_drafts`.

```json
"consensus": {"num_samples": 6, "sample_temperature": 0.8, "synthesizer_temperature": 0.1,
              "distance_threshold": 0.3, "embed_model": "all-MiniLM-L6-v2"}
```

```python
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

| You write | Returns | Contract |
|---|---|---|
| `cluster_drafts(drafts, config)` | `(labels, normed, representatives)` | Embed the drafts with `config["consensus"]["embed_model"]` using `sentence-transformers`, normalize the vectors to length 1, and group them with scikit-learn's `AgglomerativeClustering` by cosine distance under `distance_threshold`.  `labels[i]` is draft `i`'s cluster id, `normed` is the normalized embedding array, and `representatives` maps each cluster id to `(representative_draft, support_count)`.  Choose the representative by a rule you can state in one sentence, and state it in your readme.  It prints `Clustering: N drafts -> K clusters (threshold=T)` and then `  Cluster c (support=s): ` with the first 80 characters of each representative.  An embedding failure prints a located `[lab4:cluster_drafts:embed]` message and a traceback, then re-raises. |

The synthesizer sees only the representatives, so a poor choice misrepresents its group.  Clustering needs at least two drafts.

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

Run `python3 run_c.py | tee practice_c.txt`.  You should see the single answer, six sample previews, the clustering summary, each draft's cluster, and one synthesized answer, with a disclosure line when the split is close.  Abbreviated:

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

**Try It.**  Set `QUESTION` in `run_c.py` to your question, and run `python3 run_c.py | tee tryit_c.txt`.

---

## Tests

Write `test_lab.py` with `unittest`.  It must pass without Ollama, so it tests your logic and never the model.  Cover every edge case in the three contracts above.  Run it with:

```bash
python3 -m unittest -v test_lab
```

You should see one line per test, then `Ran N tests` and `OK`.  A test that only passes when the model happens to answer a certain way is a bad test.

## Common Errors

- `TypeError` on `draft[:200]`: what your loop assigns to `draft`. It must be the reply string, not a dict or `None`.
- `KeyError: 'debate'` or `'consensus'`: the block in `config.json`, and the comma before it. Add the missing block or comma.
- `ImportError: cannot import name` from `lab4` or `critique_refine`: the file name and the function name the run script imports. Make them match exactly, and run from the folder that holds the files.
- A wrong vote that looks right: how `extract_answer` cleans the answer, against how `majority_vote` counts it. Normalise case and spaces before you count.

Stuck?  Reread the matching deck on the main page, then come to office hours.

Then go on to the [Deliverables]({{ site.baseurl }}/Assignments/MultiAgentDebate#deliverables) on the main page.
