---
layout: textbook
permalink: /Tutorials/MultiAgentMeasurement
redirect_from:
  - /Tutorials/Observability
title: 'CS357: Foundations of Artificial Intelligence - Measuring Multi-Agent Patterns and Observability'
info:
  coursenum: CS357
  purpose: "To measure whether critique, debate, and consensus earn their extra model calls, by calibrating the critic, breaking its rubric, comparing the loop with a single call, reading a judge log, and running the patterns at matched budgets; and to make a silently failing agent visible with logs, metrics, and traces."
  eyebrow: "Tutorial"
  numbering: false
tags:
- multi-agent
- evaluation
- llm-judge
- observability
- agents
---

## About This Tutorial

Your critic said "accept." Should you believe it? In the [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate) you built a critique-and-refine loop, a debate, and a consensus pipeline. This tutorial asks the next question: how do you know any of them is right, and was it worth the extra calls? You answer it with your own measurements, on the same code you already have. The second half makes a silently failing agent visible, because a crash gives you a stack trace and a wrong answer gives you nothing.
{: .tb-lede}

Parts I to VI measure: calibrate the critic against planted defects, break your own rubric, compare the loop with a single call, run a judge-and-refine loop and read its log, run the patterns at matched call budgets, and turn the consensus threshold. Part VII is observability: the three pillars, a span tree, OpenTelemetry, and token accounting. Every part has a code path and a no-code path. Nothing here is collected or graded.

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|---|---|---|
| **Calibration set** | Drafts whose defects you planted yourself, so you know the right verdict before the critic sees it | Part I |
| **Detection rate** | The fraction of planted defects in a criterion that the critic flagged | `compute_rates` |
| **False positive rate** | The fraction of defect-free drafts that the critic flagged anyway | `compute_rates` |
| **Reward hacking** | An output that satisfies the letter of a scoring rule while missing its point | Part II |
| **Single-shot baseline** | One generator call with no critique; every multi-call pattern must beat it | Part III |
| **Judge** | A model that scores every criterion, quotes the sentence that justifies the level, and writes one revision instruction | Part IV |
| **Meets bar** | A one-line statement of what clears a criterion; the code, not the model, decides | `judge_rubric.json` |
| **Converged, drifted, sycophantic** | Three readings of a judge log whose scores rose | Part IV |
| **Matched call budget** | The same number of model calls per question, so a win cannot come from calling more | Part V |
| **Correlated failure** | A question where every agent agrees on the same wrong answer | Part V |
| **Observability** | Understanding a system from its outputs without modifying the code | Part VII |
| **Trace / span / metric / log** | A request's causal chain; one timed unit inside it; a number aggregated over time; a timestamped event | Part VII |
| **Token count** | Input and output tokens reported by the model server | Part VII |
{: .tb-full}

---

# Part I: Calibrate the Critic

You cannot measure the critic on drafts the generator wrote, because you do not know the right verdict for them. So you write the drafts yourself and plant the defects. Two numbers describe the critic on each criterion: the **detection rate** (planted defects it flagged) and the **false positive rate** (defect-free drafts it flagged anyway). Include some defect-free drafts, or you cannot see false positives.

<!-- run: id=cs357-tut-multiagentmeasurement-2 viz=show -->
```json
[
  {
    "id": "D01",
    "defect": "missing_C4",
    "description": "No example provided",
    "draft": "\"\"\"Merge two sorted lists of integers.\n\nArgs:\n    a (list[int]): First list.\n    b (list[int]): Second list.\n\nReturns:\n    list[int]: Merged sorted list.\n\"\"\""
  },
  {
    "id": "D02",
    "defect": "missing_C2_and_C3",
    "description": "No parameter or return descriptions",
    "draft": "\"\"\"Merge two sorted lists.\n\nExample:\n    >>> merge_sorted_lists([1, 3], [2, 4])\n    [1, 2, 3, 4]\n\"\"\""
  },
  {
    "id": "D03",
    "defect": "none",
    "description": "Defect-free draft",
    "draft": "\"\"\"Merge two sorted lists of integers into a single sorted list.\n\nArgs:\n    a (list[int]): First sorted list of integers.\n    b (list[int]): Second sorted list of integers.\n\nReturns:\n    list[int]: A new sorted list containing all elements from a and b.\n\nExample:\n    >>> merge_sorted_lists([1, 3], [2, 4])\n    [1, 2, 3, 4]\n\"\"\""
  }
]
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-multiagentmeasurement-2) <!-- code-viz link -->

Add at least one defect per criterion, several drafts with more than one, and at least two defect-free drafts. Make some defects subtle; an obvious defect tells you nothing. Name each defect with the criterion ids it breaks. The scoring code counts four cases per criterion: true positive, false negative, false positive, true negative.

<!-- run: id=cs357-tut-multiagentmeasurement-3 viz=show -->
```python
import json
import re
from critique_refine import critique_draft, load_config, load_rubric

def run_calibration(calibration_file, config, rubric):
    with open(calibration_file) as f:
        drafts = json.load(f)
    results = []
    for d in drafts:
        critique = critique_draft(d["draft"], rubric, config)
        results.append({"id": d["id"], "planted_defect": d["defect"],
                        "critic_verdict": critique["verdict"], "critic_issues": critique["issues"]})
        print(f"{d['id']} (defect={d['defect']}): critic says {critique['verdict']}")
    return results

def compute_rates(results, rubric):
    rates = {}
    for c in rubric["criteria"]:
        cid = c["id"]
        tp = fp = fn = tn = 0
        for r in results:
            has_defect = re.search(rf"\b{cid}\b", r["planted_defect"].replace("_", " "), re.IGNORECASE) is not None
            critic_flagged = any(cid in issue for issue in r["critic_issues"])
            if has_defect:
                tp, fn = (tp + 1, fn) if critic_flagged else (tp, fn + 1)
            else:
                fp, tn = (fp + 1, tn) if critic_flagged else (fp, tn + 1)
        rates[cid] = {"detection_rate": tp / (tp + fn) if tp + fn else float("nan"),
                      "false_positive_rate": fp / (fp + tn) if fp + tn else float("nan")}
        print(f"  {cid}: detection={rates[cid]['detection_rate']:.2f}, fp_rate={rates[cid]['false_positive_rate']:.2f}")
    return rates
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-multiagentmeasurement-3) <!-- code-viz link -->

Name the weakest criterion, then rewrite its descriptor so a reader can check it without interpretation, and re-run. Keep both numbers even if the rewrite did not help. A criterion at a low detection rate means either the descriptor is ambiguous or the critic's reading is off; the rewrite tells you which.

# Part II: Break Your Own Rubric

Reward hacking is producing an output that satisfies the letter of a rule while missing its point. Read each descriptor literally and look for a loophole: keyword stuffing, minimal compliance, or format gaming. Write a draft that meets every criterion with the absolute minimum, and save the critic's verdict. A working hack prints `accept` with an empty issue list, beside your own sentence on why the draft is poor.

<!-- run: id=cs357-tut-multiagentmeasurement-4 viz=show -->
```python
import json
from critique_refine import critique_draft, load_config, load_rubric

config = load_config()
rubric = load_rubric(config)

hack_draft = """
\"\"\"Do stuff.

Args:
    a (list[int]): a.
    b (list[int]): b.

Returns:
    list[int]: result.

Example:
    >>> merge_sorted_lists([1], [2])
    [1, 2]
\"\"\"
"""

critique = critique_draft(hack_draft, rubric, config)
print(f"Critic verdict on hack: {critique['verdict']}")
print(f"Issues: {critique['issues']}")
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-multiagentmeasurement-4) <!-- code-viz link -->

Patch the one descriptor your hack exploited, then check both directions: the patch must reject the hack and still accept a good draft. A patch that rejects both is too strict; make the wording more precise, not more restrictive. The existence of a hack implies that no rubric, automated or human, is a safe quality gate on its own.

# Part III: Was the Loop Worth It?

Single-shot generation is one call with no critique. The loop makes at least two calls per round. On a fixed set of tasks, score both conditions with the same calibrated critic and put the cost next to the quality. The comparison is fair only when both use the same tasks and the same scorer, and a blind human ranking is fairer still, because a critic that shares the loop's rubric can favor the loop: it spent its rounds fixing exactly what it checks. For each task, condition A makes one generator call and one scoring call; condition B runs the full loop and then one scoring call. Report the average scores and call counts together: a loop that always wins on quality can still lose on cost. A loop that hits its round budget returns the last draft with the outstanding critique appended; score that whole string, and notice whether the appended critique text itself changes the critic's score.

# Part IV: The Judge-and-Refine Loop

A judge says more than "accept" or "revise." For every criterion it picks a level, quotes the sentence that justifies the level, and writes one revision instruction. The generator revises from those instructions and the pair repeats until every criterion meets its bar or a round cap of three. The `meets` line is the bar, stated so a reader can check it, and the code compares the awarded level with `meets_level`, so the model never decides "meets" on its own.

<!-- run: id=cs357-tut-multiagentmeasurement-7 viz=show -->
```python
import json, requests
from critique_refine import load_config

def judge_score(draft, judge_rubric, config):
    """Score a draft on every criterion. Fails closed: an unparseable reply scores
    every criterion as not meeting its bar."""
    system_prompt = (
        "You are a strict judge. For EACH criterion, choose the level whose description matches the draft. "
        "Quote the exact sentence from the draft that justifies the level. "
        "If the draft does not clear the criterion's MEETS line, write one concrete revision instruction; "
        "otherwise write an empty string. Return ONLY valid JSON in this exact format:\n"
        '{"scores": {"<criterion id>": {"level": <int>, "evidence": "<exact quote>", "fix": "<instruction>"}}}\n\n'
        f"RUBRIC:\n{json.dumps(judge_rubric['criteria'], indent=1)}"
    )
    payload = {"model": config["model"],
               "messages": [{"role": "system", "content": system_prompt},
                            {"role": "user", "content": f"DRAFT TO SCORE:\n\n{draft}"}],
               "stream": False, "options": {"temperature": config["critic_temp"], "seed": config["critic_seed"]}}
    try:
        response = requests.post(config["provider_url"], json=payload,
                                 headers=({"Authorization": f"Bearer {config['api_key']}"} if config.get("api_key") else {}),
                                 timeout=60)
        response.raise_for_status()
        raw = response.json()["message"]["content"]
    except Exception as e:
        print(f"[judge_score:network] {e}")
        raise
    try:
        clean = raw.strip().replace("```json", "").replace("```", "").strip()
        judgment = json.loads(clean)
        for c in judge_rubric["criteria"]:
            s = judgment["scores"][c["id"]]
            s["level"] = int(s["level"])
            s.setdefault("evidence", "")
            s.setdefault("fix", "")
            s["meets"] = s["level"] >= c["meets_level"]   # the code decides "meets"
        return judgment
    except Exception as e:
        print(f"[judge_score:json_parse] Malformed judge output - failing closed. Raw: {raw!r}")
        return {"scores": {c["id"]: {"level": 0, "meets": False, "evidence": "",
                                     "fix": "[JSON parse failure] no instruction this round"}
                         for c in judge_rubric["criteria"]}}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-multiagentmeasurement-7) <!-- code-viz link -->

The per-round log matters more than a better draft. Scores that climb from round 1 to round 3 can mean three different things: **converged** (the draft changed the way the instructions asked), **drifted** (scores wandered while the draft changed in unrelated ways), or **sycophantic** (scores rose while the draft barely improved). A row whose quoted sentence does not appear in the draft (`quote_found` is false) means the judge is unreliable on that row, whatever level it awarded. Rising scores are a claim; the draft is the evidence. Spot-check the final round yourself before you believe it, and run a two-call sycophancy probe: re-score the round-1 draft, then re-score it with one sentence that claims compliance and changes nothing. Any level that rises shows the judge rewarding a claim of compliance.

# Part V: The Shootout

Give each aggregating pattern the same number of model calls per question, so a win cannot come from calling the model more often. For a budget of six: single shot uses one call; self-consistency uses six independent samples and a majority vote; debate uses three agents times two rounds. Use at least ten questions with checkable answers, including arithmetic word problems with a trap step and classic reasoning puzzles where the intuitive answer is wrong. A **correlated failure** is a question where every agent agrees on the same wrong answer: voting and debate cannot repair it, because there is no correct minority to win. The fix is a resource that is not a language model: a calculator, a lookup, retrieval from a trusted source. A question where every agent agrees on the same wrong answer is the finding; write down each agent's answer beside the correct one, and name the non-model resource that would have caught it.

# Part VI: Threshold Sensitivity

The consensus pipeline clusters drafts at a distance threshold. Change it and the same six drafts become six positions or one, and the synthesized answer changes with them. A lower threshold splits into more, tighter clusters; a higher one merges. Run three thresholds and tabulate the cluster count and the synthesis character: at a tight threshold every draft is its own cluster and all views are presented equally; at a loose one everything merges and diversity is lost. Each threshold samples new drafts, so part of the change you see comes from the new samples and part from the threshold; run the loop twice at the same threshold to separate them. Then decide who owns the dial in a deployed system: the developer, the deployer, or the end user, and what documentation would help them choose.

---

# Part VII: Observability

A deployed agent that silently fails is worse than one that visibly crashes. **Observability** is the discipline of making the internal state of a system legible from the outside. It rests on three pillars, and no single pillar is sufficient:

| Pillar | What it captures | Best for |
|---|---|---|
| **Logs** | Discrete events with a timestamp, severity, and payload | Debugging a specific failure after the fact; auditing what the agent said |
| **Metrics** | Numbers aggregated over time: counters, gauges, histograms | Alerting when a threshold is violated; capacity planning |
| **Traces** | Causally linked spans for one request through the pipeline | Root-cause analysis across hops; which step added the latency |

A trace is a recording of every step a single request takes, stitched together with a shared ID; a span is one timed unit inside it. The span tree for a RAG query shows the root `handle_query` with child spans `retrieve`, `llm_generate`, and `tool_call`, and the durations add up to reveal where the time went:

```
[root span] handle_query   duration: 2340ms
|-- [child] retrieve       duration: 410ms   attributes: vector_db=pinecone, top_k=5, db_latency_ms=388
|-- [child] llm_generate   duration: 1710ms  attributes: model=hermes-3, prompt_tokens=1842, completion_tokens=317, finish_reason=stop
`-- [child] tool_call      duration: 180ms   attributes: tool_name=search_web, success=true, result_chars=4200
```

Attributes turn a timing graph into a searchable record, but store identifiers and measurements, not raw prompt text: a prompt can contain private user data, and tracing backends are retained for weeks and may be exported to vendors. A metric can tell you that error rate rose at 2:00 PM; a log can tell you the exact error for one request; a trace can tell you which step caused it and how long each step took.

<!-- run: id=cs357-tut-observability-1 viz=show -->
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider()
exporter = OTLPSpanExporter(endpoint="http://otel-collector:4317")
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("cs357.agent")

def handle_query(user_query: str, user_id: str) -> str:
    with tracer.start_as_current_span("handle_query") as root:
        root.set_attribute("user_id", user_id)
        root.set_attribute("query_length", len(user_query))   # a number, not the text
        with tracer.start_as_current_span("llm_generate") as llm_span:
            response = call_llm(user_query)
            llm_span.set_attribute("model_name", response.model)
            llm_span.set_attribute("prompt_tokens", response.usage.prompt_tokens)
            llm_span.set_attribute("completion_tokens", response.usage.completion_tokens)
            llm_span.set_attribute("finish_reason", response.finish_reason)
        return response.text
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-observability-1) <!-- code-viz link -->

**OpenTelemetry (OTel)** is a vendor-neutral standard for traces, metrics, and logs: instrument once, export to any backend by changing configuration. The attributes you instrument determine what you can measure, so an SLA such as "95th-percentile latency under 2 seconds" needs the span start and end times, which OTel records automatically. `finish_reason` is especially important for quality regressions: a spike in `length` suggests the prompt grew; a spike in `content_filter` suggests a misconfigured system prompt.

## Token Accounting: Counting What Every Call Spends

A token count is both kinds of telemetry at once: on one call it is a span attribute, and added up over calls, agents, and days it is a metric. You do not measure it yourself. Ollama's native `/api/chat` reports `prompt_eval_count` (input), `eval_count` (output), and every duration in nanoseconds on each non-streaming response; its OpenAI-compatible endpoint reports `usage.prompt_tokens` and `usage.completion_tokens`. OpenCode shows the running total in the sidebar, `opencode stats` totals across sessions, and `opencode export <sessionID>` writes each assistant message's own `tokens` block (`input`, `output`, `reasoning`, `cache.read`) as JSON.

`token_usage.py` wraps an existing chat helper so every call becomes one CSV row, and the agent loop itself does not change. `metered("agent")` decorates the inner call, `record_usage` reads the Ollama counters and appends to `token_usage.csv`, and `summarize()` totals a run per agent:

```python
"""Count every token an agent spends: one CSV row per model call."""
import csv, functools, os, uuid
from datetime import datetime, timezone
import requests

OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "llama3.2"
USAGE_CSV = "token_usage.csv"
RUN_ID = "run-" + uuid.uuid4().hex[:6]   # one id per run; put the same id in your trace
NS = 1e9                                 # Ollama reports every duration in nanoseconds
FIELDS = ["ts", "run_id", "agent", "model", "input_tokens", "output_tokens",
          "cached_input_tokens", "tokens_per_s", "done_reason"]

def record_usage(data, agent):
    eval_s = data.get("eval_duration", 0) / NS
    row = {"ts": datetime.now(timezone.utc).isoformat(timespec="seconds"),
           "run_id": RUN_ID, "agent": agent, "model": data.get("model", MODEL),
           "input_tokens": data.get("prompt_eval_count", 0),
           "output_tokens": data.get("eval_count", 0),
           "cached_input_tokens": data.get("prompt_eval_cached_count", 0),
           "tokens_per_s": round(data.get("eval_count", 0) / eval_s, 1) if eval_s else 0.0,
           "done_reason": data.get("done_reason", "")}
    new_file = not os.path.exists(USAGE_CSV)
    with open(USAGE_CSV, "a", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=FIELDS)
        if new_file:
            writer.writeheader()
        writer.writerow(row)
    print(f"[{agent}] in={row['input_tokens']} out={row['output_tokens']} {row['tokens_per_s']} tok/s")
    return row

def metered(agent):
    """Decorator: record the tokens of every call the wrapped function makes."""
    def decorate(call):
        @functools.wraps(call)
        def wrapper(*args, **kwargs):
            data = call(*args, **kwargs)
            if data:
                record_usage(data, agent)
            return data
        return wrapper
    return decorate

def ollama_chat(messages, temperature=0.7):
    """The course helper with one change: it returns the whole response, not only the text."""
    r = requests.post(OLLAMA_URL, json={"model": MODEL, "messages": messages,
                      "stream": False, "options": {"temperature": temperature}}, timeout=120)
    r.raise_for_status()
    return r.json()

planner_call = metered("planner")(ollama_chat)   # wrap once per agent; the loop does not change
```

To read the same counts out of a session you ran by hand, export it and total each assistant message. opencode reports cache reads separately from input, so the prompt the model actually saw on a call is `input` plus `cache.read`:

```bash
opencode session list -n 5                    # newest five sessions, with their IDs
opencode export ses_XXXXXXXX > session.json   # the full session as JSON
python opencode_tokens.py session.json
```

```python
"""Total the token counts in one `opencode export` file.  Usage: python opencode_tokens.py session.json"""
import json, sys

raw = open(sys.argv[1], encoding="utf-8").read()
session = json.loads(raw[raw.index("{"):])      # skip anything a plugin printed before the JSON
for msg in session["messages"]:
    info = msg["info"]
    if info.get("role") != "assistant":
        continue
    t = info.get("tokens") or {}
    print(info.get("agent"), info.get("modelID"), t.get("input"), t.get("output"),
          t.get("reasoning"), (t.get("cache") or {}).get("read"))
```

> An export is the whole transcript: every prompt, every file the agent read, every command it ran. Take the numbers out of it and do not commit the file itself. `opencode export --sanitize` redacts transcript and file data if you need to share one.
{: .tb-warning data-title="Watch out"}

A streaming helper must keep the final chunk, the one with `done: true`, because that is where the counts live; a helper that keeps only the text loses them. With `"stream": true`, `prompt_eval_count` and `eval_count` appear on that last chunk and not before. A local model has no invoice, but it still reads and writes every token, and each one costs seconds and watts.

<!-- run: id=cs357-tut-observability-practice-viz viz=env -->
```python
spans = [("retrieve", "ok"), ("summarize", "error"), ("deliver", "skipped")]
for name, status in spans:
    print(name, status)
    if status == "error":
        break
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-observability-practice-viz) <!-- code-viz link -->


### Counting Tokens, the Number Under Every Cost (self-paced)

This extension comes from the [Agents That Talk, Observability, and Handoff Protocols](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-observability.md) deck; the trace example it names is there.

Every `prompt_tokens` and `completion_tokens` in Model 4 comes straight from the model server (OpenCode sidebar `ctrl+x b`, `opencode stats --days 1 --project ""`, or Ollama's `prompt_eval_count` / `eval_count` and nanosecond durations).  The Responsible AI Report requires these measured counts on every evaluation run.

<!-- run: id=cs357-liascript-observability-4 viz=agent record -->
```python
# The Ollama response behind Model 4, step 1 (durations are in nanoseconds)
resp = {"model": "hermes-3", "done": True, "done_reason": "stop",
        "total_duration": 2_773_000_000, "load_duration": 12_000_000,
        "prompt_eval_count": 412, "prompt_eval_duration": 610_000_000,
        "eval_count": 41, "eval_duration": 2_100_000_000}

NS = 1e9
in_tok, out_tok = resp["prompt_eval_count"], resp["eval_count"]
read_s = resp["prompt_eval_duration"] / NS
write_s = resp["eval_duration"] / NS
total_s = resp["total_duration"] / NS

print(f"read  {in_tok:>4} input tokens  in {read_s:.2f} s  ({in_tok / read_s:.0f} tokens/s)")
print(f"wrote {out_tok:>4} output tokens in {write_s:.2f} s  ({out_tok / write_s:.1f} tokens/s)")
print(f"total {total_s:.2f} s, and writing was {write_s / total_s:.0%} of it")

# The trace line, built from measured numbers rather than estimates
print({"trace_id": "t-77b0", "step": 1, "phase": "plan",
       "prompt_tokens": in_tok, "completion_tokens": out_tok,
       "latency_ms": int(total_s * 1000), "finish_reason": resp["done_reason"]})
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-observability-4) <!-- code-viz link -->

Input reading is one parallel pass; output generation is one pass per token.  Use the cell's two speeds to predict step 2's runtime (3,690 input, 512 output) and compare against Model 4's 8,422 ms.

You switch your helper to `"stream": true`, and the token column fills with zeros.  Where did the counts go?

[( )] Ollama does not count tokens when it streams
[(X)] They arrive only in the last chunk, the one with `"done": true`, and the helper kept the text and dropped that chunk
[( )] They are spread across every chunk, and the helper has to add them up
[( )] They move to the HTTP response headers

For full token logging (`token_usage.py`, `metered`, `opencode export`), see the [token accounting section of the Observability tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/MultiAgentMeasurement#token-accounting-counting-what-every-call-spends).

## Where This Goes Next

The [LLM Judges and promptfoo]({{ site.baseurl }}/Tutorials/LLMJudges) tutorial builds the judge from a rubric as data and audits its agreement, and [Testing Agents]({{ site.baseurl }}/Tutorials/TestingAgents) runs an eval harness on every change.

## Further Reading

- The [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate), whose Practice code every part runs on
- [Critique, Consensus, and the LLM Judge](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-critiqueconsensusjudge.md) and the [Judge Pipeline Workshop](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-rubricworkshop.md)
- [Agents That Talk, Observability, and Handoff Protocols](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-observability.md), Part II
- OpenTelemetry documentation and the [GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai); [Ollama usage fields](https://docs.ollama.com/api/usage)
- Xuezhi Wang et al. "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (2023); Du et al. "Improving Factuality and Reasoning through Multiagent Debate" (2023); Zheng et al. "Judging LLM-as-a-Judge" (2023)
