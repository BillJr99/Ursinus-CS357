<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-biasdata.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# AI and Data Bias, Explainability, and Responsible Use: Part A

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

Three things in a dataset shape the model:

- **Coverage.** Which cases were collected. A face dataset built in one country
  under-represents everyone elsewhere.
- **Label quality.** Who labelled it, and against what instruction.
- **Provenance.** Where it came from and what permission covers it.

Bias is not introduced at one step. It accumulates: data, label, model class, objective,
threshold, deployment. Auditing only the model audits the last of seven steps.

**Reflection.** Take a model you use often. Write down one thing you know about its training
data and one thing you do not. Then name the step in the pipeline where your missing fact
would be decided.

## 2. What Bias Looks Like

Bias in this context means a systematic difference in outcome between groups that the
system should treat alike. It shows up in four shapes:

- **Under-representation.** A group is a small share of the data, so accuracy is lower.
- **Label bias.** The labels encode a historical decision: a hiring model learns who was
  hired, not who was best.
- **Measurement bias.** The feature is a proxy: zip code stands in for income.
- **Deployment bias.** The model is used in a setting unlike its training one.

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

An **explainable** model is one whose output a person can account for. Two kinds:

- **Global.** What the model does in general: which features carry weight.
- **Local.** Why this decision, for this input: which features pushed it.

Two families of method:

- **Intrinsic.** The model is simple enough to read, such as a decision tree. The
  explanation is the model.
- **Post-hoc.** A black box, explained by a second method. **LIME** fits a simple model to
  one input's neighbourhood; **SHAP** assigns each feature a share of the output.

Post-hoc explanations approximate, can be unstable, and explain the model rather than the
world. A plausible explanation is not evidence the model is right.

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

# Local model: GPU runs 24/7 regardless of query volume
gpu_cost_per_hour = 0.50
monthly_gpu_cost = gpu_cost_per_hour * 24 * 30
print(f"Monthly local GPU cost: ${monthly_gpu_cost:.2f}")
```
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357-Fall2026/viz/#cs357-liascript-biasdata-2) <!-- code-viz link -->


Your policy has a structure, your project is mapped onto real frameworks, and you have numbers for what inference costs.  Now write.  Draft two sections of its final project's governance one-pager, one about data (section 5) and one about cost and routing, then trades them and reads the other team's draft the way an auditor would.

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
