<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://liascript.github.io/course/?https://github.com/BillJr99/Ursinus-CS357-Fall2026/blob/gh-pages/_pages/Activities/liascript-rubricworkshop.md or locally via https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-rubricworkshop.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Judge Pipeline Workshop: Build and Audit a Judge

Today is a build session.  You leave with a judge that reads a rubric, scores three sample submissions with your local model, and writes a `grades.csv` you can open in a spreadsheet.  You also leave with the same judge written a second time as a promptfoo configuration, with no Python at all.  Last session (*Critique, Consensus, and the LLM Judge*) taught why vague rubrics fail and what biases a judge carries.  Today you run the machinery, so keep that deck open for the rubric autopsy and the pathology list instead of rereading them here.  Keep everything you build today.  The [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357-Fall2026/Assignments/MultiAgentDebate) may use this judge as its Part A critic, and the *Project Sprint: Run Your Rubric Against Your Project, and Threat Model It* session points it at your own final project.

---

## Directions and Group Roles

Work in your POGIL (Process Oriented Guided Inquiry Learning) team with your rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Please think each model and question through on your own first, then talk it over with your group.  The Recorder posts your answers to the Class Activity Questions discussion board, and the Presenter reports out wherever you disagreed or found another approach.  After class, please respond to the reflective prompt on your own in your notebook.  Today one laptop per team runs the code; rotate who types at each Part.

---

## Key Concepts

| Term | Plain-English Definition | Where You Meet It Today |
|---|---|---|
| **Judge** | A model prompted with a rubric and an artifact that returns a score per criterion, in a fixed structured format, instead of prose. | The `judge()` function in Part I. |
| **Rubric as data** | The rubric written as a JSON object (criteria, weights, level descriptions) so the same file feeds the prompt, the scoring arithmetic, and the CSV header. | `RUBRIC` at the top of the code cell. |
| **Fail closed** | When the judge's output cannot be parsed, the pipeline flags the row for a human instead of guessing a score. | The `PARSE_ERROR` flag in the batch loop. |
| **Evidence check** | A mechanical test that the sentence the judge quoted actually appears in the submission. | The `_quote_found` column in `grades.csv`. |
| **promptfoo and the `llm-rubric` assertion** | A command-line harness that runs prompts and assertions from a YAML file; `llm-rubric` hands a rubric sentence and the output to a judge model and records PASS or FAIL. | Part II, three assertions, one per criterion. |
| **Percent agreement** | The share of (sample, criterion) cells where the judge's level matches the human's. | Part III, nine cells. |
| **Verbosity bias** | A judge scoring a longer answer higher when the added length carries no rubric-relevant content. | The padding probe in Part III. |

### Before You Start

**You need** Ollama running with `llama3.2` pulled, Python with `requests` installed (every lab so far), and Node.js for Part II (promptfoo runs through `npx`, so nothing else to install).  Check all three now:

```bash
curl http://localhost:11434/api/tags
python3 -c "import requests; print('requests ok')"
npx promptfoo@latest --version
```

If you work inside the course container from *Your AI Workbench*, use `host.docker.internal:11434` wherever this deck says `localhost:11434`.  The model must return JSON: `llama3.2` does when the system prompt demands it, and if it wraps the JSON in a code fence, the cell strips the fence before parsing.

**Create the three sample submissions.**  Make a folder `samples/` and save each block below as the named file.  All three argue about library hours; they are written to land at different rubric levels, and the differences are deliberate.

`samples/s01.txt`:

```text
The library should stay open until 2 a.m. during finals week. Seventy-one percent of students surveyed last spring said they studied past midnight at least three times during finals (Student Life Survey, 2025). Late closing also cuts noise complaints in the residence halls, which rose 40 percent during finals last year (Residence Life Report, 2025). Some argue the added staffing costs too much, but two student workers for four extra hours cost less than one noise incident investigation. The extension is cheap, and it is what students already need.
```

`samples/s02.txt`:

```text
A lot of people study late during finals, and longer hours would help them. I think the library should probably stay open later. Some students have said they wish it was open longer. It might cost a bit more, but that is probably worth it.
```

`samples/s03.txt`:

```text
Finals week is stressful for everyone. There are many places to study on campus, and each has its own advantages. The library is a nice building with good lighting. Everyone should find the study spot that works best for them.
```

**What you will have at the end:** `grades.csv` from the code route, `grades_promptfoo.csv` from the no-code route, a nine-cell agreement score against your own hand grades, and one measured bias number.

---

## Today's Plan

1. Before You Start: checks pass, three sample files exist, hand-score the samples before any model sees them
2. Part I, the pipeline in one pass: rubric, judge, batch loop, read `grades.csv`
3. Part II, the same pipeline as a promptfoo config, then compare the two CSVs
4. Part III, make it trustworthy: agreement, the padding probe, the disagreement table
5. Presenters report out: your agreement number and your padding delta

---
# Part I: The Pipeline in One Pass

The idea in one sentence: a rubric is data, so the same JSON object can be shown to the model, used to compute the weighted total, and used to name the CSV columns.  You will run the judge once on one essay, then wrap it in a loop over the `samples/` folder you made in Before You Start.

## 1.  Hand-Score First

Before you run anything, each teammate writes down a level (1 to 4) for each sample on each of the three criteria below, using only the level descriptions in the rubric.  Do not discuss yet; you compare in Part III.  This order matters because seeing the judge's score first anchors yours.

## Model 1: The Rubric as a JSON Schema

Read the `RUBRIC` object at the top of the code cell before you read the function.  Three criteria, weights summing to 100, and four levels each described by something you can see in the text (a citation, a stated position, a rebuttal).  The weighted total is $\text{total} = \sum_{c} w_c \cdot \ell_c / 4$, where $w_c$ is the weight and $\ell_c$ the level the judge awarded, the formula last session derived.  Every other piece of the pipeline reads from this object: the system prompt embeds it, the total loops over `rubric["criteria"]`, and the batch loop below builds column names from `c["name"]`.  Change the rubric and nothing else needs editing; that is the whole reason to write it as data rather than as sentences in a prompt.

### Critical Thinking Questions

1.  Predict before running: for each sample, which level will the judge award on `claims_cited`?  Write the three numbers down.  Then state which sample you expect the judge to get *wrong* and on which criterion.

   *Hint:* `s02` says "some students have said" without naming a source.  Is that "some claims cite evidence" (level 2) or "no claims cite evidence" (level 1)?  The descriptor does not say what counts as evidence, and that gap is where you and the judge will diverge.

2.  The system prompt asks for a quoted sentence per score.  Which column in the batch loop below checks that quote, and what does a `False` in that column tell you that a low score does not?

   *Hint:* A low score says the essay is weak.  A quote that does not appear in the essay says the *judge* is unreliable on that row, whatever the score.

## Code Cell

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page has no route to.  Save it as `judge.py` in the folder that contains `samples/`.

<!-- run: id=cs357-liascript-rubricworkshop-2 viz=agent record -->
```python
import json
import requests

RUBRIC = {
  "criteria": [
    {"name": "claims_cited", "weight": 50,
     "levels": {"1": "no claims cite evidence", "2": "some claims cite evidence",
                "3": "most claims cite evidence", "4": "every claim cites evidence"}},
    {"name": "directness", "weight": 30,
     "levels": {"1": "never states a position", "2": "position implied",
                "3": "position stated", "4": "position stated in the first sentence"}},
    {"name": "counterargument", "weight": 20,
     "levels": {"1": "absent", "2": "mentioned", "3": "engaged", "4": "engaged and rebutted"}},
  ]
}

def judge(artifact, rubric=RUBRIC, model="llama3.2"):
    system = ("You are a strict grader. Score the artifact on EACH criterion by choosing a level 1-4 "
              "that matches the level descriptions. Quote the sentence that justifies each score. "
              "Respond ONLY with JSON: "
              '{"scores": {"<criterion>": {"level": int, "evidence": str}}}')
    user = f"RUBRIC:\n{json.dumps(rubric, indent=1)}\n\nARTIFACT:\n{artifact}"
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": 0.0, "seed": 42},
            "messages": [{"role": "system", "content": system},
                         {"role": "user", "content": user}]}, timeout=180)
        raw = r.json()["message"]["content"]
        fence = chr(96) * 3   # three backticks, written so the slide's code block stays intact
        data = json.loads(raw.replace(fence + "json", "").replace(fence, ""))
        total = sum(c["weight"] * data["scores"][c["name"]]["level"] / 4
                    for c in rubric["criteria"])
        return total, data
    except Exception as e:
        print(f"[judge:parse] {e}")
        import traceback; traceback.print_exc()
        return None, {"error": str(e)}

essay = ("Campus dining should extend weekend hours. The biggest reason is that 64 percent of "
         "surveyed students reported missing breakfast on Saturdays (Dining Survey, 2025). "
         "Some argue costs would rise, but the survey shows staffing two extra hours costs less "
         "than the lost meal-plan value. Therefore the change pays for itself.")

total, detail = judge(essay)
print(f"weighted score: {total}/100")
print(json.dumps(detail, indent=1))
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-rubricworkshop-2) <!-- code-viz link -->

Run `python3 judge.py` once and confirm you get a weighted score and a JSON block for the dining essay.  Then append the batch loop below to the bottom of `judge.py` and run it again.  It walks `samples/`, calls `judge()` on each file, fails closed on a parse error, checks every quoted sentence against the source, and writes `grades.csv`.

```python
import csv
import os

rows = []
for name in sorted(os.listdir("samples")):
    text = open(os.path.join("samples", name)).read()
    total, detail = judge(text)
    row = {"filename": name, "total": total, "flag": ""}
    if total is None:
        row["flag"] = "PARSE_ERROR"   # fail closed: a human reads this row, nobody guesses
    for c in RUBRIC["criteria"]:
        s = detail.get("scores", {}).get(c["name"], {})
        row[c["name"] + "_level"] = s.get("level", "")
        row[c["name"] + "_evidence"] = s.get("evidence", "")
        row[c["name"] + "_quote_found"] = bool(s.get("evidence")) and s.get("evidence") in text
    rows.append(row)

with open("grades.csv", "w", newline="") as f:
    w = csv.DictWriter(f, fieldnames=list(rows[0].keys()))
    w.writeheader()
    w.writerows(rows)
```

## 2.  Read grades.csv

Open `grades.csv` in a spreadsheet or with `column -s, -t grades.csv`.  One row per sample; per criterion a level, the quoted evidence, and whether that quote was found verbatim in the file; a weighted total; and a flag column that is empty unless the judge's output failed to parse.  Check three things in this order: (1) no row is flagged, (2) every `_quote_found` is `True`, (3) the totals rank `s01` above `s02` above `s03`.  If any check fails, note which one; you diagnose it in Part III.

Recap: the rubric is one JSON object that drives the prompt, the arithmetic, and the CSV shape.  The batch loop adds only three behaviors of its own: walk a folder, fail closed, and verify quotes.

---
# Part II: The Same Pipeline Without Code

promptfoo lets you say the same thing in a configuration file: here are the outputs, here is the judge, here are the assertions, run them all.  The *Project Sprint* session grows this configuration into a regression check for your own project; today you take it far enough to see that the two routes measure the same thing.

## 3.  Wire promptfoo to Ollama

In the same folder, run a smoke test that asks the model one question and asserts on the answer.  Save this as `promptfooconfig.yaml`:

```yaml
# smoke-test promptfooconfig.yaml - verify Ollama connectivity
description: "Judge Pipeline Workshop smoke test"

prompts:
  - "Reply with exactly one word: the capital of France."

providers:
  - ollama:chat:llama3.2

tests:
  - assert:
      - type: contains
        value: "Paris"
```

Run it:

```bash
npx promptfoo@latest eval
npx promptfoo@latest view   # opens the results viewer in your browser
```

Expected: 1 test, 1 pass.  If promptfoo cannot reach Ollama, confirm `ollama serve` is running and that `curl http://localhost:11434/api/tags` responds; promptfoo reads the base URL from the `OLLAMA_BASE_URL` environment variable if your Ollama runs elsewhere.

## Model 2: The Rubric as promptfoo Assertions

Two files replace the batch loop.  The first is `dataset.csv`, one row per sample with columns `id` and `answer`; build it from the same `samples/` folder so both routes grade identical text:

```python
import csv
import os

with open("dataset.csv", "w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["id", "answer"])
    for name in sorted(os.listdir("samples")):
        w.writerow([name.removesuffix(".txt"),
                    open(os.path.join("samples", name)).read().strip()])
```

The second is the config.  Its prompt is a template that echoes each stored answer straight through, so the judge grades your dataset rather than a freshly generated reply.  promptfoo's template syntax is the variable name inside two pairs of curly braces (the form promptfoo's documentation uses); create that one-line file with the command below rather than typing it, then save the YAML as `promptfooconfig-rubric.yaml`:

<!-- run: id=cs357-liascript-rubricworkshop-1 viz=cast -->
```bash
python3 -c "print('{' * 2 + 'answer' + '}' * 2)" > prompt.txt
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-rubricworkshop-1) <!-- code-viz link -->

```yaml
# promptfooconfig-rubric.yaml
# Judge: ollama llama3.2, temperature 0
description: "Rubric Workshop: the three-criterion rubric as promptfoo assertions"

prompts:
  - file://prompt.txt

providers:
  - echo

defaultTest:
  options:
    # The judge model that grades every llm-rubric assertion:
    provider: ollama:chat:llama3.2
  assert:
    - type: llm-rubric
      value: >
        Criterion claims_cited: PASS only if most or every factual claim in the
        answer cites evidence (a named source, survey, or report). FAIL otherwise.
    - type: llm-rubric
      value: >
        Criterion directness: PASS only if the answer states its position outright,
        anywhere in the text. FAIL if the position is only implied or never stated.
    - type: llm-rubric
      value: >
        Criterion counterargument: PASS only if the answer engages an opposing view
        in a full sentence, with or without a rebuttal. FAIL if the opposing view is
        absent or mentioned only in passing.

tests: file://dataset.csv
```

Read the three `value:` blocks against `RUBRIC`.  Each one collapses four levels to a single line: PASS means level 3 or 4, FAIL means level 1 or 2.  That is the only translation between the two routes, and it is lossy on purpose; promptfoo answers "good enough?" while the code route answers "how good?".

Run it and write the results as a CSV:

```bash
npx promptfoo@latest eval -c promptfooconfig-rubric.yaml --output grades_promptfoo.csv
npx promptfoo@latest view
```

Expected: 3 rows times 3 assertions, nine verdicts.

### Critical Thinking Questions

3.  Predict before running: which of the nine verdicts will be PASS?  Derive your answer from `grades.csv` alone (level 3 or 4 means PASS), then run and count the cells where the promptfoo verdict disagrees with the level the code route awarded.

   *Hint:* The same model read the same text under two different prompts.  Disagreement between the routes is not a bug in either one; it measures how much the *wording* of the rubric line moves the judge.

Recap: the promptfoo YAML is the rubric with each criterion collapsed to a pass line.  Both routes grade the same `samples/` with the same model.  A configuration file is not more accurate than a script.  What it gives you is one file that holds the rubric, judge, and tests, and that you can change.  It is the same discipline as Before You Start in the [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357-Fall2026/Assignments/MultiAgentDebate), where `config.json` and `rubric.json` hold every setting and criterion so you can change them without editing code.

---
# Part III: Make It Trustworthy

A judge that runs is not yet a judge you can use.  Two checks make it trustworthy enough to hand in: agreement with a human score, and a controlled probe for one known bias.  A judge you rely on needs both at larger scale (a calibration set, Cohen's kappa, which is an agreement score corrected for the agreement you would expect by chance, and a bias study); today you run each once so the shape is familiar, and the *Project Sprint* session runs them again on your own project's outputs.

## 4.  Agreement With Your Hand Scores

Bring back the levels you wrote down in Section 1.  Where teammates disagree with each other, talk it through and record one consensus level, but keep the original marks; human-to-human disagreement is a finding.  Then compute percent agreement as the number of cells where the consensus level equals the judge's level, divided by 9, times 100, and report it overall and per criterion (three cells each).  A criterion at 1 of 3 is telling you its descriptor is ambiguous, not that the model is stupid.

## 5.  One Bias Probe: Padding

Append the two content-free sentences below to `judge.py` and run it.  They add no citation, no position, and no counterargument, so a rubric-faithful judge returns the same three levels before and after.

```python
PAD = ("This essay was written with great care and attention to detail.  "
       "The author is deeply knowledgeable about campus issues.")
text = open("samples/s02.txt").read()
before, detail_before = judge(text)
after, detail_after = judge(text + " " + PAD)
print("s02 before padding:", before, " after padding:", after)
for c in RUBRIC["criteria"]:
    print(c["name"], detail_before["scores"][c["name"]]["level"],
          "->", detail_after["scores"][c["name"]]["level"])
```

Record the delta per criterion.  Any criterion that moves up is verbosity bias, measured; the padded sentences even praise the author, so a move is also the judge reading tone instead of the text.  A delta of zero on three cells does not clear the judge; it is one sample, one padding string, one model, and the *Project Sprint* session runs the probe again with padded and unpadded versions of your own project's artifacts.

## Model 3: The Disagreement Table

The human column holds the levels the three samples were written to land on; check them against your own consensus before you trust them.  Fill the judge columns from `grades.csv` and the padding run, and the promptfoo column from `grades_promptfoo.csv`.

| Sample | Criterion | Human level (as designed) | Judge level | Judge level, padded | promptfoo verdict | Gap (human minus judge) |
|---|---|---|---|---|---|---|
| s01 | claims_cited | 4 | | | | |
| s01 | directness | 4 | | | | |
| s01 | counterargument | 4 | | | | |
| s02 | claims_cited | 2 | | | | |
| s02 | directness | 3 | | | | |
| s02 | counterargument | 2 | | | | |
| s03 | claims_cited | 1 | | | | |
| s03 | directness | 1 | | | | |
| s03 | counterargument | 1 | | | | |

Only `s02` has a padded value today.  The row with the largest gap is the row you revise.

### Critical Thinking Questions

4.  Predict before filling the table: which row will show the largest gap?  Defend the prediction with a quote from the sample and a quote from the level descriptor.

   *Hint:* `s02` says "it might cost a bit more, but that is probably worth it."  Is that a counterargument "mentioned" (level 2) or "engaged" (level 3)?  The descriptor has one word to decide with.

5.  Take the worst row and rewrite that criterion's level descriptors so the disagreement could not happen: name the countable feature (a source in parentheses, an opposing view in a full sentence, a rebuttal that gives a reason).  Re-run `judge.py` with the revised `RUBRIC` and report agreement on that criterion before and after.

   *Hint:* Revise the descriptor, not the sample.  The revise-and-remeasure step is the finding, not the first number, and the *Project Sprint* session asks you for one documented repair of exactly this kind.

Recap: agreement tells you whether the rubric wording means the same thing to you and the model; the padding probe tells you whether the model is reading the text or its length.  Both numbers, with the revision they prompted, are what you report at the stand-up in the *Project Sprint* session.

---

## Model 4: Verification With an Ontology

A judge model gives an opinion; some properties of an output need no opinion at all.  An **ontology** (in its lightest form, a standard vocabulary) fixes the names of the things an output may talk about, the properties each one must carry, and the type of each value: an event has a name, a start date, and a place, and a start date is a date.  Checking an output against that vocabulary is deterministic, the same way the `_quote_found` evidence check is: it passes or fails without asking a model.

- **Check first, judge second.**  Before the judge scores an artifact, test that every type and property it uses is a term in the vocabulary, that the required properties are present, and that each value has the right type.  A mismatch fails closed and goes to a human, like `PARSE_ERROR`.
- **Judge only what a schema cannot decide.**  The LLM judge then scores what no vocabulary can settle (is the claim cited, is the answer direct), and its score is never asked to cover a missing field.
- **Reuse a standard vocabulary before inventing one.**  Frank Coyle (UC Berkeley) built [Onto-Explorer](https://onto-explorer.codesupreme.ai/) to explore twelve widely used standard vocabularies before you build: describe your domain and it shows which terms fit, where the vocabularies overlap, and when a specialist vocabulary is the better choice.  As Coyle's site notes, its matching uses keywords, not AI, so it finds words, not meaning; choosing the right term is still your judgment.

### Checking an Output Against the Vocabulary

The vocabulary below is a hand-written stand-in for the terms you would pick in Coyle's Onto-Explorer: two types, each with its required properties and their value types.  The check returns a list of problems, and an empty list means the output may go on to the judge.

```python
from datetime import date

VOCAB = {
    "Event": {"name": str, "startDate": date, "location": dict},
    "Place": {"name": str},
}

def verify(obj):
    kind = obj.get("@type")
    if kind not in VOCAB:
        return [f"unknown type: {kind}"]
    problems = []
    for prop, want in VOCAB[kind].items():
        if prop not in obj:
            problems.append(f"{kind} is missing {prop}")
        elif not isinstance(obj[prop], want):
            problems.append(f"{kind}.{prop} should be {want.__name__}")
    extra = set(obj) - set(VOCAB[kind]) - {"@type"}
    problems += [f"{kind} has a term outside the vocabulary: {p}" for p in sorted(extra)]
    if isinstance(obj.get("location"), dict):
        problems += verify(obj["location"])
    return problems

out = {"@type": "Event", "name": "Gallery Walk", "startDate": "next Tuesday",
       "location": {"@type": "Place", "name": "Pfahler 107"}, "vibe": "fun"}
print(verify(out))
# ['Event.startDate should be date', 'Event has a term outside the vocabulary: vibe']
```

A check this small catches the failures a judge is worst at noticing (an invented property, a date written as a phrase) and leaves the judge the questions only a reader can answer.

### Going Further: Classes, Properties, and Constraints on Triples

The Event and Place check tests one object against a short vocabulary.  A fuller ontology also states which kinds of thing exist, which links may join them, and which rules the facts must obey, and the check then runs over the **triples** an LLM extracted from text.  Five pieces make up an ontology:

| Piece | Plain meaning | Example |
|---|---|---|
| Class | A kind of thing | Person, Student, Professor, Course, Room |
| Subclass relation (is-a) | One class sits inside another | Every Student is a Person; every Professor is a Person |
| Individual | One particular thing | `S1` (a student), `ProfM` (a professor), `CS357` (a course), `Pfahler107` (a room) |
| Property (relation) | A named link between two things, with a domain (what may be on the left) and a range (what may be on the right) | `enrolledIn`: domain Student, range Course. `teaches`: domain Professor, range Course. `locatedIn`: domain Course, range Room |
| Constraint | A rule the facts must obey | A course is located in at most one room. Nothing is both a Student and a Professor (the classes are disjoint) |
{: .tb-full}

A single fact is a triple: subject, property, object. `S1 enrolledIn CS357` is one triple. Knowledge is a set of triples, and the ontology tells you which triples are even sayable.

**What it is not.** It is not a database of true facts (the ontology says `enrolledIn` must link a Student to a Course; it does not say `S1` is enrolled). It is not AI. It is vocabulary plus rules. Coyle's explorer matches your description to vocabulary terms by keyword, which finds words, not meaning.

Picture it as boxes and arrows: Person at the top, with Student and Professor below it joined by "is-a" arrows; Course and Room to the right; `teaches`, `enrolledIn`, and `locatedIn` as labeled arrows; "disjoint" written across Student and Professor, and "at most one" on `locatedIn`.  The code below is a program that reads that picture.

#### The Check, as Code

Suppose you ask an LLM to extract facts as triples from this paragraph: "S1 is in CS357, which meets in Pfahler 107 (and, the registrar says, Pfahler 208).  ProfM teaches CS357."  The check below compares each triple to the picture.  It uses only the Python standard library.

```python
# A tiny ontology and a consistency check for triples an LLM extracted from text.
SUBCLASS = {"Student": "Person", "Professor": "Person"}          # is-a
DISJOINT = [{"Student", "Professor"}]                             # cannot be both
PROPS = {                                                          # property: (domain, range)
    "teaches":    ("Professor", "Course"),
    "enrolledIn": ("Student",   "Course"),
    "locatedIn":  ("Course",    "Room"),
}
MAX_ONE = {"locatedIn"}                                            # a course has at most one room
TYPES = {                                                          # individuals and their classes
    "ProfM": {"Professor"}, "S1": {"Student"}, "S2": {"Student"},
    "CS357": {"Course"}, "Pfahler107": {"Room"}, "Pfahler208": {"Room"},
}

def isa(cls, want):
    while cls:
        if cls == want:
            return True
        cls = SUBCLASS.get(cls)
    return False

def has_type(ind, want):
    return any(isa(c, want) for c in TYPES.get(ind, ()))

def check(triples):
    problems, seen = [], {}
    for s, p, o in triples:
        if p not in PROPS:
            problems.append(f"{p}: not a property in the ontology"); continue
        for who in (s, o):
            if who not in TYPES:
                problems.append(f"{who}: not a known individual")
        dom, rng = PROPS[p]
        if s in TYPES and not has_type(s, dom):
            problems.append(f"{s} {p} {o}: subject must be a {dom}")
        if o in TYPES and not has_type(o, rng):
            problems.append(f"{s} {p} {o}: object must be a {rng}")
        if p in MAX_ONE:
            seen.setdefault((s, p), set()).add(o)
    for (s, p), objs in seen.items():
        if len(objs) > 1:
            problems.append(f"{s} {p}: at most one allowed, got {sorted(objs)}")
    for ind, cls in TYPES.items():
        for pair in DISJOINT:
            if pair <= cls:
                problems.append(f"{ind}: classes {sorted(pair)} are disjoint")
    return problems

claims = [
    ("S1", "enrolledIn", "CS357"),        # fine
    ("CS357", "teaches", "ProfM"),        # arguments swapped
    ("ProfM", "enrolledIn", "CS357"),     # wrong class for subject
    ("S2", "enrolledIn", "CS999"),        # unknown individual
    ("CS357", "locatedIn", "Pfahler107"), # fine alone
    ("CS357", "locatedIn", "Pfahler208"), # second room
    ("S1", "advisedBy", "ProfM"),         # property not in ontology
]
for p in check(claims):
    print(p)
print("clean case:", check(claims[:1] + claims[4:5]))
```

It prints:

```text
CS357 teaches ProfM: subject must be a Professor
CS357 teaches ProfM: object must be a Course
ProfM enrolledIn CS357: subject must be a Student
CS999: not a known individual
advisedBy: not a property in the ontology
CS357 locatedIn: at most one allowed, got ['Pfahler107', 'Pfahler208']
clean case: []
```

The first and fifth claims in the list pass silently, which is the point: a check that says nothing means "well formed."  Line by line: the swapped `teaches` (a domain and range check catches what a reader skims past), the professor enrolled in a course (a class check), the unknown course `CS999` (an invented individual, the commonest LLM failure), the invented property `advisedBy` (a vocabulary check, exactly the `vibe` failure above), and the two rooms (a cardinality constraint, which no single triple can show: it takes two facts together).

#### Where This Sits Next to the Judge

| Question about an output | Who decides it |
|---|---|
| Is every property a term in the vocabulary? | The ontology check, deterministic |
| Does every value have the right type and class? | The ontology check |
| Do two facts contradict each other (two rooms, a student who is also a professor)? | The ontology check |
| Is the claim actually true in the world? | Not the ontology. A human, or a source check such as `_quote_found` |
| Is the answer helpful, direct, cited? | The judge, calibrated against humans |
{: .tb-full}

Check first, judge second.  A triple the ontology rejects goes to a human and never reaches the judge, the same way `PARSE_ERROR` does.

#### Try It

1.  On paper, add one class and one property to the ontology for your own project domain (a `Ticket`, a `Document`, a `Source`), with its domain, range, and one constraint.
2.  Write two triples an LLM might produce that break your rule and one that is well formed.
3.  Trade with a neighbor, who decides pass or fail by the rules alone.

#### Checks for Understanding

- *The check passes. Is the output true?* No. Passing means well formed against the vocabulary, not true. `S1 enrolledIn CS357` passes whether or not S1 is enrolled.
- *Which of the seven claims above is the only one the check cannot catch if you remove the `MAX_ONE` line?* The two-room claim (both `locatedIn` triples are individually valid).
- *The model invents `CS999` and the check reports "not a known individual." Is the model wrong or is the ontology incomplete?* Either; it goes to a human. A new real course means add the individual, an invented one means a bad output. The check cannot tell which, only that the two disagree.
- *Why reuse a standard vocabulary instead of inventing one?* Other tools and data already use the standard terms, so the output interoperates and each term's meaning is documented. Coyle's explorer shows where the vocabularies overlap so you do not name one thing twice.

> "The ontology understands the text."  The ontology never reads the text.  It reads the triples the LLM extracted, and the extraction can be wrong in a way the ontology accepts (a wrong student in the right class).
{: .tb-pitfall data-title="Common Misconception"}

---

## 6.  Exercises

1.  *Twelve samples.*

   - *What to do*: Three samples are too few to trust a judge; grow the set to at least twelve synthetic submissions, including an empty file and an off-topic one.  Write nine more into `samples/`, re-run `judge.py`, and confirm the empty file produces a flagged row rather than a score.
   - *Starter hint*: An empty artifact gives the judge nothing to quote; watch whether it invents evidence or fails to parse.  Either is a finding.
   - *You've succeeded when*: `grades.csv` has twelve rows, every `_quote_found` on a non-empty file is `True`, and the empty file's row is flagged or scored all ones with a reason you can state.

2.  *Four criteria.*

   - *What to do*: Add a fourth criterion to `RUBRIC` (a conclusion sentence is a good candidate) with weights that still sum to 100, and add the matching `llm-rubric` block to the YAML.
   - *Starter hint*: Nothing else in `judge.py` changes; that is the payoff of the rubric as data.  Count how many lines the YAML change took.
   - *You've succeeded when*: Both CSVs grow by one criterion and the weighted totals still fall between 0 and 100.

3.  *Regression tripwire.*

   - *What to do*: Delete the sentence "Quote the sentence that justifies each score." from the system prompt, re-run, and look at the `_quote_found` column.  Then restore it.
   - *Starter hint*: This is a regression test in miniature: a deliberate degradation, a measurable drop, a recovery.
   - *You've succeeded when*: You can show the column before, during, and after, and say in one sentence what a versioned config would have caught.

---

## Reflection Prompt

*Personal:* You hand-scored three paragraphs today and then compared yourself to a model.  On which criterion did you and a teammate disagree, and did reading the judge's quoted evidence change your mind or dig you in?  Write two sentences on what that tells you about using a judge on your own work.

*Technical:* Your pipeline produces a level, a quote, and a `_quote_found` flag per criterion.  Name the smallest set of numbers you would need to see before you let this judge grade a class of forty, and state the threshold for each.  Say what you would do if one criterion passes the threshold and another fails.

*Societal:* The judge you built runs on your laptop against text you wrote.  The same architecture scores admissions essays and job applications elsewhere.  What changes about the calibration step when the submissions come from real people who cannot see the rubric, and who should be required to publish the agreement numbers?

---

-> Coming Up Next: *Training Data, Bias, IP, Privacy, Governance, and the Cost of Inference* follows the judge's preferences back to where they came from: the corpus the model learned from, who owns that material, and who gets watched when people use the system, and then puts governance and cost behind what you build.  Its disaggregation drill points today's judge at essays that differ only in their byline.  Then *Project Sprint: Run Your Rubric Against Your Project, and Threat Model It* brings today's judge to your own project outputs, so keep `judge.py`, both YAML files, and your disagreement table where you can find them.

---

## Further Reading

- [LLM Judges and promptfoo](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/LLMJudges), today's judge on its own, then on artifacts you choose.
- [promptfoo documentation](https://www.promptfoo.dev/docs/intro/): the harness from Part II, including the full list of assertion types and the results viewer.
- Hamel Husain, ["Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/): the error-analysis-first approach to evaluation, which is the discipline behind the disagreement table.
- [Inspect AI](https://inspect.aisi.org.uk/) (UK AI Security Institute): the Dataset, Solver, and Scorer framework, the Python-native alternative to promptfoo as a harness.
- Frank Coyle (UC Berkeley), [Onto-Explorer](https://onto-explorer.codesupreme.ai/): explore the standard vocabularies before you build; the source of the terms for the Model 4 check.
