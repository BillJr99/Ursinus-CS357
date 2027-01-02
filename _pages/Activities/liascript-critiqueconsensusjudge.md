<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-critiqueconsensusjudge.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Critique, Consensus, and the LLM Judge: One Loop, Three Uses

Every pattern today is one loop: generate, evaluate, decide.  A critic feeds issues back to the generator; several generators produce answers that a vote or a clustering step compares by meaning; an evaluator scores one artifact against a rubric and emits JSON.  You leave with two runnable loops and a catalog of how each use fails, both built on by the [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate), where the check that stopped the supervisor was a program and today has to be a model.

**Learning Goals:**
- Explain the one loop, generate-evaluate-decide, and why the evaluator is a separate call.
- Run a critic that feeds issues back to a generator without showing it the rubric.
- Compare answers by majority vote, a judge agent, and a clustering consensus.
- Name how each use fails: reward hacking, correlated errors, position and verbosity bias.

## Directions and Group Roles

Work in your POGIL team with your rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Think each question through on your own first, then talk it over.  The Recorder posts your answers to the Class Activity Questions board; the Presenter reports out where you disagreed.  After class, answer the reflective prompt in your notebook.

## Key Concepts

| Term | Plain-English Definition | Example You'll See Today |
|------|--------------------------|--------------------------|
| **Generator and critic** | The generator drafts and never sees the criteria; the critic evaluates the draft against an explicit rubric and returns a structured verdict | The call that drafts a class announcement, and the call that checks it for exactly 3 sentences, a specific date, and no exclamation points |
| **Rubric** | A written list of specific, checkable criteria, with levels described in observable terms | `{"verdict": "revise", "issues": ["word count 142 exceeds 100"]}` |
| **Reward hacking** | The generator satisfies the letter of the rubric while violating its intent | "Exactly 3 sentences" met by joining three ideas with semicolons into one unreadable sentence |
| **Independent and correlated errors** | Errors are independent when two agents are unlikely to make the same mistake; correlated when shared training makes them agree on the same wrong answer | Three agents at temperature 0.9 exploring different paths, versus three agents sharing one misconception |
| **Majority vote and judge agent** | Two ways to decide after a debate: count the most common answer, or have a separate agent read all the reasoning and pick | "10", "15", "10" votes to "10"; a judge prompt that asks which reasoning is most rigorous |
| **Stochastic consensus** | Sample one question many times at high temperature, group the drafts by meaning, and let a low-temperature synthesizer write the majority position while disclosing close splits | Five salsa recipes that cluster into three positions with support 3, 1, 1 |
| **Position and verbosity bias** | Two systematic errors of an LLM judge: rating the first answer higher regardless of quality, and rating longer answers higher even when the extra length adds nothing | The judge flips its answer when you swap two essays; filler raises a score |
| **Calibration set** | A small set of artifacts already scored by humans, used to check whether the judge agrees with people before you trust it | Ten essays scored by your team and by the judge |

## Today's Plan

Anything marked self-paced is for outside class, and nothing graded assumes it.

1. Part I, one loop, and why the evaluator is a separate call
2. Part II, the critic by hand, and three failure modes
3. Part III, debate, voting on meaning, and where agreement misleads
4. Part IV, the judge: rubrics, auditing, reasoning models
5. Part V, exercises and reflection; the Human-in-the-Loop Extension is self-paced

---
# Part I: One Loop

## 1.  Generate, Evaluate, Decide

The loop has three steps; each pattern chooses who fills each.

| Step | Critique and refine | Debate and consensus | LLM as judge |
|---|---|---|---|
| Generate | One generator drafts | Several generators answer, or one generator sampled several times | Someone else already produced the artifact |
| Evaluate | A critic checks the draft against a rubric | Agents read each other's answers, or embeddings group them by meaning | A judge scores the artifact against a rubric |
| Decide | Revise with the issues list, accept, or stop at the budget | Majority vote, a judge agent, or a synthesizer following the largest cluster | Emit JSON scores, then a human audits them |

Two rules hold in every column.  Evaluate must add what generate did not have: a rubric the generator never saw, a second sample that failed differently, or a level descriptor with quoted evidence.  Decide needs a stopping rule in your code; a loop that runs "until it is good" runs forever.

## 2.  Why the Evaluator Is a Separate Call

A writer who evaluates a draft in the same sitting tends to approve it.  A model asked to "write it and make sure it's good" has the same problem: generation explores, evaluation judges, and one context doing both serves neither.  Separating them also lets the critic hold a rubric the generator never sees: "make it better" drifts, while "under 100 words, a source per claim" converges.  The critic returns structured output so the generator knows exactly what to fix:

```json
{"verdict": "revise", "issues": ["word count is 142, must be under 100", "claim 2 has no citation"]}
```

Loop until the verdict is `accept`, with a maximum number of rounds.  When the budget runs out, return the best draft with the outstanding critique attached: disclosure, not silent confidence.

## Model 1: Two Transcripts

**Transcript A:** The critic says "This is pretty good, maybe tighten it up a bit."  Five rounds later the draft oscillates between slightly different versions with no clear direction.

**Transcript B:** The critic says `{"verdict": "revise", "issues": ["word count 142 exceeds limit of 100", "claim 2 ('enrollment increased 15%') has no citation"]}`.  One round later the draft passes.

### Critical Thinking Questions

1.  Diagnose Transcript A: which property of the critique caused oscillation rather than convergence?  Name two properties present in Transcript B and absent in Transcript A.

   > *Hint:* B names the criterion and the location; A names neither.

2.  Plant two specific defects in a draft announcement of your choosing, then write the JSON critique that identifies them precisely.  What makes a critique *actionable*: reference to criteria, location of the defect, or both?

   > *Hint:* "Sentence 3 repeats sentence 1" gives both.

3.  The critic in Transcript B never proposes wording for the fix.  Should critics propose fixes or only identify defects?  Take a position and note one risk of each policy.

   > *Hint:* Proposing wording makes the critic a generator again.

---

# Part II: Use One, a Critic That Feeds Issues Back

Run one round by hand, then study its three failure modes.  [Measuring Multi-Agent Patterns](https://www.billmongan.com/Ursinus-CS357/Tutorials/MultiAgentMeasurement) measures each one; the lab spec is [Part A](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate#part-a-critique-and-refine-30-points).

## 3.  One Round of the Loop, by Hand

The loop repeats until the critic accepts or the budget runs out:

```text
draft = generate(task)
repeat at most max_rounds times:
    verdict = critique(draft)
    if the verdict is accept, stop
    draft = revise(draft, verdict's issues)
```

The code runs one round on a class announcement.  The generator and critic are separate calls; the critic gets the rubric, the generator sees only the issues; the budget caps rounds.  Generator warm (0.8 then 0.3), critic cold (0.0).

Run it locally with `ollama run llama3.2` in one terminal and the script in another:

```bash
ollama run llama3.2
python critique_round.py
```

## Code Cell

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page has no route to.  Copy it into your course container and run it there.

<!-- run: id=cs357-liascript-critiqueconsensusjudge-1 viz=agent record -->
```python
import json
import requests

def llm(system, user, temperature=0.3):
    """Call the local LLM. Temperature controls creativity vs. determinism."""
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": "llama3.2", "stream": False,
            "options": {"temperature": temperature, "seed": 42},
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}, timeout=120)
        return r.json()["message"]["content"].strip()
    except Exception as e:
        print(f"[critique:llm] {e}")
        import traceback; traceback.print_exc()
        return ""

# The RUBRIC is the critic's instructions, specific, checkable criteria.
# Crucially, the GENERATOR never sees this rubric directly.
# It only sees the list of issues the critic identified.
RUBRIC = """Evaluate the draft against ALL of these criteria:
1. Exactly 3 sentences (count them carefully).
2. Mentions a specific date (day of week, date, or both).
3. No exclamation points anywhere in the draft.
Respond ONLY with valid JSON in this exact format:
{"verdict": "accept" or "revise", "issues": ["specific defect 1", "specific defect 2"]}
If all criteria are met, return: {"verdict": "accept", "issues": []}"""

def critique(draft):
    """Run the critic on a draft. Returns a dict with 'verdict' and 'issues'."""
    out = llm(RUBRIC, draft, temperature=0.0)  # cold: deterministic evaluation
    try:
        # Strip markdown code fences if the model adds them
        fence = chr(96) * 3   # three backticks, written so the slide's code block stays intact
        clean = out.replace(fence + "json", "").replace(fence, "").strip()
        return json.loads(clean)
    except Exception as e:
        print(f"[critique:parse] {e} on output: {out[:80]}")
        import traceback; traceback.print_exc()
        # Fail closed: if we cannot parse the verdict, assume "revise"
        # This is safer than failing open (assuming "accept") for most use cases
        return {"verdict": "revise", "issues": ["critic output was not valid JSON; treating as revise"]}

TASK = "Announce that Critique and Refine is due next Friday and office hours moved to Wednesday."

# Step 1: generate the first draft (warm temperature for creative exploration)
draft = llm("You draft short announcements for a college class.", TASK, temperature=0.8)
print(f"--- first draft ---\n{draft}\n")

# Step 2: the critic checks it against the rubric
verdict = critique(draft)
print(f"--- critic: {verdict['verdict']} | issues: {verdict['issues']}\n")

# Step 3: revise, passing only the issues list and not the rubric
if verdict["verdict"] != "accept":
    draft = llm(
        "Revise the draft to fix EXACTLY the listed issues, changing nothing else.",
        f"Draft:\n{draft}\n\nIssues to fix:\n{json.dumps(verdict['issues'], indent=2)}",
        temperature=0.3  # cooler: disciplined revision rather than free exploration
    )
    print(f"--- revised draft ---\n{draft}\n")

    # Step 4: the critic checks the revision, which is where the next round would begin
    verdict = critique(draft)
    print(f"--- critic: {verdict['verdict']} | issues: {verdict['issues']}")
```
**You should see.**  The first draft, then the critic's verdict and issues, then either a revised draft with a second verdict or an `accept`.

[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-critiqueconsensusjudge-1) <!-- code-viz link -->

## Model 2: Instrumenting the Loop

### Critical Thinking Questions

4.  The generator runs warm and the critic cold.  Justify each choice: what goes wrong if the critic runs at 0.8?  What goes wrong if the first draft runs at 0.0?

   > *Hint:* A warm critic gives different verdicts on the same draft.

5.  The fallback when the critic emits invalid JSON is to demand revision (failing *closed*).  Argue which default is correct for (a) a class announcement and (b) a medical summary.

   > *Hint:* Weigh false rejection against false approval.

6.  Predict how many rounds the announcement task needs, then run it until it accepts.  Is the variance from the generator, the critic, or both?  Design a one-variable experiment that tells you which.

   > *Hint:* Fix one seed, vary the other.

## 4.  Three Ways the Critic Loop Fails

Instrument the loop, not the output: each failure has a measurable signature.

**Rubber-stamping:** the critic accepts everything (vague criteria, anchored on the generator's reasoning, or agreeable training).  Measure acceptance on deliberately flawed drafts.

**Oscillation:** fixing issue 1 reintroduces issue 2.  Track issues across rounds.

**Reward hacking:** the letter of the rubric passes while its intent fails, such as "exactly 3 sentences" met with a run-on.  Spot-audit accepted outputs.

| Failure | Measurement | Failure looks like |
|---|---|---|
| Rubber-stamping | Acceptance rate on known-flawed drafts | High, where it should be 0% |
| Oscillation | Issue-recurrence rate across rounds | Non-monotone, where it should fall every round |
| Reward hacking | Human quality rating of accepted drafts | A gap between quality and rubric-passing rate |

The principal reason the critic receives a rubric while the generator does not is:

[( )] Rubrics are too long for the generator's context
[(X)] Separating exploration from criterion-checking gives each small, focused context one job, improving both
[( )] The generator cannot read JSON
[( )] Critics require higher temperature than generators

---

# Part III: Use Two, Several Generators Compared by Meaning

## 5.  Independent Errors and Structured Conflict

A second opinion helps when it is independent: agreement by a different route raises confidence; a different answer is information.  Debate runs that way, then has agents critique each other's reasoning, so flaws surface no single agent would catch.  Reading each other first destroys the diversity.

At nonzero temperature, independent samples of one model explore different paths, so their errors are partly independent.  The canonical protocol (Du et al., 2023): round 1 independent answers; later rounds each agent sees the others and revises; then majority vote or a judge.  A 3-agent, 2-round debate costs about six calls per question and can converge on a shared mistake when errors correlate.  Use it where verification is easier than generation.  [Measuring Multi-Agent Patterns](https://www.billmongan.com/Ursinus-CS357/Tutorials/MultiAgentMeasurement) prices it.

## Model 3: Where Debate Pays

| Question | Best Approach and Why |
|----------|-----------------------|
| "What is 847 times 36?" | ? |
| "Should our club hold its fundraiser in October or February?" | ? |
| "What is the capital of Australia?" | ? |
| "Does this Python function handle the empty-list case?" | ? |

### Critical Thinking Questions

7.  For each row, decide whether debate, a single tool call, or a single model call is the right instrument, and justify each choice in one clause.

   > *Hint:* Tools win when truth can be computed or retrieved.

## 6.  Three Agents, Two Rounds, One Vote

The code runs the Du et al. protocol.  Temperature matters: 0.9 in round 1 to explore, 0.5 in round 2 to refine.  No seed, so round 1 is independent; without that diversity there is nothing to debate.

Run this locally with:

```bash
ollama run llama3.2
python debate.py
```

## Code Cell

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page has no route to.  Copy it into your course container and run it there.

<!-- run: id=cs357-liascript-critiqueconsensusjudge-2 viz=agent record -->
```python
import requests
from collections import Counter

def llm(system, user, temperature=0.9):
    """
    Call the local LLM. Note: no seed is set here.
    This is intentional; we want genuine randomness for debate diversity.
    The caller controls temperature per round.
    """
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": "llama3.2", "stream": False,
            "options": {"temperature": temperature},   # deliberately unseeded for diversity
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}, timeout=120)
        return r.json()["message"]["content"].strip()
    except Exception as e:
        print(f"[debate:llm] {e}")
        import traceback; traceback.print_exc()
        return ""

def debate(question, n_agents=3, rounds=2):
    """
    Run the Du et al. (2023) debate protocol.
    Returns: (list of final answers, (winning answer, vote count))
    """
    # Round 1: all agents answer independently, no communication yet
    # "ANSWER: <short answer>" at the end makes extraction consistent
    sys = "Solve the problem step by step. End your response with a line 'ANSWER: <your short answer>'."
    answers = [llm(sys, question, temperature=0.9) for _ in range(n_agents)]
    print("--- Round 1 answers ---")
    for i, a in enumerate(answers):
        print(f"Agent {i}: {a.split('ANSWER:')[-1].strip()}")

    # Rounds 2+: each agent reads the others' answers and revises
    for rnd in range(1, rounds):
        new_answers = []
        for i in range(n_agents):
            # Build the peer context: what everyone else said
            peers = "\n\n".join(
                f"Agent {j} answered:\n{a}"
                for j, a in enumerate(answers) if j != i
            )
            prompt = (
                f"Original question: {question}\n\n"
                f"The other agents gave these answers:\n{peers}\n\n"
                "Read their reasoning carefully. If you see an error in their reasoning, "
                "point it out specifically. Then give your final answer. "
                "End with 'ANSWER: <your short answer>'."
            )
            # Lower temperature in revision rounds: more focused, less exploratory
            new_answers.append(llm(sys, prompt, temperature=0.5))
        answers = new_answers
        print(f"\n--- Round {rnd + 1} answers ---")
        for i, a in enumerate(answers):
            print(f"Agent {i}: {a.split('ANSWER:')[-1].strip()}")

    # Extract the final short answers and vote
    finals = [a.split("ANSWER:")[-1].strip().lower() for a in answers]
    vote = Counter(finals).most_common(1)[0]   # (answer_text, vote_count)
    return finals, vote

# The classic algebra trap: the intuitive answer (15) is wrong; the correct answer is 10.
# A backpack costs $10 more than a water bottle; together they cost $30.
# If water bottle = x, then (x + 10) + x = 30, so 2x = 20, so x = 10.
question = (
    "A backpack costs 10 dollars more than a water bottle. "
    "Together they cost 30 dollars. What does the water bottle cost?"
)
finals, (winner, count) = debate(question, n_agents=3, rounds=2)
print(f"\n=== Majority vote: '{winner}' with {count}/{len(finals)} agents agreeing ===")
print("Correct answer: 10 dollars")
```
**You should see.**  Three round 1 answers, three round 2 answers, and a majority vote with its count.

[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-critiqueconsensusjudge-2) <!-- code-viz link -->

## Model 4: Autopsy of a Debate

Predict how many round 1 agents say 15 dollars.  Correct is **10**: bottle $x$, backpack $x+10$, so $x+(x+10)=30$.  The common 15 ignores the difference.

### Critical Thinking Questions

8.  Did round 2 repair the error or spread it?  Quote the decisive sentence from the transcript, and say whether the change was persuasion by evidence or by social pressure.

   > *Hint:* Find the changed answer and its reason.

9.  Round 1 uses 0.9 and round 2 uses 0.5.  Explain this as an "explore then commit" strategy, and say what goes wrong at temperature 0.0 everywhere.

   > *Hint:* At 0.0 every agent starts the same.

## 7.  Voting on Meaning Instead of Strings

Short answers compare as strings; paragraph answers do not ("simmer the tomatillos" and "boil them briefly" belong together).  Stochastic consensus does the evaluate step on meaning: embed each draft, cluster by cosine distance, and the cluster sizes show which positions recur.  A low-temperature synthesizer takes one representative per cluster plus its support count, follows the majority, and discloses a close split.
```
question --> sample k drafts at high temperature
                    |
                    v
             embed each draft --> normalize vectors --> cluster by cosine distance
                    |
                    v
      one representative per cluster + support count
                    |
                    v
             synthesizer at low temperature
                    |
                    v
   single answer, majority-following, close-disagreement disclosed
```

Three aggregations are not interchangeable: self-consistency votes on short answers, clustered consensus votes on meaning, synthesis writes the merged view and names disagreement.  The lab turns temperature and distance threshold.

## Model 5: Five Recipes, Three Positions

Five agents at temperature 1.0 propose salsa recipes: three roast, one boils, one uses raw; all use cilantro; jalapeño splits from serrano.  Work these out on paper first.

| Agent | Cooking technique | Chile | Key aromatics | Cluster |
|---|---|---|---|---|
| Agent 1 | Roasts under broiler until charred | Jalapeño | Cilantro, white onion, garlic | A |
| Agent 2 | Roasts in dry skillet | Serrano | Cilantro, white onion | A |
| Agent 3 | Roasts on open flame | Jalapeño | Cilantro, garlic, lime | A |
| Agent 4 | Boils for 10 minutes | Jalapeño | Cilantro, cumin | B |
| Agent 5 | Uses raw, no heat | Serrano | Cilantro, avocado, lime | C |

### Critical Thinking Questions

10.  Which choice is load-bearing (it changes the dish) and which is garnish-level?  What does that tell you about what the clustering has to be sensitive to, and where embeddings mislead you?

   > *Hint:* Chile is garnish; raw versus roasted is not.

11.  State precisely why exact-match voting on the full recipe texts yields five singleton answers.  The distinction you need is string identity versus semantic identity.

   > *Hint:* String identity matches texts; semantic identity matches meanings.

## 8.  When Agreement Misleads

Both patterns amplify what the model's distribution over-represents.  For checkable facts that helps; for taste, values or policy it can erase a legitimate minority, and the erasure looks like consensus.  Hence the lab's one-line disclosure rule.

This works only when the drafts are independent.  If they share a bias, they agree confidently and are wrong together, and a large cluster still looks like consensus.

### Critical Thinking Questions

12.  Where would you want the majority to win outright, and where would a candid "the samples split three to two, and here is the other position" be more useful?  Which kind of question will your community partner ask, and what does that imply about aggregating samples at all?

   > *Hint:* Taste has no checkable answer.

---

# Part IV: Use Three, an Evaluator That Scores Against a Rubric

The third use turns the loop outward: the artifact already exists and the model's only job is to score it against a rubric and emit JSON.  You take apart a bad rubric, then ask who audits the judge.  The judging pipeline and bias measurements are the work of the *Judge Pipeline Workshop*; today is the design work that comes first.

## 9.  Judgment at Scale

LLM-as-judge automates peer review: the rubric is the checklist, the prompt is the call to review, JSON is the report.  Vague criteria produce disagreement; precise ones produce agreement.  Human judgment does not scale, but a careless judge imports the model's biases silently.  Known pathologies and countermeasures: *position bias* (randomize order), *verbosity bias* (length-blind criteria), *self-preference* (a different judge model), *leniency drift* (anchor examples per level).  The [LLM Judges tutorial](https://www.billmongan.com/Ursinus-CS357/Tutorials/LLMJudges) builds and audits the pipeline.

## Model 6: Rubric Autopsy

A draft rubric for short essays: (1) "Well written, 40 percent"; (2) "Good use of evidence, 40 percent"; (3) "Proper length, 20 percent."

| Criterion (draft) | Problem | Improved version |
|---|---|---|
| "Well written, 40 percent" | Not observable; judges disagree | Split into "each sentence expresses exactly one idea" and "position stated in the first paragraph" |
| "Good use of evidence, 40 percent" | A judgment, not a description; vulnerable to verbosity bias | "Every factual claim is followed by a parenthetical source, cited in the text" |
| "Proper length, 20 percent" | Trivially machine-checkable with `len(text.split())` | Replace with `assert 150 <= word_count <= 300`; save the LLM for criteria that need reading |

### Critical Thinking Questions

13.  Rewrite "Well written" with four observable levels labeled preemerging, beginning, progressing, and proficient.  What changed about verifiability, meaning, could two people independently arrive at the same level?

   > *Hint:* One sentence, no judgment call?

14.  Which judge pathology threatens "Good use of evidence" most, and which countermeasure do you prescribe?  How would you rewrite the descriptor to be length-neutral?

   > *Hint:* Longer essays cite more, even superficially.

## 10.  Auditing the Judge

Someone has to score the judge: run it on a calibration set already scored by people, criterion by criterion, before trusting it.  Temperature 0 gives consistency, not accuracy; a judge that reliably over-scores verbosity is worse than a noisy calibrated one.

The most important safeguard before trusting an LLM judge's scores on real student work is:

[( )] Using the largest available model, because bigger models are inherently fairer
[( )] Setting temperature to 0, because that eliminates bias
[(X)] Validating the judge's scores against human scores on a labeled calibration set
[( )] Asking the judge to be fair in the system prompt

### Judging With a Reasoning Model

A reasoning model is steadier at multi-criterion bookkeeping, but its trace is generated text, not a justification; chain-of-thought faithfulness research finds traces that do not match what drove the answer.  **Never paste a reasoning trace into a rubric as evidence.**  Demand a quote from the essay instead: a quote is checkable, a trace is not.  A fluent trace also worsens verbosity bias, so score the same essays with the trace shown and hidden.

#### Critical Thinking Questions

15.  A reasoning-model judge scores criterion 2 at level 3 and its trace quotes a sentence that does not appear in the essay.  Name what went wrong, which existing check would have caught it, and which would not.

   > *Hint:* The quote is checkable; the trace is not.

---

# Part V: Synthesis and Practice

Today's loops feed the [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate).  Its Part A has its own specification at [Critique and Refine](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate#part-a-critique-and-refine-30-points); do Part A first, because the later parts reuse its scaffolding.
## 11.  Exercises

1.  **Debate versus single-shot, with cost accounting.**

   *What to do:* Build 10 arithmetic word problems with known answers.  Measure accuracy for (a) one agent, one call; (b) three agents, majority vote (`rounds=1`); (c) full two-round debate.  Tabulate calls (10, 30, 60), compute accuracy gain per additional call, and recommend with numbers whether you would ship the debate protocol here.

   *You've succeeded when:* You have a three-row table with total calls, accuracy, and accuracy-per-call, and you can say whether any gain came from more agents in the vote pool or from the revision round.

2.  **Reward-hack a rubric, then close the hole.**

   *What to do:* Write an announcement that passes all three criteria in the critique code while being a bad announcement by any human standard, then add a fourth criterion that catches it.  Do the same to the essay rubric in Model 6, and name the word that permitted the exploit.
   *You've succeeded when:* You can show the hacked draft, the criterion that catches it, and a one-sentence patch to the essay descriptor that would have caught your essay.

## Reflection Prompt

*Personal:* Did the best feedback you received resemble Transcript A or B?  Would you hand that reviewer's implicit rubric to an AI critic, and what would you add?

*Technical:* Design a hybrid debate: majority vote first, a judge agent only on a split vote, and quoted evidence required.  Write the decision logic in pseudocode and name the pathology the evidence rule catches.

*Societal:* LLM judges are used in hiring and admissions.  What limits models checking models trained on the same data, and who should run the calibration audit before such a system touches a person's outcome?

---

-> Coming Up Next: *RAG Worked Example: Build the Pipeline Together* (Week 10) builds the RAG pipeline you critiqued here.  *Judge Pipeline Workshop* follows in Week 12: hand-score three submissions, build a judge that reads the rubric as data, writes a `grades.csv`, and reruns it as promptfoo.  Bring Ollama with `llama3.2`, Node.js, and your Model 6 autopsy.

---

## Further Reading

- Madaan et al. "Self-Refine: Iterative Refinement with Self-Feedback."  *NeurIPS* (2023).
- Bai et al. "Constitutional AI: Harmlessness from AI Feedback."  (2022).
- Anthropic engineering blog.  "Building Effective Agents" (2024), evaluator-optimizer pattern.
- Du et al. "Improving Factuality and Reasoning in Language Models through Multiagent Debate."  (2023).
- Irving, Christiano, and Amodei.  "AI Safety via Debate."  (2018).
- Liang et al. "Encouraging Divergent Thinking in LLMs through Multi-Agent Debate."  (2023).
- Zheng et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena."  *NeurIPS* (2023).
- Hashemi et al. "LLM-Rubric: A Multidimensional, Calibrated Approach to Automated Evaluation."  *ACL* (2024).

The self-paced Human-in-the-Loop extension (escalation triggers, the checkpoint protocol, approval fatigue, trust calibration) now lives in [Agent Case Studies, Part VI](https://www.billmongan.com/Ursinus-CS357/Tutorials/AgentCaseStudies#part-vi-human-in-the-loop).
