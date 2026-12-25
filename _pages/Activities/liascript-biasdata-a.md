<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357-Fall2026/gh-pages/_pages/Activities/liascript-biasdata-a.md

import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# AI and Data Bias, Explainability, and Responsible Use: Part A

Part A covers training data, bias, and explainability.  Read it on its own; Part B covers
intellectual property, privacy, governance, and the cost of inference.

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

A model learns its training data, and the training data is a sample of the world taken by
particular people with particular tools.  Three things shape the model:

- **Coverage.** Which cases were collected.  A face dataset built in one country
  under-represents everyone elsewhere.
- **Label quality.** Who labelled it, and against what instruction.
- **Provenance.** Where it came from and what permission covers it.

Bias accumulates: data, label, model class, objective, threshold, deployment.  Auditing only
the model audits the last of seven steps.

**Reflection.** Take a model you use often.  Write down one thing you know about its training
data and one thing you do not.  Then name the step in the pipeline where your missing fact
would be decided.

## 2. What Bias Looks Like

Bias is a systematic difference in outcome between groups the system should treat alike.
Four shapes:

- **Under-representation.** A group is a small share of the data, so accuracy is lower.
- **Label bias.** The labels encode a historical decision: a hiring model learns who was
  hired, not who was best.
- **Measurement bias.** The feature is a proxy: zip code stands in for income.
- **Deployment bias.** The model is used in a setting unlike its training one.

A **confusion matrix** counts true positives, false positives, true negatives, and false
negatives.  **Accuracy** is the share correct.  A model can be accurate and still treat two
groups differently, because accuracy ignores how the errors are distributed.  **Selection
rate**, **false positive rate**, and **false negative rate**, computed per group, expose it.

**Reflection.** A model has 95 percent accuracy and a false positive rate twice as high for
one group.  Is that unfair?  Say which fact would settle it.

## 3. A Pipeline With Five Places Bias Enters

1. **Collection** decides coverage.
2. **Labelling** decides what the labels mean.
3. **Feature selection** decides what the model can see.
4. **Objective and threshold** decide which errors cost more.
5. **Monitoring** decides whether drift is noticed.

## 4. Explainability

An **explainable** model is one whose output a person can account for.  Two kinds:

- **Global.** What the model does in general: which features carry weight.
- **Local.** Why this decision, for this input: which features pushed it.

Two families of method:

- **Intrinsic.** The model is simple enough to read, such as a decision tree.  The
  explanation is the model.
- **Post-hoc.** A black box explained by a second method.  **LIME** fits a simple model to
  one input's neighbourhood; **SHAP** assigns each feature a share of the output.

Post-hoc explanations approximate, can be unstable, and explain the model rather than the
world.  A plausible explanation is not evidence the model is right.

## 5. A Code Cell

This cell reproduces the selection-rate and false-positive-rate comparison.  Run it, change
the threshold, and read the table.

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

## Case Table

| Scene | Setting | Who was harmed | What the system got wrong | Bias entry point |
|---|---|---|---|---|
| **White-mask discovery** | MIT Media Lab research study | Dark-skinned women, most severely | Facial analysis systems failed to detect Buolamwini's face until she wore a white mask.  Error rates for dark-skinned women were more than 10x higher than for light-skinned men. | Collection: the benchmark datasets used for training and testing were overwhelmingly light-skinned and male, so the system was never validated on the group it failed. |
| **Brooklyn apartment complex** | Residential building, New York | Tenants, without their consent | The landlord installed a facial recognition entry system.  Tenants (disproportionately people of color) became subjects of a surveillance system they did not choose and could not opt out of. | Deployment: the system was used on a population (low-income renters) who were absent from the decisions about its use.  They bore the risk while the landlord captured the benefit. |
| **UK police van trials** | Public streets, London | Pedestrians misidentified as suspects | Real-time facial recognition run from police vans misidentified innocent people as wanted individuals at high rates, particularly people of color. | Labeling: the criminal databases used as "ground truth" for suspect identification reflect historical over-policing of certain communities, which writes those inequities into the model's definition of a suspect. |

### Critical Thinking Questions

1.  For each scene, name the bias entry point using the four stages (collection, labeling,
    objective, deployment).  Justify it in one sentence.  Some scenes have more than one.
2.  The tenants were the system's *subjects*, not its *customers*.  Define both, and say
    why the distinction predicts who pays for the errors.
3.  The film predates modern LLM (Large Language Model) agents.  For each scene, describe
    its nearest 2026 agentic analogue, where an agent takes consequential actions rather
    than only classifying.

## Mitigations

| Mitigation | What it does | Its limit |
|---|---|---|
| **Curate and document training data (datasheets, model cards)** | Records who is in the data, who is absent, and what the known limitations are.  This makes bias auditable rather than hidden. | Documentation can be ignored, falsified, or written after the fact.  A datasheet does not reduce bias in the data; it only makes the bias visible to those who read it. |
| **Disaggregate evaluation by default** | Reports model performance for each demographic subgroup rather than only the overall average.  This practice would have revealed the facial recognition failures before deployment. | Disaggregation requires knowing which subgroups matter, which requires thinking in advance about who the system will be used on.  Systems are often evaluated on a convenient test set, not a representative one. |
| **Constrain agents with explicit rubrics** | A rubric that scores qualifications is harder to skew than an agent judging "general fit," because the rubric forces the agent to justify each decision against observable criteria. | Rubrics can encode bias in polite language.  "Strong communication skills" can be a proxy for accent or dialect.  "Cultural fit" is notoriously unverifiable.  The rubric must itself be audited. |
| **Keep humans on consequential decisions** | A human reviewer on high-stakes decisions (hiring, lending, medical triage, parole) can catch systematic errors the model makes, especially if the human is not simply rubber-stamping the model's output. | Human reviewers bring their own biases.  Studies of "automation bias" (reviewed by Parasuraman and Manzey, *Human Factors*, 2010) find that people often defer to automated outputs, even when other information contradicts them. |
| **Support external accountability and auditing** | Lets independent researchers (like Buolamwini) test the system, publish findings, and demand repairs, rather than relying only on vendor self-audits. | Operators have economic incentives to restrict access to auditors.  Buolamwini's audit succeeded because she obtained the commercial software herself; most researchers cannot do this at scale. |

## 6. Exercises

1. A loan model's false negative rate is the same for two groups, but its false positive
   rate differs.  Which group is harmed, and what does the bank say in its defence?
2. A hospital's triage score is used in a second hospital with a different patient mix.
   Name the bias shape and one measurement that would show it.
3. LIME and SHAP both explain a black-box model.  Give one thing each can say that the other
   cannot, and one thing neither can say.
4. A team improves accuracy by adding a feature that is a proxy for a protected class.  Is
   the model better?  Answer in terms of the five pipeline steps.
5. Write the confusion matrix for a model with 100 cases, 40 positives, 8 false positives
   and 6 false negatives.  Compute accuracy, selection rate, and both error rates.

**Reflection.** Choose the exercise you found hardest.  State the sentence in the page that
would have made it easy, and say why it was not the sentence you first read.

## Further Reading

1. Barocca and Selber, *Gender Shades* (2018).
2. Buolamwini and Gebru, *Gender Shades: Intersectional Accuracy Disparities in Commercial
   Gender Classification* (2018).
3. Mitchell et al., *Model Cards for Model Reporting* (2019).
4. Gebru et al., *Datasheets for Datasets* (2021).
5. Bender et al., *On the Dangers of Stochastic Parrots* (2021).
