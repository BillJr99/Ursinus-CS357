<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-biasdata.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# AI and Data Bias, Explainability, and Responsible Use: Part B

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

- **Who owns the training data?** The licence of each source: a dataset's terms, a site's
  terms, and the law where it was collected.
- **Who owns the model?** The terms of the training and of the base model.
- **Who owns the output?** The least settled: licences differ, and many say nothing.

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

- **Compute.** A larger model needs more operations per token and more memory.
- **Energy.** Power over time; the carbon follows the electricity source.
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

## Orders of Magnitude

**Training** a large language model is a one-time but enormous expenditure.  Estimates for GPT-3 (175B parameters) place training energy at approximately 1,287 MWh and carbon emissions at roughly 500 tonnes of CO$_2$ equivalent, about 125 transatlantic flights.  (The often-quoted "five cars over their lifetimes" comparison is a different estimate: Strubell, Ganesh, and McCallum (ACL 2019), for training a large Transformer with neural architecture search.)  The actual figure depends heavily on the grid carbon intensity (the grams of CO$_2$ emitted per kilowatt-hour) where training runs.

**Inference** at scale often exceeds training in total impact because it recurs with every query.  With hundreds of millions of queries per day, inference can become the dominant term.  Water compounds this: a widely cited 2023 estimate from UC Riverside researchers (Li et al., "Making AI Less 'Thirsty'") put the water cost of a GPT-3-era model at roughly a 500 mL bottle per 20-50 prompts, depending on when and where the model runs.

**Embodied carbon** (the emissions from manufacturing GPUs, servers, networking equipment, and undersea cables, before any of them are switched on) is usually excluded from AI carbon accounting.  Estimates put it at 50-80% of a data center's lifetime footprint for hardware-intensive workloads.

## Model 7: Carbon Cost Comparison

Every time you choose which model to use for a task (a frontier API, a local quantized model, a fine-tuned small model) you make an environmental decision, whether or not you think of it that way.  As you read the table, look for the ratio between the smallest and largest entries.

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

## From Measured Tokens to Energy, Carbon, and Cost

Your final project prices tokens you measured: Area 1 of the [Responsible AI Report](https://www.billmongan.com/Ursinus-CS357-Fall2026/Projects/FinalProject#the-responsible-ai-report-required-in-every-direction) requires input and output token counts for every evaluation run, converted to an energy, carbon, and dollar estimate whose assumptions are stated and sourced.  The counts come from OpenCode's token display or `opencode stats`, or from Ollama's `prompt_eval_count` and `eval_count`, as the *Agents That Talk, Observability, and Handoff Protocols* session and its [tutorial](https://www.billmongan.com/Ursinus-CS357-Fall2026/Tutorials/Observability#token-accounting-counting-what-every-call-spends) showed; the tutorial's `token_usage.csv` already holds tokens and seconds per call.  This step turns those columns into the three numbers.

Each conversion is one multiplication, and each multiplies by an assumption.  That is fine.  A hidden assumption is not.

- **Energy** is measured time times power: the seconds your machine spent generating (the sum of Ollama's `total_duration`, or `total_s` in the CSV) times its power draw under load.
- **Carbon** can be reached two ways, and you should do both.  Energy times your grid's carbon intensity is one.  Tokens times a per-token rate is the other, and the course already has rates: the deliberation harness's [`energy-profiles.json`](https://www.billmongan.com/Ursinus-CS357-Fall2026/files/agent-templates/deliberation-harness/config/energy-profiles.json) derives them from commonly cited per-query carbon bands, with its sources named in the file, and adds a share of the model's one-time training emissions whose denominator the file itself calls an assumption.  Its [`token_meter.py`](https://www.billmongan.com/Ursinus-CS357-Fall2026/files/agent-templates/deliberation-harness/tools/token_meter.py) does this arithmetic from an Ollama response.
- **Cost** is the same tokens priced at a comparable hosted model's published rate, the bill you avoided by running locally, plus the kilowatt-hours times the rate on your electricity bill.

Here is a two-agent run over ten tasks, as `summarize()` would report it.  Before you run the cell, predict whether the two carbon methods agree to within a factor of two.

<!-- run: id=cs357-liascript-biasdata-1 viz=env -->
```python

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

---

## Jevons Paradox: Why Efficiency Gains May Not Reduce Impact

Individually good decisions (use a smaller model, cache more queries, choose renewable energy) can add up to a collective outcome worse than if no one had tried to be efficient.  Efficiency enables expansion.  This is one of the most durable patterns in the history of technology, and there is no strong reason to expect AI to be exempt.  Knowing the paradox exists lets you design interventions that guard against it.

**Jevons paradox** is named for economist William Stanley Jevons, who documented in *The Coal Question* (1865) that more efficient steam engines in Victorian England did not reduce coal consumption; they increased it, because efficiency lowered the cost per unit of work, expanding the range of economically viable uses and the scale of deployment.  The pattern recurs across energy history: fuel-efficient cars increase vehicle miles traveled; LED lighting increases total light-hours consumed; efficient appliances are bought in larger numbers.

Applied to AI: as models become more capable and cheaper to run, the range of tasks they are applied to expands.  A 10x efficiency improvement met with a 20x increase in use produces a net doubling of total consumption.  Strong economic incentives push toward exactly this.

The Green AI movement (Schwartz et al., 2019 preprint; *Communications of the ACM*, 2020) proposed reporting the computational cost of a result, measured in floating-point operations (FLOPs), alongside its accuracy, so that efficiency is visible in the research community's incentive structure.  Adoption has been partial.

---

## Carbon Audit: One Student's AI Week

Sofia is a CS student working on a capstone project for one week.  Her AI use includes: 120 chat queries for coding assistance (frontier model API); 15 image generations for a presentation; 3 hours of code-completion suggestions via IDE plugin (frontier model); 2 documents summarized via a web interface; and one fine-tuned local model running on her laptop for 4 hours to experiment with a custom classifier.

| Activity | Queries or Duration | Estimated CO$_2$eq | Notes on the Estimate |
|---|---|---|---|
| Chat coding queries via frontier API | 120 queries | ~0.06 kg | Using ~0.5g per query as the working estimate; varies by model and grid |
| Image generations via cloud diffusion model | 15 images | ~0.045 kg | Using ~3g per generation; diffusion models are more compute-intensive per output than text |
| IDE code completion via frontier model | 3 hours continuous | ~0.03 kg | Estimate based on typical autocomplete query rate; continuous use adds up quickly |
| Document summarization via web interface | 2 documents | ~0.001 kg | Lightweight inference for short summarization tasks; cloud overhead dominates |
| Local model experiment on laptop | 4 hours of local inference | ~0.035 kg | Grid electricity cost with no data center cooling overhead; comparable to frontier API queries |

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

---

## 12. Exercises

1. A dataset carries a copyleft licence and a model is trained on it. What does the licence
   require of the model's distribution?
2. Name one way a model can leak a training record, and the defence for it.
3. A model card says a model should not be used for medical advice. It is used anyway. Who
   is accountable, and what happens next?
4. Quantisation halves the memory and costs two points of accuracy. Distillation halves the
   latency and costs four points. Choose one for a phone and one for a data centre.
5. Price 10,000 queries of 200 input and 100 output tokens, then again with a cache that
   answers 40 percent.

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
