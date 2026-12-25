---
layout: textbook
permalink: /Tutorials/TokensEnergyCost
title: 'CS357: Foundations of Artificial Intelligence - Tokens, Energy, and Cost: Measuring What Your Agent Spends'
info:
  coursenum: CS357
  purpose: "To count the tokens an agent actually spends, from the numbers the model server hands back, and to turn those counts into an energy, carbon, and cost estimate whose every assumption is named, sourced, and replaceable."
  eyebrow: "Tutorial"
  numbering: false
tags:
- tokens
- observability
- responsible-ai
- cost
---

## About This Tutorial

[Walk through this tutorial's code, step by step](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/?mode=explain&tour=walkthrough#cs357-tut-tokensenergycost-1) <!-- code-viz walkthrough link -->

Your teammate writes "our agent use had no cost" because the OpenCode sidebar said `$0.00`.  No one can check that sentence, and it is not true.  A local model still reads and writes every token, and each token costs your machine seconds and draws watts from the wall.  This tutorial shows you how to replace that sentence with numbers that someone else can check against your logs.
{: .tb-lede}

This tutorial is also the how-to guide for **Area 1 of the Responsible AI Report**, which every final-project team submits.  Area 1 is "Environmental Tracking and Token Use" on the [Final Project page](https://www.billmongan.com/Ursinus-CS357-Fall2026/Projects/FinalProject#the-responsible-ai-report-required-in-every-direction).  Part I counts the tokens in one recorded model response by itself, so you can see where every number comes from.  Part II builds trace lines from those measured numbers and adds them up per run, per task, and per agent.  Part III turns the totals into energy, carbon, and cost, with every assumption written down as a named parameter.  Part IV maps all of it onto the report.

Each part has two paths, and either one is enough:

- **The code path** is plain Python over a saved Ollama JSON response.  Every cell runs as written, with no network and no Ollama.  Run the cells in order in one folder.
- **The no-code path** reads the same counts from OpenCode or Open WebUI and does the arithmetic in a spreadsheet.

Once the practice numbers make sense, try the same steps on runs of a system you choose.  Your team's final project is the obvious choice, but any agent you have run this semester works.

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|:-----|:------------------------|:------------------------|
| **Input (prompt) tokens** | The tokens the model read on one call: the system prompt, the history you resent, tool results, and the new question | Ollama's `prompt_eval_count`; OpenCode's input total |
| **Output (completion) tokens** | The tokens the model wrote on one call.  The model writes each one in a separate step, so output tokens cost far more time than input tokens | Ollama's `eval_count`; OpenCode's output total |
| **Measured versus estimated** | A measured count is the number the model server handed back.  An estimate is one you computed yourself, for example by dividing characters by four.  The report asks for measured counts, and it marks any rows that are not | The `measured` field in every trace line in Part II |
| **Trace line** | One JSON object per model call, with a run identifier, the agent, the model, the token counts, and the time | `trace.jsonl`, the same file the Observability session writes |
| **Named parameter** | An assumption stored under a name, with its unit and its source, so a reader can see it and replace it | The `P` dictionary in Part III, or the Assumptions tab of your spreadsheet |
| **Grid carbon intensity** | Grams of CO2 equivalent emitted per kilowatt-hour of electricity where your machine is plugged in.  It varies by region | `grid_g_per_kwh` in Part III |
| **Hosted price avoided** | Your token counts priced at a comparable hosted model's published rate: the bill you would have paid if you had not run locally | `price_in_per_million` and `price_out_per_million` in Part III |
{: .tb-full}

---

# Part I: One Response, Counted by Hand

## 1.  Where the Counts Come From

You never have to compute a token count.  The model server counts every token it reads and writes, and it hands you the number.  Your job is to read that number, keep it, and add it up.  This semester you can read it in the places below, taken from the [token accounting section of the Observability tutorial](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/Observability#token-accounting-counting-what-every-call-spends):

| Where | Input tokens | Output tokens | Also there |
|:--|:--|:--|:--|
| **OpenCode**, the sidebar (`ctrl+x b` if hidden) | The session's running token count, and the share of the context window used | (same panel) | Cost, which reads `$0.00` for a local model |
| **OpenCode**, `opencode stats --days 1 --project ""` | Input, totaled | Output, totaled | Cache reads, cost, tokens per session; add `--models` for a per-model split |
| **OpenCode**, `opencode export <sessionID>` | `tokens.input` on each assistant message | `tokens.output` | `tokens.cache.read`, `agent`, `modelID`; the prompt the model saw is `input` plus `cache.read` |
| **Ollama**, every `/api/chat` or `/api/generate` response | `prompt_eval_count` | `eval_count` | `prompt_eval_duration`, `eval_duration`, `total_duration`, `load_duration`, all in **nanoseconds** |
{: .tb-full}

> Ollama reports every duration in nanoseconds.  A `total_duration` of `2773000000` is 2.773 seconds, not 2,773 seconds.  Divide by one billion before you do anything else with it.
{: .tb-warning data-title="Watch out"}

**To save a response of your own** (this needs Ollama running on your machine; inside the course container, change `localhost` to `host.docker.internal`):

<!-- run: id=cs357-tut-tokensenergycost-3 viz=show -->
```bash
curl -s http://localhost:11434/api/chat -d '{
  "model": "llama3.2",
  "messages": [{"role": "user", "content": "In one sentence, what is a token?"}],
  "stream": false
}' > response.json
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/?mode=explain#cs357-tut-tokensenergycost-3) <!-- code-viz link -->

Keep `"stream": false`.  With streaming on, the counts arrive only in the last chunk (the one with `"done": true`).  A helper that keeps only the text loses them.

## 2.  Code Path: Read One Saved Response

The response below comes from step 1 of Model 4 in the *Agents That Talk, Observability, and Handoff Protocols* session, trimmed to its usage fields.  The cell writes it to `response.json`, the same file that the `curl` command above makes.  Then the cell reads the file back, so it runs with no network.  To use your own response, delete the two lines that write the file.

```python
import json

# A recorded Ollama /api/chat response, trimmed to the usage fields.  Every duration is in nanoseconds.
# Writing it to a file stands in for the `curl ... > response.json` you would run on your own machine.
RECORDED = """{"model": "hermes-3", "done": true, "done_reason": "stop",
 "total_duration": 2773000000, "load_duration": 12000000,
 "prompt_eval_count": 412, "prompt_eval_duration": 610000000,
 "eval_count": 41, "eval_duration": 2100000000}"""
with open("response.json", "w") as f:
    f.write(RECORDED)

with open("response.json") as f:
    resp = json.load(f)

NS = 1e9
in_tok = resp["prompt_eval_count"]       # input (prompt) tokens
out_tok = resp["eval_count"]             # output (completion) tokens
read_s = resp["prompt_eval_duration"] / NS
write_s = resp["eval_duration"] / NS
total_s = resp["total_duration"] / NS

print(f"read  {in_tok:>4} input tokens  in {read_s:.2f} s  ({in_tok / read_s:.0f} tokens/s)")
print(f"wrote {out_tok:>4} output tokens in {write_s:.2f} s  ({out_tok / write_s:.1f} tokens/s)")
print(f"total {total_s:.2f} s, and writing was {write_s / total_s:.0%} of it")

# The trace line, built from measured numbers rather than estimates
measured = "prompt_eval_count" in resp and "eval_count" in resp
line = {"run_id": "t-77b0", "task": "T1", "agent": "planner", "model": resp["model"],
        "prompt_tokens": in_tok, "completion_tokens": out_tok,
        "latency_ms": int(total_s * 1000), "finish_reason": resp["done_reason"],
        "measured": measured}
with open("trace.jsonl", "a") as f:
    f.write(json.dumps(line) + "\n")
print(json.dumps(line))
```

It prints:

```
read   412 input tokens  in 0.61 s  (675 tokens/s)
wrote   41 output tokens in 2.10 s  (19.5 tokens/s)
total 2.77 s, and writing was 76% of it
{"run_id": "t-77b0", "task": "T1", "agent": "planner", "model": "hermes-3", "prompt_tokens": 412, "completion_tokens": 41, "latency_ms": 2773, "finish_reason": "stop", "measured": true}
```

The model read ten times as many input tokens in well under a second, but it took two seconds to write forty-one output tokens.  Reading the prompt is one parallel pass, and writing is one pass per token.  Notice also that every number in the trace line came from the response.  Nobody typed in or guessed any of them, and the `measured` field says so.

## 3.  No-Code Path: Read the Same Numbers on Screen

- **OpenCode.**  At the end of a run, open the sidebar (`ctrl+x b`) and write down the session's token count.  Then run `opencode stats --days 1 --project ""` and find the same session's input and output tokens in the totals.  The sidebar's `$0.00` is the bill you avoided, not the energy you spent.
- **Open WebUI.**  When the reply comes from an Ollama model, hover over the small information icon under the reply.  Open WebUI shows the response's usage fields there, including `prompt_eval_count`, `eval_count`, and the durations.  If your version shows nothing there, use OpenCode or the `curl` command above instead.  Do not fill the gap with a guess.

Copy each reading into one row of a spreadsheet.  Use the columns that the report's token table asks for: **run, task, agent, model, input tokens, output tokens, time**.  If your tool does not report time, write down the clock time when the run starts and when it ends.  Label that column as wall-clock time, because it includes time spent in tools as well as in the model.

### Questions to Work Through

1.  Use the two speeds from the cell to predict how long a call with 3,690 input and 512 output tokens should take on the same machine.  Write your prediction down before you look at question 2.

2.  Model 4 in the Observability session logged that call at 8,422 milliseconds.  Compare your prediction with it, and say what the gap suggests: a faster machine, a prompt served partly from cache, or a trace line you should not trust.

    *Hint:* Which of the two speeds dominates your prediction, and which of the two token counts does a cache change?

3.  A streamed response, or a reply from a provider that does not report counts, reaches the Section 2 cell without `prompt_eval_count`.  Which line of the cell fails first?  Is a cell that stops better or worse than one that quietly writes a zero into your token table, and why?

---

# Part II: From One Call to a Whole Run

## 4.  A Trace Line per Call, Summed per Run, Task, and Agent

One response is one call.  A run of your system is many calls, made by several agents across several tasks.  Area 1 asks you to report tokens **per run, per task, and per agent**, so a reader can see which agent or step dominates the cost.  If every call writes one trace line with a `run_id`, a `task`, and an `agent`, each of those totals is the same loop with a different key.

The cell below uses a small practice trace.  The two planner rows are Model 4's two plan steps from the Observability session.  **The two critic rows are made up for practice; they are not measurements.**  Before you run it, predict which agent reads more input tokens and which writes more output tokens.

<!-- run: id=cs357-tut-tokensenergycost-1 viz=env -->
```python
import json
from collections import defaultdict

# Practice trace: one run, two tasks, two agents.  The planner rows are Model 4's two
# plan steps from the Observability session; the critic rows are made up for practice.
TRACE = """\
{"run_id": "t-77b0", "task": "T1", "agent": "planner", "model": "hermes-3", "prompt_tokens": 412, "completion_tokens": 41, "latency_ms": 2773, "measured": true}
{"run_id": "t-77b0", "task": "T1", "agent": "critic", "model": "hermes-3", "prompt_tokens": 980, "completion_tokens": 60, "latency_ms": 1900, "measured": true}
{"run_id": "t-77b0", "task": "T2", "agent": "planner", "model": "hermes-3", "prompt_tokens": 3690, "completion_tokens": 512, "latency_ms": 8422, "measured": true}
{"run_id": "t-77b0", "task": "T2", "agent": "critic", "model": "hermes-3", "prompt_tokens": 4310, "completion_tokens": 88, "latency_ms": 4600, "measured": true}
"""
with open("practice_trace.jsonl", "w") as f:
    f.write(TRACE)

with open("practice_trace.jsonl") as f:
    rows = [json.loads(line) for line in f if line.strip()]

unmeasured = [r for r in rows if not r.get("measured")]
if unmeasured:
    print(f"WARNING: {len(unmeasured)} rows are estimates, not measurements")

def total_by(key):
    sums = defaultdict(lambda: {"calls": 0, "in": 0, "out": 0, "s": 0.0})
    for r in rows:
        t = sums[r[key]]
        t["calls"] += 1
        t["in"] += r["prompt_tokens"]
        t["out"] += r["completion_tokens"]
        t["s"] += r["latency_ms"] / 1000
    return sums

for key in ["run_id", "task", "agent"]:
    print(f"\nper {key}")
    print(f"{key:<8} {'calls':>5} {'input':>7} {'output':>7} {'seconds':>8}")
    for name, t in total_by(key).items():
        print(f"{name:<8} {t['calls']:>5} {t['in']:>7} {t['out']:>7} {t['s']:>8.1f}")

tasks = total_by("task")
avg_in = sum(t["in"] for t in tasks.values()) / len(tasks)
avg_out = sum(t["out"] for t in tasks.values()) / len(tasks)
print(f"\naverage per task: {avg_in:.0f} input, {avg_out:.0f} output tokens")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-tut-tokensenergycost-1) <!-- code-viz link -->

The run totals 9,392 input and 701 output tokens over 17.7 seconds.  The cell also prints the per-task and per-agent tables and the average per task.  To use your own system, point the `open` call at your own `trace.jsonl` (or at the `token_usage.csv` that the Observability tutorial's `metered` decorator writes) and delete the lines that write the practice file.  If your trace has more than one run, the `run_id` table gets one row per run.

## 5.  No-Code Path: Totals in the Spreadsheet

Put one call (or, from OpenCode, one session) per row in a tab named **Tokens**, with the columns from Section 3.  Then:

- **Per run:** `=SUMIF(A:A, "t-77b0", E:E)` totals the input tokens of run `t-77b0` when column A is the run and column E is input tokens.  Change the column letter for output tokens and time.
- **Per task and per agent:** the same `SUMIF`, with the condition on the task column or the agent column.  A pivot table does all three at once if you know how to make one.  It is optional.
- **Average per task:** the per-task totals divided by the number of tasks.

OpenCode's sidebar and `opencode stats` give you totals per session, not per agent.  If your system has several agents and you are on the no-code path, give each agent its own rows.  Run each agent in its own session, or read the counts for each reply in Open WebUI.

### Questions to Work Through

{:start="4"}
4.  Check the prediction you made before running the cell.  Which agent read more input tokens, and which wrote more output tokens?  What does high input with low output suggest that agent is being sent?

    *Hint:* Question 11 of the Observability tutorial asks the same thing about a critic that uses 70% of the input tokens.  Does a critic need the whole transcript, or only the draft it is judging?

5.  Task T2 cost far more than task T1.  Using the [Memory and Context tutorial](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/MemoryAndContext), say where you would expect the extra input tokens to come from, and which column of your table would show a fix working.

6.  One teammate's rows come from OpenCode and another's from a characters-divided-by-four estimate.  What should the report's token table say about those rows, and why does the `measured` field exist?
{: start="4"}

---

# Part III: From Tokens to Energy, Carbon, and Cost

## 6.  Every Assumption Gets a Name

Each conversion is one multiplication by an assumption.  That is fine, but a hidden assumption is not.  The method comes from Part VII of the [Training Data, Bias, IP, Privacy, Governance, and the Cost of Inference](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-biasdata.md) session, which Area 1 points to:

- **Energy** is measured generation time multiplied by your machine's power draw under load.
- **Carbon** is that energy multiplied by your region's grid carbon intensity.  The Cost of Inference session also asks you to compute it a second way, as tokens multiplied by a per-token rate, and to report both.
- **Cost** is the token count priced at a comparable hosted model's published rate (the bill you avoided by running locally), plus the electricity.

Here is where each parameter's value comes from, and which ones you must find yourself:

| Parameter | Unit | Value in the cell | Where it comes from |
|:--|:--|:--|:--|
| `machine_watts` | watts | **blank, you fill it** | No course source.  Measure your machine under load (a plug-in meter, `nvidia-smi`, or `powermetrics` on a Mac) and say how |
| `grid_g_per_kwh` | g CO2e per kWh | 770.9 lb per MWh, converted | EPA eGRID2023 U.S. total output rate, as cited in Part VII of the Cost of Inference session.  Replace it with your region's rate from the EPA Power Profiler (epa.gov/egrid/power-profiler) |
| `g_per_input_token`, `g_per_output_token` | g CO2e per token | 5.3e-7 and 1.6e-6 | The offline profile in the course's [`energy-profiles.json`](https://www.billmongan.com/Ursinus-CS357-Fall2026/files/agent-templates/deliberation-harness/config/energy-profiles.json), derived from a 0.0005 g per local query midpoint; the file names its sources |
| `price_in_per_million`, `price_out_per_million` | dollars per million tokens | **blank, you fill it** | Look up a comparable hosted model's published price.  Write down the model, the page, and the date you read it |
| `dollars_per_kwh` | dollars per kWh | **blank, you fill it** | The rate on your electricity bill |
{: .tb-full}

## 7.  Code Path: The Estimate

The cell takes the run totals from Part II and leaves every unsourced parameter as `None`.  It computes whatever it can from the parameters that have values, and it lists the ones still missing instead of inventing them.

<!-- run: id=cs357-tut-tokensenergycost-2 viz=env -->
```python
# Run t-77b0, totaled in the previous cell
input_tokens = 9392
output_tokens = 701
generation_seconds = 17.695

# ---- Parameters: every assumption has a name, a unit, and a source.  Replace them. ----
LB_TO_G = 453.592
P = {
    # MEASURE: no source in the course gives your machine's draw.  Use a plug-in meter,
    # nvidia-smi, or powermetrics on a Mac, and write down which.
    "machine_watts": None,
    # SOURCE: EPA eGRID2023 U.S. total output rate, 770.9 lb CO2e/MWh, as cited in Part VII
    # of the Cost of Inference session.  Replace with your region (epa.gov/egrid/power-profiler).
    "grid_g_per_kwh": 770.9 * LB_TO_G / 1000,
    # SOURCE: energy-profiles.json, offline profile (0.0005 g per local query midpoint).
    "g_per_input_token": 5.3e-7,
    "g_per_output_token": 1.6e-6,
    # LOOK UP: a comparable hosted model's published price, in dollars per million tokens.
    # Write down the model, the page, and the date you read it.
    "price_in_per_million": None,
    "price_out_per_million": None,
    # LOOK UP: the rate on your electricity bill, in dollars per kWh.
    "dollars_per_kwh": None,
}

missing = [name for name, value in P.items() if value is None]

def need(*names):
    """True only when every named parameter has a value."""
    return all(P[n] is not None for n in names)

kwh = None
if need("machine_watts"):
    kwh = P["machine_watts"] * generation_seconds / 3600 / 1000
    print(f"Energy: {kwh * 1000:.3f} Wh")
    print(f"Carbon from measured time: {kwh * P['grid_g_per_kwh']:.4f} g CO2e")

carbon_tokens = input_tokens * P["g_per_input_token"] + output_tokens * P["g_per_output_token"]
print(f"Carbon from per-token rates: {carbon_tokens:.4f} g CO2e")

if need("price_in_per_million", "price_out_per_million"):
    hosted = (input_tokens / 1e6) * P["price_in_per_million"] + (output_tokens / 1e6) * P["price_out_per_million"]
    print(f"Hosted price avoided: ${hosted:.4f}")
if kwh is not None and need("dollars_per_kwh"):
    print(f"Electricity: ${kwh * P['dollars_per_kwh']:.6f}")

print(f"grid intensity in use: {P['grid_g_per_kwh']:.1f} g CO2e per kWh")
print("still to fill and source:", ", ".join(missing) if missing else "nothing")
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-tut-tokensenergycost-2) <!-- code-viz link -->

As shipped, the cell can compute only the per-token carbon line.  It prints that line and then names the four parameters you still have to fill and source.  Fill in your measured wattage, and the energy and time-based carbon lines appear.  Fill in a price, and the hosted price line appears.  Change nothing else.  If the two carbon figures disagree, that is a finding, not a bug.  Report both, and say which assumption drives the gap.

The course's [`token_meter.py`](https://www.billmongan.com/Ursinus-CS357-Fall2026/files/agent-templates/deliberation-harness/tools/token_meter.py) computes the per-token part from an Ollama response.  It also adds a share of the model's one-time training emissions.  That share is optional for Area 1.  If you include it, say in your report that `energy-profiles.json` itself calls its lifetime-request denominator an assumption.

## 8.  No-Code Path: An Assumptions Tab

Add a second tab named **Assumptions** with four columns: **name, value, unit, source**.  Put each parameter from the table in Section 6 on its own row.  Leave a value blank until you have a source for it.  Then name each value cell with the parameter names above (in Google Sheets, Data > Named ranges; in Excel, Formulas > Define Name), so the formulas read like the code:

| Result | Formula, for a row where E is input tokens, F is output tokens, and G is seconds |
|:--|:--|
| Energy (kWh) | `=G2*machine_watts/3600/1000` |
| Carbon from time (g) | `=H2*grid_g_per_kwh`, where H holds the energy |
| Carbon from tokens (g) | `=E2*g_per_input_token + F2*g_per_output_token` |
| Hosted price avoided ($) | `=E2/1000000*price_in_per_million + F2/1000000*price_out_per_million` |
| Electricity ($) | `=H2*dollars_per_kwh` |
{: .tb-full}

A blank assumption shows up as a zero or an error in every cell that uses it.  That is how the spreadsheet tells you which values still need a source.  Do not type a number into a formula.  Anyone who wants to check your estimate should be able to change one cell on the Assumptions tab and see every total change.

### Questions to Work Through

{:start="7"}
7.  Before you fill in `machine_watts`, predict whether the time-based and token-based carbon figures will agree to within a factor of two.  Then fill it in with your own measured number and check.

8.  Which parameter in the table has the most assumptions between it and the thing it describes?  Which one could you settle with a single measurement?

    *Hint:* The per-token rate was derived from a per-query band, not from your machine.  Your wattage can be read off a meter.

9.  The estimate for one run is a fraction of a gram.  What do you multiply it by before it is a number a policy could govern?
{: start="7"}

> "The dashboard said $0.00, so the run was free."  The token count is the same whether or not anyone bills for it.  That is why the report asks for tokens rather than dollars, and then converts them to energy, carbon, and cost with every assumption stated.
{: .tb-pitfall data-title="Common Misconception"}

---

# Part IV: Your Area 1 Write-Up

## 9.  What the Report Asks For

Area 1 asks for four things, and its evidence list has three items.  Here they are with the part of this tutorial that produces each one:

| Area 1 requires | What you submit | Made in |
|:--|:--|:--|
| **Count the tokens**: input and output for every evaluation run, from OpenCode's session display or Ollama's `prompt_eval_count` and `eval_count`, with `eval_duration` and `total_duration` for time | A token table with the columns run, task, agent, model, input tokens, output tokens, time | Part I |
| **Total and average them**: tokens per run, per task, and per agent | The same table, with the totals and the average per task | Part II |
| **Estimate energy, carbon, and cost**, stating and citing every assumption; an order-of-magnitude estimate is acceptable, a hidden assumption is not | The estimate with its assumptions and sources | Part III |
| **Compare one alternative**: a smaller model, fewer agents, a shorter context, or the monolith baseline, and say whether the difference in quality justifies the difference in cost | The comparison | Exercise 3 below |
{: .tb-full}

For each of the four areas, the report's deliverables also ask for at least one change that the team made, or deliberately declined to make, because of what it measured.  For Area 1, that change usually comes from the comparison.

**How it fits your direction.**  The Final Project page says what to measure in each direction:

- **Direction A:** run it on the frozen 10-task evaluation set, for both the monolith baseline and the multi-agent system, so the token and cost comparison sits beside the accuracy comparison.
- **Direction B:** count the tokens of your team's own AI use: the model you probed during adversarial probing and any AI tools you used in the research.  Do not count the audited system.
- **Direction C:** run it on the published artifact, using its worked examples and property-test inputs, and publish the token figures in the README or in GOVERNANCE.md's known limitations.  In the contribution variant, measure the feature you contributed.

> Start measuring in Sprint 1.  You cannot rebuild token counts from memory in week 14.  The Final Project page also says that a report assembled at the end from a single run cannot score above beginning.  Your proposal's Responsible AI measurement plan already names how you will count tokens and who owns this area.  This tutorial shows that person how to do it.
{: .tb-warning data-title="Watch out"}

On Demo Day, the technical segment shows the token and cost table next to your evaluation results, and the stakeholder segment gives one plain-language sentence about what the system costs to run.

---

# Part V: Counting Tokens by Tokenizer, and Pricing a Chat

Parts I to IV used the counts the model server handed back.  This part explains what those counts are made of, why two tokenizers disagree about the same text, and how to turn a count into a price and a context-window check before you run anything.  The measured counts still come from the model server (Ollama's `prompt_eval_count` and `eval_count`; OpenCode's sidebar and `opencode stats`).  Counting by hand is for planning only.

## 10.  What a Token Is

A model does not read letters or words.  It reads **tokens**: chunks of text from a fixed vocabulary the tokenizer learned, usually 100,000 to 200,000 entries.  Common words are one token.  Rare words, names, and numbers are split into pieces.  The model's input, output, price, and context limit are all counted in tokens, not words.

## 11.  Tokenizing Real Sentences

These were produced with `tiktoken` 0.14.0 (OpenAI's open tokenizer library), run locally, with two of its encodings: `cl100k_base` (used by GPT-4 and GPT-3.5-era models) and `o200k_base` (used by GPT-4o-era models). A tokenizer belongs to a model family. Llama, Gemini, Claude and others use different vocabularies, so their counts will differ; tiktoken counts are a teaching example, not a count for your model.

Command: `uv run --with tiktoken python tok.py`, where `tok.py` encodes each string with `tiktoken.get_encoding(name).encode(s)` and decodes each id to show the piece. Pieces are shown with their leading space, which is part of the token.

| Text | Characters | Words | `cl100k_base` | `o200k_base` | Pieces in `o200k_base` |
|---|---|---|---|---|---|
| The cat sat on the mat. | 23 | 6 | 7 | 7 | `The`, ` cat`, ` sat`, ` on`, ` the`, ` mat`, `.` |
| Tokenization is unbelievably straightforward. | 45 | 4 | 7 | 6 | `Token`, `ization`, ` is`, ` unbelievably`, ` straightforward`, `.` (`cl100k_base` splits ` unbelievably` into ` unbelie` + `vably`) |
| Ursinus College is in Collegeville, Pennsylvania. | 49 | 6 | 11 | 11 | `U`, `rs`, `inus`, ` College`, ` is`, ` in`, ` College`, `ville`, `,`, ` Pennsylvania`, `.` |
| The quick brown fox jumps over the lazy dog. | 44 | 9 | 10 | 10 | one token per word and the final `.` |
| Explain photosynthesis in one sentence. | 39 | 5 | 8 | 7 | `Explain`, ` photos`, `ynthesis`, ` in`, ` one`, ` sentence`, `.` |
| def add(a, b): return a + b | 27 | 7 | 10 | 10 | `def`, ` add`, `(a`, `,`, ` b`, `):`, ` return`, ` a`, ` +`, ` b` |
| Mongan | 6 | 1 | 2 | 2 | `M`, `ongan` |
| ontology | 8 | 1 | 1 | 1 | `ontology` |
| unhappiness | 11 | 1 | 3 | 3 | `un`, `h`, `appiness` |
| 1234567 | 7 | 1 | 3 | 3 | `123`, `456`, `7` (digits chunk in threes) |
| hello (no space) and ` hello` (with a space) | 5 and 6 | 1 | 1 and 1 | 1 and 1 | two different tokens |
| Hello, world! | 13 | 2 | 4 | 4 | `Hello`, `,`, ` world`, `!` |
| I love you. Te quiero. 我爱你. | 27 | 6 | 13 | 11 | `I`, ` love`, ` you`, `.`, ` Te`, ` quiero`, `.`, ` 我`, `爱`, `你`, `.` (`cl100k_base` splits the Chinese into byte fragments) |
{: .tb-full}

### What to Notice

1. The rule of thumb "a token is about four characters, or three quarters of a word" is a planning figure for English prose, not a law. The first row is 23 characters and 7 tokens (3.3 characters per token); `Mongan` is 6 characters and 2 tokens (3.0). A name the vocabulary has not seen costs more than a common word of the same length.
2. A word and its capitalized or spaced variant are different tokens (`hello` and ` hello`). This is why prompts that differ only by a space can change a model's behavior.
3. `ontology` is one token but `unhappiness` is three. Frequency in the training text, not length, decides whether a string is a token.
4. The two encodings disagree on 3 of the 13 rows in the table: the same text costs more or less depending on the tokenizer. The newer vocabulary was cheaper on the multilingual line (11 against 13), which matters for pricing in languages other than English.
5. Numbers are chunked in threes, which is one reason models are shaky at arithmetic on long numbers.

## 12.  Cost and Context-Window Arithmetic

Two prices and one window decide a request. Every number below is a parameter you replace with your model's published value. **The prices here are illustrative round numbers, not any provider's current price list.** Read the real price page the day you do the arithmetic and write down the model, the page and the date.

- Input price, illustrative: $3 per million tokens. Output price, illustrative: $15 per million tokens. Output costs more because each output token takes a separate pass through the model.
- Context window, illustrative: 8,192 tokens, counting input plus output.

**One request.** A 600-token prompt and a 300-token answer:

- Input cost: 600 / 1,000,000 x $3 = $0.0018. Output cost: 300 / 1,000,000 x $15 = $0.0045. Total: $0.0063.

**A chat of 10 turns where the history is resent every turn** (the model keeps no memory; the client resends everything). The system prompt is 500 tokens, each user message is 100 tokens, each answer is 300 tokens. Turn *n* sends 500 + 400 x (n - 1) + 100 = 600 + 400 x (n - 1) input tokens.

| Turn | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Input tokens | 600 | 1,000 | 1,400 | 1,800 | 2,200 | 2,600 | 3,000 | 3,400 | 3,800 | 4,200 |

- Total input over the chat: 24,000 tokens. Total output: 10 x 300 = 3,000 tokens. (Output is only 11% of the tokens and it is 38% of the cost: 3,000 x `$15/M` = `$0.045` against 24,000 x `$3/M` = `$0.072`. Total `$0.117`.)
- **The lesson:** input grows by a constant step each turn, so the total input grows with the *square* of the number of turns. Doubling the turns roughly quadruples the input cost. This is why the Memory and Context tutorial's trimming and summarizing matter, and why a critic agent that is shown the whole transcript costs so much more than one shown only the draft.
- **When does the window run out?** Turn *n* needs 600 + 400 x (n - 1) + 300 (the answer it must also fit) at most 8,192. Turn 19 sends 7,800 input tokens and needs 8,100 in all, which fits. Turn 20 sends 8,200 input tokens, which already exceeds the window before it writes a word. The chat breaks at turn 20 without trimming.

**Speed.** From the recorded Ollama call in Section 1: 412 input tokens read in 0.61 s (675 tokens a second) and 41 output tokens written in 2.10 s (19.5 tokens a second). Reading is one parallel pass, and writing is one pass per token.

### Try It

1.  Predict, then count with the table above: how many tokens is `Collegeville` alone?

    *Answer:* two tokens in both encodings (`College` and `ville`, with no leading space when the word stands alone; inside a sentence the first piece carries its space).  The point is the prediction, then the check.

2.  Using the illustrative prices, price a request with a 2,000-token prompt and a 500-token answer.

    *Answer:* 2,000/1,000,000 x 3 = `$0.006`; 500/1,000,000 x 15 = `$0.0075`; total `$0.0135`.

3.  A 12-turn chat with the same sizes as above: how many input tokens in total, and does turn 12 fit an 8,192-token window?

    *Answer:* turn 12 sends 600 + 400 x 11 = 5,000 input tokens; the total over 12 turns is 12 x 600 + 400 x (0 + 1 + ... + 11) = 7,200 + 400 x 66 = 33,600 input tokens.  Turn 12 needs 5,300 in all, which fits.

4.  Your team: copy this sprint's token counts from OpenCode's sidebar or `opencode stats` into the evidence folder's table, marking each row measured or estimated.

### Checks for Understanding

- *Why do output tokens cost more than input tokens?* Input is processed in one parallel pass. Each output token needs its own pass, and passes cannot be parallelized across tokens of the same answer.
- *A teammate's token estimate uses characters divided by four. What does the report say about that row?* It is marked estimated, not measured. For code and non-English text the estimate is worse.
- *Your prompt stays the same but your model changes. Do the token counts change?* Usually yes: each model has its own tokenizer.
- *Does a cached prompt change the input count?* The count stays; the price and time can drop. Record cache reads separately.

> "A token is a word."  It is neither a word nor a character.  `Mongan` is two tokens; `ontology` is one.
{: .tb-pitfall data-title="Common Misconception"}

---

# Part VI: How Far Published Estimates Spread

The estimate in Part III used your own measurements and named assumptions.  This part sets it beside published figures for training and running a model, so you can see how far real estimates spread.  The course's learning goal asks you to analyze the carbon and water footprint of a deployment and to propose efficiency changes, and Area 1 of the Responsible AI report turns token counts into energy, carbon, and cost.  The deck *Training Data, Bias, IP, Privacy, Governance, and the Cost of Inference* (Part VII) uses a 3 Wh query and a 500 mL bottle per 35 prompts; the newer disclosures below put the per-query energy lower by roughly an order of magnitude, and the spread is the lesson.

**Ground rules.**  Every number here is an estimate from a stated method, and some are company self-reports that no outside party has verified.  Two numbers that look like they measure the same thing often do not (for instance, "energy in the GPU" versus "energy at the wall including cooling and idle machines").  Ask "what is included?" before comparing any two figures.

## 13.  Training a Model

| Model (year of the source) | What was measured or estimated | Figure | Source |
|---|---|---|---|
| GPT-3, 175B parameters (estimate published 2021) | Training electricity | 1,287 MWh (the paper's Table 4); 552.1 tCO2e gross, on V100 GPUs | Patterson et al., "Carbon Emissions and Large Neural Network Training," arXiv:2104.10350 (2021), Table 4. An estimate by Google researchers using OpenAI's hardware and run data; OpenAI did not publish these numbers |
| BLOOM, 176B (2022) | Measured training electricity on the Jean Zay cluster in France (low-carbon grid, about 57 gCO2e per kWh) | 433,196 kWh (433 MWh). 24.69 tCO2e from running power alone; 50.5 tCO2e for the whole life cycle: 11.2 t embodied in the hardware (22%), 24.69 t dynamic (49%), 14.6 t idle consumption (29%) | Luccioni, Viguier and Ligozat, "Estimating the Carbon Footprint of BLOOM," arXiv:2211.02001 (2022), Tables 3 and the energy table. Measured by the model's builders, with the grid factor named |
| Llama 3.1, 405B / 70B / 8B (2024) | Meta's own reported training | 405B: 30.84 million GPU hours, 8,930 tCO2e location-based. 70B: 7.0 million GPU hours, 2,040 tCO2e. 8B: 1.46 million GPU hours, 420 tCO2e. The family total is 39.3 million GPU hours and 11,390 tCO2e location-based. Market-based emissions are listed as 0, because Meta matches 100% of its electricity with renewable purchases | Meta, Llama 3.1 model card (2024), Hugging Face. Company self-report, not independently verified |
| Mistral Large 2 (2025) | A full life-cycle analysis, after 18 months of operation to January 2025 | 20.4 ktCO2e and 281,000 cubic meters of water consumed, covering training, inference over the period and equipment | Mistral AI, "Our contribution to a global environmental standard for AI" (July 2025). Company report; the company says it follows the AFNOR Frugal AI method and ISO 14040/44, reviewed by outside consultancies, and notes that reliable life-cycle data for GPUs does not exist |
{: .tb-full}

**Training water.** Li, Yang, Islam and Ren, "Making AI Less 'Thirsty': Uncovering and Addressing the Secret Water Footprint of AI Models," arXiv:2304.03271 (first posted 2023; revised 2025; published in *Communications of the ACM*) estimate that training GPT-3 in Microsoft's US data centers can directly evaporate **700,000 liters** of fresh water on site (scope 1, cooling) and consume **5.4 million liters** in total once the water used to generate the electricity is added (their Table 1, "U.S. Average" row: 0.708 million liters on site plus 4.731 million off site, using a site water-usage effectiveness of 0.55 liters per kWh and 3.142 liters per kWh for the grid's water). The authors say this information has not been disclosed, so it is an outsiders' estimate of GPT-3, and they describe it as conservative.


## 14.  Running a Model (Inference)

Energy and water per prompt are far more disputed than training figures, because they depend on the model, the prompt length, the hardware, how busy the servers are, and what the accountant counts.

| Source (year) | Per-prompt figure | What it covers | Caveat |
|---|---|---|---|
| Google, "Measuring the environmental impact of AI inference" (Google Cloud blog, August 21, 2025) | Median Gemini Apps text prompt: **0.24 Wh**, **0.03 gCO2e**, **0.26 mL of water** (about five drops), which Google compares to under nine seconds of TV | Full serving system: active chips, idle chips kept ready, host CPU and RAM, data-center overhead (cooling and power distribution), cooling water. Google says counting only the active TPUs or GPUs gives 0.10 Wh, 0.02 g and 0.12 mL, which it calls "an optimistic scenario at best" | Company's own measure of its own fleet; the energy is from May 2025, the carbon uses 2024 fleet averages, and Google says it has not been independently verified. The median prompt, not the heavy one |
| OpenAI, Sam Altman, "The Gentle Singularity" blog post (June 2025) | Average ChatGPT query: about **0.34 Wh**, and about **0.000085 gallons** of water (roughly one fifteenth of a teaspoon, about 0.3 mL) | Not documented in the post | A single sentence in a blog post, with no method, no model named, and no stated boundary. Treat as a company claim |
| Epoch AI, "How much energy does ChatGPT use?" (February 2025) | A typical GPT-4o query: about **0.3 Wh** | An outside estimate from one second of H100 time at 1,500 W with a 70% power factor (1,050 watt-seconds, about 0.3 Wh) | Epoch says heavier queries (long inputs, long outputs, reasoning models) can be substantially higher. Its own long-input estimates reach about 2.5 Wh for a 10,000-token input and about 40 Wh for a 100,000-token one |
| Alex de Vries (2023), as reported by ZME Science | About **3 Wh** per ChatGPT query | A 2023 outside estimate. This is the figure still printed in the course's cost-of-inference session | Older hardware, older assumptions; Epoch's 2025 estimate is about ten times lower |
| Mistral, life-cycle analysis (July 2025) | One 400-token response on Le Chat: **1.14 gCO2e** and **45 mL of water** | The whole life cycle charged to the response, including the hardware, so it is not a like-for-like with Google's 0.26 mL | Company report; reviewed by outside consultants |
| Li et al., "Making AI Less 'Thirsty'" (2023, updated 2025) | GPT-3 drinks a 500 mL bottle of water for roughly **10 to 50** medium-length responses depending on where and when it runs; the US-average row gives 16.9 mL per request, or 29.6 requests per bottle (Arizona 16.7, Washington 10.5, Texas 65.9, Ireland 70.4) | On-site cooling water plus the water used to make the electricity | A GPT-3 estimate from 0.004 kWh per request; the authors note the real figure could be several times higher for modern serving |
{: .tb-full}

**Water per 1,000 prompts, from the table above (a unit conversion; each line is one source's own assumption set):** Google 0.26 L; Mistral 45 L; Li et al. (US average) about 16.9 L. The spread is a factor of about 170 between the lowest and the highest, and it comes mostly from what the water count includes: on-site cooling only, or also the water consumed to generate the electricity, or also the manufacturing life cycle.

**Energy per 1,000 prompts:** Google 0.24 kWh; Epoch 0.3 kWh; Altman 0.34 kWh; the 2023 estimate 3 kWh. A factor of 12 from lowest to highest, and the recent three are within about 45% of each other (0.24 to 0.34 is a spread of 42%).

## 15.  The Whole Industry, So One Prompt Has a Scale

| Figure | Value | Source |
|---|---|---|
| US data-center electricity, 2023 | About 176 TWh, about 4.4% of US electricity (the draft report text reads 178 TWh); up from 58 TWh in 2014; 325 to 580 TWh projected for 2028 | Shehabi et al., *2024 United States Data Center Energy Usage Report*, Lawrence Berkeley National Laboratory, LBNL-2001637 (December 2024). The projection is a range because the report cannot see how many AI servers will ship |
| US data-center direct water, 2023 | 66 billion liters (hyperscale and colocation 84%); 60 to 124 billion liters projected for hyperscale alone in 2028. Indirect water (consumed generating the electricity) nearly 800 billion liters | Same report. The copy this table was built from was an embargoed draft; check the final text before quoting the water numbers |
| Global data-center electricity | About 415 TWh in 2024 (about 1.5% of world electricity), growing about 12% a year for five years; about 945 TWh in 2030 in the IEA's base case | International Energy Agency, *Energy and AI* (April 2025). Its later update puts 2025 near 485 TWh. Projections, not measurements |
{: .tb-full}

## 16.  Converting to Things You Know

Assumptions, stated so a student can replace them: a US home uses about **861 kWh a month**, or 10,332 kWh a year, which is **28.3 kWh a day** (EIA, average residential customer, 2023; the annual and daily figures are our multiplication). A 500 mL bottle is 0.5 L. A recent smartphone battery holds about 13 Wh (an assumption; check your own phone's specification).

| Quantity | Conversion (worked) |
|---|---|
| GPT-3 training, 1,287 MWh | 1,287,000 kWh / 28.3 kWh a day = about **45,000 household-days**, or about **125 household-years** |
| BLOOM training, 433,196 kWh | About **15,300 household-days**, or about 42 household-years |
| GPT-3 training water, 700,000 L on site | 700,000 / 0.5 = **1.4 million bottles**. For the 5.4 million liter total, 10.8 million bottles |
| Mistral Large 2 life-cycle water, 281,000 m3 (281 million L) | 562 million bottles |
| One prompt at 0.24 Wh (Google) | One phone charge (13 Wh) is about **54 prompts**. One household-day buys about **118,000 prompts** |
| One prompt at 0.34 Wh (Altman) | One phone charge is about 38 prompts; one household-day about 83,000 prompts |
| One prompt at 3 Wh (2023 estimate) | One phone charge is about 4 prompts; one household-day about 9,400 prompts |
| Helpdesk chatbot, the deck's example: 3,000 queries a day for 30 days = 90,000 queries | At 3 Wh: 270 kWh (about 9.5 household-days). At 0.24 Wh: 21.6 kWh (about 0.76 of a household-day). The deck's water arithmetic uses 0.5 L per 35 prompts; at 0.26 mL a prompt it is about 23 L a month instead of about 1,300 L |
| US data-center water, 66 billion L, 2023 | About 26,000 Olympic pools (2.5 million L each) of direct use |
{: .tb-full}

## 17.  What Each Estimate Gets Wrong

- **Training is one event; inference is every use.** A single training run is dwarfed by a popular service's use over time. With a billion prompts a day at 0.24 Wh, one day of inference is 240,000 kWh, which is 240 MWh, about 19% of GPT-3's training run, every day. (This is arithmetic on a hypothetical volume, not a reported figure.)
- **The boundary changes the answer.** Counting only active chips, adding idle chips, adding cooling and power loss, adding the water used at the power plant, and adding the manufacturing of the hardware each increase the number, and each is a defensible choice. Google's own report shows a factor of about 2.4 between its narrow and broad counts (0.10 against 0.24 Wh).
- **Location is a multiplier.** Li et al.'s table has the same model needing 10.5 to 70.4 requests to drink a bottle depending on the data center. Patterson et al. report that the carbon-free share of the grid, and so the emissions, vary by roughly five to ten times by location. BLOOM's 24.7 tonnes would have been several times larger on a high-carbon grid.
- **Self-reports are not audits.** Meta's market-based figure of zero emissions is a statement about renewable electricity purchases, not about the electricity the GPUs drew. The course already has the misconception that "renewable energy makes AI carbon-neutral": it removes none of the energy, the water, or the embodied carbon of the hardware.
- **Some things are missing everywhere.** Mistral says reliable life-cycle data for GPUs does not exist, and Epoch notes that long inputs and reasoning models move the per-prompt number a lot. Do not treat any of the figures here as exact.

### Discussion Activity

1. **On your own, 2 minutes.** On paper, before any figures are shown: guess how many ChatGPT-style prompts equal one smartphone charge, and how many bottles of water the training of GPT-3 used. Write both down. (The figures above: roughly 4 to 54 prompts depending on the source, and 1.4 million bottles for the on-site water alone.)
2. **Pairs, 4 minutes.** Take one row from Section 14 and one from Section 15, say what is included and what is left out, and decide whether you would rely on it for a decision. Each pair names a number it trusts least and why.
3. **Together, 4 minutes.** Discuss: your team's final project sends N prompts a day. Which of these would you report: the energy per prompt (and whose figure), the water per prompt, the training cost of the model you chose, or none? Which design choices cut the number most: a smaller model, a cache, a shorter prompt, a local model, a different region? Our answer: report your measured token counts, state every assumption by name and source, and never present an estimate as a measurement.

### Questions to Work Through

- *Two sources give 0.26 mL and 45 mL for one prompt's water. Which is right?* Neither is wrong; they count different things. Google counts cooling water used in its data centers. Mistral's number includes the water charged to the whole life cycle, hardware included, and the response lengths differ (400 tokens against a median prompt).
- *Why did the per-prompt energy estimate fall from 3 Wh to about 0.3 Wh in two years?* Faster and more efficient hardware, smaller and more efficient models, better batching, and a different method (a measured production median against a 2023 assumption). It did not necessarily fall for every prompt: long inputs and reasoning models can cost much more.
- *Training cost one big number once; inference is smaller each time. Which matters more?* It depends on volume. At the hypothetical billion prompts a day above, inference uses 240 MWh a day and passes GPT-3's 1,287 MWh of training in about 5.4 days. For a model used by four teams, training dominates. Ask for the volume before answering.
- *A company reports zero market-based emissions. What does that mean?* The company bought enough renewable electricity to match its use on paper. The GPUs still drew the power, and the grid they drew from still emitted what it emitted.

**Misconception.** "A single AI query uses a swimming pool of water." No source above supports that. The published per-prompt figures run from a fraction of a milliliter to tens of milliliters. The concern is the multiplication by billions of prompts and by the training runs, and the missing disclosure.

### Sources for This Part

1. Patterson et al., "Carbon Emissions and Large Neural Network Training," arXiv:2104.10350 (2021). 2. Luccioni, Viguier, Ligozat, "Estimating the Carbon Footprint of BLOOM, a 176B Parameter Language Model," arXiv:2211.02001 (2022). 3. Li, Yang, Islam, Ren, "Making AI Less 'Thirsty'," arXiv:2304.03271 (2023, v5 2025), *Communications of the ACM*. 4. Meta, Llama 3.1 model card, Hugging Face (2024). 5. Mistral AI, "Our contribution to a global environmental standard for AI" (July 2025). 6. Google, "Measuring the environmental impact of AI inference," Google Cloud Blog (August 21, 2025). 7. Sam Altman, "The Gentle Singularity" (June 2025). 8. Epoch AI, "How much energy does ChatGPT use?" (February 2025). 9. Shehabi et al., *2024 United States Data Center Energy Usage Report*, LBNL-2001637 (December 2024). 10. International Energy Agency, *Energy and AI* (April 2025). 11. U.S. Energy Information Administration, average monthly residential electricity consumption, 2023 (861 kWh). 12. Strubell, Ganesh, McCallum, ACL 2019, already cited in the course deck. The course deck states GPT-3 training at "roughly 500 tonnes"; the source table (Patterson et al., Table 4) gives 552.1 tCO2e, so say 552 in class.

---

## Exercises

Everything below is optional.  This is a tutorial, so nothing here is collected or graded.  If you are on a final-project team, though, keep this work: it is the start of your Area 1 evidence.

1.  **Count one response of your own.**

    *What to do:* Save one Ollama response with the `curl` command in Section 1 (or read one reply's counts in Open WebUI or OpenCode), and put it through the Section 2 cell or one row of your spreadsheet.

    *Starter hint:* In the Section 2 cell, delete the two lines that write `RECORDED` to the file, and the cell reads your `response.json` instead.

    *You've succeeded when:* You have one trace line or spreadsheet row whose token counts and time came from the response, not from you, and you can say how many tokens per second your machine read and wrote.

2.  **Total a real run of a system you choose.**

    *What to do:* Pick a system you can run several times: your team's final project, or any agent from this semester.  Run it at least three times on the same tasks, and record every call with a `run_id`, `task`, and `agent`.

    *Starter hint:* The Observability tutorial's `metered` decorator writes these rows to `token_usage.csv` without changing your agent loop.  On the no-code path, one row per OpenCode session or Open WebUI reply is enough.

    *You've succeeded when:* You have a token table with the columns run, task, agent, model, input tokens, output tokens, and time, plus totals per run, per task, and per agent, and the average per task.  Every row is either measured or marked as an estimate.

3.  **Fill the parameters, and compare one cheaper option.**

    *What to do:* Fill every blank parameter in Section 6 with a value you measured or looked up, and write its source beside it.  Then run the same tasks with one cheaper option (a smaller model, fewer agents, a shorter context, or the monolith baseline) and estimate both.

    *Starter hint:* For the price, name the hosted model you chose as comparable and the date you read its price page.  For the cheaper option, keep the tasks identical, so the only thing that changes is the option.

    *You've succeeded when:* A reader can change any one assumption and recompute your estimate, and you can say in one sentence whether the difference in quality between the two options justifies the difference in cost.

---

## Reflection Prompt

**Personal level:** In your notebook: before this tutorial, how much did you think one evening of agent work cost in energy?  What number would you now put in its place, and which assumption are you least sure of?

**Technical level:** Your estimate has two carbon figures that may disagree.  Which one would you defend to an auditor, and what one measurement would change your mind?

**Societal level:** A local model has no invoice, so its cost is easy to leave out of a report.  Who pays the cost of a run that no one bills for, and who should be told about it?

---

## Further Reading

- This course: [Agent Observability and Tracing](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/Observability), especially its [token accounting section](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/Observability#token-accounting-counting-what-every-call-spends), with `token_usage.py`, the `metered` decorator, and the `opencode export` script.
- This course: [Agents That Talk, Observability, and Handoff Protocols](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-observability.md), whose Extension "Counting Tokens, the Number Under Every Cost" is where the response in Part I comes from.
- This course: [Training Data, Bias, IP, Privacy, Governance, and the Cost of Inference](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-biasdata.md), Part VII, for the method and the orders of magnitude behind it.
- This course: [The Responsible AI Report](https://www.billmongan.com/Ursinus-CS357-Fall2026/Projects/FinalProject#the-responsible-ai-report-required-in-every-direction) on the Final Project page, and the Responsible AI measurement plan on the [Final Project Proposal](https://www.billmongan.com/Ursinus-CS357-Fall2026/Projects/FinalProjectProposal) page.
- This course: [Memory and the Small Context Window Principle](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/MemoryAndContext), for why input tokens grow as an agent resends its history.
- This course: the deliberation harness's [`energy-profiles.json`](https://www.billmongan.com/Ursinus-CS357-Fall2026/files/agent-templates/deliberation-harness/config/energy-profiles.json) and [`token_meter.py`](https://www.billmongan.com/Ursinus-CS357-Fall2026/files/agent-templates/deliberation-harness/tools/token_meter.py).
- Ollama API, usage fields: https://docs.ollama.com/api/usage
- opencode CLI reference, including `stats`, `export`, and `session list`: https://opencode.ai/docs/cli/
- Patterson, D. et al. "Carbon Emissions and Large Neural Network Training."  *arXiv* 2104.10350 (2021).
- Strubell, E., Ganesh, A., and McCallum, A. "Energy and Policy Considerations for Deep Learning in NLP." *ACL* (2019).
