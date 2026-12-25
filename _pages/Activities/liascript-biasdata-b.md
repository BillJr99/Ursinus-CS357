<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-biasdata-b.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# AI and Data Bias, Explainability, and Responsible Use: Part B

Part B covers intellectual property, privacy, governance, and the cost of inference.  Read
it on its own; Part A covers training data, bias, and explainability.

## 1. Who Owns the Data and the Weights

Three questions, usually asked as one:

- **Who owns the training data?** The licence of each source: a dataset's terms, a site's
  terms, and the law where it was collected.
- **Who owns the model?** The terms of the training and of the base model.
- **Who owns the output?** The least settled: licences differ, and many say nothing.

A **permissive** licence, such as MIT or Apache, allows use with attribution.  A
**copyleft** licence, such as GPL, requires that derivative works carry the same licence.
A model's licence and its training data's licence are different things, and both bind you.

## 2. What a Model Can Leak

- **Memorization.** A model reproduces a passage it was trained on, including a name or a
  key.
- **Membership inference.** An attacker learns whether a given record was in the training
  set.
- **Model inversion.** Repeated queries reconstruct a feature, such as a face.

The defences are **differential privacy**, which adds noise so no single record changes the
output much, and **federated learning**, which trains on devices and shares only weight
updates.  Both cost accuracy.

**GDPR** gives a person the right to access, correct, and delete their data, and an
explanation of an automated decision.  **HIPAA** protects health data in the United States.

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

## 3. Governance

Governance is the set of decisions outside the model:

- **Risk classification.** Which uses are high risk and need human oversight.
- **Approval gates.** What must be shown before a model ships: an evaluation, a
  documentation card, a red-team report.
- **Accountability.** Who is named responsible when the model is wrong.
- **Incident response.** What happens when a failure is found.

A **model card** states what a model was trained on, how it was evaluated, and where it
should not be used.  A **data sheet** does the same for a dataset.

## 4. The Cost of Inference

Three things move together:

- **Compute.** A larger model needs more operations per token and more memory.
- **Energy.** Power over time; the carbon follows the electricity source.
- **Latency.** A longer response arrives later, and the user experience sets a bound.

Three levers reduce the cost: **quantisation** (fewer bits per weight), **distillation** (a
small model trained to imitate a large one), and **caching** (answering a repeated query from
memory).

## 5. A Code Cell

This cell counts the tokens and the approximate cost of a request.

<!-- run: id=cs357-liascript-biasdata-2 viz=env -->
```python
# cost model for the Ursinus tutoring agent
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

# local model: the GPU runs 24/7 regardless of query volume
gpu_cost_per_hour = 0.50
monthly_gpu_cost = gpu_cost_per_hour * 24 * 30
print(f"Monthly local GPU cost: ${monthly_gpu_cost:.2f}")
```

## 6. Exercises

1. A dataset carries a copyleft licence and a model is trained on it.  What does the licence
   require of the model's distribution?
2. Name one way a model can leak a training record, and the defence for it.
3. A model card says a model should not be used for medical advice.  It is used anyway.  Who
   is accountable, and what happens next?
4. Quantisation halves the memory and costs two points of accuracy.  Distillation halves the
   latency and costs four points.  Choose one for a phone and one for a data centre.
5. Price 10,000 queries of 200 input and 100 output tokens, then again with a cache that
   answers 40 percent.

**Reflection.** Part B began with ownership and ended with cost.  Write one sentence that
connects the two, using a fact from the page.

## Further Reading

1. Dwork and Roth, *The Algorithmic Foundations of Differential Privacy* (2014).
2. Carlini et al., *Extracting Training Data from Large Language Models* (2021).
3. GDPR, Articles 13 to 15 and 22.
4. Strubell et al., *Energy and Policy Considerations for Deep Learning in NLP* (2019).
5. US Copyright Office, *Copyright and Artificial Intelligence* (2023-2025).
