<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS357/gh-pages/_pages/Activities/liascript-evaluatingoutputs.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Hallucinations and Evaluating Agent Outputs

A model that writes fluently can be fluently wrong.  In *The Karpathy Loop and the Gauntlet Loop* you scored each round of an agent's work against a rubric you wrote first.  Today you take up the case that defeats a rubric: an output whose criteria all pass and whose content is still false.  A **hallucination** is a model output that is confident and fluent but false.  This module explains why next-token prediction produces hallucinations, sorts them into three types that need three different fixes, and builds your first evaluation harness: a program that scores a model on questions with known answers.  An agent you cannot measure is an agent you cannot trust or improve.

## Directions and Group Roles

Work in your POGIL team with your rotated roles (**Manager**, **Recorder**, **Presenter**, **Reflector**).  Think each question through on your own first, then talk it over.  The Recorder posts your answers to the Class Activity Questions board; the Presenter reports out where you disagreed.  After class, answer the reflective prompt in your notebook.

## Key Concepts

| Term | Plain-English Definition | Example You'll See Today |
|------|--------------------------|--------------------------|
| Hallucination | A model output that is confident and fluent but false.  Training rewarded plausible text, and plausible is not always true | A fabricated but well-formatted academic citation, complete with volume, issue, and page numbers |
| Factual hallucination | The model asserts something false about the world, with no source document in play | Claiming that a real journal published an article that does not exist |
| Faithfulness hallucination | The model contradicts, or adds to, a source document you gave it; the type retrieval-augmented systems produce most often | Summarizing a paragraph and adding a detail that was not in the original text |
| Reasoning error | The model has the right facts but combines them with bad logic | Knowing the speed of sound but computing travel time by multiplying instead of dividing |
| Evaluation harness | A program that runs a model on a fixed set of questions with known answers, scores the responses automatically, and records results so anyone can rerun them | The `tasks` list and scoring loop in today's code cell |
| Exact-match accuracy | Scores 1 when the response contains the correct answer string and 0 otherwise; simple and objective, strict about phrasing | "The answer is Canberra" passes for gold "canberra"; "the Australian capital" fails although it is correct |

## Today's Plan

Anything marked self-paced is for outside class, and nothing graded assumes it.

1. Part I, why models hallucinate, mechanism first
2. Part II, build the tiny evaluation harness
3. Part IIb, design the benchmark your evaluation work will keep needing
4. Part III, two exercises and the reflection prompt

---
# Part I: Why Models Hallucinate

Hallucination is a predictable result of how language models are trained, not a bug someone can patch.  Learn the mechanism, then sort hallucinations into three types.  Each type calls for a different fix.

## 1.  Fluency Is the Objective, Truth Is Not

Training rewards text that sounds right, and nothing in the objective checks whether the text is true.  Picture a writing student who earns credit whenever an essay *sounds* expert: correct grammar, confident tone, the right vocabulary.  That student soon writes convincing prose on topics they know nothing about, because the grade never depended on the facts.  A language model is that student at enormous scale.  The analogy stops here: the student could look the facts up if asked, while the model has no separate store of verified facts to consult.

In symbols, training maximizes the probability of each next token given the tokens before it, $\max \sum_t \log P(x_t \mid x_{<t})$, and that expression never mentions truth.  When the context looks like confident factual writing, the most probable continuation is more confident factual-sounding text, whether or not a real fact stands behind it.

Hallucinations cluster where training data is thin: specific citations, niche biographies, exact recent statistics, obscure local facts.  The model fills the gap by interpolating between patterns it has seen, and interpolation between facts is often fiction.  That tells you *where* to check hardest.

Three types call for three fixes.  A *factual hallucination* asserts something false about the world; the fix is retrieval or tool use.  A *faithfulness hallucination* contradicts, or adds to, a source document you supplied; the fix is strict grounding and retrieval-augmented generation.  A *reasoning error* combines correct facts with invalid logic; the fix is chain-of-thought prompting or a critique agent.

---

## Model 1: The Confident Citation

A student asks a local model for three peer-reviewed sources on a niche topic.  The model answers: "See Hartman, R. (2018).  *Tidal Dynamics of Inland Estuaries*, Journal of Coastal Research, 34(2), 211-228."  The journal is real; the article does not exist; the author's name appears in the training data elsewhere.  Every part looks plausible on its own, which is why it is hard to catch without checking.

### Critical Thinking Questions

1.  Use the training objective to explain why every individual part of that citation (author format, journal, year, page range) looks plausible even though the whole citation is fabricated.

   > *Hint:* The model learned the citation pattern, not the facts.

2.  Which category is it: factual, faithfulness, or reasoning?  If you had given the model a PDF of real papers first, what category would the errors move to?

   > *Hint:* With a source document, summarizing errors become faithfulness errors.

---

# Part II: Building a Tiny Evaluation Harness

"It seems pretty good" is not an engineering standard.  In this part you write a minimal evaluation harness you can reuse on any agent you build this semester.

## 3.  Measure Before You Trust

Before you trust an agent in a real application, you need to know where it succeeds and fails as a number rather than an impression.  The code below is a minimal version of the infrastructure behind every published benchmark: five fixed questions, temperature 0.0, a fixed seed, and a substring check for the correct answer.  Read it before you run it; you will critique both the scoring rule and the task set.

## Code Cell

> **Runs on your machine, not here.**  This cell talks to the Ollama server on your own laptop at `localhost:11434`, which a web page has no route to.  Copy it into your course container and run it there.

<!-- run: id=cs357-liascript-evaluatingoutputs-1 viz=agent record -->
```python
import requests

def chat(prompt, model="llama3.2"):
    try:
        r = requests.post("http://localhost:11434/api/chat", json={
            "model": model, "stream": False,
            "options": {"temperature": 0.0, "seed": 42},
            "messages": [{"role": "user",
                          "content": prompt + " Respond with only the answer, no explanation."}]},
            timeout=120)
        return r.json()["message"]["content"].strip().lower()
    except Exception as e:
        print(f"[evaluating:chat] {e}")
        import traceback; traceback.print_exc()
        return ""

tasks = [
    ("What is the capital of Australia?", "canberra"),
    ("What year did the Apollo 11 mission land on the Moon?", "1969"),
    ("Who wrote the novel Frankenstein?", "mary shelley"),
    ("What is 17 * 24?", "408"),
    ("In what year was Ursinus College founded?", "1869"),
]

correct = 0
for q, gold in tasks:
    pred = chat(q)
    hit = gold in pred
    correct += hit
    print(f"{'PASS' if hit else 'FAIL'} | {q} -> {pred!r} (expected {gold!r})")

print(f"\naccuracy = {correct}/{len(tasks)} = {correct/len(tasks):.2f}")
```
**You should see.**  Five PASS/FAIL lines, one per question, and an accuracy out of five.

[Visualize this example](https://billjr99.github.io/Ursinus-CS357/viz/#cs357-liascript-evaluatingoutputs-1) <!-- code-viz link -->

---

## Model 2: Interrogating the Harness

Read the PASS/FAIL output line by line.  Before you talk with your group, form your own hypothesis about each result.

### Critical Thinking Questions

3.  The scoring rule is `gold in pred`.  Construct a model answer that is factually wrong yet scores PASS, and one that is factually correct yet scores FAIL.  What does this teach about the relationship between metrics and truth?

   > *Hint:* "408 is not correct; the real answer is 412" contains 408.

4.  Add two questions where you predict the model will hallucinate (thin training data) and two where it will answer correctly.  Run them.  Did your theory of where models fail predict the results?

   > *Hint:* Thin-data questions use recent, local, exact or niche facts.

> **Common Misconception:** A model that answers a factual question wrong does not necessarily "not know" it.  The same weights can answer correctly at one temperature and fail at another, or answer differently when the question is rephrased.  That is why evaluation needs a fixed protocol: not because we distrust the model, but because its behavior depends on parameters and phrasing, and we cannot learn anything unless those stay put.

A team reports that their agent "seems pretty accurate" after trying a few questions.  The most important missing element of a real evaluation is:

[( )] A larger language model with more parameters
[( )] Higher temperature for greater response diversity
[(X)] A fixed task set with known answers, a defined metric, and a reproducible protocol
[( )] A faster computer to run more experiments

---

# Part IIb: Designing the Benchmark You Are About to Need

Triaging bad answers one at a time does not scale.  A benchmark turns "it seems better" into a number you can defend, and you will need a real one soon: the retrieval evaluation in *RAG: Building and Measuring a Knowledge Base* opens with a golden set written before any tuning, and every later evaluation builds on it.  Sketch yours here while today's failure modes are fresh.

## What Makes a Good Benchmark?

A benchmark that frontier models ace is like a test everyone scores 100% on: it no longer measures anything.  A benchmark that is too hard or too narrow fails differently: it measures the wrong thing, or the right thing in the wrong way.

A **benchmark** is a standardized test that measures what an AI system can do, and a good one has five properties:

1.  *Validity*: it measures the capability you care about, not a proxy that correlates on easy examples.
2.  *Reliability*: it gives consistent results when you evaluate the same system repeatedly.
3.  *Coverage*: it spans the domain widely enough to represent real-world variation.
4.  *Difficulty calibration*: neither so easy that every system nears 100% nor so hard that every system nears 0%.
5.  *Contamination resistance*: the test data was not seen during training, so scores reflect capability rather than memorized answers.

### Historical Benchmarks and Saturation

Frontier models have scored so high on once-hard benchmarks that those benchmarks no longer separate the leading systems.  This is **benchmark saturation**.

| Benchmark | What It Measures | Approximate Frontier Score | Why Scores Are No Longer Informative |
|-----------|-----------------|----------------------------|--------------------------------------|
| **ImageNet** | Visual object classification across 1,000 categories | 99%+ | Effectively solved for years |
| **MMLU** | Multidisciplinary knowledge across 57 subjects | Above 90% | Near-saturation and suspected training contamination |
| **HumanEval** | Python generation from docstrings, verified by tests | Above 95% | Examples appear in pretraining corpora |
| **MATH** | Competition mathematics requiring multi-step reasoning | 70-90% | Easier problems saturated; hardest remain challenging |
| **BIG-Bench** | Over 200 diverse tasks | Mixed | Many easier tasks saturated; hardest remain |

### Critical Thinking Questions

5.  Frontier models score above 90% on MMLU.  Does that mean AI systems understand most of what humans know?  Give two reasons the score might overstate real understanding.

   > *Hint:* Four-option multiple choice scores about 25 percent by guessing.

## Designing Your Own Benchmark

A valid benchmark takes more than a list of questions.  Six steps protect its quality, and each can fail in a way that invalidates the results.

*Step 1: Define the capability.*  State it in precise, testable terms.  "Common sense" is too vague to write items for; "detecting when a stated action violates an unstated social norm in a given cultural context" is specific enough for two researchers to agree.

*Step 2: Choose the instance format.*  Multiple choice is easy to score but open to option elimination.  Free response reflects real use but needs expensive human evaluation or an LLM judge.

*Step 3: Write instances with known answers.*  Every item needs a ground-truth answer that does not depend on the model's output.  For subjective items, collect independent human judgments and use majority vote or expert review.

*Step 4: Calibrate difficulty.*  Aim for roughly 20-30% easy, 40-50% medium, 20-30% hard, and pilot with humans before you finalize.

*Step 5: Establish inter-rater reliability.*  Have several humans answer every item.  If they disagree often, the item is ambiguous; revise or remove it.  Cohen's kappa below 0.6 is generally too low for a published benchmark.

*Step 6: Resist contamination.*  Release training and validation splits publicly and keep the test split private.  Release aggregate scores, not per-item results, so nobody can reverse-engineer the items.

Three recurring bias traps: *selection bias* (items come from a narrow slice, such as Western English-language news); *cultural specificity* (correct answers assume norms not everyone shares); and *language complexity confound* (items test reading difficulty rather than the target capability).

### Multiple Choice Question

A benchmark is released publicly with all test examples available for download.  After one year, state-of-the-art models score 97%.  The most important caveat is:

[[ ]] Difficulty is fixed at design time, so a 97% score proves the benchmark was always trivially easy
[[ ]] A state-of-the-art score means the underlying real-world capability is fully solved
[[x]] Models may have been trained on or fine-tuned using the published examples, inflating scores beyond genuine capability
[[ ]] The 3% failure rate is evenly distributed across all input categories

> **Why this answer?**  Published examples can end up in future training data, through the pretraining corpus or deliberate fine-tuning.  A 97% score on a contaminated benchmark shows the model answers those questions well, not that it learned the capability.  The benchmark has become a memorization test.

---

## Evaluation Beyond Accuracy

Benchmark accuracy is one signal and rarely enough to decide a real deployment.  Real-world evaluation combines several methods.

**Human evaluation** judges outputs directly, in three common formats: *pairwise preference* (which of two responses is better; more reliable than absolute ratings and used in RLHF and LMArena), *Likert scales* (rate 1 to 5 on dimensions such as helpfulness and safety), and *task completion rate* (does a human reach the goal within a set number of turns).  Humans catch tone, appropriateness, and safety edge cases that keyword filters miss; the cost is money, time, annotator bias, and drift as guidelines change.

**Automatic metrics** give cheap, repeatable signals with known blind spots:

| Metric | What It Measures | Key Blind Spot | When to Use It |
|--------|-----------------|----------------|----------------|
| BLEU | N-gram overlap with a reference | Penalizes valid paraphrases | Rough filter for translation |
| ROUGE | Recall-oriented n-gram overlap | Surface overlap, not accuracy | Sanity check for summarization |
| BERTScore | Semantic similarity via contextual embeddings | Can miss factual errors | Generation quality, not facts |
| G-Eval / LLM-as-Judge | A model scores output on a rubric | Inherits the judge's biases and style preferences | Large-scale evaluation when humans are scarce |

**Live production evaluation** closes the loop with real users: *canary queries* (fixed prompts inserted silently into traffic, scored automatically, catching regressions early) and *A/B testing* (route a fraction of users to a new version and compare task completion, escalation rate, and feedback).

### Critical Thinking Questions

6.  When is human evaluation worth the extra cost?  Describe a scenario where automatic metrics alone would give a dangerously misleading picture of agent quality.

   > *Hint:* A metric can name the right drug and still miss the wrong dose.

---

# Part III: Synthesis and Practice

In this part you build your own benchmark: a task set for a domain your team knows well, which you verify now and reuse all semester.  Every later module that compares techniques runs on it, so the care you put in now pays off repeatedly.

## 4.  Exercises

1.  *Benchmark sketch.*

   - *What to do*: Draft a 10-item task set for a domain your team knows well: a sport, a fandom, a local community, a scientific field.  Specify the 10 questions, the gold answers, the metric (exact match, substring, or something else), and the full protocol (model, temperature, seed).
   - *Starter hint*: Choose a domain where you can verify answers yourself.  Make at least two questions "thin training data" questions where you expect the model to struggle.  Save the set; it is the seed of a golden set like the one in *RAG: Building and Measuring a Knowledge Base*.
   - *You've succeeded when*: Your task set has 10 questions with verified gold answers, a written metric definition, and a written protocol specific enough that a teammate could run it without asking you anything.

2.  *Calibration probe.*

   - *What to do*: Change the prompt so each question also asks, "State your confidence as high, medium, or low."  Run the 5-item set and record accuracy and confidence per item, then compute accuracy within each confidence bucket.
   - *Starter hint*: Add `" Respond with only the answer and your confidence (high/medium/low), no explanation."` to `chat()`, parse the confidence before scoring, and compare accuracy in the high bucket against the low bucket.
   - *You've succeeded when*: You have a two-column table (confidence, accuracy) and a one-sentence verdict: is this model's confidence informative, misleading, or unrelated to its accuracy?

## Reflection Prompt

*Personal*: Describe one time you accepted an AI output that turned out to be wrong: a hallucinated fact, a fabricated citation, a confidently stated number that was off.  Classify it as factual, faithfulness, or reasoning.  What about the response made it seem credible?

*Technical*: The harness used a human-written list of questions with known answers.  Identify its three biggest limitations for evaluating a real agent in production, and name a technique that would partly address each.

*Societal*: What is the cheapest check that would have caught the error from your personal reflection?  Why was it not performed?  What does systematic fact-checking of every AI output cost, and who should bear that cost: the model developer, the deploying organization, or the end user?

---

-> Coming Up Next: In *Tool Use and Function Calling*, the agent stops recalling facts it should look up and calls a real function instead, which is the mitigation for fabricated specifics.  The harness pattern returns in the RAG Knowledge Base lab's retrieval evaluation and in the rubric judge you build in the *Judge Pipeline Workshop*.

## 5.  Further Reading

- [AI by Hand: Tokens, Cosine, Attention, Softmax, and a Forward Pass](https://www.billmongan.com/Ursinus-CS357/Tutorials/AIByHand)
- Ziwei Ji et al. "Survey of Hallucination in Natural Language Generation."  *ACM Computing Surveys* (2023).
- Melanie Mitchell.  *AI: A Guide for Thinking Humans*, Chapter 3.
- Lin, Hilton, and Evans.  "TruthfulQA: Measuring How Models Mimic Human Falsehoods."  *ACL* (2022).
