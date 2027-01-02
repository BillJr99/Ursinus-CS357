---
layout: textbook
permalink: /Tutorials/EthicalFrameworks
title: 'CS357: Foundations of Artificial Intelligence - Ethical Decisions, Accessibility and AI Regulation'
info:
  coursenum: CS357
  purpose: "Evaluate a proposed AI action, test who can use it and choose controls that people can review."
  eyebrow: "Tutorial"
  numbering: false
tags:
- ethics
- frameworks
- responsible-ai
redirect_from:
  - /Tutorials/AIAccessibility
  - /Tutorials/Regulation
  - /Tutorials/PhilosophyAI
---

## Start with the people affected

A client wants an agent to write a persuasive essay on a contested policy and distribute it widely on social media.  Drafting gives someone a chance to review the words.  Once the agent publishes, readers may already have acted on them.  Draw a line between the steps you can reverse and those that need a decision before they happen.

Write a recommendation using each of these approaches.  Identify one person whose interests the client’s request leaves out.

| Ethical approach | Question to ask about the essay |
|---|---|
| Utilitarianism | Who benefits and who could suffer harm? Compare the likely effects on readers and the client. |
| Duties and rights | Would the method respect readers’ ability to choose freely, even if the client benefits? |
| Virtue ethics | What would an honest and practically wise writer do with the evidence? |
| Design justice | Who has a voice in the design? Ask the communities affected by the policy what the system should do. |

Run this small evidence check in Python.  Decide what you would ask the client before changing any value.

<!-- run: id=cs357-tut-ethicalframeworks-practice-viz viz=env -->
```python
questions = {"benefit": True, "consent": False, "recourse": False}
for name, evidence in questions.items():
    print(name, "evidence present" if evidence else "needs review")
print("Evidence checklist complete:", all(questions.values()))
```

[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-ethicalframeworks-practice-viz) <!-- code-viz link -->

The benefit has evidence.  Consent and a way to challenge the result still need review.  The final check should print `False`.  Filling in the checklist helps expose missing evidence.  You still have to decide whether to proceed.

Apply the **dual newspaper test**.  Describe what an accurate account of a harmful action would say.  Then describe the cost of an unnecessary refusal.  Could the agent offer a draft for review without giving itself permission to publish?

## Turn a principle into a test

Use the ACM Code of Ethics to ask for a specific design choice and a way to verify it.

| Clause | Mechanism | Evidence to request |
|---|---|---|
| 1.1, societal well-being | Assess effects on third parties. | Identify people affected beyond the immediate user. |
| 1.2, avoiding harm | Detect anomalies, alert a person and log incidents. | Demonstrate a likely failure and the control that stops it. |
| 1.6, privacy | Let users decline optional data collection. | Show which fields the task requires and what the system discards. |
| 2.5, thorough evaluation | Test adversarial inputs and break results down by group. | Test failure modes and report limitations. |
| 3.1, public good | Require ethics review and record reasons for overrides. | Name who can escalate a conflict with the client’s goal. |

A minimal footprint means asking only for the access a task needs, preferring reversible changes and asking a person when uncertain.  Compare an inbox assistant that reads and drafts with one that can also send.  Write down the extra permission, the point of confirmation and the evidence you would keep if a mistake occurred.

### Who answers when an agent causes harm?

An employer trains a screening tool on past hiring decisions. The tool learns a pattern in those records and filters out qualified applicants from one group. The hiring manager never sees their applications.

Trace the decision backward. What could the manager have checked? Who chose to use the tool? What could the developer have tested before deployment? Who assembled the historical records? For each party, identify what they knew, what they controlled and when they could have prevented the harm. Use the table to ask for evidence before you assign responsibility.

## Can everyone use the control?

Try reviewing a reply with only the keyboard.  Can you reach the copy button and tell where focus is?  Would a screen reader announce the new response?  Consider what a five-minute timeout does to someone who needs more time to navigate.  Check contrast, spacing, reading length and alternatives to audio.  Use the Web Content Accessibility Guidelines (WCAG) to structure the review.

**Universal design** starts with a range of users.  Invite disabled users into design and testing.  A useful feature can still exclude the people who depend on it.

- Captions can open a conversation to a deaf participant.  Check the words the system misses.
- Generated alternative text can describe an image to a blind reader.  Check whether it conveys the information the task requires.
- Voice controls can replace a mouse for someone with limited movement.  Test speech differences present among actual users.
- Reading assistance can simplify language.  Check whether the meaning survived.
- Augmentative and alternative communication (AAC) can help someone compose a message.  Let the speaker control what the system says for them.
- Sign recognition needs examples of the people and language it is meant to serve.  Ask whose signing the training data represents.

### The training data gap

If training data contains little speech from a particular group, a captioning system may make more mistakes for those speakers. A high overall accuracy can hide that gap when the same speakers also make up a small share of the test set.

### Compare error rates

Run the example.  For each group divide errors by cases before comparing the groups.

<!-- run: id=cs357-tut-aiaccessibility-practice-viz viz=env -->
```python
groups = {"sample A": (2, 20), "sample B": (6, 20)}
for name, (errors, cases) in groups.items():
    print(name, f"{errors / cases:.0%} errors")
```

[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-aiaccessibility-practice-viz) <!-- code-viz link -->

You should see 10% and 30%.  An overall figure would hide that difference.  For a captioning system, examine errors separately for regional accents, non-native speakers and people with motor speech differences such as dysarthria.  Check who contributed training examples and who appears in the evaluation.  What would you change about the sample before relying on the comparison?

## What does a fluent reply show?

The program ELIZA used pattern matching to imitate a therapist.  People still read understanding into its responses.  The **ELIZA effect** matters when a user trusts an agent with a consequential choice.

<!-- run: id=cs357-tut-philosophyai-practice-viz viz=env -->
```python
claims = [("The agent produced a fluent answer.", "observation"), ("The agent understands the question.", "interpretation")]
for text, kind in claims:
    print(kind + ":", text)
```

[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-philosophyai-practice-viz) <!-- code-viz link -->

The first line reports behavior.  The second interprets it.  Explain which further evidence each position would ask for.

| Position | What counts as evidence? |
|---|---|
| Behavioral sufficiency | The Turing test asks whether an interlocutor can distinguish the system from a person through conversation. |
| Searle’s Chinese Room | Someone could follow rules for manipulating symbols without understanding the language. What would establish meaning? |
| Functionalism | Examine the causal role of a state, including its inputs, connections and effects on behavior. |
| Integrated Information Theory | Ask how the system integrates information internally. Fluent output alone leaves that question open. |

The **frame problem** asks what should stay unchanged when an agent acts.  In the inbox example, name the messages it should leave alone.  **Corrigibility** means the agent accepts correction or shutdown.  Show where a user can interrupt it.  If the user asks it to harm someone else, which obligations still apply?

## Review the use before deployment

Compare an inbox filter with a system ranking job applicants.  Both classify inputs.  A mistaken ranking can cost someone an opportunity.  Use the course’s EU AI Act examples to distinguish risk categories and identify the evidence to investigate.

| Category | Example | Review question |
|---|---|---|
| Unacceptable | Government social scoring | Is the proposed use prohibited? |
| High | Screening résumés | Who documents risk, tests the system and provides human oversight? |
| Limited | A chatbot | How will users know they are interacting with AI? |
| Minimal | Spam filtering | What safeguards would you still choose? |

The NIST AI Risk Management Framework gives you four functions to apply throughout a project.  **Govern** by naming the accountable owner and rules.  **Map** the context, people and potential harms.  **Measure** the risks with evidence such as the group error rates above.  **Manage** the results by changing the system, limiting its use or stopping deployment.  Repeat the assessment when the use changes.

<!-- run: id=cs357-tut-regulation-practice-viz viz=env -->
```python
record = {"purpose": "sort practice files", "users": "course team"}
for field in ("purpose", "users", "human oversight", "known risks"):
    print(field, "recorded" if field in record else "ask for evidence")
```

[Step through the code]({{ site.baseurl }}/viz/?mode=run#cs357-tut-regulation-practice-viz) <!-- code-viz link -->

The practice record names a purpose and users.  It lacks human oversight and known risks.  Write one question for the project owner about each gap.

Sector matters too.  In healthcare investigate patient privacy under HIPAA and whether FDA software rules apply.  In finance check model risk management guidance such as SR 11-7.  In education ask which student records fall under FERPA and relevant state protections.  Use the readings below to identify questions for review.

Return to the essay.  Give your recommendation, one accessible way to challenge the action and one test that could change your mind.  Separate responsibility for building the model, choosing where to deploy it and authorizing the particular action.

### Which records does the agent handle?

Check the duties that apply to the particular use as well as its risk category.

| Rule | Duty in the example | What to check |
|---|---|---|
| HIPAA | Protect identifiable patient information. | Before sending intake forms to an external model provider, check for the required business associate agreement. |
| FERPA | Restrict access to student education records. | Can a student asking for grades see another student’s record? |
| GDPR, Article 17 | Handle requests to erase personal data where the right applies. | Can the team trace a person’s record and respond to a removal request? |

## Reflection Prompt

The practice exercises and reflections here are optional.  You do not submit them for a grade.

### Ethical frameworks

*Personal:* Vallor (2016) argues that technology shapes character: habitual use of tools trains dispositions, and dispositions determine how we respond to situations that rules and calculations cannot anticipate.  Reflect on this semester: has any of your habitual ways of working, thinking about problems, or evaluating your own judgment changed through building and using AI systems?

*Technical:* The minimal footprint principle asks you to build agents that are capable but deliberately limited in autonomy.  Where in your course project did you make a choice between autonomy and caution?  Looking back, would you make the same choice?  What information would change your answer?

*Societal:* The ACM Code of Ethics requires computing professionals to act in the public interest even when that conflicts with organizational pressure.  What professional infrastructure (legal protections, union representation, ethics boards, disclosure requirements) would make it practically possible for individual engineers to honor that obligation?  What is missing from that infrastructure today?

### Accessibility

**Personal level:** Describe a time when a tool or interface assumed something about you that was not true (how fast you read, what device you had, what language you spoke).  What did you do to work around it, and what would it have cost you if there had been no workaround?

**Technical level:** Pick one accuracy number you have reported or read in this course.  What subgroups does it average over, and which of those subgroups would you need to report separately before you would trust the number for an accessibility use?

**Societal level:** "Nothing about us without us" asks that disabled people be decision-makers, not test subjects.  Who is in the room when your project's defaults get chosen, and who is not?  What would it take to change that?

---

**Coming Up Next:** *Tokens, Energy, and Cost* compares prediction with preference learning and estimates what one full agent run costs.

### Regulation

**Personal level:** Have you ever interacted with an automated decision-making system (a scholarship algorithm, a loan application screener, a social media content ranker) without knowing it was AI? How did you feel when you learned (or imagined learning) that a machine was making a consequential decision about you?  How does that experience change how you think about building AI systems for others?

**Technical level:** If you publish an open-source agent on GitHub and someone else later deploys it in a high-risk context you never intended (say, screening job applications at a Fortune 500 company) who bears legal and moral responsibility for compliance failures?  Consider the roles of: the original developer, the company deploying it, the vendor providing the underlying LLM, and the regulatory framework that governs the deployment context.

**Societal level:** The EU AI Act bans certain AI applications outright (social scoring, real-time biometric surveillance in public spaces).  The United States has no equivalent federal ban.  What values are expressed by each approach?  Which approach do you think better serves the public, and what evidence would change your mind?

---

### Machine understanding

*Personal:* Weizenbaum (1976) wrote that the danger of AI is not that machines will think like people, but that people will think like machines, narrowing their conception of what thought, care, and relationship require until machines appear to satisfy them.  Do you notice any version of this in your own relationship to AI tools you use regularly?

*Technical:* In your course project, what design choices did you make about how the system presents itself: its tone, its first-person or third-person framing, whether it acknowledges uncertainty, whether it discloses its nature?  Now that you know about the ELIZA effect, would you change any of those choices?

*Societal:* The responsibility map you drew for your project has clear gaps: parties who bear some moral responsibility but no formal legal accountability.  Is this a feature or a bug of the way AI is regulated today?  What governance change would close the most important gap?

# Part VI: Governance Frameworks and the Drafting Workshop

Moved here from *Training Data, Bias, IP, Privacy, Governance, and the Cost of Inference* so the deck stays short.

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

---

## Further Reading

- Vallor, S. *Technology and the Virtues: A Philosophical Guide to a Future Worth Wanting.*  Oxford University Press (2016).  The most accessible book-length argument for virtue ethics as an AI ethics framework.
- ACM. *Code of Ethics and Professional Conduct* (2018). acm.org/code-of-ethics.  Read in full; the case studies are the most useful part.
- Costanza-Chock, S. *Design Justice: Community-Led Practices to Build the Worlds We Need.*  MIT Press (2020), chapters 1-2.
- Gabriel, I. "Artificial Intelligence, Values, and Alignment."  *Minds and Machines* 30: 411-437 (2020).  A careful analysis of what alignment requires beyond stated preferences.
- W3C.  *Web Content Accessibility Guidelines (WCAG) 2.2.* https://www.w3.org/TR/WCAG22/
- NV Access.  *NVDA screen reader* (free download for Windows). https://www.nvaccess.org/
- EU AI Act full text (Regulation 2024/1689): https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689
- NIST AI RMF 1.0: https://www.nist.gov/itl/ai-risk-management-framework
- FDA AI/ML-Based Software as a Medical Device: https://web.archive.org/web/20250709112541/https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-software-medical-device
- Federal Reserve SR 11-7 Model Risk Management Guidance: https://web.archive.org/web/20170501055438/https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm
- Future of Privacy Forum.  "Student Privacy and AI." https://fpf.org/
- Turing, A.M. "Computing Machinery and Intelligence."  *Mind* 59(236): 433-460 (1950).  The original imitation game paper, surprisingly readable and frequently misquoted.
- Searle, J.R. "Minds, Brains, and Programs."  *Behavioral and Brain Sciences* 3(3): 417-424 (1980).  Read with the peer commentaries.
- Weizenbaum, J. *Computer Power and Human Reason.*  Freeman (1976).  The ELIZA creator's own critique of the systems he helped build.
- Mitchell, M. *Artificial Intelligence: A Guide for Thinking Humans.*  Farrar, Straus and Giroux (2019), chapters 2-4.
