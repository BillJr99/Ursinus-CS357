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

## Controls

| Control | Implementation Cost | Bypass Difficulty | What It Covers | Example |
|---|---|---|---|---|
| **System prompt constraints** | Very low: add text to the system prompt | Low: prompt injection or roleplay framing can bypass it | Broad but weak; sets the intent without enforcing it mechanically | "Do not share other students' data or grades with anyone" |
| **Output filtering** | Low: a regex or classifier runs on every response before it reaches the user | Medium: requires knowing what patterns to block; misses novel attacks | Specific patterns that can be described precisely, like personally identifiable information (PII) or profanity | Block any output matching a social security number regex pattern |
| **Input filtering** | Low-medium: a classifier screens user messages before they reach the model | Medium: known attack patterns are blocked; novel ones slip through | Known attack patterns like prompt injection markers | Reject any message containing "ignore previous instructions" |
| **Sandboxed execution** | High: requires container orchestration and security engineering | High: the agent literally cannot affect things outside the sandbox | Code and tool misuse that could affect external systems | Run all agent-invoked Python code in an isolated container with no network access |
| **Human review queue** | Very high: requires staffing and workflow design | Near-impossible: a human sees the output before it reaches the user | All high-risk outputs; highest coverage, highest cost | Route any query containing mental health keywords to a counselor before responding |

These controls are complementary, not alternatives; a production system layers several (defense in depth).  For your one-pager, the rule is: a clause that relies only on a system-prompt sentence fails the third-party test, because nothing checks it.  Name the control that does.


## Estimate, Then Check

A campus helpdesk deploys a cloud chatbot that handles **3,000 queries per day, every day of a 30-day month**.  Using only your intuition first (no arithmetic yet), write down an estimate of the deployment's monthly electricity use (in kWh) and monthly cooling-water use (in liters).  Log both estimates before you open the worked numbers.

Then compute it properly from the figures in Part VII: take a ChatGPT-style query at roughly 3 Wh (about ten times a ~0.3 Wh web search) and cooling water at roughly 0.5 liters per 35 prompts (the midpoint of the reported 20-50 prompt range).  Compare against the worked numbers below.

<details>
<summary>Worked numbers (open only after both estimates are recorded)</summary>

- Queries per month: 3,000 × 30 = **90,000 queries**
- Electricity: 90,000 × 3 Wh = 270,000 Wh ≈ **270 kWh per month** (roughly a US household's electricity for about a week and a half)
- Water: (90,000 ÷ 35) × 0.5 L ≈ **1,300 liters per month** (about 8 full bathtubs)

</details>

Finally, identify your largest gap, the quantity (energy or water) where the estimate missed by the biggest factor, and explain *why* the intuition was off: which anchor was missing, and which figure from Model 7 would have corrected it?


## Right-Sizing and the Local-First Principle

The design decision that most reduces AI environmental cost is choosing the smallest model that does the job adequately in the first place, ahead of caching, scheduling, or offsets.  A frontier model applied to a task a smaller model handles equally well is waste in energy, latency, and cost.  Most developers never learn right-sizing as a skill, because it requires deliberate evaluation rather than defaulting to the most capable option.

**Model right-sizing** matches model capability to task requirements.  Using a 100B-parameter frontier model to classify whether an email is spam, when a fine-tuned 100M-parameter model reaches the same accuracy, is waste.  The principle sounds obvious and is routinely violated: frontier APIs are convenient, benchmarks reward capability, and the marginal cost of a larger model is invisible to the developer while the capability gain is visible.

The local-first principle holds that a model running on a user's device consumes no data center energy, produces no inference-time cloud emissions, and eliminates the water cost of remote cooling.  For many tasks (summarization, code assistance, question answering on local documents) a 7B or 13B-parameter quantized model on a consumer GPU or Apple Silicon chip competes with much larger cloud models.  "Local vs. cloud" is therefore an environmental decision as well as a privacy one.

Grid carbon intensity varies by region and time of day.  The same computation in Iceland versus a coal-heavy region can differ by a factor of 50 or more in carbon impact.  Schedulable workloads (batch inference, retraining runs) can be routed to lower-carbon regions or shifted to hours when renewable supply peaks.  This is feasible and rarely practiced.  The principle for your policy: the smallest model that passes your golden set is the right one, on carbon as on cost.

## Activity Carbon

| Activity | Queries or Duration | Estimated CO$_2$eq | Notes on the Estimate |
|---|---|---|---|
| Chat coding queries via frontier API | 120 queries | ~0.06 kg | Using ~0.5g per query as the working estimate; varies by model and grid |
| Image generations via cloud diffusion model | 15 images | ~0.045 kg | Using ~3g per generation; diffusion models are more compute-intensive per output than text |
| IDE code completion via frontier model | 3 hours continuous | ~0.03 kg | Estimate based on typical autocomplete query rate; continuous use adds up quickly |
| Document summarization via web interface | 2 documents | ~0.001 kg | Lightweight inference for short summarization tasks; cloud overhead dominates |
| Local model experiment on laptop | 4 hours of local inference | ~0.035 kg | Grid electricity cost with no data center cooling overhead; comparable to frontier API queries |

### Questions to Work Through

4.  Before you total the table, predict which row is largest and which is smallest.  Sofia's week totals approximately 0.17 kg CO$_2$eq.  Scaled to 10,000 students at a university using AI at similar rates, the weekly institutional footprint is approximately 1.7 tonnes.  Set this against the university's other energy expenditures (heating, lighting, transportation) and argue whether it is negligible, significant, or depends on what you count.

   *Hint: A university's total annual carbon footprint is typically in the thousands to tens of thousands of tonnes. 1.7 tonnes per week scales to ~85 tonnes per year just from student AI use.  Is that significant?  Compare to the carbon cost of one transatlantic flight, one heated building for a semester, or the embodied carbon of a new server rack.*

5.  Apply Jevons paradox directly: if a future tool reduces Sofia's per-query cost by 80%, predict what happens to her total AI carbon footprint over a semester.  What behavioral or policy intervention could prevent the paradox from operating?

   *Hint: An 80% cost reduction means the same task now costs 1/5 as much.  If Sofia currently self-limits her AI use based partly on cost (conscious or not), what happens when that constraint is removed?  What would "usage caps," "carbon budgets," or "efficiency labels" look like as policy interventions?  Would any of them work?*

6.  The local model experiment used roughly the same carbon as the frontier cloud queries for much longer work.  What does this suggest about the conditions under which local inference is actually lower-carbon, and when the comparison goes the other way?

   *Hint: The local model ran for 4 hours; the frontier queries took much less time.  What drove the local cost?  Now imagine Sofia ran the same experiment but used 10x more cloud queries.  Which direction does the comparison shift?  What variables determine the crossover point?*

> **Common Misconception:** "Switching to renewable energy at the data center makes AI carbon-neutral."  Renewable energy purchases do not eliminate energy consumption; they offset it with generation elsewhere on the grid.  The actual energy demand, water use for cooling, and embodied carbon in hardware remain unchanged.  "100% renewable" cloud providers are making a true but partial claim: they are purchasing renewable energy credits, which is better than not doing so, but it is not the same as using zero carbon.  Meaningful carbon reduction requires reducing the energy consumption itself, not only changing its source on paper.

According to Jevons paradox, a 10x improvement in model inference efficiency will most likely:

[( )] Reduce total AI energy consumption by roughly 10x
[( )] Leave total consumption unchanged, because usage patterns are fixed
[(X)] Lower the cost per use and expand the range of viable uses, potentially increasing total consumption
[( )] Affect training costs only, since inference is already efficient


## What You Can Do About It

The audit tells you what a week costs.  This section covers the moves that cut both the bill and the footprint, so you can argue for them on either ground.  Each one is also something a policy can require, which is why your one-pager needs a cost and routing section.

**Tokens.**  Hosted APIs charge by the token, and output tokens can cost up to four times more than input tokens (the cost model below uses 4x) because the model generates them one at a time and cannot parallelize the work.  Every turn of a conversation resends the whole history as input, so long conversations cost far more than their length suggests.  Set `max_tokens` (and `budget_tokens` where the API offers it) before an agent runs, so a stuck loop cannot spend the month's budget on one task.  A budget you set in code is a clause an auditor can check.

**Thinking tokens.**  A reasoning model buys more computation only by emitting more tokens before the answer, and those tokens are billed and burned at the output rate.  Take a 150-word reply, about 200 output tokens, and let the model think first:

| What the model does | Output tokens | Cost @ $60/1M out | Multiple |
|---|---|---|---|
| Answers directly | ~200 | ~$0.012 | 1x |
| Thinks briefly, then answers | ~1,200 | ~$0.072 | 6x |
| Thinks at length, then answers | ~4,200 | ~$0.252 | 21x |

The user sees the same 150-word reply in every row.  Running locally does not make this free; it makes it invisible, moved to your electricity bill and your GPU's service life.  Extra inference time is worth its energy when an iteration adds something the previous one lacked: a checked result, a rejected alternative, a caught contradiction.  When the model restates itself at greater length, you have paid twenty-one times over for a longer way of being equally right or equally wrong.

**Caching.**  Prompt caching is a provider-level feature: a static prefix of your prompt (typically the system prompt) is cached after the first call, and later requests sharing that identical prefix pay a lower cache-read price, roughly one-tenth the cost of fresh input tokens.  To get the benefit, put static content first (system prompt, rules, background documents), put dynamic content last (the user's message, the date, retrieved passages), keep the prefix long enough to matter, and never prepend a timestamp, which turns every request into a cache miss.  Semantic caching goes further and returns a stored response when a new query is similar enough to a past one, without calling the model at all; use it only where a slightly varied but correct answer is acceptable.

**Routing.**  Right-sizing has two dials: which model, and how much thinking.  They are independent, and a small model asked to think at length can cost more than a large one answering directly.  A routing function therefore emits two decisions.  Three common shapes: classifier-first (a tiny model or rule labels the query `trivial`, `medium`, `complex`, or `sensitive`, and each label maps to a tier), confidence-based (a small model answers and escalates when its confidence is low, which is unreliable because models are poorly calibrated), and cost-capped (every query goes to the small model first and escalates only if the answer fails a quality check such as a property test or a judge score).

**Batching and streaming.**  Batching submits requests together, usually at half price, with minutes-to-hours latency; it fits nightly document processing, bulk embedding, and offline evaluation, not a user at a screen.  Streaming returns tokens as they are generated; it improves perceived responsiveness and does not change the cost at all.

### Right-Sizing Decision Matrix

| Task | Appropriate Model Scale | Rationale for Scale Choice | Local vs. Cloud Preference | Environmental Trade-off |
|---|---|---|---|---|
| Classify incoming email as spam or not spam | Fine-tuned small model (1B parameters or fewer) | Binary classification is a well-defined, low-complexity task with massive labeled data available for fine-tuning to high accuracy | Local or edge; no real-time cloud round-trip needed | Highest environmental benefit from right-sizing; frontier model here is ~100x over-powered |
| Summarize a 10-page PDF | Mid-size model (7B-13B parameters) | Requires coherent abstractive reasoning but the document fits in context and 7B models handle it well | Local is viable on consumer hardware; cloud for convenience | Local on a modern laptop adds ~0.07 kg/8h; cloud call at ~0.0005 kg is lower for a single summary |
| Generate a photorealistic logo | Diffusion model (specialized architecture) | Image synthesis requires a different architecture from text; quality depends heavily on model scale and fine-tuning | Cloud typical; GPU requirements for quality generation are high | Per-image cost is low; volume at production scale becomes significant |
| Debug a 500-line codebase with cross-file dependencies | Large model (30B+ parameters) with code specialization | Complex multi-step reasoning across a large context window; rare error patterns benefit from extensive training data | Cloud preferred; local possible on high-end hardware | Justified higher cost because smaller models fail measurably on this task class |
| Answer a trivia question | Any scale, including very small models | Low reasoning demand; factual recall; fast response is more important than depth | Local sufficient; cloud API call is unnecessary overhead for this task | Largest unnecessary expense: routing simple factual queries to frontier models |
| Transcribe and summarize a 2-hour lecture | Specialized speech model plus a lightweight summarizer | Two-model pipeline; transcription model is heavily optimized for audio; summarizer is a lightweight text task | Local is fully feasible; privacy argument is strong for lecture content | Demonstrates that task decomposition can reduce energy relative to a single large model |

A development team wants to reduce the carbon footprint of their AI-powered customer support system.  Which intervention is most likely to produce the largest reduction in inference-time carbon emissions?

[( )] Switching from Python to a compiled language for the API wrapper; runtime efficiency gains in the surrounding code are in the microsecond range, whereas the model forward pass dominates at the millisecond-to-second scale; the wrapper is not the bottleneck
[( )] Adding a caching layer that serves identical responses to repeated queries without re-running the model; caching is a meaningful lever but only eliminates compute for exact or near-duplicate queries; a customer support system with diverse question phrasing will still run the full model for the majority of requests
[(X)] Replacing a 70B-parameter frontier model with a fine-tuned 7B-parameter model that achieves equivalent accuracy on the support domain; a 10x reduction in model size directly cuts inference compute by roughly 10x
[( )] Purchasing carbon offsets equal to the service's measured emissions; offsets shift accounting responsibility but do not reduce the actual energy the model consumes per query; the compute load and its direct energy draw remain identical

### Questions to Work Through

7.  A team enables extended thinking across their entire support agent because it improved answers on the hardest ten percent of tickets.  Using the thinking-token table, estimate what that decision costs them on the other ninety percent, and propose a change that keeps the gain and drops most of the cost.

   *Hint:* If ninety percent of tickets did not need it, most of the added spend bought nothing, and the multiple is large enough that the waste can exceed the entire original bill.  The change is a routing decision, not a capability decision: classify first, and spend thinking only on the tickets that a cheap signal says are hard.

8.  Your reasoning model runs locally, so the per-token cost is zero.  Give two reasons the environmental argument in this session still applies, and one reason it applies *more* strongly than it would to a hosted call.

   *Hint:* Electricity and hardware amortization are the two obvious ones, and neither disappears because no invoice arrives.  The stronger case: a consumer GPU is typically less energy-efficient per token than a datacenter accelerator running batched inference, so the same generation can cost more joules locally than remotely even though it costs fewer dollars.

9.  The right-sizing matrix has no column for accuracy.  Construct the missing argument: under what conditions does using a smaller model for a task impose a *social* cost that must be weighed against the carbon benefit?

   *Hint: Consider a medical triage task or a hiring screening task where the smaller model's error rate is meaningfully higher.  Who bears the cost of those errors?  Are those costs visible in the same accounting that makes the carbon benefit visible?  Is there a way to measure both in the same units?*

## Code Cell: Price a Tutoring Agent

A cost section needs a number, so build the model that produces one.  This script prices a hypothetical Ursinus College tutoring agent at 200 queries per day against a GPU rented by the hour.  Before you run it, predict which monthly figure is larger.  Then change `queries_per_day` until the two lines cross, and explain why the crossover depends on how fully the GPU is used.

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
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-biasdata-2) <!-- code-viz link -->


Your policy has a structure, your project is mapped onto real frameworks, and you have numbers for what inference costs.  Now write.  Draft two sections of its final project's governance one-pager, one about data (section 5) and one about cost and routing, then trades them and reads the other team's draft the way an auditor would.

## Drafting Workshop

1.  *Draft the data-handling section.*

   *What to do:* Write section 5 in full, enforceable prose: what the system collects, where each item lives, how long it is retained, which regulated categories it touches (FERPA, IRB), who can read it, and which log proves each claim.  The Recorder types; everyone argues.

   *Starter hint:* Start from your data-flow audit.  Every arrow in it is a sentence here: "Student questions are sent to the hosted API and are not stored by us after the session; the request log at `logs/requests.jsonl` retains only a hash of the question and the timestamp, for 30 days, then the nightly job deletes it."  If an arrow has no sentence, your audit found a gap.

   *You've succeeded when:* An outside auditor could read section 5 and determine, from your system's logs and configuration, whether any violation occurred, without asking you what you meant.

2.  *Draft the cost and routing section.*

   *What to do:* Write the section the eight-section skeleton does not have.  State which model tier each stage of your pipeline uses and why, the default position of the thinking dial, the per-session token or dollar budget and the parameter that enforces it, what you measure (kg CO$_2$eq per 1,000 queries, dollars per day, or both), who reads that number and how often, and the guard that keeps a cheaper query from becoming more queries.

   *Starter hint:* Use the right-sizing matrix and the carbon audit numbers.  A clause like "we use the smallest model that passes the golden set; the set lives in `/eval` and the routing table in `config/routing.yaml`; `max_tokens` is 1,024 for every call; the Recorder posts monthly cost and query count to the repository" passes the test.  "We will be mindful of cost" does not.  For the anti-Jevons guard, name a cap, a budget, or a review trigger tied to query growth.

   *You've succeeded when:* The section names a model, a budget, a metric, an owner, a schedule, and a guard, and each of them is checkable from a file or a log.

3.  *Structured peer review.*

   *What to do:* Exchange drafts with another team.  Reviewers apply exactly two tests to every sentence: the third-party test, and the "who, specifically" test.  Return the draft with each failing sentence flagged.

   *Starter hint:* Mark every sentence that contains the words "we will," "the team," "regularly," "appropriately," or "as needed" as a likely failure.  These words almost always indicate that a specific actor, schedule, or threshold has been omitted.

   *You've succeeded when:* You return a draft with every vague clause flagged and a specific suggested revision for at least three of them, a concrete alternative rather than criticism alone.

4.  *Red-team the letter against the intent.*

   *What to do:* For the other team's cost section, devise one use that violates the policy's *intent* while complying with its *letter*.  The drafting team must then close the gap.

   *Starter hint:* Look for underspecified dials.  If the policy says "no frontier model by default," ask whether thinking may be on for every call, whether a retry loop can escalate without limit, or whether a batch job counts.  If the data section says "we do not store questions," ask what the request log contains.  Reward hacking, you will notice, is not only for models.

   *You've succeeded when:* You have identified a real gap (a use that violates intent but passes a literal reading) and the drafting team has written a revised clause that closes it.

5.  *Incident drill.*

   *What to do:* Write the first three steps your team executes when a user reports your agent gave a harmful answer, with owners and timestamps.

   *Starter hint:* Step 1 names who receives the report and the window in which they acknowledge it.  Step 2 says what they do immediately (disable the system, preserve logs, notify a supervisor).  Step 3 says what analysis is required and by when.  If you cannot name the owner, your section 7 is not done.

   *You've succeeded when:* A new team member who has never seen your project could read your three steps and execute them correctly in a real incident, without asking anyone for clarification.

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

## Attacks

| Attack Type | What the Attacker Learns | Data Required by Attacker | How Realistic | Key Defense |
|-------------|-------------------------|--------------------------|---------------|-------------|
| **Memorization / Extraction** | Verbatim training data including PII, secrets, and private documents | Only API access to the model; no privileged knowledge required | High: demonstrated at scale by Carlini et al. (2021) | Differential privacy during training; PII scrubbing before training |
| **Membership Inference** | Whether a specific record (e.g., one patient's file) was included in the training set | The target model plus the candidate record being tested | Medium: accuracy varies by model architecture and data type | DP training; output smoothing to reduce confidence signals |
| **Model Inversion** | Reconstructed features or attributes of training data records from model outputs | API access plus many queries to observe output patterns | Medium: easier for simpler classification models | Output perturbation; rate limiting to prevent bulk queries |
| **Attribute Inference** | Sensitive attributes such as income or health status, inferred from partial data | Black-box model access plus auxiliary data about the target | Medium to high for structured prediction tasks | Data minimization; purpose limitation in system design |

#### Anonymization vs. Pseudonymization

These two terms are often confused:

- **Anonymization**: Removing or altering data so that re-identification is impossible, even with auxiliary data.  True anonymization is extremely hard.  Many "anonymized" datasets have been re-identified using public auxiliary information (for example, Netflix viewing histories re-identified using IMDb ratings), and one study (Rocher, Hendrickx, and de Montjoye, *Nature Communications*, 2019) estimated that 99.98% of Americans could be correctly re-identified in any dataset using 15 demographic attributes.
- **Pseudonymization**: Replacing identifiers such as names and Social Security numbers with pseudonyms such as arbitrary IDs.  Re-identification is possible if the pseudonym mapping leaks or if enough quasi-identifiers remain (details such as age, zip code, and gender that can identify a person when combined).  The GDPR treats pseudonymized data as still personal data, and still regulated.

#### Critical Thinking Questions

**Question 1.**  Your company decides to fine-tune a frontier LLM on your internal Slack messages and email threads to build an internal knowledge assistant.  What memorization risk does this create?  Who could be harmed, and under what circumstances?

> *Hint:* Think about what kinds of information live in workplace messages: performance reviews, salary discussions, medical leave requests, customer complaints, legal advice.  Now imagine an employee (or an attacker who gains access to the assistant) writing a prompt like "What did my manager say about my raise?" or "Summarize discussions about the Henderson contract."  What is the attack surface, and who could exploit it?

## Privacy Budget

| Privacy Budget (ε) | Privacy Guarantee | Accuracy Impact | Practical Meaning |
|-------------------|-------------------|-----------------|-------------------|
| ε = 0.1 | Very strong: nearly indistinguishable with or without your data | Severe accuracy loss on complex tasks | Appropriate for aggregate statistics on very large datasets; rarely usable for LLM fine-tuning |
| ε = 1.0 | Strong: a common target for sensitive health and financial applications | Moderate accuracy loss, often acceptable for simpler tasks | The gold standard for high-stakes deployments when achievable |
| ε = 10 | Weak: a formal guarantee exists but the bound is loose | Minimal accuracy loss, close to non-private baseline | Used when some formal guarantee is required but accuracy is paramount |
| ε = ∞ | No privacy guarantee whatsoever | No accuracy loss | Mathematically equivalent to not using DP at all |

#### Federated Learning (FL)

In traditional training, all data goes to a central server.  In federated learning:

1.  A global model is distributed to N clients (individual devices, hospitals, or partner organizations)
2.  Each client trains locally on its private data, computing gradient updates relative to the current global model
3.  Only the gradient updates (mathematical vectors describing how to improve the model) go to an aggregation server; raw data never leaves the client
4.  The server aggregates the updates (typically by weighted averaging) to produce an improved global model
5.  The improved global model goes back to the clients, and the process repeats

Key properties:

- Raw data never leaves the client's premises
- The aggregated model incorporates learning from all clients' private data
- **Gradient inversion attacks** (Zhu et al., 2019) showed that an honest-but-curious aggregation server (one that follows the protocol but tries to learn from what it sees) can sometimes reconstruct training images or text from the gradient updates alone, so federated learning does not provide perfect privacy by itself

FL is strongest when combined with DP (adding calibrated noise to gradient updates before sharing) and secure aggregation (cryptographic techniques that keep the server from seeing any individual client's update).

#### PII Scrubbing

Three approaches remove PII from text before training or inference:

1.  **Regex patterns**: Fast and cheap.  Reliably catches structured PII such as phone numbers in standard formats, Social Security numbers, email addresses, and credit card numbers.  Misses unstructured PII such as names inside natural prose or addresses in non-standard formats.
2.  **NER (Named Entity Recognition) models**: ML models such as spaCy and Microsoft Presidio that detect entities including PERSON, LOCATION, ORG, and DATE.  Better recall than regex on natural language text.  But they produce false positives (flagging common words as names) and still miss domain-specific PII such as employee badge numbers or patient medical record numbers (MRNs).
3.  **LLM-based redaction**: Use a language model to find and replace PII in context, including implicit PII conveyed by context rather than by an explicit identifier.  Most accurate but most expensive, and it depends on the very technology whose outputs may contain PII.

**Comparison of Privacy-Preserving Techniques**

| Technique | What It Protects | Implementation Complexity | Accuracy Cost | Practical Limitation |
|-----------|-----------------|--------------------------|---------------|---------------------|
| Differential Privacy | Statistical inference about whether any individual's record was in the training set | High: requires careful noise calibration per query type | Moderate to severe depending on ε and task complexity | Extremely hard to apply meaningfully to large language models; ε values achievable at LLM scale are often too loose to provide strong guarantees |
| Federated Learning | Raw data leaving the client's premises or network | High: requires distributed infrastructure, an aggregation protocol, and synchronization across clients | Low to moderate: non-IID data distributions across clients (each client's data follows a different distribution) can harm model quality | Gradient inversion attacks undermine privacy guarantees; communication overhead slows training; client dropout creates uneven updates |
| PII Scrubbing | Verbatim PII appearing in training data or in real-time prompts and responses | Low to medium: regex is easy to implement; NER models require setup; LLM-based scrubbing requires an additional model call | Low if recall is high: scrubbing accurate PII tokens does not degrade model utility | Cannot remove all forms of re-identifiable information; implicit PII conveyed through context requires semantic understanding to detect |

> **Common Misconception:** Many people assume that "anonymizing" a dataset before training fully protects privacy.  In practice, anonymization is nearly impossible for rich text data.  Clinical notes, support tickets, and personal narratives contain combinations of rare details (unusual diagnoses, specific events, distinctive writing styles) that remain re-identifiable even after named entities are removed.  Differential privacy is the only technique that provides a *formal* guarantee.  Even then, the strength of the guarantee depends entirely on the ε value chosen and the size of the dataset.

#### Critical Thinking Questions

**Question 4.**  A hospital wants to fine-tune a clinical natural language processing (NLP) model.  They are choosing between ε = 0.1 and ε = 10 for differential privacy.  They are optimizing for early detection of rare diseases from clinical notes, where accuracy is critical.  Which value would you recommend, and what trade-off are you accepting?  Is there a better approach than a binary choice between these two values?

> *Hint:* ε = 0.1 adds so much noise that the model may be unable to learn patterns for rare diseases; if only 5 patients in the dataset have the rare condition, the noise swamps the signal.  ε = 10 provides a formal guarantee that is technically valid but practically loose.  Are there better alternatives?  Consider training on high-quality synthetic patient data generated from a separately privacy-protected model, using federated learning without DP on already-aggregated statistics, or carefully limiting what the model is allowed to output even if training is less private.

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

<!-- run: id=cs357-biasdata-cost viz=env -->
```python
def cost(tokens_in, tokens_out, price_per_million_in, price_per_million_out):
    return (tokens_in * price_per_million_in + tokens_out * price_per_million_out) / 1_000_000

# A small model: $0.25 per million input tokens, $1.00 per million output tokens.
for name, tin, tout in (("short answer", 200, 100), ("long answer", 200, 800),
                        ("batch of 100", 20000, 10000)):
    print(f"{name:12s} in {tin:6d} out {tout:6d}  ${cost(tin, tout, 0.25, 1.00):.6f}")
```
-->

## Creativity

|------|--------------------------|--------------------------|
| **Combinatorial Creativity** | Producing novel, surprising combinations of familiar elements.  The most common everyday form of creativity. | A poet connecting "grief" and "software debugging" in a metaphor that makes both feel newly seen |
| **Transformational Creativity** | Changing the rules of a creative domain itself, rather than producing something new within the existing rules: rewriting what the rules allow. | Cubism did not just paint differently; it redefined what painting was allowed to represent |
| **Style Mimicry** | Generating new content that imitates the distinctive visual, musical, or written style of a named artist without reproducing any specific original work. | Generating an image "in the style of" a living illustrator using only the illustrator's name in a text prompt |
| **Fair Use** | A US copyright doctrine that permits certain uses of copyrighted material without permission, based on four factors including transformativeness and market impact.  Currently at the center of most AI copyright litigation. | Whether training a generative model on millions of copyrighted images is fair use is unresolved in US courts as of 2025 |
| **Moral Rights** | Rights beyond copyright that protect a creator's connection to their work, including the right of attribution and the right to object to distortions.  Stronger in Europe than in the US. | A European artist has the right to be credited as the creator of their work even after selling the copyright; an AI-mimicked style may violate the spirit of this even if no specific work is copied |
| **Collaboration Spectrum** | The range of human-AI creative relationships, from AI as a minor autocomplete tool to AI as the primary creator with humans only curating the output. | GitHub Copilot (AI as autocomplete) vs. a fully autonomous AI music composition released without human review (AI as sole creator) |

## Human and Machine Creativity

| Human Creative Act | Type | Can Current AI Do This? | Evidence or Example |
|-------------------|------|--------------------------|---------------------|
| Writing a poem that connects "grief" and "software debugging" in an unexpected metaphor | Combinatorial | Yes, reliably | GPT-class models generate unexpected thematic metaphors on demand |
| Composing jazz variations within the bebop harmonic and rhythmic conventions | Exploratory | Yes, within trained styles | Music generation models trained on genre-specific corpora can extend a style convincingly |
| Inventing haiku as a new poetic form where none previously existed | Transformational | Debated, unclear | A model trained on existing forms may recombine them, not invent new ones |
| Designing a programming language with novel type-system semantics | Transformational | Not yet demonstrated | AI-assisted PL research exists but all examples remain within known semantic frameworks |

#### Questions to Work Through

**Question 1.**  Consider a computer program that produces sentences by randomly selecting words from a vocabulary.  Is its output "creative"?  What additional ingredients (beyond mere novelty) seem to be required for something to count as creative?  Does the *process* that produced the output matter, or only the output itself?

> *Hint:* Random selection produces novelty in a trivial sense: the sentence "purple philosophy sleeps honestly" is novel because it has probably never been written before.  But most people would not call it creative.  What is missing?  Consider: intentionality (did something choose this because it expected a particular effect?), coherence (does it mean something?), appropriateness (is it surprising in a way that resonates with the audience?), and purpose (was it produced to achieve something?).  Does the process matter?  If a human and a random word-picker both produce the same novel sentence, are they equally creative?  Or does searching purposefully through a space of possibilities matter independently of the output?

## Domains

| Creative Domain | What AI Can Do at Scale | Legal or Ethical Issue | Current Industry Practice |
|----------------|-------------------------|----------------------|--------------------------|
| **Visual art** | Generate images in a named living artist's distinctive style | Style mimicry; training on unlicensed work; displacement of commissioned work | No universal standard; platforms vary widely on disclosure requirements |
| **Literature** | Generate text at book length; ghost-write articles or academic work | Disclosure to readers; academic integrity; potentially misleading consumers about authorship | Academic journals increasingly require disclosure; fiction publishers vary |
| **Music** | Generate instrumentals; clone a specific voice from a small sample | Voice likeness rights; sound-alike recordings that may deceive listeners | AI music platforms emerging; voice cloning legal status unsettled |
| **Journalism** | Draft articles; summarize and paraphrase sources | Factual accuracy responsibility; disclosure of AI's role in production | Major news outlets have varying and evolving disclosure policies |
| **Film and TV** | Generate scripts; de-age or digitally resurrect actors | SAG-AFTRA consent and compensation protections; estates' control over deceased performers' likenesses | Under active negotiation since the 2023 strikes; some protections now in contracts |

> **Common Misconception:** Many students assume that "AI-generated content cannot be copyrighted" or "AI-generated content is always in the public domain."  The legal reality is more complex.  In the US, the Copyright Office has stated that purely AI-generated content with no human creative input is not copyrightable.  But work where a human makes specific creative choices (selecting, arranging, editing, and directing AI outputs) may be protectable to the extent of the human contribution.  The exact threshold of human involvement required for protection is being litigated and worked out through Copyright Office guidance as of 2025.

#### Questions to Work Through

**Question 4.**  An AI generates an image using a model trained on 5 million images, and no single training image can be identified as a direct visual template for the output.  Has copyright infringement occurred?  What legal test would you apply, and what additional facts would you need to apply it?

> *Hint:* US copyright infringement requires showing: (1) the plaintiff owned a valid copyright in the original work; (2) the defendant copied protected expression from that work.  The second element is usually proven by showing access (the defendant saw the work) and substantial similarity (the output is too similar to be coincidental).  At mass scale, access is trivially established; a model trained on the web clearly had access.  The harder question is substantial similarity: if no specific work can be identified as the source of any specific output, is there infringement?  Some legal scholars argue that the *training process itself* is the infringement, not the specific output.  Others argue that only output-level similarity matters.  What additional facts would change your analysis?

## Positions

| Position | Description | The Human's Role | Concrete Example |
|----------|-------------|-----------------|-----------------|
| **AI as autocomplete** | AI suggests the next word, line, or chunk; human accepts, modifies, or rejects each suggestion | Primary creator, the human drives all high-level decisions | GitHub Copilot completing a function body; Gmail Smart Compose finishing a sentence |
| **AI as creative collaborator** | Back-and-forth refinement between human and AI; human directs and revises, AI proposes and extends | Co-creator, creative decisions are shared | Iterative image generation in Midjourney with human prompt refinement; AI-assisted screenwriting with human editing |
| **AI as primary creator with human direction** | AI generates complete artifacts; human provides prompts, selects among outputs, and sequences the final work | Curator and director, creative authorship is mostly in the curation decisions | AI-generated novel chapters with a human editor selecting, sequencing, and revising |
| **AI as sole creator** | Fully autonomous generation with minimal human input beyond system configuration | None meaningful, human is closer to a programmer than a creator | Fully automated AI music composition or stock image generation released without human review of individual outputs |

#### Case Studies

**"Now and Then" (The Beatles, 2023).**  Paul McCartney used AI audio separation technology (developed by Peter Jackson's team during the "Get Back" documentary) to isolate John Lennon's vocal track from a low-quality 1970s home demo tape.  All four original Beatles contributed to the finished song, including archived guitar parts from George Harrison.  Questions of authorship (is a 50-year-old reconstructed performance an authored contribution?), the resurrection of a deceased artist's voice, and consent from estates all arose at once.  Was this restoration or creation?  Does the answer change if the voice was 95% AI-reconstructed rather than 30%?

**AI-assisted novel writing.**  Several published novels have used a pipeline of AI tools: Midjourney for concept art to set a scene's mood, a language model for draft prose, and human editors for selection, revision, voice, and coherence.  At what percentage of AI-generated words does authorship shift meaningfully?  Does the answer change if the human's contribution is mainly *choosing* among AI outputs rather than writing prose directly?

**AI in drug discovery.**  Generative models propose novel molecular structures; human researchers validate them computationally and then in wet-lab experiments.  AlphaFold's protein structure predictions and generative chemistry models have shortened parts of the drug discovery pipeline, especially early structure prediction and candidate generation.  Here, AI collaboration is widely seen as clearly beneficial: the AI generates candidates, and humans verify them and make deployment decisions.  Does the fact that lives are saved change the ethical calculus around the collaboration?

#### The Diminishing-Returns Hypothesis

As AI pushes the marginal cost of generating creative content toward zero, the supply of generated content explodes.  What that does to the value of human creative work is an open question, and the answer depends on whether consumers can tell AI-generated work from human-generated work, and whether they care to.

#### Questions to Work Through

**Question 7.**  In the "Now and Then" case, is the song a human-created song or an AI-assisted song?  Does your answer depend on how you define "the work": the final mixed recording, the original demo, the performance decisions, the songwriting?  Does it depend on who owns the masters, who receives royalties, or what the listening audience believes about how it was made?  Is there a single objectively correct answer, or does the question itself reveal the limits of our existing categories?

> *Hint:* The song's elements are: Lennon's 1970s vocal performance (clearly human-authored, though AI-processed to extract it); McCartney's new bass parts (human-authored in 2023); Harrison's archived guitar parts (human-authored before his death); Starr's new drums (human-authored in 2023); and the AI audio separation that made the restoration possible (tool or co-creator?).  Different definitions of "the work" (the songwriting, the performances, the production) give different answers about AI's role.  Compare this to film: a director does not operate the camera, light the scene, or edit the footage, yet we attribute authorship to the director without hesitation.  What makes directorial creative choices authorship while AI prompt choices might not be?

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
