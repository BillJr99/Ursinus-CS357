---
layout: assignment
permalink: /Assignments/MultiAgentDebate
title: "CS357: Foundations of Artificial Intelligence - Lab: Multi-Agent Patterns"

info:
  coursenum: CS357
  purpose: "To practice the three multi-agent patterns your final project can draw on (critique and refine, debate, and consensus), so that you know how each one runs, what it costs in model calls, and whether it beats a single call on a task you care about."
  tilt:
    task: "For each pattern (critique and refine, debate, and consensus), finish and run the provided code (or use the provided presets and a spreadsheet), change one setting, and record what changed.  Then run the pattern once on a task of your own choosing beside a single model call, and write one sentence on whether it helped and what it cost."
    criteria: "I assess each pattern on its Practice run, its changed setting, and its Try It comparison, plus a readme that lets me rerun what you did.  The rubric below breaks it down in full."
  points: 100
  goals:
    - To run a critique-and-refine loop, a multi-agent debate, and a sample, cluster, and synthesize consensus pipeline, and read what each one does round by round
    - To change one setting in each pattern and say what changed in its output
    - To try each pattern once on a task of your own and decide whether it beat a single call for what it cost in model calls
  rubric:
    - weight: 30
      description: "Part A: Critique and Refine"
      preemerging: "No critique-and-refine run, or the critic's issues never reach the next draft."
      beginning: "The loop runs, but no setting was changed and recorded, or the Try It run is missing.  On the no-code path: the presets exist, but the critic's issues are not pasted back to the Reviser, or the rounds are not in the spreadsheet."
      progressing: "The Practice loop runs until it prints a stopping reason (accepted or budget exhausted), and a saved transcript of at least two rounds shows a draft changing in response to a critique.  One setting was changed, with a line on what changed.  The Try It task of your choosing was run once beside a single call.  On the no-code path: the same runs through the Generator, Critic, and Reviser presets, with one spreadsheet row per round."
      proficient: "As progressing, and the Try It sentence points at the two drafts and says whether the loop helped and what it cost in model calls (two per round, against one).  Every model call in your code, including any you added, is wrapped in an exception handler that prints a located message and a traceback.  On the no-code path, the same Try It sentence earns this row on equal terms, with every preset setting (base model, system prompt, temperature, seed) and the round budget you enforced recorded in the readme in place of the exception handlers."
    - weight: 25
      description: "Part B: Debate"
      preemerging: "No debate runs, or the program fails to run."
      beginning: "A debate runs, but the agents never see each other's previous answers, or no setting was changed and recorded, or the Try It run is missing.  On the no-code path: the chats answer once and are never shown each other's answers."
      progressing: "The Practice debate runs three agents for two rounds from config.json, reads each answer from its ANSWER: line, combines the final round by both majority vote and the judge agent, and saves the full transcript.  One debate setting was changed, with a line on what changed.  The Try It question of your choosing was run once beside a single call.  On the no-code path: three Debater chats, a rebuttal round, a majority vote taken by hand, and a Debate Judge chat, with every answer in the spreadsheet."
      proficient: "As progressing, and the Try It sentence says whether the debate helped and what it cost in model calls (agents times rounds, plus one for the judge, against one).  A missing ANSWER: line shows up as a located warning instead of a silent wrong answer.  Every model call in your code, including any you added, is wrapped in an exception handler that prints a located message and a traceback.  On the no-code path, the same Try It sentence earns this row on equal terms, with a missing ANSWER: line recorded as no answer in the spreadsheet and every preset setting recorded in the readme in place of the exception handlers."
    - weight: 25
      description: "Part C: Consensus"
      preemerging: "No consensus run, or the program fails to run."
      beginning: "Drafts are sampled, but clustering or synthesis is missing, or no setting was changed and recorded, or the Try It run is missing.  On the no-code path: the samples are collected but never grouped, or the synthesizer is given every draft."
      progressing: "The Practice pipeline samples six drafts, clusters their normalized embeddings by cosine distance under the configured threshold, and synthesizes from one representative per cluster with its support count.  The saved printout shows the clusters and the synthesis.  One consensus setting was changed, with a line on what changed.  The Try It question of your choosing was run once beside a single call.  On the no-code path: six Sampler chats, a cluster label for each sample in the spreadsheet, and a Synthesizer chat given one representative per cluster with its support count."
      proficient: "As progressing, and the readme says whether the clusters match your own reading of the drafts, naming one draft you would have grouped differently or saying why you would not.  The Try It sentence says whether consensus helped and what it cost in model calls (samples plus one, against one).  Every model and embedding call in your code, including any you added, is wrapped in an exception handler that prints a located message and a traceback.  On the no-code path, the same reading of your hand clusters and the same Try It sentence earn this row on equal terms, with every preset setting recorded in the readme in place of the exception handlers."
    - weight: 20
      description: "Writeup and Reproducibility"
      preemerging: "No readme, or one that cannot be followed."
      beginning: "A readme exists, but a reader could not rerun the three Practice runs from it."
      progressing: "The readme names your path and records the model, the package versions, config.json, and the commands well enough to rerun all three Parts.  On the no-code path: the Open WebUI version, every preset, and the spreadsheet."
      proficient: "As progressing, plus the three Try It sentences side by side with their call counts, the Learning Log, a pair log with at least two timestamped role swaps if you worked in a pair, and an AI-use disclosure."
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

Ask a model for a docstring, and the first draft often looks fine until you read it against a checklist and notice that the usage example is missing.  You could point that out and ask again.  You could also ask three copies of the model and let them argue, or ask six times and keep what most of them agree on.  Each of those spends extra model calls in the hope of a better answer.  In this lab you finish and run all three, so that you can see what each one does before you decide whether your final project needs one.

There are three Parts, one per pattern:

- **Part A: Critique and Refine.**  A **generator** writes a draft.  A **critic** checks it against a written rubric and says "accept" or "revise" with a list of issues.  A loop passes the issues back until the critic accepts or the round budget runs out.
- **Part B: Debate.**  Three agents answer a question alone, then each reads the others' answers and answers again.  You combine the final answers by majority vote and by a judge agent.
- **Part C: Consensus.**  One model answers the same question six times, the answers are grouped by meaning, and a synthesizer writes one answer from the groups.

Each Part has two pieces.  **Practice** gives you most of the code (or ready presets).  You write the core of each pattern from the `# TODO`s, run it, change one setting, and record what changed.  **Try It** runs the same code once on a task you choose, beside a single model call, and asks for one sentence: did it help, and what did it cost in model calls?  Your task can come from anywhere: another course, a club, a hobby, or your team's [final project]({{ site.baseurl }}/Projects/FinalProject) if that is useful to you.

The optional [Measuring Multi-Agent Patterns]({{ site.baseurl }}/Tutorials/MultiAgentMeasurement) tutorial runs on the code you build here.  It calibrates the critic and adds a rubric judge, a shootout, and a threshold sweep.

**Pair policy.**  You may do this lab in pairs: driver and navigator roles, a swap at least every 30 minutes, and a swap log.  You each submit the same files, name each other in them, and earn the same grade.  You may also work alone.  If you do, skip the swap log and say so in your readme.  See the course schedule for the assigned and due dates.

---

## Choose Your Path

Both paths run the same three patterns and earn the same rubric.  Pick one before you start and name it at the top of your readme.

- **Ollama** runs a language model on your own computer and answers requests sent to `http://localhost:11434`.  `llama3.2` is the model both paths use.
- **Open WebUI** is a chat page in your browser that sends your messages to Ollama.  A saved **preset** (a custom Model in Open WebUI) is a model with its own system prompt, temperature, and seed.

| Path | What you run | What you need | Pick this if |
|------|--------------|---------------|--------------|
| [**Code**]({{ site.baseurl }}/Assignments/MultiAgentDebateCode) | `critique_refine.py`, `lab4.py`, and one short run script per Part, all reading one `config.json` | Python 3, Ollama with `llama3.2`, and the packages below | You want the round budget, the answer parsing, and the call counts in code you can rerun |
| [**No-code**]({{ site.baseurl }}/Assignments/MultiAgentDebateNocode) | The same three patterns as Open WebUI presets, with you moving text between chats and a spreadsheet keeping the record | Open WebUI pointed at your local Ollama, and a spreadsheet | You would rather see each seam (where the critic's words become the reviser's instructions, where you decide which answers say the same thing) than write the code that crosses it |

Each Part's **Practice** and **Try It** are on the route page you pick; the shared setup, the change-a-setting step in each Part, the troubleshooting table, the deliverables, and the rubric stay on this page.

---

## Before You Start

> **Python you will use.**  Dictionaries, `re.findall`, `Counter`, and NumPy arrays are all in [Python Essentials]({{ site.baseurl }}/Tutorials/PythonEssentials).

Complete these first: [Critique, Consensus, and the LLM Judge]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-critiqueconsensusjudge.md) (the loop, debate, and clustering ideas this lab runs) and [Orchestration and Multi-Agent Patterns]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-orchestrationworkshop.md) (round budgets in configuration, fail-closed parsing, and counting calls).

**Both paths.**  Make a folder for this lab (for example `cs357-multiagent`) and create `config.json` in it.  Every setting lives here, so you can change a temperature or the round budget without editing code.  You start with Part A's settings, and Parts B and C each add a block.  On the no-code path, this file is your record of the settings your presets use.

```json
{
  "model": "llama3.2",
  "provider_url": "http://localhost:11434/api/chat",
  "api_key": null,
  "generator_temp_first": 0.8,
  "generator_temp_revise": 0.3,
  "critic_temp": 0.0,
  "critic_seed": 42,
  "round_budget": 5,
  "rubric_file": "rubric.json"
}
```

Leave `api_key` as `null` for local Ollama.  If your computer cannot run the model, point `provider_url` at a hosted Ollama server and set `api_key` to its key, as in the Local Agent lab.  Ask me if you need help choosing a server.

> **You should see.** `python3 -m json.tool config.json` prints the file back with no error.  An error means a missing comma or quote near the line it names.

> **Time budget.** Plan on more than one sitting: roughly an hour and a half for each Part and an hour for the readme.

---

## Part A: Critique and Refine (30 points)

**Both paths: change one setting.**  Pick one, rerun, and write one line in your readme: the setting, its old and new value, and what changed (round count, verdicts, or the drafts themselves).  Then put it back.

- `round_budget` from 5 to 1
- `generator_temp_first` from 0.8 to 0.1
- delete criterion C4 from `rubric.json` (no-code: from the Critic's system prompt)

---

## Part B: Debate (25 points)

**Both paths: change one setting.**  Pick one, rerun, and write one line in your readme: the setting, its old and new value, and what changed.  Then put it back.

- `num_rounds` from 2 to 3 (no-code: a third round with Debater R2)
- `temperature_schedule` from `[0.7, 0.4]` to `[1.0, 1.0]`
- `num_agents` from 3 to 5

---

## Part C: Consensus (25 points)

**Both paths: read the clusters.**  Read the drafts in each cluster yourself.  In your readme, say whether the grouping matches your own reading, and name one draft you would have put in a different group, or say why you would not.  (No-code: did any draft take you more than a moment to place?  Which one, and what made it hard?)

**Both paths: change one setting.**  Pick one, rerun, and write one line in your readme: the setting, its old and new value, and what changed in the clusters or the synthesis.  Then put it back.

- `distance_threshold` from 0.3 to 0.1 or to 0.5 (no-code: merge your two closest clusters into one, or split your largest)
- `sample_temperature` from 0.8 to 0.3
- `num_samples` from 6 to 3 (keep it at 2 or more; clustering needs at least two drafts)

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Connection refused, or an error tagged `[lab3:...]` or `[lab4:...]` with a connection message | Ollama is not running | Start it with `ollama serve` and retry |
| The critic says "revise" every round | The critic's JSON is not parsing, or a descriptor is too strict | Look for the `json_parse` line and the raw reply; loosen one descriptor as a test |
| `ANSWER = None` with a `[lab4:extract_answer] WARNING` | The model wrote `**ANSWER:**` or left the line off | Add `response_text = re.sub(r'\*+', '', response_text)` at the top of `extract_answer`, or rerun |
| All debate agents agree in round 1 every time | Temperature too low, or the question has one obvious answer | Try `[0.9, 0.5]`, or a question people often get wrong |
| `ValueError` from `AgglomerativeClustering` about too few samples | `num_samples` is below 2 | Set it to 2 or more |
| Every draft lands in one cluster, or each in its own | The threshold is too loose or too tight for your drafts | Move `distance_threshold` toward 0.15 or 0.5 and rerun |
| (No-code) Three Debater or Sampler chats give the same answer word for word | A seed is set on the preset | Clear the seed field and start fresh chats |

---

## Deliverables

Submit one ZIP.  The readme names your path at the top.

| File or artifact | What it shows | Rubric row |
|---|---|---|
| `config.json`, `rubric.json`, `rubric_mytask.json`, `critique_refine.py`, `run_a.py`, `practice_a.txt`, and `tryit_a.txt` (no-code: the Generator, Reviser, and Critic presets and the Part A spreadsheet tab) | The loop running to a stop, a draft changing in response to a critique, your changed setting, and the Try It comparison | Part A: Critique and Refine (30) |
| `lab4.py`, `run_b.py`, `practice_b.txt`, and `tryit_b.txt` (no-code: the Debater and Debate Judge presets, the chats, and the Part B tab) | A three-agent, two-round debate combined by vote and by judge, your changed setting, and the Try It comparison | Part B: Debate (25) |
| `lab4.py`, `run_c.py`, `practice_c.txt`, and `tryit_c.txt` (no-code: the Sampler and Synthesizer presets, the chats, and the Part C tab with your clusters) | Six samples, their clusters, the synthesis, your reading of the clusters, your changed setting, and the Try It comparison | Part C: Consensus (25) |
| A readme with your path, model and package versions (`pip show requests sentence-transformers scikit-learn numpy`), the commands you ran, the three changed-setting lines, the three Try It sentences side by side with their call counts, the Learning Log, a pair log if you worked in a pair, and an AI-use disclosure (no-code: the Open WebUI version and every preset setting) | A reader could rerun everything | Writeup and Reproducibility (20) |

---

## Self-Check Before You Submit

- [ ] My readme names my path, code or no-code.
- [ ] **Part A:** the loop ran to a printed stop (accepted or budget exhausted), and my saved transcript shows at least two rounds with a draft changing in response to a critique.
- [ ] **Part B:** a three-agent, two-round debate ran, with every answer read from its `ANSWER:` line and the final round combined by both majority vote and the judge.
- [ ] **Part C:** six samples were clustered and synthesized from one representative per cluster with its support count, and I wrote whether the clusters match my own reading.
- [ ] For each Part, one changed setting with its old value, new value, and what changed.
- [ ] For each Part, one Try It run on a task I chose, beside a single call, with one sentence on whether it helped and what it cost in model calls.
- [ ] Code path: every model and embedding call, including any I added, sits inside an exception handler with a located message and a traceback.  No-code path: every preset setting is in the readme.
- [ ] Model name and package versions (or the Open WebUI version) are recorded, with `config.json`.
- [ ] Learning Log, AI-use disclosure, and (if I worked in a pair) a pair log with at least two timestamped role swaps.

---

## Learning Log

Keep a learning log for this lab in your readme.  You may answer each prompt in prose, in bullet points, or with an annotated diagram, whichever best shows your thinking.  (Prompt 4 adapts the AI-Assisted Learning Template by Marc Watkins.)

1. **What I ran.**  One paragraph a friend outside of computer science could follow.
2. **What surprised me.**
3. **What I checked and how.**  Point to a transcript, not a feeling.
4. **How I used AI during this lab**, and what I learned from that use.
5. **What I'd tell the next student** before they start.
6. **Which of the three patterns, if any, I would put in my final project**, and for which step.
