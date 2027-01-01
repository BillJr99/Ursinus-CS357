---
layout: textbook
permalink: /Tutorials/TestingAgents
redirect_from:
  - /Tutorials/ShipIt
  - /Tutorials/AISDLC
title: 'CS357: Foundations of Artificial Intelligence - Testing, SDLC, and Shipping Agents'
info:
  coursenum: CS357
  purpose: "To verify AI-assisted software across the five SDLC stages, build property-based eval harnesses that catch prompt regressions, and ship a publicly verifiable artifact through CI."
  eyebrow: "Tutorial"
tags:
- testing
- evaluation
- ci
- agents
- software-engineering
---

## About This Tutorial

AI tools are fast and confident even when wrong.  Because you are responsible for what you ship, engineering with agents rests on three habits: knowing what a human must verify at every stage of the software lifecycle, testing non-deterministic outputs with deterministic property checks and regression harnesses, and gating every public release behind automated Continuous Integration (CI) and a stranger check.
{: .tb-lede}

---

## Part I: AI in the Software Development Lifecycle

| Stage | Where AI helps | What you still review and verify |
|---|---|---|
| **Requirements** | Draft user stories, list stakeholder questions, spot missing cases | Whether stories match real stakeholders and what the AI invented |
| **Design** | Suggest architectures, compare options, draft diagrams | Whether the design fits your constraints and what trade-offs it hides |
| **Implementation** | Write a first draft, explain unfamiliar code, suggest refactors | Whether the code meets requirements, runs cleanly, and is safe |
| **Testing** | Suggest test cases, write scaffolding, propose edge cases | Whether tests check the right property and can actually fail |
| **Maintenance** | Explain old code, draft docs, summarize bug reports | Whether the explanation is true and a fix breaks nothing else |
{: .tb-full}

### Write the Check Before Accepting Code

Suppose the requirement is "report whether a year is a leap year."  Write the checks from the requirement first, including calendar edge cases (`1900` is not a leap year; `2000` is), then test the AI's draft:

```python
def is_leap_year(year):
    return year % 4 == 0

def is_leap_year_fixed(year):
    return year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)

def check(fn):
    cases = {2024: True, 2023: False, 1900: False, 2000: True}
    return [year for year, want in cases.items() if fn(year) != want]

print("first draft fails on:", check(is_leap_year))
print("fixed version fails on:", check(is_leap_year_fixed))
```

You should see `first draft fails on: [1900]` and `fixed version fails on: []`.

**Five habits that keep you safe:** (1) write the check before accepting code, (2) keep changes small enough to read in a minute, (3) never paste secrets or private data into an external tool, (4) note in your commit or README where AI helped, and (5) review AI output like a teammate's pull request.

---

## Part II: Testing Agents and Prompt Regressions

Exact-string assertions break on language models because valid replies vary in wording.  Combine four layers:

- **Deterministic unit tests:** Test tools, parsers, schemas, and permission gates in plain code without calling a model.
- **Property checks:** Pure Python functions `output -> bool` (citations present, on-topic keywords, length cap, valid JSON, no leaked secrets).
- **Behavioral golden sets:** Fixed inputs covering happy paths, edge cases, unanswerable queries (abstention), and adversarial inputs.
- **Prompt regression runs:** Version prompts (`system_prompt_v1.txt`, `system_prompt_v2.txt`), run the same golden set against both, and compare timestamped results side by side before keeping a change.

### Property Checks

<!-- run: id=cs357-tut-testingagents-1 viz=show -->
```python
import re

def has_citation(output: str) -> bool:
    """The response must include at least one citation or source reference."""
    return bool(re.search(r'\[\d+\]|\(.*\d{4}\)', output))

def is_on_topic(output: str, keywords: list) -> bool:
    """The response must mention at least one course-relevant keyword."""
    output_lower = output.lower()
    return any(kw.lower() in output_lower for kw in keywords)

sample = "See the syllabus (2026) for midterm dates [1]."
results = {"has_citation": has_citation(sample), "is_on_topic": is_on_topic(sample, ["syllabus", "midterm"])}
print(results, "pass_rate:", sum(results.values()) / len(results))
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-testingagents-1) <!-- code-viz link -->

### Minimal Eval Harness

Load test cases from `test_cases.json` (`[{"id": "tc01", "input": "...", "expected_properties": ["has_date", "is_on_topic"]}]`), run your agent, score each property, and write a timestamped JSON file so you can diff runs across prompt versions:

<!-- run: id=cs357-tut-testingagents-2 viz=show -->
```python
import json, datetime

# Load test cases, run each through run_agent(), and save timestamped results.
with open("test_cases.json") as f:
    cases = json.load(f)

results = []
for case in cases:
    output = run_agent(case["input"])
    case_result = {"id": case["id"], "passed": []}
    for prop_name in case["expected_properties"]:
        passed = PROPERTY_FUNCTIONS[prop_name](output)
        case_result["passed"].append({"property": prop_name, "passed": passed})
    results.append(case_result)

timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
with open(f"eval_results_{timestamp}.json", "w") as f:
    json.dump(results, f, indent=2)
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-testingagents-2) <!-- code-viz link -->

<!-- run: id=cs357-tut-testingagents-practice-viz viz=env -->
```python
reply = {"answer": "Read the syllabus.", "source": "syllabus"}
contract = ("answer", "source")
for field in contract:
    print(field, "passes:", bool(reply.get(field)))
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-testingagents-practice-viz) <!-- code-viz link -->

---

## Part III: ShipIt (Specify, Verify, CI, Publish)

Shipping a Final Project artifact (code or static/no-code) follows four stages:

1. **Specify before building:** Write failing tests (Track A) or a concrete acceptance checklist (Track B) before generating code, and include at least one **deliberate misuse case** (empty input, oversized input, wrong file type, or rate-limit probe).
2. **Build and verify:** Run your checks locally; for Track B, run a **stranger test** and log where a classmate got confused and what you fixed.
3. **Continuous Integration (CI):** Run your real checks automatically on every push in GitHub Actions (mock external network calls so tests stay deterministic).  Keep evidence of one red run and one green run, and gate publication behind a deliberate human action (a release tag or merge).  A minimal workflow in `.github/workflows/ci.yml`:

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: python -m pytest tests/ -v
```

4. **Publish and verify with a stranger:**
   - Choose a public registry or host (a private repo cannot satisfy stranger verification), run its pre-publication audit, and publish yourself:
     - **npm (Track A CLI):** `npm publish --access public` (audit package contents with `npm pack --dry-run` first).
     - **GHCR / Docker Hub (Track A container):** `docker image inspect <image>` to audit layers for credentials, then `docker push` and set package visibility to public.
     - **Cloudflare Pages or Workers (Track A/B):** review the deploy directory listing to confirm no `.env` files or keys are staged, then `wrangler pages deploy` or `wrangler deploy`.
   - Start at semantic version `0.1.0` and ship at least one patch (`0.1.1`) with pinned dependency versions, a license, and a 30-second README (*what it is, how to install, how to use*).
   - Record a **classmate's stranger confirmation** (name or GitHub username + exact words describing what they ran from the README alone).
   - Include an honest **AI contribution statement** (what the agent wrote, what you wrote/changed, what you verified).
   - Pin the repo on your GitHub profile with a **200-word project story** (problem, what *you* built, evidence) and a drafted 150-250 word LinkedIn-style post (submitting the draft is required; publishing it is always optional and never graded).  Reuse that story as your opening at [Demo Day]({{ site.baseurl }}/Tutorials/DemoDay).

<!-- run: id=cs357-tut-shipit-practice-viz viz=env -->
```python
checks = {"build": True, "tests": True, "install instructions": False}
print("Release ready:", all(checks.values()))
print("Still needed:", [name for name, passed in checks.items() if not passed])
```
[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-shipit-practice-viz) <!-- code-viz link -->

---

## Exercises

1. **Prompt regression test.**  Save `system_prompt_v1.txt` and make one deliberate edit in `system_prompt_v2.txt`.  Run both through your eval harness.  *You've succeeded when* you report a side-by-side table of cases that improved or regressed and name one blind spot in your test suite.
2. **Pre-publish dry run.**  Add one CI check (tests, link check, or HTML validation) to your project repo and verify one red run and one green run.  *You've succeeded when* a classmate can install or open your artifact from the README alone.

## Reflection

- **Personal:** Where did an agent's output most need your review, and what bug would have shipped without your check?
- **Technical:** What makes a test suite deterministic when the system under test calls a stochastic model?
- **Societal:** Publication is effectively irreversible.  What evidence must exist before you feel entitled to run the publish command?

## Further Reading

- Ribeiro et al. "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList."  *ACL* (2020).
- Guo et al. "Evaluating Large Language Models: A Comprehensive Survey." arXiv:2310.19736 (2023).
- Shankar et al. "Who Validates the Validators?  Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences."  *UIST* (2024).
- OpenAI. "Evals: A Framework for Evaluating LLMs and LLM Systems."  (2023, github.com/openai/evals).
- Brundage et al. "Toward Trustworthy AI Development: Mechanisms for Supporting Human Oversight." arXiv:2004.07213 (2020).
