---
layout: textbook
permalink: /Tutorials/AISDLC
title: 'CS357: Foundations of Artificial Intelligence - AI in the Software Development Lifecycle'
info:
  coursenum: CS357
  purpose: "To see where AI helps at each stage of building software, and what a person still has to review and verify before trusting it."
  eyebrow: "Tutorial"
tags:
- ai
- software-engineering
- testing
---

AI tools can help at every stage of building software. They are fast, and they are confident even when they are wrong. This tutorial walks through the five stages and, for each one, says where AI helps and what you still have to check yourself. The rule underneath all of it is simple: you are responsible for what you ship, so anything an AI gives you gets reviewed and verified before it goes in.

## The Five Stages

| Stage | Where AI helps | What a person still reviews and verifies |
|-------|----------------|-------------------------------------------|
| Requirements | Draft user stories, list questions to ask stakeholders, spot missing cases | That the stories match what the stakeholders actually said; anything the AI invented |
| Design | Suggest an architecture, compare options, draft diagrams | That the design fits your constraints, and the trade-offs it hides |
| Implementation | Write a first draft, explain unfamiliar code, suggest refactors | That the code does what the requirement says, runs, and is safe to use |
| Testing | Suggest test cases, write test scaffolding, find edge cases | That the tests check the right thing and can actually fail |
| Maintenance | Explain old code, draft documentation, summarize a bug report | That the explanation is true, and that a fix does not break something else |

## A Worked Example: Implementation and Testing

Suppose the requirement is: "report whether a year is a leap year." You ask an AI assistant for a function. A typical first draft looks right at a glance:

```python
def is_leap_year(year):
    return year % 4 == 0
```

Reading it is not enough. Write the checks from the requirement first, including the edge cases a calendar has: 2024 is a leap year, 2023 is not, 2000 is, and 1900 is not.

```python
def check(fn):
    cases = {2024: True, 2023: False, 1900: False, 2000: True}
    return [year for year, want in cases.items() if fn(year) != want]
```

Run the checks on the first draft:

```
first draft fails on: [1900]
```

The draft passed the easy cases and failed the one that matters. A year divisible by 100 is not a leap year unless it is also divisible by 400. Now you can tell the AI exactly what failed, or fix it yourself:

```python
def is_leap_year_fixed(year):
    return year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)
```

```
fixed version fails on: []
```

Both blocks above were run in a fresh Python 3.12 container before this page was published, and the output is what it printed. The lesson is the order of the work: the requirement came first, the checks came from the requirement, and the checks, not the AI's confidence, decided whether the code was done.

## Habits That Keep You Safe

1. **Write the check before you accept the code.** A test that you wrote from the requirement is evidence. The AI saying "this works" is not.
2. **Keep the AI's work in small pieces.** A function you can read in a minute is a function you can review. A thousand lines you did not read is a risk.
3. **Never paste secrets or private data into a tool you do not control.** Keys, passwords and other people's data stay out of prompts.
4. **Record what you used.** Note in your commit message or README where AI helped, so a teammate knows what to review closely.
5. **Review it like a teammate's pull request.** Ask what it assumes, what it leaves out, and what happens when the input is strange.

## Try It

1. Pick one requirement from your project. Ask an AI assistant for a user story and acceptance criteria, then list one thing it got wrong or invented.
2. Pick a small function in your project. Write three checks from its requirement, including one edge case, then ask an AI to implement it. Run your checks. Did it pass the first time?
3. For one stage in the table, write one sentence about what you will review before you trust the AI at that stage.
