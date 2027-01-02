---
layout: assignment
permalink: /Assignments/MultiAgentDebate
title: "CS357: Foundations of Artificial Intelligence - Lab: Multi-Agent Patterns"

info:
  coursenum: CS357
  purpose: "To practice the three multi-agent patterns your final project can draw on (critique and refine, debate, and consensus), so that you know how each one runs, what it costs in model calls, and whether it beats a single call on a task you care about."
  tilt:
    task: "For each pattern (critique and refine, debate, and consensus), finish and run the provided code (or use the provided presets and a spreadsheet), change one setting, and record what changed.  Then run the pattern once on a task of your own choosing beside a single model call, and write one sentence on whether it helped and what it cost."
    criteria: "I assess each pattern on its Practice run, its changed setting, and its Try It comparison, plus a readme that lets me rerun what you did and shows how you used the draft feedback.  The rubric below breaks it down in full."
  points: 100
  goals:
    - To run a critique-and-refine loop, a multi-agent debate, and a sample, cluster, and synthesize consensus pipeline, and read what each one does round by round
    - To change one setting in each pattern and say what changed in its output
    - To try each pattern once on a task of your own and decide whether it beat a single call for what it cost in model calls
  rubric:
    - weight: 26
      description: "Part A: Critique and Refine"
      preemerging: "No critique-and-refine run, or the critic's issues never reach the next draft."
      beginning: "The loop runs, but no setting was changed and recorded, or the Try It run is missing.  On the no-code path: the presets exist, but the critic's issues are not pasted back to the Reviser, or the rounds are not in the spreadsheet."
      progressing: "The Practice loop runs until it prints a stopping reason (accepted or budget exhausted), and a saved transcript of at least two rounds shows a draft changing in response to a critique.  One setting was changed, with a line on what changed.  The Try It task of your choosing was run once beside a single call.  On the no-code path: the same runs through the Generator, Critic, and Reviser presets, with one spreadsheet row per round."
      proficient: "As progressing, and the Try It sentence points at the two drafts and says whether the loop helped and what it cost in model calls (two per round, against one).  Every model call in your code, including any you added, is wrapped in an exception handler that prints a located message and a traceback.  On the no-code path, the same Try It sentence earns this row on equal terms, with every preset setting (base model, system prompt, temperature, seed) and the round budget you enforced recorded in the readme in place of the exception handlers."
    - weight: 21
      description: "Part B: Debate"
      preemerging: "No debate runs, or the program fails to run."
      beginning: "A debate runs, but the agents never see each other's previous answers, or no setting was changed and recorded, or the Try It run is missing.  On the no-code path: the chats answer once and are never shown each other's answers."
      progressing: "The Practice debate runs three agents for two rounds from config.json, reads each answer from its ANSWER: line, combines the final round by both majority vote and the judge agent, and saves the full transcript.  One debate setting was changed, with a line on what changed.  The Try It question of your choosing was run once beside a single call.  On the no-code path: three Debater chats, a rebuttal round, a majority vote taken by hand, and a Debate Judge chat, with every answer in the spreadsheet."
      proficient: "As progressing, and the Try It sentence says whether the debate helped and what it cost in model calls (agents times rounds, plus one for the judge, against one).  A missing ANSWER: line shows up as a located warning instead of a silent wrong answer.  Every model call in your code, including any you added, is wrapped in an exception handler that prints a located message and a traceback.  On the no-code path, the same Try It sentence earns this row on equal terms, with a missing ANSWER: line recorded as no answer in the spreadsheet and every preset setting recorded in the readme in place of the exception handlers."
    - weight: 21
      description: "Part C: Consensus"
      preemerging: "No consensus run, or the program fails to run."
      beginning: "Drafts are sampled, but clustering or synthesis is missing, or no setting was changed and recorded, or the Try It run is missing.  On the no-code path: the samples are collected but never grouped, or the synthesizer is given every draft."
      progressing: "The Practice pipeline samples six drafts, clusters their normalized embeddings by cosine distance under the configured threshold, and synthesizes from one representative per cluster with its support count.  The saved printout shows the clusters and the synthesis.  One consensus setting was changed, with a line on what changed.  The Try It question of your choosing was run once beside a single call.  On the no-code path: six Sampler chats, a cluster label for each sample in the spreadsheet, and a Synthesizer chat given one representative per cluster with its support count."
      proficient: "As progressing, and the readme says whether the clusters match your own reading of the drafts, naming one draft you would have grouped differently or saying why you would not.  The Try It sentence says whether consensus helped and what it cost in model calls (samples plus one, against one).  Every model and embedding call in your code, including any you added, is wrapped in an exception handler that prints a located message and a traceback.  On the no-code path, the same reading of your hand clusters and the same Try It sentence earn this row on equal terms, with every preset setting recorded in the readme in place of the exception handlers."
    - weight: 17
      description: "Writeup and Reproducibility"
      preemerging: "No readme, or one that cannot be followed."
      beginning: "A readme exists, but a reader could not rerun the three Practice runs from it."
      progressing: "The readme names your path and records the model, the package versions, config.json, and the commands well enough to rerun all three Parts.  On the no-code path: the Open WebUI version, every preset, and the spreadsheet."
      proficient: "As progressing, plus the three Try It sentences side by side with their call counts, the Learning Log, a pair log with at least two timestamped role swaps if you worked in a pair, and an AI-use disclosure."
    - weight: 10
      description: "Using the Draft Feedback"
      preemerging: The final submission does not mention the draft feedback
      beginning: The feedback is named, but the final work does not show the changes it prompted
      progressing: The final work shows some of the feedback applied, with a note naming the changes
      proficient: The final submission names the draft feedback that changed the work and shows the change in the code, configuration, evaluation, or writeup
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
  first_draft:
    description: "A complete attempt at Parts A to C with the readme started, scored 1 to 3 in each category. I return written feedback; use it in the final."
    rubric:
      - description: "Part A: Critique and Refine"
        one: "No critique-and-refine run, or the critic's issues never reach the next draft."
        two: "The loop runs, but no setting changed or the Try It run is missing."
        three: "The Practice loop runs to a printed stop with a draft changing in response to a critique, one setting changed, and the Try It comparison."
      - description: "Part B: Debate"
        one: "No debate runs, or the program fails."
        two: "A debate runs, but agents never see each other's answers, or no setting changed or no Try It run."
        three: "The debate runs three agents for two rounds, combines by vote and judge, changes one setting, and runs the Try It question."
      - description: "Part C: Consensus"
        one: "No consensus run, or the program fails."
        two: "Drafts are sampled but clustering or synthesis is missing, or no setting changed or no Try It run."
        three: "Six drafts are clustered and synthesized from one representative per cluster with support counts, one setting changed, and the Try It run."
      - description: "Readme started"
        one: "No readme."
        two: "A readme exists but a reader could not rerun the three Practice runs."
        three: "The readme names the path and records model, versions, config, and commands for all three Parts."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
  readings:
    - rtitle: "Critique, Consensus, and the LLM Judge: One Loop, Three Uses"
      rlink: "Activities/liascript-critiqueconsensusjudge.md"
      liapage: true
    - rtitle: "Orchestration and Multi-Agent Patterns"
      rlink: "Activities/liascript-orchestrationworkshop.md"
      liapage: true
    - rtitle: "Agents That Talk, Observability, and Handoff Protocols"
      rlink: "Activities/liascript-observability.md"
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

A model's first draft often looks fine until you check it against a list.  You can point that out and ask again, ask three copies of the model to argue, or ask six times and keep what most of them say.  Each spends more calls for a better answer.  You build all three on one workbench and see what each does.

- **Part A: Critique and Refine.**  A **generator** writes a draft.  A **critic** checks it against a written rubric and says "accept" or "revise" with a list of issues.  A loop passes the issues back until the critic accepts or the round budget runs out.
- **Part B: Debate.**  Three agents answer a question alone, then each reads the others' answers and answers again.  You combine the final answers by majority vote and by a judge agent.
- **Part C: Consensus.**  One model answers the same question six times, the answers are grouped by meaning, and a synthesizer writes one answer from the groups.

Each Part has a **Practice** run on a given input and a **Try It** run on a task you choose, beside a single model call, with one sentence on whether the pattern helped and what it cost in calls.  Your task can come from another course, a club, or your team's [final project]({{ site.baseurl }}/Projects/FinalProject).

I give you each Part's specification, the code the Parts call, and the rubric.  You design the pattern code, write your tests, and plan the work.  The optional [Measuring Multi-Agent Patterns]({{ site.baseurl }}/Tutorials/MultiAgentMeasurement) tutorial reuses your code.

**Pair policy.**  You may do this lab in pairs: driver and navigator roles, a swap at least every 30 minutes, and a swap log.  You submit the same files, name each other, and earn the same grade.  You may work alone; say so in your readme.

---

## Two Hand-Ins

The lab is worth 115 points in two hand-ins.  The [course schedule]({{ site.baseurl }}/) lists the date of each.

| Hand-in | What you hand in | Points | Rubric |
|---|---|---|---|
| First draft | A complete attempt at Parts A to C: each Practice run saved, and the readme started with your path, your plan, and the commands | 15 | The first draft rubric below |
| Final | The finished lab, with a note on how the draft feedback changed your work | 100 | The rubric rows above |

The first draft is scored 1 to 3 in five categories, for 15 points, and the usual late penalty of 10% per day applies to it as to all work.  I return written feedback, and the final is graded partly on how you used it.

---

## Before the Lab

The lectures come one to two weeks before this lab.  Open the matching deck when you are stuck.

- [Critique, Consensus, and the LLM Judge]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-critiqueconsensusjudge.md): the ideas Parts A to C run.
- [Orchestration and Multi-Agent Patterns]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-orchestrationworkshop.md): round budgets, fail-closed parsing, and counting calls.
- [Agents That Talk, Observability, and Handoff Protocols]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-observability.md): traces, claims, and handoffs.

---

## Choose Your Path

Both paths run the same patterns and earn the same rubric.  Name yours at the top of your readme.

- **Ollama** runs a language model on your own computer and answers requests sent to `http://localhost:11434`.
- **Open WebUI** is a chat page in your browser that sends your messages to Ollama.  A **preset** is a saved custom Model with its own system prompt, temperature, and seed.

| Path | What you run | What you need | Pick this if |
|------|--------------|---------------|--------------|
| [**Code**]({{ site.baseurl }}/Assignments/MultiAgentDebateCode) | `critique_refine.py`, `lab4.py`, `test_lab.py`, and one short run script per Part, all reading one `config.json` | Python 3, Ollama with `llama3.2`, and the packages in the course container | You want the round budget, the answer parsing, and the call counts in code you can rerun |
| [**No-code**]({{ site.baseurl }}/Assignments/MultiAgentDebateNocode) | The same three patterns as Open WebUI presets, with you moving text between chats and a spreadsheet keeping the record | Open WebUI pointed at your local Ollama, and a spreadsheet | You would rather see each seam (where the critic's words become the reviser's instructions, where you decide which answers say the same thing) than write the code that crosses it |

---

## Before You Start

Make a folder for this lab inside your `cs357-work` repository (for example `multiagent/`) and create `config.json` in it.  Every setting lives here; Parts B and C each add a block.  On the no-code path, it records your preset settings.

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

Leave `api_key` as `null` for local Ollama.  If your computer cannot run the model, use a hosted Ollama server's URL and key, as in the Local Agent lab.

> **You should see.** `python3 -m json.tool config.json` prints the file back with no error.  An error means a missing comma or quote near the line it names.

> **Time budget.** Plan on more than one sitting: an hour for the workbench, an hour and a half per Part, an hour for the readme.

---

## The Workbench

Every run happens on one workbench.  Assemble it in this order.  Each piece leaves one file or transcript that you commit as evidence for your runs and readme; it earns no points of its own.

1. **A contract.**  Write a one-page `AGENTS.md` in the form of [OpenCode Studio]({{ site.baseurl }}/Assignments/OpenCodeStudio#grow-agentsmd-into-a-contract), and add which agent writes and which reviews.  *Leaves:* `AGENTS.md`.
2. **Permissions and a hook.**  In `opencode.json`, ask before every command except git, and deny `rm`, as in [Hooks as Gates]({{ site.baseurl }}/Assignments/OpenCodeStudioRun#part-3-hooks-as-gates).  *Leaves:* `opencode.json` and one transcript in which the gate refuses an action.
3. **A handoff board.**  Keep a `kanban/` folder with one Markdown card per Part, in the card format of [How I AI]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-howiai.md) (id, title, status, owner, Goal, State, Next step, Resume notes, Log).  Claim a card before you work on it.  The rules are in [Handoff Protocols]({{ site.baseurl }}/Tutorials/OrchestrationPatterns#part-ii-handoff-through-a-durable-medium).  *Leaves:* three committed cards with dated Log lines.
4. **A cross-model review.**  After each Part, a second agent on a different model family reviews your code and output against that Part's rubric row.  A model rates its own output more generously than another's.  *Leaves:* `reviews/part-a.md`, `-b`, and `-c`, each naming both models, the findings, and what you changed or why you did not.
5. **A throwaway container.**  Run every command of the lab inside `docker compose run --rm cs357`, from your `.devcontainer/` folder ([Course Container]({{ site.baseurl }}/Tutorials/CourseContainer)).  Inside it, `localhost` means the container, so set `provider_url` to `http://host.docker.internal:11434/api/chat`.  *Leaves:* a readme line with the command and the `provider_url` you used.


---

## Part A: Critique and Refine (26 points) {#part-a-critique-and-refine-30-points}

**Practice input.**  Write a docstring for `merge_sorted_lists`, which merges two sorted integer lists.  Save the critic's criteria as `rubric.json`:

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

**Three rules keep the loop honest.**  The critic runs at temperature 0 with a fixed seed.  A reply that is not valid JSON **fails closed**: it counts as "revise" and is logged.  When the budget runs out, the loop returns the last draft with the outstanding critique.  A round costs two model calls.

**Both paths: change one setting.**  Pick one, rerun, and note the setting, old and new value, and what changed.  Then put it back.

- `round_budget` from 5 to 1
- `generator_temp_first` from 0.8 to 0.1
- delete criterion C4 from `rubric.json` (no-code: from the Critic's system prompt)

**Try It.**  Choose a task a reader can check against criteria.  Copy `rubric.json` to `rubric_mytask.json`, rewrite the four descriptors for your task (keep the ids and the `accept_threshold` line), and run it once beside a single call.

---

## Part B: Debate (21 points)

**Practice input.**  The question is "A backpack costs 10 dollars more than a water bottle.  Together they cost 30 dollars.  What does the water bottle cost?"  The answer is 10.

Round one is independent.  In later rounds each agent reads the *other* agents' previous responses and may revise or hold its position.  Every response ends with a line `ANSWER: <answer>`, and the answer is read from that line only.  A missing line means no answer, with a warning.  The final round is combined by **majority vote** and by a **judge agent**, one more call that picks the best-supported answer, even if only one agent gave it.

**Both paths: change one setting.**  Pick one, rerun, and note the setting, old and new value, and what changed.  Then put it back.

- `num_rounds` from 2 to 3 (no-code: a third round with Debater R2)
- `temperature_schedule` from `[0.7, 0.4]` to `[1.0, 1.0]`
- `num_agents` from 3 to 5

**Try It.**  Choose a question with a short answer you can check.

---

## Part C: Consensus (21 points)

**Practice input.**  The question is "What makes a great study group, and what are the biggest pitfalls to avoid?"

Six calls at a temperature above zero give six different paragraphs, so a vote has nothing to count.  An **embedding** gives drafts with similar meaning nearby vectors.  Normalize them and group them by **cosine distance**: drafts closer than `distance_threshold` share a group, and its size is its **support count**.  A low-temperature **synthesizer** gets one representative draft per group with its support count, follows the majority, and says so in one line when the largest group holds under 60% of the samples.

> **Watch out.** Sampling helps only when the drafts' mistakes scatter.  If every draft shares the same bias, they land in one big group and look exactly like a strong consensus.

**Both paths: read the clusters.**  Read each cluster's drafts.  In your readme, say whether the grouping matches your reading, and name one draft you would have moved, or say why you would not.

**Both paths: change one setting.**  Pick one, rerun, and note the setting, old and new value, and what changed.  Then put it back.

- `distance_threshold` from 0.3 to 0.1 or to 0.5 (no-code: merge your two closest clusters into one, or split your largest)
- `sample_temperature` from 0.8 to 0.3
- `num_samples` from 6 to 3 (keep it at 2 or more; clustering needs at least two drafts)

**Try It.**  Choose an open-ended question with several reasonable answers.

---

## Troubleshooting

One line each: the symptom, where to look, and the fix.  The route pages list more.  If you are still stuck, reread the matching deck above, then come to office hours with the error, the command, and what you tried.

| Symptom | Where to look | Fix |
|---|---|---|
| Connection refused, or an error tagged `[lab3:...]` or `[lab4:...]` with a connection message | Whether Ollama is running on your computer, and which `provider_url` the container uses | Start Ollama with `ollama serve`; from inside the container use `http://host.docker.internal:11434` |
| The critic says "revise" every round | The `json_parse` line and the raw reply, then the descriptors in `rubric.json` | Fix the reply format if the JSON does not parse; loosen one descriptor as a test |
| `ANSWER = None` with a `[lab4:extract_answer] WARNING` | The raw reply: how the model wrote the `ANSWER:` label | Strip the `**` markers from the reply before you look for the label, or rerun |
| All debate agents agree in round 1 every time | `temperature_schedule`, and whether the question has one obvious answer | Raise the temperatures (try `[0.9, 0.5]`), or pick a question people often get wrong |
| `ValueError` from `AgglomerativeClustering` about too few samples | `num_samples` | Set it to 2 or more |
| Every draft lands in one cluster, or each in its own | `distance_threshold` against how far apart your drafts really are | Move `distance_threshold` toward 0.15 (looser) or 0.5 (tighter) and rerun |
| `ModuleNotFoundError` for a package the lab uses | Which Python you are running: the container's, or a virtual environment without the packages | Run inside the course container, or activate the environment where you installed the packages |
| `permission denied` writing in `/workspace` | Whether the container user matches your host user ([Course Container]({{ site.baseurl }}/Tutorials/CourseContainer)) | Start the container as your host user, as that tutorial shows |
| (No-code) Three Debater or Sampler chats give the same answer word for word | The seed field on the preset | Clear the seed field and start fresh chats |

---

## Deliverables

Submit one ZIP.  The readme names your path at the top.

| File or artifact | What it shows | Rubric row |
|---|---|---|
| `config.json`, `rubric.json`, `rubric_mytask.json`, `critique_refine.py`, `run_a.py`, `practice_a.txt`, and `tryit_a.txt` (no-code: the Generator, Reviser, and Critic presets and the Part A spreadsheet tab) | The loop running to a stop, a draft changing in response to a critique, your changed setting, and the Try It comparison | Part A: Critique and Refine (26) |
| `lab4.py`, `run_b.py`, `practice_b.txt`, and `tryit_b.txt` (no-code: the Debater and Debate Judge presets, the chats, and the Part B tab) | A three-agent, two-round debate combined by vote and by judge, your changed setting, and the Try It comparison | Part B: Debate (21) |
| `lab4.py`, `run_c.py`, `practice_c.txt`, and `tryit_c.txt` (no-code: the Sampler and Synthesizer presets, the chats, and the Part C tab with your clusters) | Six samples, their clusters, the synthesis, your reading of the clusters, your changed setting, and the Try It comparison | Part C: Consensus (21) |
| `test_lab.py` (code path), `AGENTS.md`, `opencode.json`, one gate transcript, `kanban/`, and `reviews/` | Your tests and the workbench, as evidence for the runs above | Evidence for the Part rows and Writeup and Reproducibility (17) |
| A readme with your path, plan, model and package versions (`pip show requests sentence-transformers scikit-learn numpy`), the commands you ran and the container command, the three changed-setting lines, the three Try It sentences side by side with their call counts, the Learning Log, a pair log if you worked in a pair, and an AI-use disclosure (no-code: the Open WebUI version and every preset setting) | A reader could rerun everything | Writeup and Reproducibility (17) |
| A note in the readme naming the draft feedback that changed your work and where the change shows | You used the feedback | Using the Draft Feedback (10) |

---

## Self-Check Before You Submit

- [ ] My readme names my path, and my plan.
- [ ] **Part A:** the loop ran to a printed stop, and my transcript shows a draft changing in response to a critique.
- [ ] **Part B:** a three-agent, two-round debate ran, combined by majority vote and by the judge.
- [ ] **Part C:** six samples were clustered and synthesized, and I wrote whether the clusters match my reading.
- [ ] Each Part has one changed setting and one Try It run beside a single call, with call counts.
- [ ] Code path: every model and embedding call sits inside a located exception handler.  No-code path: every preset setting is in the readme.
- [ ] Versions, the container command, the Learning Log, the AI-use disclosure, and any pair log are in the readme.
- [ ] The workbench files are committed, and my readme names the draft feedback that changed my work.


## Learning Log

Keep a learning log in your readme, in prose, bullets, or an annotated diagram.  (Prompt 4 adapts the AI-Assisted Learning Template by Marc Watkins.)

1. **What I ran.**  One paragraph a friend outside of computer science could follow.
2. **What surprised me.**
3. **What I checked and how.**  Point to a transcript, not a feeling.
4. **How I used AI during this lab**, and what I learned from that use.
5. **What I'd tell the next student** before they start.
6. **Which of the three patterns, if any, I would put in my final project**, and for which step.
