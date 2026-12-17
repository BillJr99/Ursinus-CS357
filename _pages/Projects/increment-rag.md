---
layout: assignment
permalink: /Projects/IncrementRAG
title: "CS357: Foundations of Artificial Intelligence - Project Increment: Add Retrieval (RAG) to Your Project"

info:
  coursenum: CS357
  purpose: "Your project's users will ask questions about documents your model never saw. In this increment your team adds retrieval to the project, so answers come from those documents and name their source, and you measure whether it works with a test you write first."
  tilt:
    task: "As a team, write a golden set for your own project's documents, add retrieval to your project (in code or in Langflow), ground the answers, measure them, fix one failure and measure again."
    criteria: "I look for a golden set written before indexing, retrieval that runs inside your project, answers that name their source, honest measurements before and after one fix, and a tidy, documented submission turned in on time. The rubric below lists every item."
  points: 100
  goals:
    - To add retrieval-augmented generation to a working project, on the code path or the no-code path
    - To write a golden set before indexing, and to measure retrieval and answers against it
    - To trace a failure to the chunker, the retriever or the model, fix it, and show the change in the numbers
  first_draft:
    description: "Due before the final increment. Turn in your golden set, your retrieval running on your corpus, and your recall numbers, scored 1 to 3 in each category. Use my feedback in the final increment."
    rubric:
      - description: "Golden set"
        one: "No golden set, or it was written after looking at search results."
        two: "A golden set with gaps: fewer than six questions, no unanswerable question, or questions copied word for word from the documents."
        three: "Six questions written before indexing: four answerable and reworded, one the documents cannot answer, and one you expect to be hard, each with a three- to five-word evidence phrase."
      - description: "Retrieval runs"
        one: "Nothing is indexed yet."
        two: "The documents are indexed, but a search does not return passages with their file names."
        three: "A search on your corpus returns the top three passages, each labeled with its file name."
      - description: "Recall and questions for feedback"
        one: "No numbers and no questions."
        two: "Recall@1 and recall@3 are reported, or questions are asked, but not both."
        three: "Recall@1 and recall@3 are reported for your golden set, with specific questions about what is not working yet and what you already tried."
  rubric:
    - weight: 5
      description: "Corpus"
      preemerging: "No corpus is chosen, or it has nothing to do with the project."
      beginning: "A corpus is chosen, but it has fewer than five files or includes personal details about real people."
      progressing: "Five to twenty files related to the project, but the README does not say what they are or why your users would ask about them."
      proficient: "Five to twenty `.md` or `.txt` files your project's users would ask about, with no passwords, health records or personal details, and a README sentence on what they are and where they came from."
    - weight: 10
      description: "Golden set written first"
      preemerging: "No golden set."
      beginning: "A golden set exists, but it was committed after the index was built, or it has fewer than six questions."
      progressing: "Six questions committed before the index, but one evidence phrase is in more than one chunk or in none, or the questions copy the documents' wording."
      proficient: "`golden.py` is committed before any index file, with four reworded answerable questions, one unanswerable, one hard, and evidence phrases that each land in exactly one chunk."
    - weight: 12
      description: "Retrieval in the project"
      preemerging: "Retrieval is not attempted."
      beginning: "Retrieval runs only as a separate script or canvas that the project does not use."
      progressing: "The project calls retrieval, but results come back without file names, or the number of passages is not set."
      proficient: "The project itself searches the index and gets the top k passages with file names (code: a search function the project calls; no-code: a Langflow flow the project's chat uses), with k written down."
    - weight: 10
      description: "Grounded answers"
      preemerging: "The model answers without any passages."
      beginning: "Passages are passed to the model, but the prompt does not limit it to them."
      progressing: "The prompt says to answer only from the passages and to name the file, but it has no abstention sentence, or answers often leave out the file."
      proficient: "The prompt carries all three rules (only the passages, name the file, the fixed sentence when the answer is not there), and the answers name their files."
    - weight: 12
      description: "Measurement"
      preemerging: "No measurements."
      beginning: "Only recall, or only a few answers, are reported."
      progressing: "Recall@1, recall@3 and a verdict for each golden question are reported, but the by-hand grounding check is missing for some answers."
      proficient: "Recall@1, recall@3, a right, wrong or abstained verdict for every golden question, and a one-line grounding check for each answer (you opened the named file and say whether it supports the answer)."
    - weight: 6
      description: "Retrieval off and on"
      preemerging: "Not attempted."
      beginning: "One question is asked with retrieval off, with no comparison."
      progressing: "Two questions are asked both ways, but there is no sentence on what changed."
      proficient: "Two golden questions are asked with retrieval off and on, both answers are recorded, and one sentence each says what retrieval changed and what it did not."
    - weight: 10
      description: "One fix, measured again"
      preemerging: "No fix is attempted."
      beginning: "Something is changed, but there are no numbers after the change."
      progressing: "A change is made and measured again, but the failure is not traced to a part of the pipeline."
      proficient: "One failure is traced to the chunker, the retriever or the model, one change is made to that part, and the numbers before and after are shown side by side, whether or not they improved."
    - weight: 6
      description: "Revision from the first draft"
      preemerging: "No first draft was turned in, and the final does not mention feedback."
      beginning: "A first draft was turned in, but the final repeats it without changes."
      progressing: "The final responds to some of the feedback, but the reflection does not say what changed."
      proficient: "The final responds to the feedback throughout, and the reflection says what changed because of it, what did not, and why."
    - weight: 4
      description: "Reflection"
      preemerging: "No reflection."
      beginning: "The reflection answers only one of the three questions."
      progressing: "All three questions are answered, but briefly or without referring to your numbers."
      proficient: "The reflection answers all three questions, refers to your own numbers, and says what AI tools the team used and how."
    - weight: 4
      description: "On time"
      preemerging: "Not submitted before the increment locks (10 days after the due date)."
      beginning: "Submitted two or more days late, before it locks."
      progressing: "Submitted up to one day late."
      proficient: "Submitted on Canvas by 11:59 PM Eastern on the due date."
    - weight: 6
      description: "Documented"
      preemerging: "No README section and no comments."
      beginning: "A README section exists, but it does not say how to run the pipeline."
      progressing: "The README says how to run it, but leaves out some settings or who did what."
      proficient: "The README's Retrieval section says how to run it and lists every setting (embedding model, language model, chunking, k, temperature and the prompt text), the code has a comment on each function (or the canvas has a note on each node), and the README says which teammate did which part."
    - weight: 5
      description: "All required files included"
      preemerging: "Nothing is submitted, or only a link to the repository with no commit."
      beginning: "Two or more of the required items are missing."
      progressing: "One required item is missing, such as the measurement output or the fix's before-and-after numbers."
      proficient: "The Canvas submission has the commit link, and that commit has `golden.py`, `measure_project.py` or `measurements.xlsx`, `measurements.txt`, the README's Retrieval section and `REFLECTION.md`."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "Secrets or personal data are committed."
      beginning: "Generated or bulky files are committed, such as `chroma_db/`, `.venv/` or downloaded models."
      progressing: "Only source and results are committed, but old experiments or copies (`measure_old.py`, `golden2.py`) are left in."
      proficient: "Only the files listed under What to Turn In are added, and `.gitignore` keeps the index folder, the virtual environment and any keys out of the repository."
    - weight: 4
      description: "Well organized"
      preemerging: "Files are scattered with no structure."
      beginning: "The files are in the repository, but not together, and the README does not point to them."
      progressing: "The files are in a `rag/` folder, but the measurement output is out of step order or unlabeled."
      proficient: "Everything for this increment is in a `rag/` folder, the README links to it, and `measurements.txt` follows the order of the steps (recall, per-question verdicts, retrieval off and on, before and after the fix)."
    - weight: 3
      description: "Properly named"
      preemerging: "Files have names like `test.py` or `new.txt`."
      beginning: "Some files use the required names, and others do not."
      progressing: "Every file uses the required name, but commit messages do not say what changed (`update`, `fix`)."
      proficient: "Every file uses the name in What to Turn In, and each commit message says what changed, such as \"Add golden set before indexing\"."
  readings:
    - rtitle: "Tutorial: Introduction to RAG"
      rlink: "Tutorials/IntroductionToRAG"
    - rtitle: "RAG Knowledge Base starter code: index.py, rag_agent.py and the Langflow steps"
      rlink: "Assignments/RAGKnowledgeBase"
    - rtitle: "RAG: Building and Measuring a Knowledge Base"
      rlink: "Activities/liascript-rag.md"
      liapage: true

tags:
  - project
  - increment
  - rag
  - retrieval
  - evaluation

---

## What to Do

Do the [Introduction to RAG tutorial]({{ site.baseurl }}/Tutorials/IntroductionToRAG) first: it builds every piece you use here, on a small corpus you can check by hand. This increment does the same thing on your own project. It has two parts: a first draft (Steps 1 to 4) and the final increment (Steps 5 to 9).

Pick a path. Both paths earn the same credit on the same rubric.

| | Code path | No-code path |
|---|---|---|
| **Index and search** | The `index.py` and `rag_agent.py` starter code from [RAG Knowledge Base, Steps 2 and 3]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#step-2-index-it) | A Langflow flow, following [RAG Knowledge Base, Steps N1 to N3]({{ site.baseurl }}/Assignments/RAGKnowledgeBase#no-code-path) |
| **Measure** | `measure_project.py` below | A spreadsheet, `measurements.xlsx`, with the same columns |
| **Good fit if** | Your project is already in Python | Your project is a chat front end, or your team prefers a canvas |

Put everything for this increment in a `rag/` folder in your project repository.

### Part 1: First Draft

1. **Choose a corpus.** Put five to twenty `.md` or `.txt` files in `rag/corpus/`: documents your project's users would actually ask about. Leave out passwords, health records and personal details about anyone you interviewed.
2. **Write the golden set before you index anything.** Copy this into `rag/golden.py` and replace the example rows with your own:

   ```python
   # golden.py: (question, a phrase only the right passage contains, the fact a right answer states)
   GOLDEN = [
       ("How much does a membership cost for a student?", "pay $10",            "$10"),
       ("When is the workshop open on Saturday?",          "Saturday from 10am", "10am to 2pm"),
       ("Can I take a pump home overnight?",                "borrow a pump",      "$5"),
       ("What do I need before using a repair stand?",     "30-minute orientation", "orientation"),
       ("Who do I tell if I get hurt?",                     "Report any injury",  "shift volunteer"),
       ("Does the co-op sell new bikes?",                   None,                 None),
   ]
   ```

   You need four questions your documents answer (worded differently from the documents), one they cannot answer (`None`, `None`), and one you expect to be hard. Commit `golden.py` now, before Step 3, with the message "Add golden set before indexing."
3. **Index and search.** Follow your path's starter steps with `rag/corpus/` as the corpus. Check that a search returns three passages, each labeled with its file name.
4. **Measure recall.** On the code path, save the script below as `rag/measure_project.py`, fill in `search`, and run `python3 measure_project.py --recall-only`. On the no-code path, ask each golden question in a fresh Playground session, paste the three returned passages into the spreadsheet beside it, and mark 1 when the evidence phrase is in one of them.

   ```python
   # measure_project.py: measure your project's retrieval and answers against golden.py.
   # Fill in search() and answer() so they call your project's own code.
   # Run "python3 measure_project.py --recall-only" for the first draft, and with no flag for the final.
   import sys

   from golden import GOLDEN

   ABSTAIN = "I could not find that in your notes."


   def search(question, k):
       """Return your retriever's top k passages, best first, as a list of (file name, text)."""
       raise NotImplementedError("call your project's search here")


   def answer(question, passages):
       """Return your model's answer, given the passages. An empty list means retrieval is off."""
       raise NotImplementedError("call your project's model here")


   def recall_at_k(k):
       """The share of answerable golden questions whose evidence is in the top k passages."""
       answerable = [(q, ev) for q, ev, _ in GOLDEN if ev]
       found = [any(ev in text for _, text in search(q, k)) for q, ev in answerable]
       return sum(found) / len(found)


   def verdict(reply, fact):
       """Right, wrong or abstained, judged against the golden fact."""
       abstained = ABSTAIN.rstrip(".").lower() in reply.lower()
       if fact is None:
           return "abstained" if abstained else "ANSWERED (should abstain)"
       if abstained:
           return "abstained (should answer)"
       return "right" if fact.lower() in reply.lower() else "WRONG"


   def main(k=3):
       print(f"recall@1 = {recall_at_k(1):.2f}   recall@{k} = {recall_at_k(k):.2f}")
       if "--recall-only" in sys.argv:
           return
       for question, evidence, fact in GOLDEN:
           passages = search(question, k)
           reply = answer(question, passages)
           print(f"\n{question}\n  {verdict(reply, fact)}, from {sorted({f for f, _ in passages})}\n  A: {reply}")
       for question, _, _ in [g for g in GOLDEN if g[1]][:2]:
           print(f"\nretrieval OFF: {question}\n  A: {answer(question, [])}")
           print(f"retrieval ON:  {question}\n  A: {answer(question, search(question, k))}")


   if __name__ == "__main__":
       main()
   ```

Turn in the first draft (see What to Turn In). I will send feedback before the final is due.

### Part 2: The Final Increment

5. **Ground the answers.** Give your model the grounding prompt from Step 4 of the tutorial: answer only from the passages, name the file for each fact, and say `I could not find that in your notes.` when the answer is not there. On the code path, fill in `answer` so it calls your project's model with that prompt.
6. **Measure everything.** Run `python3 measure_project.py > measurements.txt`, or fill in the spreadsheet's verdict columns. For each answer, open the file it names and add one line to `measurements.txt`: does that file support the answer?
7. **Compare retrieval off and on.** The script asks two questions both ways. Under each pair, write one sentence on what retrieval changed and one on what it did not.
8. **Fix one failure.** Pick one wrong or missing answer. Decide which part owns it (the chunker, the retriever or the model), change only that part, and measure again. Add the before and after numbers to `measurements.txt`, side by side. A fix that does not help still counts, as long as you measured it.
9. **Document and reflect.** Add a Retrieval section to your project's README: how to run it, every setting (embedding model, language model, chunking, k, temperature and the prompt text), and which teammate did which part. Then answer the three questions below in `rag/REFLECTION.md`.

## What to Turn In

One submission per team on Canvas: a link to the commit in your project repository, with these files in `rag/`.

**First draft:**

- `golden.py`, committed before any index file.
- `measure_project.py` (code path) or `measurements.xlsx` (no-code path), with recall@1 and recall@3.
- `FEEDBACK-QUESTIONS.md`: two or three specific questions about what is not working yet, with what you already tried.

**Final increment:**

- Everything from the first draft, updated.
- `measurements.txt`: recall, a verdict and a grounding line for every golden question, retrieval off and on, and the numbers before and after your fix.
- The README's Retrieval section.
- `REFLECTION.md`, answering:
  1. Which part of your pipeline owned the failure you fixed, and how did you know?
  2. With retrieval off, what did your model do? What should your project show its users so they can tell an answer from your documents from an answer from training?
  3. What did you change because of the first-draft feedback, and what AI tools did your team use, and how?

Add nothing else: keep `chroma_db/`, `.venv/`, downloaded models and any keys out of the repository with `.gitignore`.

## How It Is Graded

The first draft is scored 1 to 3 in each of three categories. The final increment rubric at the bottom of this page is a checklist of everything I look for: one row for each step, one for how you used the first-draft feedback, and one each for turning it in on time, documenting it, including every file, leaving out anything extra, keeping it organized, and naming files and commits clearly. If your work matches the Proficient column in every row, you have full credit.

## Self-Check

Before you submit the final increment, check that:

- `git log --oneline -- rag/` shows `golden.py` committed before any index or search code.
- `python3 measure_project.py` (or the spreadsheet) gives a verdict for every golden question.
- Every answer in `measurements.txt` has a grounding line.
- The before and after numbers for your fix sit side by side.
- `git status` shows no `chroma_db/`, `.venv/` or key files waiting to be added.
