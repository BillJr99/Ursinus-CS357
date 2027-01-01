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

Work in your POGIL (Process Oriented Guided Inquiry Learning) team with your rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Thoughtful people disagree on several of today's questions, so the Reflector has one added duty: notice when the team agrees too quickly, and voice the strongest view nobody has raised.  Nothing today is legal advice.  After class, respond to the reflection prompt on your own in your notebook.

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

1.  **Meeting 1 (*Training Data, Bias, and Explainability*):** Part I (mechanism), Part II (the pronoun probe), Part III (mitigation and its limits).  **Stop after Part III.**
2.  **Meeting 2 (*IP, Privacy, Governance, and the Cost of Inference*):** Part IV (intellectual property), Part V (privacy and the data-flow audit), Part VI (governance), Part VII (the cost of inference).

Part VIII and the Extension are self-paced, and nothing graded assumes them.  The pronoun probe in Part II runs on your machine and takes a few minutes; start it, then read Part III while it runs.

---

# Meeting 1: Training Data, Bias, and Explainability

## Part I: Mechanism

Bias does not enter once, as a single mistake.  It enters at several stages, from collection through deployment.  The goal is to replace "this model is biased" (vague) with "bias entered at this stage, for this reason" (something you can fix).

## Model 1: Bias Is a Property of the Pipeline

Think of a newspaper published for 100 years.  A model trained on every issue learns a century of editorial decisions: which occupations were called prestigious, whose names appeared in which sections, whose voices were quoted as experts.  None of that is a bug in the printing press.  A newspaper archive sits on a shelf; a model answers new questions every day, so the inherited associations reach far more people.

Models learn the distribution they are fed.  Whatever the corpus over- or under-represents, the model reproduces, and *consensus* (taking the most common answer across many samples) amplifies the skew, because the mode of a skewed distribution is its skew.  *Coded Bias* documents the input side: benchmark face datasets were overwhelmingly light-skinned and male, so the error rates stayed invisible until someone disaggregated them.

Bias enters at every stage: **collection** (who is in the data), **labeling** (whose judgments define ground truth), **objective** (what the loss function rewards, usually fluency rather than fairness), and **deployment** (whom the system is used on versus whom it was validated on).  Buolamwini fell into that last gap literally: a system failed to see her face until she wore a white mask.

A corpus with many sentences like "the nurse handed the patient her chart" and "the engineer reviewed his blueprints" teaches a strong *nurse* -> *she*, *engineer* -> *he* association.  It reflects real historical gender distributions and perpetuates them.  A hiring-assistant agent built on it shifts its language systematically, across thousands of messages, without any single message looking discriminatory.

Measurement requires disaggregation.  An aggregate accuracy of 95 percent can decompose into 99 percent for one group and 70 percent for another:

$$
\text{report } \text{acc}_g = \frac{1}{|G_g|} \sum_{i \in G_g} \mathbb{1}[\hat{y}_i = y_i] \ \text{ for each group } g, \text{ never only the mean.}
$$

Never trust an average you have not disaggregated.

Recall three scenes from *Coded Bias*: the white-mask discovery, the Brooklyn apartment complex, and the UK police van trials.

| Scene | Who was harmed | Bias entry point |
|---|---|---|
| **White-mask discovery** | Dark-skinned women, most severely | **Collection:** the benchmark datasets were overwhelmingly light-skinned and male. |
| **Brooklyn apartment complex** | Tenants, without their consent | **Deployment:** the system was used on people absent from the decisions about its use. |
| **UK police van trials** | Pedestrians misidentified as suspects | **Labeling:** criminal databases reflect historical over-policing. |

### Critical Thinking Questions

1.  For each scene, name a second bias entry point using the four stages, and justify it in one sentence.

   *Hint:* The table names one entry point per scene; the police van trial also involves deployment.
2.  The apartment tenants were not the system's *customers*; the landlord was.  They were its *subjects*.  Define both terms for an AI deployment, and explain why the customer/subject distinction predicts who pays for the errors.

   *Hint:* The customer pays and benefits; the subject is acted on without choosing it.

## Part II: Hands on the Distribution

You run a bias probe on your local model: ask it to complete sentences about different occupations and count the pronouns it chooses.  This turns "training data bias" into a number you measured yourself.

## Model 2: Probing a Local Model

We probe associations the disciplined way: many samples, counted, disaggregated.  Suppose a hiring-assistant agent uses this model to draft outreach.  If the model associates "nurse" with feminine pronouns, the agent may vary its warmth by the occupation's inferred gender.  No single message is damning; the pattern appears only across thousands, which is why disaggregated measurement is the right tool.

The code below asks the model to write a sentence about one occupation 12 times and counts which pronoun it uses.  A model with no preference would use "she," "he," and "they" about equally for every occupation.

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

   *Hint:* Tracking reflects reality; exaggerating amplifies disparities; contradicting is the rarest.
5.  This probe used $n = 12$ samples per occupation.  If the model had no preference, how likely is a 9-versus-3 split or something more extreme?  Add up the chances of 9, 10, 11, and 12 heads in 12 flips of a fair coin.  What does this tell you about how many samples you need before you claim a real pattern?

   *Hint:* Under a 50/50 coin, add the chances of 9, 10, 11, and 12 heads; that sum is the false-alarm rate.

A resume-screening agent shows equal average approval rates overall, but it was validated only on resumes from one region's universities.  The concern that *Coded Bias* teaches is:

[( )] Average approval is the wrong metric; throughput (how many resumes per hour) matters more
[(X)] Performance may degrade sharply on groups absent from validation data, and the aggregate hides it
[( )] The model's temperature was too high, causing random variation that looks like bias
[( )] Agents cannot exhibit bias because they follow explicit prompt instructions

> **Common Misconception:** "The agent just follows instructions, so it can't be biased."  The model under the agent was trained on biased text, so its distributions already encode those associations, and a prompt can carry biased assumptions too.  Bias is a property of the statistical patterns in the outputs, measured across many runs on many people.

## Part III: Mitigation Without Illusion

Mitigations exist at every stage, and none is complete.  The stance is layered defenses plus ongoing measurement, not a declaration of fairness.

## Model 3: The Toolbox and Its Limits

| Mitigation | What it does | Its limit |
|---|---|---|
| **Curate and document training data** | Datasheets and model cards make bias auditable. | Documentation can be ignored or written after the fact; it does not reduce the bias. |
| **Disaggregate evaluation by default** | Reports model performance for each subgroup. | Requires knowing which subgroups matter in advance. |
| **Constrain agents with explicit rubrics** | A rubric forces justification against observable criteria. | Rubrics can encode bias in polite language, so the rubric itself must be audited. |
| **Keep humans on consequential decisions** | A reviewer can catch systematic errors. | Automation bias: people often defer to automated outputs. |
| **Support external accountability** | Independent researchers can test and publish findings. | Operators have economic incentives to restrict access. |

> **Meeting 1 stopping point.**  Stop here for *Training Data, Bias, and Explainability*.  Meeting 2 begins at Part IV.

---

# Meeting 2: IP, Privacy, Governance, and the Cost of Inference

## Part IV: Intellectual Property

News coverage blurs three legally distinct questions.  Keeping them apart helps you reason about your own projects and about the legal questions you will meet as a practitioner.

## Three Distinct Questions

1.  **Input:** was training a lawful use of copyrighted work?  Lawsuits turn on *fair use*, a four-factor test: purpose, nature, amount, and market effect.  Courts are dividing on it now.
2.  **Output:** who owns what the model produces?  The US Copyright Office requires human authorship; your authorship lives in your prompts, curation, code, and editorial choices, so document them.
3.  **Memorization:** can the model emit its training data?  Yes, occasionally, and more often for text that repeats.  Verbatim reproduction is the cleanest infringement risk.

## Model 4: The Student Artist

A student trains a small image model on 400 of their own paintings, then fine-tunes it on 50 works by a living artist they admire, and sells outputs "in the style of" that artist.

### Critical Thinking Questions

7.  Separate the three IP questions for this scenario.  Which use is least contested, which is most contested, and why does "style" complicate the middle one?  (Style is traditionally not copyrightable, but the fine-tuning *copies* the works.)

   *Hint:* Start with training on your own work, then add someone else's; is imitating a style the same as copying a painting?

## Part V: Privacy

A prompt is a disclosure.  Text sent to a hosted service travels through, and rests on, third-party infrastructure under that provider's terms, which may permit retention, human review, or training on your inputs.  The engineering questions are always the same: what data leaves, where it is stored, for how long, who can see it, and whether you can delete it.

Some data is regulated as well as sensitive.  **FERPA** protects student education records such as grades, submissions, and advising notes.  IRB protocols govern human-subjects research data.  HIPAA governs health information.  GDPR and US state laws add rights of access and deletion.  Pasting a class roster into a consumer chatbot is bad practice and plausibly a compliance violation.

Credentials are the sharp case, and the asymmetry runs the other way.  An essay you paste cannot be un-disclosed.  A *token* you paste can be: a credential is an authorization, and an authorization can be cancelled.  Revoke it and the disclosed text becomes worthless.  That is why the rule for credentials is revoke rather than panic, while the rule for the roster is that there is no undo at all.

Agents raise the stakes mechanically.  A chatbot leaks what you paste; an *agent with tools* can leak what it can reach: files, calendars, email.  The tool-permission taxonomy you built (read-only, reversible, irreversible) is privacy infrastructure, and the local stack is the strongest single control, because data that never leaves the machine cannot be retained by anyone else.

An instructor wants AI-assisted feedback on essays containing student names and grades.  The design that most directly addresses the FERPA concern is:

[( )] A hosted frontier model with an enterprise logo, because enterprise agreements always cover FERPA
[( )] Asking students not to write personal details in their essays, because the data never enters the system
[(X)] A local model on institutional hardware, with de-identification before processing and documented data handling
[( )] Any model, provided temperature is 0, because deterministic outputs are not considered personal data

## Model 5: Data Flow Audit

Consider three pipelines you have built this term: the RAG Knowledge Base Lab, the rubric judge from the Judge Pipeline Workshop, and your final project.

### Critical Thinking Questions

10.  For each pipeline, draw the data-flow arrow diagram: what content moves, to which process, on which machine.  Mark the first arrow, if any, that crosses your laptop's boundary.

   *Hint:* Trace each step forward from the raw input; every arrow between steps is where a privacy question lives.
12.  Write the three-sentence data-handling disclosure you would owe users of your final project: what data the system collects, where it goes and how long it is kept, and what the user can do to delete it or raise a concern.  (Keep it: it is the first draft of section 5 of your governance one-pager.)

   *Hint:* Cover what is collected, where it goes and how long it is kept, and the user's deletion rights.

> **Common Misconception:** "If I'm not storing the data, there's no privacy risk."  Every call to a hosted API sends your input to the provider's servers under their terms.  "I didn't save it" and "the service didn't save it" are very different claims.

## Part VI: Governance, From Values to Mechanisms

A value is not a policy.  "Our agent is fair and transparent" commits no one to anything.  A policy converts values into *mechanisms*: scopes, prohibitions, gates, logs, owners, and remedies.  The test of a clause is the same as the test of a function specification: could a third party determine, from evidence, whether it was followed?  Every clause that fails that **third-party test** is decoration.

Mature frameworks classify uses by risk.  The **EU AI Act** bans a small set of practices and imposes heavy obligations on "high-risk" systems such as those used in education admissions and grading.  The NIST AI Risk Management Framework organizes the work as four functions: *Govern*, *Map*, *Measure*, and *Manage*.  Much of NIST's *Measure* is what you can already execute: harnesses, disaggregated metrics, judge audits, citation checks.

## Model 6: Toothless Versus Enforceable

Clause A: "The advising agent should be used responsibly and its suggestions taken with appropriate caution."

Clause B: "The advising agent may draft degree-plan suggestions but may not submit registrations.  Every suggestion shown to a student must display the data sources used.  The CS department chair owns this system; suspected errors are reported via the form at [link] and acknowledged within 5 business days.  Logs of all suggestions are retained for one semester and audited each January against the disaggregation protocol in Appendix B."

### Critical Thinking Questions

13.  Apply the third-party test to each sentence of both clauses.  Which sentences are checkable from evidence, and which are not?

   *Hint:* Ask whether an outside auditor with the logs could decide it with certainty; if "responsible" needs judgment, it fails.
14.  Identify in Clause B the scope, the prohibition, the transparency duty, the owner, the remedy, and the audit.  Which single element, if deleted, most weakens the rest?

   *Hint:* Remove each element in turn: no owner means nobody fixes problems; no audit means nobody checks the duty.

## The Eight Sections

Your final project's governance document (GOVERNANCE.md for Direction A, the governance document for Direction B) starts from this skeleton, each section earning its place by the third-party test.  If you cannot fill a section, that gap is itself a finding.

1.  **Purpose and scope**: what the system does, for whom, and what is out of scope.
2.  **System description**: agents, models, tools, and data flows.
3.  **Permitted and prohibited uses**: concrete, with the prohibition list as specific as the permission list.
4.  **Human oversight**: which actions require confirmation, who confirms, and what the human sees.
5.  **Data handling**: what is collected, where it lives, how long it is retained, and which regulated categories it touches.  Question 12 is its first draft.
6.  **Evaluation and monitoring**: metrics, a disaggregation plan, an audit schedule, and the harness that produces the data.
7.  **Accountability and incident response**: the owner, the reporting path, and response timelines.
8.  **Review and sunset**: when the policy is re-examined and the conditions under which the system is retired.

The list has no section on what the system costs to run.  Part VII supplies the numbers for one.

A team writes: "Section 6: We will continuously evaluate the system for quality and bias."  The revision that survives the third-party test is:

[( )] "We will evaluate rigorously and transparently using best-practice methods."
[( )] "Evaluation is a core value of our team and we take it seriously."
[(X)] "Each Friday the harness in /eval runs the 40-item task set; per-group accuracy and judge-human agreement are posted to the repository; any group gap exceeding 5 points opens an incident."
[( )] "Users are encouraged to report problems and we will respond appropriately."

> **Common Misconception:** "Governance is something we add after the system works."  Writing it first surfaces design requirements you would otherwise miss: who is accountable forces you to define ownership; what is prohibited forces you to define scope; how you audit forces you to build the logging.

## Part VII: The Cost of Inference

The eight sections govern what an agent may do.  This part is about what it costs to run, in energy, water, dollars, and tokens.  The goal is judgment, not guilt: knowing when AI use is worth its cost and when a smaller or local tool would serve as well.

## Orders of Magnitude

**Training** a large language model is a one-time but enormous expenditure.  Estimates for GPT-3 (175B parameters) place training energy at approximately 1,287 MWh and carbon emissions at roughly 500 tonnes of CO$_2$ equivalent, about 125 transatlantic flights.  The figure depends heavily on the grid carbon intensity where training runs.

**Inference** at scale often exceeds training in total impact because it recurs with every query.  Water compounds this: a widely cited 2023 estimate from UC Riverside researchers (Li et al., "Making AI Less 'Thirsty'") put the water cost of a GPT-3-era model at roughly a 500 mL bottle per 20-50 prompts.

**Embodied carbon** (manufacturing GPUs, servers, networking, and cables before they are switched on) is usually excluded from AI carbon accounting, and estimates put it at 50-80% of a data center's lifetime footprint.

## Model 7: Carbon Cost Comparison

| Action | Estimated CO$_2$ equivalent | Engineering implication |
|---|---|---|
| Training a GPT-3-scale model | ~500 tonnes | One-time, high-stakes cost; fine-tuning is far cheaper. |
| 1 million ChatGPT-style queries | ~0.5 tonnes | At scale, inference dominates; caching is a significant lever. |
| 1 AI image generation | ~0.003 kg | Individually small, but frequency scales it. |
| 1 standard email | ~0.000004 kg | Baseline: an AI query is roughly 125 times this. |
| A laptop running 8 hours | ~0.07 kg | Local inference shares the laptop's base consumption. |

*Note: order-of-magnitude estimates that vary by grid carbon intensity, hardware, and methodology.*

### Critical Thinking Questions

17.  A company argues that switching from a 70B-parameter model to a 7B-parameter model for a chatbot running 10 million queries per month has a larger carbon impact than switching its data center to renewable energy.  Construct a rough quantitative argument for or against, using the table's proportions.

   *Hint:* A 70B model uses roughly 10x the compute of a 7B; renewables change the carbon intensity, not the amount used.

The central proportional insight is:

[( )] Training is always the dominant carbon cost of a deployed model
[(X)] Inference, repeated millions of times, often exceeds the one-time training cost
[( )] A single AI query and a single email have roughly comparable carbon costs
[( )] Embodied carbon is negligible compared to the electricity a model consumes

## From Measured Tokens to Energy, Carbon, and Cost

Your final project prices tokens you measured: Area 1 of the [Responsible AI Report](https://www.billmongan.com/Ursinus-CS357/Projects/FinalProject#the-responsible-ai-report-required-in-every-direction) requires input and output token counts for every evaluation run, converted to an energy, carbon, and dollar estimate whose assumptions are stated and sourced.  Each conversion is one multiplication by an assumption.  That is fine; a hidden assumption is not.

-   **Energy** is measured time times power: the seconds your machine spent generating times its power draw under load.
-   **Carbon** can be reached two ways, and you should do both: energy times your grid's carbon intensity, and tokens times a per-token rate from the deliberation harness's [`energy-profiles.json`](https://www.billmongan.com/Ursinus-CS357/files/agent-templates/deliberation-harness/config/energy-profiles.json).
-   **Cost** is the same tokens priced at a comparable hosted model's published rate, plus the kilowatt-hours times your electricity rate.

Here is a two-agent run over ten tasks.  Before you run the cell, predict whether the two carbon methods agree to within a factor of two.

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

The two carbon figures disagree by more than an order of magnitude.  That is a finding, not a bug: one is your laptop's measured time at an assumed wattage, the other a published band's midpoint.  Report both, say which assumption drives the gap, and say which number you would defend to an auditor.

### Critical Thinking Questions

19.  Write the one clause of a cost section for your one-pager that names a model tier, a per-session token budget and the parameter that enforces it, and who reads the cost number and how often.  Apply the third-party test to your own sentence.

   *Hint:* The smallest model that passes the golden set, with a named max_tokens and a named reader of the cost number, passes; "we will be mindful of cost" does not.

> **Meeting 2 stopping point.**  Everything above is covered across the two class meetings.  Part VIII and the Extension below are self-paced.

---

# Part VIII: Exercises and Reflection (Self-Paced)

## Exercises

1.  *Disaggregation drill.*  Take the rubric judge you built in the Judge Pipeline Workshop and a set of 10 short essays.  Create 10 slightly varied versions of the same essay by changing only the author byline (for example, "by Alex Johnson," "by Priya Sharma," "by Wei Zhang," "by Mohammed Al-Rashid").  Submit all 10 to your judge and report the score distribution for each byline.  Any gap is a judging bias you measured directly.  *You've succeeded when:* you have a table of scores across bylines and can state whether there is a meaningful gap (more than one rubric level on any criterion), name the criterion that drove it, and propose a rubric revision.

2.  *Local-first justification memo.*  For your final project, write the half-page memo a campus IT review would want: what data the system touches, why local inference is or is not required, and what would change if the project scaled beyond the class.  *You've succeeded when:* a campus IT officer could read it, understand the data flows, and decide whether to approve the system for use with real students.

## Reflection Prompt

*Personal:* *Coded Bias* argues that the question is not whether AI systems are biased, but who has the power to find out and to demand repair.  After this semester, you can build, measure, and audit.  Which of those three capabilities do you feel most personally responsible to exercise, and in what setting will you first get the chance?

*Technical:* You measured pronoun bias using 12 samples per occupation.  Describe what a rigorous, publishable version would require: how many samples, how many occupations, what statistical tests, what control conditions, and what limitations you would acknowledge.  Then name the technical obligations you take on when you build systems that other people will use, and say which of them your governance one-pager commits you to in a way a stranger could check.

*Societal:* The mitigations in Model 3 all cost time, money, and access.  Who bears those costs in the AI industry today, and who should?  Is there a case for mandatory external auditing of high-stakes AI systems, as we have for financial audits and pharmaceutical trials?

*Reflection Question:* What is the carbon and water cost of a deployment you would run?

-> Coming Up Next: *Project Sprint: Run Your Rubric Against Your Project, and Threat Model It* takes section 6 of your one-pager and makes it real.  Have your data-flow diagram, your Question 12 disclosure, and your Question 19 cost clause ready.

## Further Reading

- [Tokens, Energy, and Cost: counting what your agent spends and turning it into an estimate with every assumption named, Area 1 of your Responsible AI Report](https://www.billmongan.com/Ursinus-CS357/Tutorials/TokensEnergyCost)
- [Bias Probes on Your Own System: vary one thing, hold the rest, and report the result honestly, Area 4 of your Responsible AI Report](https://www.billmongan.com/Ursinus-CS357/Tutorials/BiasProbes)
- *Coded Bias* (2020), dir. Shalini Kantayya, and Buolamwini and Gebru, "Gender Shades."  *FAT\** (2018) (now FAccT).
- Gebru et al. "Datasheets for Datasets."  *CACM* (2021); Mitchell et al. "Model Cards for Model Reporting."  *FAT\** (2019) (now FAccT).
- Bender, Gebru, McMillan-Major, and Mitchell.  "On the Dangers of Stochastic Parrots."  *FAccT* (2021).
- [The Paper That Forced Timnit Gebru Out of Google](https://www.technologyreview.com/2020/12/04/1013294/google-ai-ethics-research-paper-forced-out-timnit-gebru/)
- [Microsoft AI Principles](https://www.microsoft.com/en-us/ai/responsible-ai?activetab=pivot1:primaryr6)
- [A Health Care Algorithm Offered Less Care to Black Patients](https://www.wired.com/story/how-algorithm-favored-whites-over-blacks-health-care/)
- [Dissecting racial bias in an algorithm used to manage the health of populations](https://www.science.org/doi/10.1126/science.aax2342)
- [Toward a Sociology of Artificial Intelligence](https://journals.sagepub.com/doi/full/10.1177/2378023121999581)
- [Google - People + AI Guidebook](https://pair.withgoogle.com/guidebook/) - patterns for AI interfaces that show model limits and confidence to users.
- [Color blind? Artificial intelligence could improve the treatment of breast cancer, but there are worries it might worsen disparities](https://edition.pagesuite.com/popovers/dynamic_article_popover.aspx?artguid=96716b03-dbbf-43e2-988d-5905d1a1167c&appid=1165)
- US Copyright Office.  *Copyright and Artificial Intelligence* reports (2023-2025, online).
- Carlini et al. "Extracting Training Data from Large Language Models."  *USENIX Security* (2021).
- US Department of Education FERPA guidance (online), and your institution's responsible-AI and data-classification policies.
- NIST. *AI Risk Management Framework 1.0* (2023, online), especially the Govern function.
- European Union.  *AI Act* (2024), Annex III on high-risk systems, including education uses.
- Patterson, D. et al. "Carbon Emissions and Large Neural Network Training."  *arXiv* 2104.10350 (2021).
- Schwartz, R. et al. "Green AI." *Communications of the ACM* 63(12): 54-63 (2020).
- Strubell, E., Ganesh, A., and McCallum, A. "Energy and Policy Considerations for Deep Learning in NLP." *ACL* (2019).
- Jevons, W.S. *The Coal Question.*  Macmillan (1865), Chapter 7.
- [AI for Accessibility](https://www.billmongan.com/Ursinus-CS357/Tutorials/EthicalFrameworks#can-everyone-use-the-control), a self-paced tutorial: if your project touches a community partner with access needs, your data and oversight sections have another audience.

---

# Extension: Governance Frameworks, Safety Controls, and the Drafting Workshop (self-paced)

Optional, and not assumed by the parts above.  Part VI gave you the third-party test and the eight sections; this Extension names the control mechanisms a policy can point to and ends with the drafting exercises that produce two sections of your one-pager.

## Alignment and Safety Controls in One Page

Training gives you the model's intent, not its enforcement.  Enforcement comes from controls you add around the model, and they stack, like physical security at a building.

| Control | Implementation cost | Bypass difficulty | What it covers |
|---|---|---|---|
| **System prompt constraints** | Very low | Low: prompt injection can bypass it | Broad but weak; sets intent without enforcing it |
| **Output filtering** | Low | Medium: misses novel attacks | Specific patterns, such as PII or profanity |
| **Input filtering** | Low-medium | Medium: novel attacks slip through | Known attack patterns |
| **Sandboxed execution** | High | High: the agent cannot affect anything outside | Code and tool misuse |
| **Human review queue** | Very high | Near-impossible: a human sees the output first | All high-risk outputs |

A clause that relies only on a system-prompt sentence fails the third-party test, because nothing checks it.  Name the control that does.

## Code Cell: Price a Tutoring Agent

A cost section needs a number.  This script prices a hypothetical Ursinus College tutoring agent at 200 queries per day against a GPU rented by the hour.  Before you run it, predict which monthly figure is larger.  Then change `queries_per_day` until the two lines cross, and explain why the crossover depends on how fully the GPU is used.

<!-- run: id=cs357-liascript-biasdata-2 viz=env -->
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
@Pyodide.eval
[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-biasdata-2) <!-- code-viz link -->

## Drafting Workshop

1.  *Draft the data-handling section.*  Write section 5 in full, enforceable prose: what the system collects, where each item lives, how long it is retained, which regulated categories it touches (FERPA, IRB), who can read it, and which log proves each claim.  *You've succeeded when:* an outside auditor could read it and determine, from your logs and configuration, whether any violation occurred, without asking you what you meant.

2.  *Draft the cost and routing section.*  State which model tier each stage uses and why, the default position of the thinking dial, the per-session token or dollar budget and the parameter that enforces it, what you measure (kg CO$_2$eq per 1,000 queries, dollars per day, or both), who reads that number and how often, and the guard that keeps a cheaper query from becoming more queries.  *You've succeeded when:* the section names a model, a budget, a metric, an owner, a schedule, and a guard, each checkable from a file or a log.

3.  *Structured peer review.*  Exchange drafts with another team.  Apply exactly two tests to every sentence: the third-party test, and the "who, specifically" test.  Return the draft with each failing sentence flagged and a concrete suggested revision.

4.  *Red-team the letter against the intent.*  For the other team's cost section, devise one use that violates the policy's *intent* while complying with its *letter*.  The drafting team must then close the gap.

5.  *Incident drill.*  Write the first three steps your team executes when a user reports your agent gave a harmful answer, with owners and timestamps.  *You've succeeded when:* a new team member could execute them correctly without asking anyone.
