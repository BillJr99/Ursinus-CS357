---
title: AI and Data Bias, Explainability, and Responsible Use
---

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

<!-- run: cs357-biasdata-rates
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

<!-- run: cs357-biasdata-cost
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
