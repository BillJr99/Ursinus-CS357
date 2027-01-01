<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-rubricworkshop.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Judge Pipeline Workshop: Build and Audit a Judge

Today you build an LLM judge twice: once in Python (`grades.csv`) and once as a no-code promptfoo YAML config (`grades_promptfoo.csv`): then audit it against your hand scores and a padding bias probe.  Keep everything you build: the [Multi-Agent Patterns lab](https://www.billmongan.com/Ursinus-CS357/Assignments/MultiAgentDebate) can use this judge as its Part A critic, and *Project Sprint* points it at your final project.

**Learning Goals:**
- Encode a rubric as JSON data so one object drives the prompt, weighted score, and CSV columns.
- Build a batch judge loop that fails closed (`PARSE_ERROR`) and verifies quoted evidence (`_quote_found`).
- Express the same rubric as promptfoo `llm-rubric` assertions and compare both routes.
- Measure human-judge agreement and verbosity bias, then revise an ambiguous descriptor and re-measure.

---

## Directions and Group Roles

Work in your POGIL team (**Manager**, **Recorder**, **Presenter**, **Reflector**), rotating who types at each Part.  The **Recorder** posts team answers; the **Presenter** reports your agreement percentage and padding delta.

## Key Concepts

| Term | Plain-English Definition | Where Today |
|---|---|---|
| **Judge / Rubric as data** | JSON rubric driving prompt, scoring math, and CSV headers | `RUBRIC` and `judge()` (Part I) |
| **Fail closed** | Flag unparseable judge replies (`PARSE_ERROR`) for a human instead of guessing | Batch loop (Part I) |
| **Evidence check** | Mechanical check that the quoted sentence appears verbatim in the artifact | `_quote_found` column |
| **promptfoo `llm-rubric`** | YAML harness running judge assertions (`PASS`/`FAIL`) without Python | Part II |
| **Percent agreement / Verbosity bias** | Share of cells matching human scores; higher score from content-free padding | Part III |

### Before You Start

Verify Ollama (`llama3.2` pulled; use `host.docker.internal:11434` inside the course container), Python `requests`, and `npx promptfoo`:

```bash
curl http://localhost:11434/api/tags
python3 -c "import requests; print('requests ok')"
npx promptfoo@latest --version
```

Create `samples/` with three submissions designed for different rubric levels:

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

## Today's Plan

1. Hand-score `s01`–`s03` before any model runs, then build `judge.py` and read `grades.csv` (Part I)
2. Express the same rubric in promptfoo YAML and compare both CSVs (Part II)
3. Measure agreement, run the padding probe, fill the Disagreement Table, and revise one descriptor (Part III)
4. Report out.  Model 4 (Ontology Verification), Exercises, and Reflection are self-paced.

---

# Part I: The Pipeline in One Pass

## 1.  Hand-Score First

Before running any model, each teammate scores `s01`, `s02`, and `s03` (levels 1–4 on each criterion in `RUBRIC` below) without discussing, so the model cannot anchor your scores.

## Model 1: The Rubric as a JSON Schema

`RUBRIC` holds three criteria (weights summing to 100) and four observable level descriptions.  Weighted total: $\text{total} = \sum_{c} w_c \cdot \ell_c / 4$.  Because the rubric is data, editing `RUBRIC` updates the prompt, arithmetic, and CSV columns together.

### Critical Thinking Questions

1.  Predict which `claims_cited` level the judge will award each sample, and name which sample/criterion you expect it to get *wrong*.

   *Hint:* `s02` says "some students have said" without naming a source.  Is that "some claims cite evidence" (level 2) or "no claims cite evidence" (level 1)?  The descriptor does not say what counts as evidence, and that gap is where you and the judge will diverge.

2.  Which column in the batch loop checks the quoted sentence, and what does `False` there tell you that a low score does not?

   *Hint:* A low score says the essay is weak.  A quote that does not appear in the essay says the *judge* is unreliable on that row, whatever the score.

## Code Cell: `judge.py`

> **Runs on your machine, not here.**  Save as `judge.py` beside `samples/` and run `python3 judge.py`.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-rubricworkshop-2) <!-- code-viz link -->

Append the batch loop to `judge.py` and re-run to write `grades.csv`:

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

## 2.  Read `grades.csv`

Inspect `grades.csv` (`column -s, -t grades.csv`) and verify: (1) no `PARSE_ERROR` flags, (2) every `_quote_found` is `True`, and (3) totals rank `s01 > s02 > s03`.

---

# Part II: The Same Pipeline Without Code

## 3.  Wire promptfoo to Ollama

Save a one-test smoke check as `promptfooconfig.yaml` and run it:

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

```bash
npx promptfoo@latest eval
npx promptfoo@latest view   # opens the results viewer in your browser
```

Expected: 1 test, 1 pass.  If promptfoo cannot reach Ollama, confirm `ollama serve` is running and `curl http://localhost:11434/api/tags` responds; set `OLLAMA_BASE_URL` if Ollama runs elsewhere.

## Model 2: The Rubric as promptfoo Assertions

Build `dataset.csv` from `samples/`, create `prompt.txt`, and save `promptfooconfig-rubric.yaml`:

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

<!-- run: id=cs357-liascript-rubricworkshop-1 viz=cast -->
```bash
python3 -c "print('{' * 2 + 'answer' + '}' * 2)" > prompt.txt
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-rubricworkshop-1) <!-- code-viz link -->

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

Each `llm-rubric` collapses levels 3–4 to `PASS` and 1–2 to `FAIL`.  Run it:

```bash
npx promptfoo@latest eval -c promptfooconfig-rubric.yaml --output grades_promptfoo.csv
npx promptfoo@latest view
```

Expected: 3 rows x 3 assertions = 9 verdicts.

### Critical Thinking Questions

3.  Predict which of the 9 verdicts will be `PASS` from `grades.csv` (level 3 or 4 = PASS), then run and count disagreements between the two routes.

   *Hint:* The same model read the same text under two different prompts.  Disagreement between the routes is not a bug in either one; it measures how much the *wording* of the rubric line moves the judge.

---

# Part III: Make It Trustworthy

## 4.  Agreement With Your Hand Scores

Reconcile your Section 1 hand scores into one team consensus per cell (keep individual marks; human disagreement is a finding).  Compute percent agreement = (matching cells / 9) x 100 overall and per criterion.

## 5.  One Bias Probe: Padding

Append two content-free praise sentences to `judge.py` and measure the delta on `s02`:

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

Any upward shift measures verbosity/tone bias.

## Model 3: The Disagreement Table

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

### Critical Thinking Questions

4.  Predict which row will show the largest gap, citing both the sample and the descriptor.

   *Hint:* `s02` says "it might cost a bit more, but that is probably worth it."  Is that a counterargument "mentioned" (level 2) or "engaged" (level 3)?  The descriptor has one word to decide with.

5.  Rewrite the worst criterion's level descriptors around countable features (named source in parentheses, opposing view in a full sentence, rebuttal with a reason), re-run `judge.py`, and report agreement before and after.

   *Hint:* Revise the descriptor, not the sample.  The revise-and-remeasure step is the finding, not the first number, and the *Project Sprint* session asks you for one documented repair of exactly this kind.

---

> **In-class stopping point.**  Model 4 (Ontology Verification), Exercises, and Reflection below are self-paced.

---

# Model 4: Verification With an Ontology (Self-Paced)

**Check first, judge second.**  An **ontology** fixes allowed classes, properties, types, and constraints so deterministic code catches invented fields or impossible facts before an LLM judge ever runs.  Explore standard vocabularies with Frank Coyle's [Onto-Explorer](https://onto-explorer.codesupreme.ai/) before inventing your own.

### Checking an Output Against a Vocabulary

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

### Classes, Properties, and Constraints on Triples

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

Output:
```text
CS357 teaches ProfM: subject must be a Professor
CS357 teaches ProfM: object must be a Course
ProfM enrolledIn CS357: subject must be a Student
CS999: not a known individual
advisedBy: not a property in the ontology
CS357 locatedIn: at most one allowed, got ['Pfahler107', 'Pfahler208']
clean case: []
```

Passing means *well-formed against the vocabulary*, not *true in the world* (an ontology never reads the source text; source checks like `_quote_found` and calibrated judges still run after it).

---

## 6.  Exercises (Self-Paced)

1. **Twelve samples.**  Grow `samples/` to 12 submissions including an empty file and an off-topic essay; re-run `judge.py` and verify the empty file is flagged or scored all 1s without invented quotes.
   *You've succeeded when:* `grades.csv` has 12 rows, every non-empty `_quote_found` is `True`, and the empty file is handled cleanly.
2. **Regression tripwire.**  Remove `"Quote the sentence that justifies each score."` from `judge.py`, re-run, observe `_quote_found` drop, and restore it.
   *You've succeeded when:* you show `_quote_found` before, during, and after, and state what a versioned config catches.

## Reflection Prompt

- **Personal:** On which criterion did you and a teammate disagree, and did the judge's quoted evidence change your mind?
- **Technical:** What minimum metrics and thresholds would you require before letting this judge grade a class of 40?
- **Societal:** What changes about calibration when a judge scores real admissions essays or job applications whose authors cannot see the rubric?

-> Coming Up Next: *Training Data, Bias, and Explainability* points today's judge at essays differing only by byline; *Project Sprint* points it at your own project outputs, so keep `judge.py`, both YAML files, and your Disagreement Table.

## Further Reading

- [LLM Judges and promptfoo](https://www.billmongan.com/Ursinus-CS357/Tutorials/LLMJudges), today's judge on its own, then on artifacts you choose.
- [promptfoo documentation](https://www.promptfoo.dev/docs/intro/): the harness from Part II, including the full list of assertion types and the results viewer.
- Hamel Husain, ["Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/): the error-analysis-first approach to evaluation, which is the discipline behind the disagreement table.
- [Inspect AI](https://inspect.aisi.org.uk/) (UK AI Security Institute): the Dataset, Solver, and Scorer framework, the Python-native alternative to promptfoo as a harness.
- Frank Coyle (UC Berkeley), [Onto-Explorer](https://onto-explorer.codesupreme.ai/): explore the standard vocabularies before you build; the source of the terms for the Model 4 check.
