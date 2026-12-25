<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-biasdata.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# AI and Data Bias, Explainability, and Responsible Use

## Welcome

This page holds two meetings' worth of material, and each half stands alone.

- **Part A** covers training data, bias, and explainability: why a model that is accurate on
  average can still be unfair, what the parts of a machine learning pipeline contribute, and
  how a model explains itself.
- **Part B** covers intellectual property, privacy, governance, and the cost of inference:
  who owns the data and the weights, what a model can leak, who decides what may be built,
  and what a query costs.

Read either half on its own. The only shared material is the tiny code cell in Part A and the
one in Part B, each of which runs on its own.

---

# Part A: Training Data, Bias, and Explainability

## Key Concepts

| Term | Plain-English Definition | Example You'll See Today |
|---|---|---|
| **Training distribution** | The full set of text or images a model was trained on: its diet of data.  The model learns to reproduce the patterns in this set, including its gaps and skews. | A language model trained mostly on English-language websites links "nurse" more strongly with feminine pronouns than with masculine ones, because that pairing appears more often in the training text. |
| **Bias (in AI)** | A systematic difference in model performance or outputs across demographic groups.  It comes from patterns in the training data, from labeling choices, or from the deployment context.  It is not a random error; it is a consistent one that disadvantages specific groups. | The facial recognition systems in *Coded Bias* had error rates above 30% for dark-skinned women and below 1% for light-skinned men, because the datasets used for training and testing were overwhelmingly light-skinned and male. |
| **Disaggregation** | Reporting a performance metric separately for each subgroup (by gender, race, age, income level, and so on) instead of reporting only an overall average.  An average can hide large gaps between groups. | A resume-screening model with 95% overall accuracy might be 99% accurate for applicants from one university and 70% accurate for applicants from another.  Disaggregation reveals this; a single average conceals it. |
| **Labeling bias** | Errors or skews introduced when humans assign labels to training data.  For example, annotators may describe the same behavior differently depending on the race of the person shown. | Sap et al. (2019, "The Risk of Racial Bias in Hate Speech Detection") found that widely used hate speech datasets labeled tweets written in African American English as offensive more often, and that annotators told the tweet's dialect were significantly less likely to label it offensive, so the annotators' judgments put racial bias into the labeled training set. |
| **Datasheet for datasets** | A standard document that records who collected a dataset, what it contains, who is represented, who is missing, known limitations, and intended and prohibited uses.  It makes the data's properties auditable. | The datasheet for your RAG Knowledge Base Lab corpus would record the publication dates of the documents, the languages covered, which authors or regions are over- or under-represented, and whether any demographic group is absent. |
| **Disaggregated evaluation** | Running your evaluation metrics separately for each subgroup and reporting every subgroup metric beside the overall one.  This is the single most important habit this module teaches. | Instead of "the judge pipeline agrees with humans 85% of the time," you report "85% overall, 91% for essays on scientific topics, 74% for essays on social topics, 88% for longer essays, 79% for shorter essays." |
| **Copyright** | A legal right that gives the creator of an original work exclusive control over its use and distribution for a limited time. | An author owns the text of their novel.  A model trained on that novel raises the question of whether that use was authorized. |
| **Fair Use** | A doctrine in US copyright law that permits limited use of copyrighted material without permission.  Courts weigh four factors: purpose, nature of the work, amount used, and market effect. | Courts use fair use to decide whether AI training on copyrighted books is lawful.  The answer is not yet settled. |
| **FERPA** | The Family Educational Rights and Privacy Act, a US law that restricts who may access student education records such as grades, transcripts, and advising notes. | Pasting a class roster with student names and grades into a consumer chatbot could violate FERPA. |
| **Data Minimization** | The privacy engineering principle of collecting, processing, and keeping only the data a specific task needs.  Nothing extra, nothing "just in case." | Stripping student names before running essays through an AI grading assistant is data minimization. |
| **Memorization** | When a model reproduces verbatim text from its training data in its outputs.  This creates copyright infringement risk. | Researchers have shown that repeating a prompt about a specific book excerpt can make a model reproduce full passages. |
| **Local Inference** | Running an AI model entirely on your own hardware, so no input data ever travels to a third-party server. | Using Ollama on your laptop to analyze sensitive documents keeps those documents off every external service. |
| **Governance** | The written rules, structures, and processes that decide what an AI system may do, who is accountable for its behavior, and how problems are detected and fixed, before harm occurs. | A policy stating that an advising agent may suggest course plans but may not register students |
| **Third-Party Test** | A check for whether a policy clause is real: could an independent outside party examine evidence and determine whether the clause was followed?  If not, the clause is decoration. | "We will be fair" fails; "every Friday the harness runs 40 tasks and any group gap above 5 points opens an incident" passes |
| **Inference Carbon Cost** | The emissions produced by running a trained model to answer queries.  Because inference recurs with every query, its total often exceeds the one-time training cost. | Model 7, and the measured-tokens cell in Part VII |

## 1. Why the Training Data Comes First

A model does not learn the world. It learns its training data, and the training data is a
sample of the world taken by particular people with particular tools. Every later decision
inherits the choices made at collection.

Three things in a dataset shape what the model will do:

- **Coverage.** Which cases were collected and which were not. A face dataset built in one
  country under-represents everyone elsewhere.
- **Label quality.** Who labelled the data and against what instruction. A sentiment label
  depends on the annotator's reading of the sentence.
- **Provenance.** Where the data came from and what permission covers it. A scraped corpus
  carries the terms of the sites it came from.

Bias is not a bug introduced at one step. It accumulates: the data, the label, the model
class, the objective, the threshold, and the deployment all contribute. A team that audits
only the model is auditing the last of seven steps.

**Reflection.** Take a model you use often. Write down one thing you know about its training
data and one thing you do not. Then name the step in the pipeline where your missing fact
would be decided.

## 2. What Bias Looks Like

Bias in this context means a systematic difference in outcome between groups that the
system should treat alike. It shows up in four shapes:

- **Under-representation.** A group is a small share of the training data, so the model is
  less accurate on it.
- **Label bias.** The labels themselves encode a historical decision. A hiring model trained
  on past hires learns who was hired, not who was best.
- **Measurement bias.** The feature used is a proxy for the thing wanted. Zip code stands in
  for income, and income stands in for risk.
- **Deployment bias.** The model is used in a setting unlike the one it was trained for. A
  triage score built in one hospital is applied in another with different equipment.

Two numbers make the difference concrete. A **confusion matrix** counts true positives,
false positives, true negatives, and false negatives. **Accuracy** is the share of correct
answers. A model can be accurate and still treat two groups differently, because accuracy
ignores how the errors are distributed. The measures that expose this are **selection
rate**, **false positive rate**, and **false negative rate**, computed per group.

**Reflection.** A model has a 95 percent accuracy and a false positive rate twice as high for
one group. Is that unfair? Say which fact would settle it for you and why.

## 3. A Pipeline With Five Places Bias Enters

1. **Collection.** The source and the sampling plan decide coverage.
2. **Labelling.** The instructions and the annotators decide what the labels mean.
3. **Feature selection.** The proxies decide what the model can see.
4. **Objective and threshold.** The loss function and the cut-off decide which errors cost
   more.
5. **Monitoring.** What is measured after deployment decides whether drift is noticed.

The same exercise appears in three guises in this course: in the reading, in the video, and
in the discussion. Keep a note of which treatment told you something the others did not.

## 4. Explainability, and Why It Is Not Optional

An **explainable** model is one whose output a person can account for. The term covers two
different things:

- **Global explanation.** What the model does in general: which features carry weight, and
  how the decision boundary is shaped.
- **Local explanation.** Why this decision, for this input: which features pushed it, and
  by how much.

Two families of method are used:

- **Intrinsic.** The model is simple enough to read, such as a decision tree or a linear
  model. The explanation is the model.
- **Post-hoc.** The model is a black box and a second method explains it. **LIME** fits a
  simple model to the neighbourhood of one input. **SHAP** assigns each feature a share of
  the output from a game-theoretic argument.

Post-hoc explanations have limits worth naming: they approximate, they can be unstable, and
they explain the model rather than the world. A plausible explanation is not evidence that
the model is right.

## 5. A Code Cell

This cell reproduces the selection-rate and false-positive-rate comparison. It takes two
groups with the same underlying score and shows that a single threshold gives different
error rates per group. Run it, change the threshold, and read the table.

run: id=cs357-liascript-biasdata-3 viz=agent record -->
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
```python
import random

def rates(group, threshold):
    selected = [s for s in group if s >= threshold]
    positives = [s for s in group if s >= 0.8]
    false_positives = [s for s in selected if s < 0.8]
    return {
        "n": len(group),
        "selected": len(selected),
        "selection_rate": len(selected) / len(group),
        "false_positive_rate": (len(false_positives) / len(group)) if group else 0.0,
    }

random.seed(7)
group_a = [random.gauss(0.6, 0.1) for _ in range(200)]
group_b = [random.gauss(0.5, 0.1) for _ in range(200)]

for threshold in (0.5, 0.6, 0.7):
    print(f"threshold {threshold:.2f}")
    for name, group in (("A", group_a), ("B", group_b)):
        r = rates(group, threshold)
        print(f"  {name}: selected {r['selected']:3d}/{r['n']} "
              f"rate {r['selection_rate']:.3f} "
              f"false positive {r['false_positive_rate']:.3f}")
```
-->

## Case Table

| Scene | Setting | Who was harmed | What the system got wrong | Bias entry point |
|---|---|---|---|---|
| **White-mask discovery** | MIT Media Lab research study | Dark-skinned women, most severely | Facial analysis systems failed to detect Buolamwini's face until she wore a white mask.  Error rates for dark-skinned women were more than 10x higher than for light-skinned men. | Collection: the benchmark datasets used for training and testing were overwhelmingly light-skinned and male, so the system was never validated on the group it failed. |
| **Brooklyn apartment complex** | Residential building, New York | Tenants, without their consent | The landlord installed a facial recognition entry system.  Tenants (disproportionately people of color) became subjects of a surveillance system they did not choose and could not opt out of. | Deployment: the system was used on a population (low-income renters) who were absent from the decisions about its use.  They bore the risk while the landlord captured the benefit. |
| **UK police van trials** | Public streets, London | Pedestrians misidentified as suspects | Real-time facial recognition run from police vans misidentified innocent people as wanted individuals at high rates, particularly people of color. | Labeling: the criminal databases used as "ground truth" for suspect identification reflect historical over-policing of certain communities, which writes those inequities into the model's definition of a suspect. |

### Critical Thinking Questions

1.  For each of the three scenes above, name the bias entry point using the four stages (collection, labeling, objective, deployment).  Write one sentence justifying your choice.  Some scenes involve more than one entry point.

   *Hint:* The table names one entry point per scene.  Can you find a second entry point for at least one scene?  For example, the police van trial involves labeling (biased criminal databases) and deployment (using the system on a population not represented in the validation data).

2.  The apartment tenants were not the system's *customers*; the landlord was.  They were its *subjects*.  Define both terms for an AI deployment: who is a customer, and who is a subject?  Then explain why the customer/subject distinction predicts who pays for the errors when the system fails.

   *Hint:* The customer pays for the system and benefits from it.  The subject is acted on by the system without choosing it.  In each of the three scenes, the people most harmed (Buolamwini, the tenants, the misidentified pedestrians) were subjects, not customers.  What does that tell you about whose interests each system was optimized for?

3.  The film predates modern LLM (Large Language Model) agents.  For each scene, describe its nearest 2026 agentic analogue: a system where an agent takes consequential actions rather than only making classifications.

   *Hint:* For the white-mask scene, picture an agent that screens medical images for diagnostic flags and never flags conditions that look different from its training data.  For the apartment scene, picture an agent that manages building access and flags "unusual" entry patterns.  For the police scene, picture an agent that adds people to watchlists automatically.  In each case, what is worse about an *agent* than a classifier?

## Mitigations

| Mitigation | What it does | Its limit |
|---|---|---|
| **Curate and document training data (datasheets, model cards)** | Records who is in the data, who is absent, and what the known limitations are.  This makes bias auditable rather than hidden. | Documentation can be ignored, falsified, or written after the fact.  A datasheet does not reduce bias in the data; it only makes the bias visible to those who read it. |
| **Disaggregate evaluation by default** | Reports model performance for each demographic subgroup rather than only the overall average.  This practice would have revealed the facial recognition failures before deployment. | Disaggregation requires knowing which subgroups matter, which requires thinking in advance about who the system will be used on.  Systems are often evaluated on a convenient test set, not a representative one. |
| **Constrain agents with explicit rubrics** | A rubric that scores qualifications is harder to skew than an agent judging "general fit," because the rubric forces the agent to justify each decision against observable criteria. | Rubrics can encode bias in polite language.  "Strong communication skills" can be a proxy for accent or dialect.  "Cultural fit" is notoriously unverifiable.  The rubric must itself be audited. |
| **Keep humans on consequential decisions** | A human reviewer on high-stakes decisions (hiring, lending, medical triage, parole) can catch systematic errors the model makes, especially if the human is not simply rubber-stamping the model's output. | Human reviewers bring their own biases.  Studies of "automation bias" (reviewed by Parasuraman and Manzey, *Human Factors*, 2010) find that people often defer to automated outputs, even when other information contradicts them. |
| **Support external accountability and auditing** | Lets independent researchers (like Buolamwini) test the system, publish findings, and demand repairs, rather than relying only on vendor self-audits. | Operators have economic incentives to restrict access to auditors.  Buolamwini's audit succeeded because she obtained the commercial software herself; most researchers cannot do this at scale. |

## Carbon

| Action | Estimated CO$_2$ equivalent | Approximate real-world equivalent | Engineering implication |
|---|---|---|---|
| Training a GPT-3-scale model | ~500 tonnes | Lifetime emissions of ~5 American passenger cars | Training runs are high-stakes, one-time costs; fine-tuning existing models is far cheaper |
| Training a GPT-4-scale model | ~1,000-10,000 tonnes (estimated) | 250-2,500 transatlantic flights | Undisclosed costs from frontier labs mean independent accountability is not possible |
| 1 million ChatGPT-style queries | ~0.5 tonnes | Driving a gasoline car ~2,000 km | At scale, inference dominates; caching repeated queries is a significant lever |
| 1 AI image generation (diffusion model) | ~0.003 kg | Charging a smartphone once | Individually small, but frequency and user base scale this rapidly |
| 1 standard email (no attachment) | ~0.000004 kg | 1 second of a 60W light bulb | Baseline for comparison; at the table's per-query figure, an AI query is roughly 125 times more expensive |
| A laptop running for 8 hours | ~0.07 kg | ~17,500 emails or ~23 AI image generations | Local inference shares the laptop's base consumption; no additional cooling overhead |
| 1 hour of video streaming | ~0.036 kg | Comparable to a laptop at moderate load | Streaming infrastructure is already at data-center scale; AI inference is an additional load |

*Note: All figures are order-of-magnitude estimates that vary by grid carbon intensity, hardware generation, and methodology.  Treat them as rough anchors for proportional reasoning, not precise measurements.*

### Critical Thinking Questions

16.  Before reading the table closely, rank the five most expensive items from memory.  Then check your ranking against the figures.  Which comparison surprised you most, and what does the surprise reveal about your prior mental model of AI energy costs?

17.  A company argues that switching from a 70B-parameter model to a 7B-parameter model for a customer service chatbot running 10 million queries per month has a larger carbon impact than switching its data center to renewable energy.  Construct a rough quantitative argument for or against this claim using the proportional reasoning the table supports.

   *Hint: A 70B model uses roughly 10x the compute of a 7B model at inference.  Use the per-query estimate from the table to compute monthly carbon for each model.  Then compare to what "switching to renewable energy" would actually change; it changes the carbon intensity of the same electricity, not the amount used.*

The central proportional insight of Model 7 is that:

[( )] Training is always the dominant carbon cost of a deployed model, so one-time training decisions matter most
[(X)] Inference, repeated millions or billions of times, often exceeds the one-time training cost in total impact
[( )] A single AI query and a single email have roughly comparable carbon costs
[( )] Embodied carbon is negligible compared to the electricity a model consumes

## From Measured Tokens to Energy, Carbon, and Cost

Your final project prices tokens you measured: Area 1 of the [Responsible AI Report](https://www.billmongan.com/Ursinus-CS357-Fall2026/Projects/FinalProject#the-responsible-ai-report-required-in-every-direction) requires input and output token counts for every evaluation run, converted to an energy, carbon, and dollar estimate whose assumptions are stated and sourced.  The counts come from OpenCode's token display or `opencode stats`, or from Ollama's `prompt_eval_count` and `eval_count`, as the *Agents That Talk, Observability, and Handoff Protocols* session and its [tutorial](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/Observability#token-accounting-counting-what-every-call-spends) showed; the tutorial's `token_usage.csv` already holds tokens and seconds per call.  This step turns those columns into the three numbers.

Each conversion is one multiplication, and each multiplies by an assumption.  That is fine.  A hidden assumption is not.

- **Energy** is measured time times power: the seconds your machine spent generating (the sum of Ollama's `total_duration`, or `total_s` in the CSV) times its power draw under load.
- **Carbon** can be reached two ways, and you should do both.  Energy times your grid's carbon intensity is one.  Tokens times a per-token rate is the other, and the course already has rates: the deliberation harness's [`energy-profiles.json`](https://www.billmongan.com/Ursinus-CS357-Fall2026/files/agent-templates/deliberation-harness/config/energy-profiles.json) derives them from commonly cited per-query carbon bands, with its sources named in the file, and adds a share of the model's one-time training emissions whose denominator the file itself calls an assumption.  Its [`token_meter.py`](https://www.billmongan.com/Ursinus-CS357-Fall2026/files/agent-templates/deliberation-harness/tools/token_meter.py) does this arithmetic from an Ollama response.
- **Cost** is the same tokens priced at a comparable hosted model's published rate, the bill you avoided by running locally, plus the kilowatt-hours times the rate on your electricity bill.

Here is a two-agent run over ten tasks, as `summarize()` would report it.  Before you run the cell, predict whether the two carbon methods agree to within a factor of two.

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
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-biasdata-1) <!-- code-viz link -->

The two carbon figures disagree by more than an order of magnitude.  That is a finding, not a bug: one is your laptop's measured time at an assumed wattage, and the other is a published band's midpoint for a typical local query.  Report both, say which assumption drives the gap, and say which number you would defend to an auditor.  Then multiply by your evaluation set and your expected users, because a gram per run is not the number a policy governs.

### Critical Thinking Questions

18.  Change `machine_watts` until the two carbon methods agree.  Is that wattage plausible for your machine?  If it is not, which of the two methods do you trust for your project, and what one measurement would settle it?

   *Hint:* The per-token rate was derived from a per-query band, not from a machine.  Your wattage can be read off a meter.  Which number has fewer assumptions between it and the thing it describes?

19.  Write the one clause of a cost section for your one-pager that names a model tier, a per-session token budget and the parameter that enforces it, and who reads the cost number and how often.  Apply the third-party test to your own sentence.

   *Hint:* "We use the smallest model that passes the golden set; `max_tokens` is 1,024 for every call; the Recorder posts monthly cost and query count to the repository" passes the test.  "We will be mindful of cost" does not.

> **Common Misconception:** "Switching to renewable energy at the data center makes AI carbon-neutral."  Renewable energy purchases do not eliminate energy consumption; they offset it with generation elsewhere on the grid.  The actual energy demand, water use for cooling, and embodied carbon in hardware remain unchanged.  Meaningful carbon reduction requires reducing the energy consumption itself, not only changing its source on paper.

## 6. Exercises

1. A loan model's false negative rate is the same for two groups, but its false positive
   rate differs. Which group is harmed, and what does the bank say in its defence?
2. A hospital's triage score is used in a second hospital with a different patient mix.
   Name the bias shape and one measurement that would show it.
3. LIME and SHAP both explain a black-box model. Give one thing each can say that the other
   cannot, and one thing neither can say.
4. A team improves accuracy by adding a feature that is a proxy for a protected class. Is
   the model better? Answer in terms of the five pipeline steps.
5. Write the confusion matrix for a model with 100 cases, 40 positives, 8 false positives
   and 6 false negatives. Compute accuracy, selection rate, and both error rates.

**Reflection.** Choose the exercise you found hardest. State the sentence in the page that
would have made it easy, and say why it was not the sentence you first read.

---

# Part B: Intellectual Property, Privacy, Governance, and the Cost of Inference

run: id=cs357-liascript-biasdata-2 viz=env -->
```python
# Cost model for Ursinus tutoring agent
queries_per_day = 200
system_prompt_tokens = 300   # input
question_tokens = 100        # input
answer_tokens = 250          # output

price_input_per_million = 15.00   # GPT-4 class
price_output_per_million = 60.00  # GPT-4 class (4x input)

input_per_query = system_prompt_tokens + question_tokens
output_per_query = answer_tokens

cost_per_query = (
    (input_per_query / 1_000_000) * price_input_per_million +
    (output_per_query / 1_000_000) * price_output_per_million
)

daily_cost = queries_per_day * cost_per_query
monthly_cost = daily_cost * 30
print(f"Monthly API cost: ${monthly_cost:.2f}")

# Local model: GPU runs 24/7 regardless of query volume
gpu_cost_per_hour = 0.50
monthly_gpu_cost = gpu_cost_per_hour * 24 * 30
print(f"Monthly local GPU cost: ${monthly_gpu_cost:.2f}")
```

## 7. Who Owns the Data and the Weights

Three separate questions are often asked as one:

- **Who owns the training data?** The answer lies in the licence of each source: a public
  dataset's terms, a site's terms of service, and the law of the country where it was
  collected.
- **Who owns the model?** Weights are the product of training, and their ownership follows
  the terms under which the training was done and the licence under which the base model
  was obtained.
- **Who owns the output?** This is the least settled. Some licences say the output belongs
  to the user, some say the provider retains it, and some say nothing.

Two licences matter in practice. A **permissive** licence, such as MIT or Apache, allows use
with attribution. A **copyleft** licence, such as GPL, requires that derivative works carry
the same licence. A model's licence and its training data's licence are different things,
and both bind you.

## 8. What a Model Can Leak

A model trained on private data can reveal it, in three ways:

- **Memorisation.** A large language model can reproduce a passage it was trained on,
  including a name, an address, or a key.
- **Membership inference.** An attacker asks whether a given record was in the training set,
  which is itself a disclosure.
- **Model inversion.** Repeated queries reconstruct a feature, such as a face, from the
  outputs.

The defences are **differential privacy**, which adds noise so that no single record changes
the output much, and **federated learning**, which trains on devices and shares only weight
updates. Both cost accuracy, and the trade-off is explicit.

Privacy law adds duties on top. **GDPR** gives a person the right to access, correct, and
delete their data, and the right to an explanation of an automated decision. **HIPAA**
protects health data in the United States. A model that can be queried is a system with
duties, not only a component.

## 9. Governance: Who Decides What May Be Built

Governance is the set of decisions that stand outside the model:

- **Risk classification.** Which uses are high risk and need human oversight.
- **Approval gates.** What must be shown before a model ships: an evaluation, a
  documentation card, a red-team report.
- **Accountability.** Who is named as responsible when the model is wrong.
- **Incident response.** What happens when a failure is found, including rollback and
  notification.

A **model card** states what a model was trained on, how it was evaluated, and where it
should not be used. A **data sheet** does the same for a dataset. Neither is a substitute for
testing, but both make the testing auditable.

## 10. The Cost of Inference

Inference costs money, energy, and latency, and the three move together:

- **Compute.** A larger model needs more operations per token, and more memory to hold the
  weights.
- **Energy.** The operations are measured in power over time, and the carbon follows the
  electricity source.
- **Latency.** A longer response arrives later, and the user experience sets a bound.

Three levers reduce the cost without changing the model: **quantisation** (fewer bits per
weight), **distillation** (a small model trained to imitate a large one), and **caching**
(answering a repeated query from memory). Each has a cost in quality or in complexity, and
the trade-off should be written down.

**Reflection.** A team must cut inference cost by half. Quantisation, distillation, and
caching each offer a route. Pick one and name the quality you would measure to know you did
not lose too much.

## 11. A Code Cell

This cell counts the tokens and the approximate cost of a request, so the abstract cost has
a number attached. Run it, change the model's price, and see what dominates.

<!-- run: id=cs357-liascript-biasdata-1 viz=env
```python
def cost(tokens_in, tokens_out, price_per_million_in, price_per_million_out):
    return (tokens_in * price_per_million_in + tokens_out * price_per_million_out) / 1_000_000

# A small model: $0.25 per million input tokens, $1.00 per million output tokens.
for name, tin, tout in (("short answer", 200, 100), ("long answer", 200, 800),
                        ("batch of 100", 20000, 10000)):
    print(f"{name:12s} in {tin:6d} out {tout:6d}  ${cost(tin, tout, 0.25, 1.00):.6f}")
```
-->

## 12. Exercises

1. A dataset carries a copyleft licence and a model is trained on it. What does the licence
   require of the model's distribution? Say what you would check before relying on the
   answer.
2. Name one way a model can leak a training record, and name the defence that addresses it.
3. A model card says a model should not be used for medical advice. It is used anyway. Who
   is accountable, and what does governance say should happen next?
4. Quantisation halves the memory and costs two points of accuracy. Distillation halves the
   latency and costs four points. Which do you choose for a phone app, and which for a
   data centre?
5. Compute the cost of 10,000 queries of 200 input and 100 output tokens at the prices in
   the code cell. Then recompute it with a cache that answers 40 percent of them.

**Reflection.** Part B began with ownership and ended with cost. Write one sentence that
connects the two, using a fact from the page rather than a slogan.

---

## Further Reading

1. Barocca and Selber, *Gender Shades* (2018). The face-classification audit that started
   much of this work.
2. Buolamwini and Gebru, *Gender Shades: Intersectional Accuracy Disparities in Commercial
   Gender Classification* (2018).
3. Mitchell et al., *Model Cards for Model Reporting* (2019).
4. Gebru et al., *Datasheets for Datasets* (2021).
5. Dwork and Roth, *The Algorithmic Foundations of Differential Privacy* (2014).
6. Carlini et al., *Extracting Training Data from Large Language Models* (2021).
7. GDPR, Articles 13 to 15 and 22 (the rights and the automated-decision provisions).
8. Bender et al., *On the Dangers of Stochastic Parrots* (2021).
9. Strubell et al., *Energy and Policy Considerations for Deep Learning in NLP* (2019).
10. Distill, *Distill* (2017), on explainability as a subject in its own right.
