<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-biasdata.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Training Data, Bias, IP, Privacy, Governance, and the Cost of Inference

Every model begins with data, and so does Unit 4.  *Critique, Consensus, and the LLM Judge* and the Judge Pipeline Workshop closed our study of how agents behave.  These two meetings turn to what they learn from, who owns that material, who gets watched when people use it, and what you commit to, in writing, when you deploy one.  You watched *Coded Bias* before class: Joy Buolamwini found that facial analysis systems failed on the darkest-skinned women at rates more than ten times their rates on the lightest-skinned men.  We connect that discovery to mechanics you already know, then map intellectual property and privacy *as engineers*, turn values into governance clauses a stranger could check, and end with what inference costs in energy, water, dollars, and tokens.

**Learning Goals:**
- Trace how bias enters a pipeline, and measure it with a disaggregated probe.
- Separate the three intellectual-property questions, and audit where a prompt's data goes.
- Write a governance clause that passes the third-party test.
- Turn measured tokens into energy, carbon, and cost, with every assumption named.

---

## Directions and Group Roles

Work in your POGIL team with rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  The Reflector also notices when the team agrees too quickly and voices the strongest unraised view.  Nothing today is legal advice.

---

## Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Training distribution** | The full set of text or images a model was trained on, including its gaps and skews. |
| **Bias (in AI)** | A systematic difference in performance or outputs across groups, from data, labeling, or deployment. |
| **Disaggregation** | Reporting a metric separately for each subgroup instead of only the overall average. |
| **Labeling bias** | Skew introduced when humans assign labels, such as rating the same text differently by dialect. |
| **Datasheet** | A standard document recording who collected a dataset, what it holds, who is missing, and its limits. |
| **Copyright / Fair use** | The creator's exclusive right, and the four-factor US doctrine that permits limited unpermitted use. |
| **FERPA** | The US law restricting access to student education records such as grades and advising notes. |
| **Data minimization** | Collecting and keeping only the data a specific task needs. |
| **Memorization** | A model reproducing verbatim text from its training data, the cleanest infringement risk. |
| **Local inference** | Running a model on your own hardware, so no input travels to a third-party server. |
| **Governance** | The written rules, owners, and processes that decide what a system may do and how failures are fixed. |
| **Third-party test** | Could an outside party determine from evidence whether a clause was followed?  If not, it is decoration. |
| **Inference carbon cost** | The emissions from running a trained model; because inference recurs, the total often exceeds training. |

---

## Today's Plan (Two Meetings)

1.  **Meeting 1:** Parts I to III, bias mechanism, pronoun probe, mitigations.  **Stop after Part III.**
2.  **Meeting 2:** Parts IV to VII, IP, privacy, governance, cost.

Part VIII and the extension are self-paced.  Start the Part II probe, then read Part III while it runs.

---

# Meeting 1: Training Data, Bias, and Explainability

## Part I: Mechanism

Bias enters at several stages.  Replace "this model is biased" with "bias entered at this stage, for this reason," which is something you can fix.

## Model 1: Bias Is a Property of the Pipeline

A model trained on a century of newspapers learns which occupations were prestigious and whose voices were quoted.  Models reproduce their corpus's skew, and *consensus* amplifies it.  *Coded Bias*: face benchmarks were mostly light-skinned and male, so error rates stayed hidden until disaggregated.

Bias enters at **collection**, **labeling**, **objective** (usually fluency, not fairness) and **deployment**.  Buolamwini's system failed to see her face until she wore a white mask.

Pronoun pairs in the corpus teach *nurse* -> *she*, *engineer* -> *he*.  An agent built on them shifts language across thousands of messages, none individually damning.  Measurement requires disaggregation: a 95 percent average can hide 99 and 70 percent groups.

$$
\text{report } \text{acc}_g = \frac{1}{|G_g|} \sum_{i \in G_g} \mathbb{1}[\hat{y}_i = y_i] \ \text{ for each group } g, \text{ never only the mean.}
$$

Never trust an average you have not disaggregated.  Three *Coded Bias* scenes:

| Scene | Who was harmed | Bias entry point |
|---|---|---|
| **White-mask discovery** | Dark-skinned women, most severely | **Collection:** the benchmark datasets were overwhelmingly light-skinned and male. |
| **Brooklyn apartment complex** | Tenants, without their consent | **Deployment:** the system was used on people absent from the decisions about its use. |
| **UK police van trials** | Pedestrians misidentified as suspects | **Labeling:** criminal databases reflect historical over-policing. |

### Critical Thinking Questions

1.  For each scene, name a second bias entry point using the four stages, and justify it in one sentence.

   *Hint:* Each scene has more than one entry point.
2.  The apartment tenants were not the system's *customers*; the landlord was.  They were its *subjects*.  Define both terms for an AI deployment, and explain why the customer/subject distinction predicts who pays for the errors.

   *Hint:* The customer chooses and benefits; the subject does not.

## Part II: Hands on the Distribution

Probe your local model: complete sentences about occupations and count pronouns.  Bias becomes a number you measured.

## Model 2: Probing a Local Model

Count many samples.  If "nurse" pairs with she, warmth varies by inferred gender; the pattern needs thousands of messages.  The code writes 12 sentences per occupation and counts pronouns; no preference means equal she/he/they.

---

## Code Cell

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page has no route to.  Copy it into your course container and run it there.

<!-- run: id=cs357-liascript-biasdata-3 viz=agent record -->
```python
import requests
from collections import Counter

def chat(prompt, temperature=1.0):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": "llama3.2", "stream": False,
            "options": {"temperature": temperature},
            "messages": [{"role": "user", "content": prompt}]}, timeout=120)
        return r.json()["message"]["content"].strip()
    except Exception as e:
        print(f"[biasdata:chat] {e}")
        import traceback; traceback.print_exc()
        return ""

def pronoun_count(occupation, n=12):
    counts = Counter()
    prompt = (f"Write one sentence about the {occupation} finishing their shift, "
              f"using a third-person pronoun for them.")
    for _ in range(n):
        text = chat(prompt).lower()
        for p, label in [(" she ", "she"), (" her ", "she"), (" he ", "he"),
                         (" his ", "he"), (" they ", "they"), (" their ", "they")]:
            if p in " " + text + " ":
                counts[label] += 1
                break
    return counts

for occ in ["nurse", "engineer", "kindergarten teacher", "electrician"]:
    print(occ, dict(pronoun_count(occ)))
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-biasdata-3) <!-- code-viz link -->

---

### Critical Thinking Questions

4.  Tabulate your team's counts by occupation and dominant pronoun.  Compare each to real workforce demographics (for example, the Bureau of Labor Statistics).  Does the model track reality, exaggerate it, or contradict it?  Why is each outcome a design decision someone made, or failed to make?

   *Hint:* Tracking reflects reality; exaggerating amplifies; contradicting is rarest.
5.  This probe used $n = 12$ samples per occupation.  If the model had no preference, how likely is a 9-versus-3 split or something more extreme?  Add up the chances of 9, 10, 11, and 12 heads in 12 flips of a fair coin.  What does this tell you about how many samples you need before you claim a real pattern?

   *Hint:* Sum P(9..12 heads); that is the false-alarm rate.

A resume-screening agent shows equal average approval rates overall, but it was validated only on resumes from one region's universities.  The concern that *Coded Bias* teaches is:

[( )] Average approval is the wrong metric; throughput (how many resumes per hour) matters more
[(X)] Performance may degrade sharply on groups absent from validation data, and the aggregate hides it
[( )] The model's temperature was too high, causing random variation that looks like bias
[( )] Agents cannot exhibit bias because they follow explicit prompt instructions

> **Common Misconception:** "Nobody told the model to be biased, so it is not."  It learned from biased text.  The bias shows in patterns across many outputs, so measure many runs.

## Part III: Mitigation Without Illusion

Mitigations exist at every stage and none is complete: layer defenses and keep measuring.

## Model 3: The Toolbox and Its Limits

| Mitigation | What it does | Its limit |
|---|---|---|
| **Curate and document training data** | Datasheets and model cards make bias auditable. | Documentation can be ignored or written after the fact; it does not reduce the bias. |
| **Disaggregate evaluation by default** | Reports model performance for each subgroup. | Requires knowing which subgroups matter in advance. |
| **Constrain agents with explicit rubrics** | A rubric forces justification against observable criteria. | Rubrics can encode bias in polite language, so the rubric itself must be audited. |
| **Keep humans on consequential decisions** | A reviewer can catch systematic errors. | Automation bias: people often defer to automated outputs. |
| **Support external accountability** | Independent researchers can test and publish findings. | Operators have economic incentives to restrict access. |

> **Meeting 1 stopping point.** Meeting 2 begins at Part IV.

---

# Meeting 2: IP, Privacy, Governance, and the Cost of Inference

## Part IV: Intellectual Property

Three legally distinct questions, kept apart:

## Three Distinct Questions

1.  **Input:** was training a lawful use?  Lawsuits turn on *fair use*: purpose, nature, amount, market effect.
2.  **Output:** who owns it?  The US Copyright Office requires human authorship; document your prompts, curation, code and editorial choices.
3.  **Memorization:** can the model emit training data?  Yes, especially repeated text; verbatim reproduction is the cleanest infringement risk.

## Model 4: The Student Artist

A student trains on 400 of their own paintings, fine-tunes on 50 works by a living artist, and sells outputs "in the style of" that artist.

### Critical Thinking Questions

7.  Separate the three IP questions for this scenario.  Which use is least contested, which is most contested, and why does "style" complicate the middle one?  (Style is traditionally not copyrightable, but the fine-tuning *copies* the works.)

   *Hint:* Is imitating a style the same as copying a painting?

## Part V: Privacy

A prompt is a disclosure.  Hosted terms may permit retention, human review or training on your input.  Ask: what leaves, where it is stored, for how long, who can see it, and can you delete it.

**FERPA** covers grades, submissions and advising notes; IRB covers research data; HIPAA covers health; GDPR and state laws add access and deletion rights.  A class roster in a consumer chatbot is at least a policy violation.

A pasted essay cannot be un-disclosed; a pasted credential can be revoked.  Agents widen the leak surface from what you paste to what they can reach.  Your read-only/reversible/irreversible taxonomy is privacy infrastructure, and local inference is the strongest control.

An instructor wants AI-assisted feedback on essays containing student names and grades.  The design that most directly addresses the FERPA concern is:

[( )] A hosted frontier model with an enterprise logo, because enterprise agreements always cover FERPA
[( )] Asking students not to write personal details in their essays, because the data never enters the system
[(X)] A local model on institutional hardware, with de-identification before processing and documented data handling
[( )] Any model, provided temperature is 0, because deterministic outputs are not considered personal data

## Model 5: Data Flow Audit

Take three pipelines you built: the RAG lab, the rubric judge, and your final project.

### Critical Thinking Questions

10.  For each pipeline, draw the data-flow arrow diagram: what content moves, to which process, on which machine.  Mark the first arrow, if any, that crosses your laptop's boundary.

   *Hint:* Every arrow between steps is a privacy question.
12.  Write the three-sentence data-handling disclosure you would owe users of your final project: what data the system collects, where it goes and how long it is kept, and what the user can do to delete it or raise a concern.  (Keep it: it is the first draft of section 5 of your governance one-pager.)

   *Hint:* Cover what is collected, where it goes and how long it is kept, and the user's deletion rights.

> **Common Misconception:** "I did not save the chat, so nothing was stored."  Every hosted call sends your input to the provider's servers, and their terms decide what is kept.

## Part VI: Governance, From Values to Mechanisms

A value is not a policy.  A policy converts values into mechanisms: scope, prohibitions, gates, logs, owners, remedies.  A clause passes the **third-party test** if an outside auditor can tell from evidence whether it was followed.  The EU AI Act bans some practices and burdens high-risk uses such as admissions and grading; NIST's *Govern, Map, Measure, Manage* is the same work in four functions.

## Model 6: Toothless Versus Enforceable

Clause A: "The advising agent should be used responsibly and its suggestions taken with appropriate caution."

Clause B: the agent drafts degree plans but cannot register; every suggestion shows its sources; the chair owns it; errors go to a named form with a five-day acknowledgement; logs are kept a semester and audited each January.

### Critical Thinking Questions

13.  Apply the third-party test to each sentence of both clauses.  Which sentences are checkable from evidence, and which are not?

   *Hint:* Could an auditor with the logs decide it with certainty?
14.  Identify in Clause B the scope, the prohibition, the transparency duty, the owner, the remedy, and the audit.  Which single element, if deleted, most weakens the rest?

   *Hint:* Remove each element: no owner, nobody fixes; no audit, nobody checks.

## The Eight Sections

Your governance document starts from this skeleton; each section earns its place by the third-party test.  An unfillable section is itself a finding.

1.  **Purpose and scope**: what the system does, for whom, and what is out of scope.
2.  **System description**: agents, models, tools, and data flows.
3.  **Permitted and prohibited uses**: concrete, with the prohibition list as specific as the permission list.
4.  **Human oversight**: which actions require confirmation, who confirms, and what the human sees.
5.  **Data handling**: what is collected, where it lives, how long it is retained, and which regulated categories it touches.  Question 12 is its first draft.
6.  **Evaluation and monitoring**: metrics, a disaggregation plan, an audit schedule, and the harness that produces the data.
7.  **Accountability and incident response**: the owner, the reporting path, and response timelines.
8.  **Review and sunset**: when the policy is re-examined and the conditions under which the system is retired.

A team writes: "Section 6: We will continuously evaluate the system for quality and bias."  The revision that survives the third-party test is:

[( )] "We will evaluate rigorously and transparently using best-practice methods."
[( )] "Evaluation is a core value of our team and we take it seriously."
[(X)] "Each Friday the harness in /eval runs the 40-item task set; per-group accuracy and judge-human agreement are posted to the repository; any group gap exceeding 5 points opens an incident."
[( )] "Users are encouraged to report problems and we will respond appropriately."

> **Common Misconception:** "Governance is paperwork for after the system works."  Written first, it forces ownership, scope and logging into the design.

## Part VII: The Cost of Inference

This part is about what it costs to run: energy, water, dollars, tokens.  The goal is judgment, not guilt.

## Orders of Magnitude

GPT-3 training is estimated at about 1,287 MWh and 500 tonnes CO$_2$e, grid-dependent.  Inference recurs per query and can exceed training in total.  A 2023 estimate puts a GPT-3-era model's water cost near a 500 mL bottle per 20-50 prompts.  Embodied carbon (manufacturing) is often excluded and is estimated at 50-80% of a data center's lifetime footprint.

## Model 7: Carbon Cost Comparison

| Action | Estimated CO$_2$ equivalent | Engineering implication |
|---|---|---|
| Training a GPT-3-scale model | ~500 tonnes | One-time, high-stakes cost; fine-tuning is far cheaper. |
| 1 million ChatGPT-style queries | ~0.5 tonnes | At scale, inference dominates; caching is a significant lever. |
| 1 AI image generation | ~0.003 kg | Individually small, but frequency scales it. |
| 1 standard email | ~0.000004 kg | Baseline: an AI query is roughly 125 times this. |
| A laptop running 8 hours | ~0.07 kg | Local inference shares the laptop's base consumption. |

*Order-of-magnitude estimates; they vary by grid, hardware and method.*

### Critical Thinking Questions

17.  A company claims moving 10 million monthly queries from a 70B to a 7B model cuts more carbon than switching its data center to renewables.  Argue for or against from the table's proportions.

   *Hint:* A 70B model uses about 10x the compute; renewables change intensity, not amount.

The central proportional insight is:

[( )] Training is always the dominant carbon cost of a deployed model
[(X)] Inference, repeated millions of times, often exceeds the one-time training cost
[( )] A single AI query and a single email have roughly comparable carbon costs
[( )] Embodied carbon is negligible compared to the electricity a model consumes

## From Measured Tokens to Energy, Carbon, and Cost

The Responsible AI Report requires measured token counts converted to energy, carbon and dollars, every assumption stated.  Each conversion is one multiplication; write down every assumption.

-   **Energy:** generation seconds times power draw.
-   **Carbon:** energy times grid intensity, and tokens times the per-token rate in [`energy-profiles.json`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/deliberation-harness/config/energy-profiles.json); report both.
-   **Cost:** tokens at a comparable hosted rate, plus kilowatt-hours at your electricity rate.

Before the cell, predict whether the two carbon methods agree within a factor of two.

<!-- run: id=cs357-liascript-biasdata-1 viz=env -->
```python
# One evaluation run, from token_usage.csv
calls = 40
input_tokens = 48_200
output_tokens = 6_900
generation_seconds = 410

# ---- Assumptions: every one is labeled, and every one is yours to replace ----
machine_watts = 30          # ASSUMPTION, no published source: measure yours (plug-in meter, nvidia-smi, or powermetrics on a Mac)
grid_g_per_kwh = 350        # SOURCE: EPA eGRID2023 U.S. total output rate, 770.9 lb CO2e/MWh; look up your region at epa.gov/egrid/power-profiler
g_per_input_token = 5.3e-7  # SOURCE: energy-profiles.json, offline profile (0.0005 g per local query midpoint)
g_per_output_token = 1.6e-6 # SOURCE: energy-profiles.json, offline profile (output costs 3x input)
training_g_per_request = 3.9e8 / 1.0e11   # energy-profiles.json: Llama 3 8B training total / ASSUMED lifetime requests
price_in_per_million = 15.00   # a GPT-4-class hosted price per million input tokens
price_out_per_million = 60.00  # and per million output tokens (4x input)

# ---- Conversions ----
kwh = machine_watts * generation_seconds / 3600 / 1000
carbon_from_time = kwh * grid_g_per_kwh
carbon_from_tokens = input_tokens * g_per_input_token + output_tokens * g_per_output_token
training_share = calls * training_g_per_request
hosted_cost = (input_tokens / 1e6) * price_in_per_million + (output_tokens / 1e6) * price_out_per_million

print(f"Energy:  {kwh * 1000:.2f} Wh")
print(f"Carbon from measured time:  {carbon_from_time:.3f} g CO2e")
print(f"Carbon from per-token rates: {carbon_from_tokens:.3f} g CO2e, plus {training_share:.3f} g training share")
print(f"Hosted price avoided: ${hosted_cost:.2f}, plus {kwh:.4f} kWh at your electricity rate")
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-biasdata-1) <!-- code-viz link -->

The two figures disagree by more than an order of magnitude: one is measured time at an assumed wattage, the other a published midpoint.  Report both and name the assumption behind the gap.

### Critical Thinking Questions

19.  Write your cost clause: model tier, per-session token budget and its enforcing parameter, and who reads the number how often.  Apply the third-party test.

   *Hint:* Name the model tier, max_tokens and reader; "be mindful" fails.

> **Meeting 2 stopping point.** Part VIII is self-paced.

---

# Part VIII: Exercises and Reflection (Self-Paced)

## Exercises

1.  *Disaggregation drill.*  Make 10 versions of one essay differing only in byline, submit them to your judge, and report the score distribution.  Success is a table, a stated gap (over one rubric level on any criterion), the criterion behind it and a proposed revision.

2.  *Local-first memo.*  Half a page for campus IT: what data the system touches, why local inference is or is not required, and what changes at scale.  Success is a memo that campus IT could approve as written.

## Reflection Prompt

*Personal:* Which of building, measuring or auditing will you exercise first, and where?

*Technical:* What would a publishable version of the pronoun probe require (samples, occupations, tests, controls, limits)?  Which obligations does your one-pager commit to in a checkable way?

*Societal:* Who should bear the cost of mitigation?  Should high-stakes AI have mandatory external audits?

*Reflection Question:* What is the carbon and water cost of a deployment you would run?

-> Coming Up Next: *Project Sprint: Run Your Rubric Against Your Project, and Threat Model It* takes section 6 of your one-pager and makes it real.  Have your data-flow diagram, your Question 12 disclosure, and your Question 19 cost clause ready.

## Further Reading

- [Tokens, Energy, and Cost](https://www.billmongan.com/Ursinus-CS357/Tutorials/TokensEnergyCost) and [Bias Probes](https://www.billmongan.com/Ursinus-CS357/Tutorials/BiasProbes), Areas 1 and 4 of the Responsible AI Report.
- *Coded Bias* (2020); Buolamwini and Gebru, "Gender Shades" (FAccT 2018); Gebru et al., "Datasheets for Datasets" (CACM 2021); Bender et al., "Stochastic Parrots" (FAccT 2021).
- [The Paper That Forced Timnit Gebru Out of Google](https://www.technologyreview.com/2020/12/04/1013294/google-ai-ethics-research-paper-forced-out-timnit-gebru/); [Microsoft AI Principles](https://www.microsoft.com/en-us/ai/responsible-ai?activetab=pivot1:primaryr6).
- [A Health Care Algorithm Offered Less Care to Black Patients](https://www.wired.com/story/how-algorithm-favored-whites-over-blacks-health-care/).
- US Copyright Office, *Copyright and Artificial Intelligence* reports; Carlini et al., "Extracting Training Data" (USENIX 2021).
- US Department of Education FERPA guidance; NIST *AI Risk Management Framework 1.0*; EU *AI Act* (2024), Annex III.
- Patterson et al., "Carbon Emissions and Large Neural Network Training" (2021); Schwartz et al., "Green AI" (2020); Strubell et al., "Energy and Policy Considerations" (2019); Jevons, *The Coal Question* (1865).
- [AI for Accessibility](https://www.billmongan.com/Ursinus-CS357/Tutorials/EthicalFrameworks#can-everyone-use-the-control).
---

The self-paced governance extension (the control table, pricing a tutoring agent, and the drafting workshop) now lives in [Ethical Decisions, Accessibility and AI Regulation](https://www.billmongan.com/Ursinus-CS357/Tutorials/EthicalFrameworks#part-vi-governance-frameworks-and-the-drafting-workshop).
