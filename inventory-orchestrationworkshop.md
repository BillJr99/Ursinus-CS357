# inventory-orchestrationworkshop.md: section-by-section inventory of liascript-orchestrationworkshop.md

Source: `_pages/Activities/liascript-orchestrationworkshop.md` on `origin/gh-pages` (16,226 total
words, 10,546 prose words). Worktree: `pi-cs357-orchestrationworkshop`, branch
`concise-orchestrationworkshop`, no page edit (step A only).
Inbound links found by `git grep`: syllabus.md:513 (session link, week 9 date 0, lines 511-518);
lab-multiagentdebate.md:47 and :97 (reading links); tut-orchestrationpatterns.md:586 (names
Part III, Part IV, Part VI); liascript-howiai.md:231 (names section 3b). No `#anchor` links into
this page exist; the named parts are the only section-level references.

## Inventory table

| # | Heading | Words | What a student does there (10 words) | Cells / commands / questions | Inbound links to this anchor | Same thing already on another page (checked) | Advice |
|---|---|---|---|---|---|---|---|
| 1 | # Orchestration and Multi-Agent Patterns | 250 | Reads why decompose, and the digest task | No cells, commands, or questions | syllabus.md:513; lab-multiagentdebate.md:47,97; tut-orchestrationpatterns.md:586; liascript-howiai.md:231 (page-level) | tut-orchestrationpatterns.md "About This Tutorial" has the same task and the same three patterns | Shorten to ~120: keep the digest task and the design rule; link the pattern framing to the tutorial |
| 2 | ## Directions and Group Roles | 124 | Reads POGIL roles and the Reflector's watch | No cells, commands, or questions | none | Standard POGIL directions on every CS357 deck (e.g. liascript-agentloop.md "Directions and Group Roles") | Keep as is (124 words; the deck's own roles name its own models) |
| 3 | ## Key Concepts | 4 (+ 12-row table) | Reads 12 term definitions | Table only; no cells or questions | none | tut-orchestrationpatterns.md "Key Concepts" defines 8 of the 12 (fixed pipeline, check in code, router, supervisor loop, roster, budget, stop condition, fail closed) | Keep the 4 unique terms (orchestrator, subagent, seam, planner); link the 8 shared ones to the tutorial's table in one line each |
| 4 | ### Before You Start | 114 | Checks Ollama and Python are ready; runs cells in order | No commands; points to the lab's Step 0.2 | none | lab-multiagentdebate.md "Before You Start" / Step 0.2 (Ollama + requests); tut-orchestrationpatterns.md Part III warning | Shorten to ~60: keep "run the Part V cells in order" and the two routes; link the setup to the lab |
| 5 | ## Today's Plan | 129 | Reads the day's seven parts | No cells, commands, or questions | none | Not repeated elsewhere | Keep, trim to ~80: the seven parts stay |
| 6 | # Part I: Decomposition + ## 1. Three Foundational Patterns | 537 | Matches pipeline, router, planner to tasks | Five-shape table; no cells | none | tut-agentteams.md "Team Shapes and the Blackboard" (topology); the workshop's own Model 4 table (row 24) and Recap (row 45) repeat the five shapes | Shorten to ~250: keep the design rule and the planner distinction; the five-shape table duplicates rows 24 and 45, so keep one and link the others |
| 7 | ## Model 1: Match the Pattern + CTQs | 269 | Assigns a pattern to three tasks, justifies | Questions 1-3 | none | Unique to this page | Keep (269 words); trim the hints |
| 8 | # Part II + ## 2. Small Agents, Explicit Seams | 135 | Reads why one-sentence prompts and seams matter | Commands `ollama run llama3.2`, `python orchestration.py` | none | tut-orchestrationpatterns.md sections 2 and 3 carry the same pipeline and router code | Shorten to ~80: keep the two commands and the seam point; link the isolated practice to the tutorial |
| 9 | ## Code Cell (Part II) | 84 | Runs the combined pipeline + router cell | Cell `cs357-liascript-orchestrationworkshop-2` | none | tut-orchestrationpatterns.md sections 2-3 hold the same code as separate cells | Keep whole (84 words of prose; the cell and its id stay) |
| 10 | ## Model 2: Reading the Seams + CTQs | 423 | Argues silent defaults, seam checks | Questions 4-6; one multiple-choice | none | Unique questions; the silent-fallback point is in tut-orchestrationpatterns.md section 3 | Keep the questions; shorten the hints to ~300 |
| 11 | # Part III + ## Four Loop Architectures | 242 | Compares Simple Loop, ReAct, Reflexion, Tree-of-Thought | Four-pattern table; no cells | tut-orchestrationpatterns.md:586 names Part III | liascript-agentloop.md "2. The ReAct Pattern" (ReAct); liascript-iterationloops.md "8. Which Loop, When" (choosing a loop). Reflexion and Tree-of-Thought appear only on this page | Keep the four-pattern table (Reflexion and ToT are first taught here); link ReAct to liascript-agentloop.md; shorten the framing to ~180 |
| 12 | ### CTQs (7-9) | 252 | Computes context overflow, memory vs prompt, ToT cost | Questions 7-9 | none | Unique to this page | Keep (252 words) |
| 13 | ## A ReAct Trace: Five Steps in Detail | 178 | Reads a five-step ReAct trace and its flaw | Five-step trace table | tut-orchestrationpatterns.md:586 names Part III | liascript-agentloop.md "2. The ReAct Pattern" has a shorter ReAct trace; this detailed five-step trace is unique | Keep (178 words); shorten the surrounding paragraphs |
| 14 | ### CTQs (10-12) | 409 | Weighs rule of thumb vs exhaustive; writes a timeout Thought | Questions 10-12 | none | Unique to this page | Keep the questions; shorten the hints to ~300 |
| 15 | ## Loop Safety Controls | 229 | Reads six circuit-breaker controls | Six-control table; no cells | tut-orchestrationpatterns.md:586 names Part III | liascript-observability.md "3. Logs, Metrics, and Traces" and its step/token budget material; liascript-codingagents.md CTQ on the step budget; tut-orchestrationpatterns.md "Common Mistakes" | Keep the six-control table (unique synthesis); shorten the prose to ~180 and link the budget/escalation general case to observability |
| 16 | ### CTQs (13-15) | 328 | Judges oscillation, checkpoint trust, token estimation | Questions 13-15 | none | Unique to this page | Keep (328 words) |
| 17 | ## Termination: How Does an Agent Know It Is Done? | 351 | Compares three ways to define done | Three-approach prose; no cells | tut-orchestrationpatterns.md:586 names Part III | tut-orchestrationpatterns.md "Common Mistakes" (trusting the stop); the refused-stop example is Step 3 (row 28) | Keep the three approaches; shorten to ~250 |
| 18 | ### CTQs (16-17) | 194 | Rewrites a task to be checkable; writes a spiral trace | Questions 16-17 | none | Unique to this page | Keep (194 words) |
| 19 | ## Multiple Choice Checkpoint | 94 | Chooses the token-budget action | One multiple-choice | none | Unique to this page | Keep (94 words) |
| 20 | # Part IV + ## Model 3: Two Families of Orchestration | 408 | Compares fixed vs dynamic orchestration | Two-family table; no cells | tut-orchestrationpatterns.md:586 names Part IV | tut-agentteams.md "Team Shapes and the Blackboard" (hierarchical topology); tut-agentframeworks.md "Raising the Ceiling with a Deep Agent" | Shorten to ~250: keep the two-family table and the least-dynamic rule; link the framework supervisor to tut-agentframeworks.md |
| 21 | ## 3. Dynamic Orchestration: the Supervisor Loop | 234 | Reads the supervisor loop mechanism | No cells | tut-orchestrationpatterns.md:586 names Part IV | tut-agentframeworks.md "Raising the Ceiling with a Deep Agent" (DeepAgents) | Shorten to ~120: keep the loop mechanism; link DeepAgents to the framework tutorial |
| 22 | ## Code Cell (Part IV) | 296 | Reads and runs the ten-line supervisor sketch | Cell `cs357-liascript-orchestrationworkshop-3` | tut-orchestrationpatterns.md:586 names Part IV | tut-orchestrationpatterns.md section 4 holds the full `supervise` loop | Keep whole (296 words of prose; the cell and its id stay) |
| 23 | ## 3b. A Supervisor You Can Watch: herdr and HerdrDroid | 508 | Watches the herdr/HerdrDroid supervisor setup | Video; mapping table; question 19b | liascript-howiai.md:231 names section 3b | Unique to this page (Bill's own setup) | Keep (508 words); shorten the mapping-table prose, keep the video and the approval rule |
| 24 | ## Model 4: Who Decides Control Flow? + CTQs | 529 | Picks a family; argues auditability and runaway | Six-pattern table; questions 18-20; one multiple-choice | tut-orchestrationpatterns.md:586 names Part IV | The six-pattern table duplicates row 45 (Recap) and row 6 (Part I five shapes); tut-agentframeworks.md "3. The Selection Decision" | Shorten to ~300: keep questions 18-20; keep one pattern table and link the other |
| 25 | # Part V + ## Setup | 188 | Reads the task, settings, and stand-in | Cell `cs357-liascript-orchestrationworkshop-1` | none | tut-orchestrationpatterns.md section 1 (same task, same stand-in) | Shorten to ~120; keep cell -1 whole; link the isolated setup to the tutorial |
| 26 | ## Step 1: A Fixed Pipeline With a Check at the Seam | 167 | Runs the pipeline and watches the check fail | Cell `cs357-liascript-orchestrationworkshop-4`; checkpoint 1 | none | tut-orchestrationpatterns.md section 2 (same code and check) | Keep whole (cell -4); shorten prose to ~120; link to the tutorial |
| 27 | ## Step 2: A Router in Front of the Pipeline | 138 | Runs the router and counts its calls | Cell `cs357-liascript-orchestrationworkshop-5`; checkpoint 2 | none | tut-orchestrationpatterns.md section 3 (same router) | Keep whole (cell -5); shorten prose to ~100 |
| 28 | ## Step 3: A Supervisor Loop With a Budget and Stop Conditions | 402 | Runs the supervisor; fires three stop conditions | Cells `-6`, `-7`; checkpoint 3 | none | tut-orchestrationpatterns.md section 4 (same `supervise`) | Keep whole (cells -6, -7); shorten prose to ~250 |
| 29 | ## The Cost Table + ### Common Mistakes | 333 | Fills the cost table; reads seven mistakes | Checkpoint 4 table | none | tut-orchestrationpatterns.md section 5 and its "Common Mistakes" callout | Keep the table; shorten the mistakes to the ones not in the tutorial (~220) |
| 30 | # Part VI + ## Code Route: Swap in Ollama | 199 | Swaps the stand-in for Ollama | Code block (Ollama swap); checkpoint 5 | tut-orchestrationpatterns.md:586 names Part VI | tut-orchestrationpatterns.md section 6 (same swap) | Keep, shorten to ~150; link to the tutorial |
| 31 | ### What One Real Run Looked Like | 294 | Reads Bill's real llama3.2 run | No cells | tut-orchestrationpatterns.md:586 names Part VI | Unique to this page | Keep (294 words); shorten to ~200 |
| 32 | ## No-Code Route: Run the Protocol by Hand | 274 | Runs the protocol with presets by hand | No cells; checkpoint 5 | tut-orchestrationpatterns.md:586 names Part VI | tut-orchestrationpatterns.md section 7 (same no-code path) | Keep, shorten to ~180; link to the tutorial |
| 33 | ## Where These Controls Appear in the Lab | 63 | Maps each control to the lab | Mapping table | tut-orchestrationpatterns.md:586 names Part VI | lab-multiagentdebate.md (the lab it maps to) | Keep (63 words) |
| 34 | # Part VII + ## Model 5: Reflection and Recovery | 250 | Reads the two reliability upgrades and a compact loop | Code block (compact loop) | none | This summarizes Part III (rows 11-18), which is the full treatment | Shorten to ~150: keep the compact loop code whole and one paragraph; link the rest to Part III |
| 35 | ### CTQs (21-22) | 176 | Matches controls to pipeline vs supervisor | Questions 21-22 | none | Unique to this page | Keep (176 words) |
| 36 | ## 4. Exercises | 563 | Does four extend-the-page exercises | Four exercises; starter code | none | Exercise 1 duplicates tut-orchestrationpatterns.md "Exercises" 1; exercises 2-4 are unique | Keep exercises 2-4; link exercise 1 to the tutorial (~350) |
| 37 | ## Reflection Prompt | 436 | Writes five reflection answers | Five prompts | none | tut-orchestrationpatterns.md "Reflection Prompt" overlaps the personal and societal prompts | Keep, shorten to ~250; the technical prompt is unique |
| 38 | ## Further Reading | 185 | Reads the sources | Links | none | tut-orchestrationpatterns.md "Further Reading" overlaps several links | Keep, trim duplicates to ~120 |
| 39 | # Going Deeper (optional) + ## 5. Fixed Pipelines, Explained Separately | 136 | Reads the optional fixed-shape reference | No cells | none | tut-orchestrationpatterns.md (the patterns); the workshop's own tables (rows 6, 24, 45) | Shorten to ~60; link the reference to the tutorial and keep one pattern table on the page |
| 40 | ### 5a. Sequential Pipeline | 61 | Reads the pipeline flow sketch | Text diagram | none | tut-orchestrationpatterns.md section 2; row 6 | Link to the tutorial (~30) |
| 41 | ### 5b. Router / Dispatch | 57 | Reads the router flow sketch | Text diagram | none | tut-orchestrationpatterns.md section 3; row 6 | Link to the tutorial (~30) |
| 42 | ### 5c. Parallel Fan-Out / Gather | 71 | Reads the fan-out flow sketch | Text diagram | none | tut-agentteams.md "Team Shapes and the Blackboard"; the critique session | Keep short (~40) or link; fan-out is not built elsewhere |
| 43 | ### 5d. Critique-Refine | 79 | Reads the critique-refine flow sketch | Text diagram | none | liascript-critiqueconsensusjudge.md (its own activity) | Link to that activity (~40) |
| 44 | ### 5e. Debate / Stochastic Consensus | 108 | Reads the debate flow sketch | Text diagram | none | liascript-critiqueconsensusjudge.md; lab-multiagentdebate.md | Link to that activity and lab (~50) |
| 45 | ### Recap: All Six Patterns, One Table | 45 | Reads the six-pattern recap table | Table | none | Duplicates row 24 (Model 4 table) and row 6 (Part I five shapes) | Keep one table as the reference sheet; link the other two to it |

## Totals by advice

| Choice | Rows | Words now | Words after |
|---|---|---|---|
| Keep as is | 2, 19, 33 | 124 + 94 + 63 = 281 | 281 |
| Keep whole (cells/code/recipes; prose may shorten) | 9, 22, 25, 26, 27, 28, 34 | 84 + 296 + 188 + 167 + 138 + 402 + 250 = 1,525 | ~1,200 |
| Shorten | 1, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15, 16, 17, 18, 20, 21, 23, 24, 29, 30, 31, 32, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45 | 8,740 | ~4,600 |
| Move whole to another page | none: the tutorial already holds the recipes and code, so the workshop links instead | 0 | 0 |

Core page after step B: ~281 + 1,200 + 4,600 = **~6,100 prose words**. The GUIDE activity row
is target 2,500, upper 3,500 for one deck; the in-class rows below are about 4,000, still over.
The page is scheduled as one meeting but its content spans Parts I-VII plus the optional
Going Deeper. claude to mark the rows; step B is several small commits.

## Which 75 minutes the "keep" rows fill

The syllabus gives this page one meeting: `_pages/syllabus.md` lines 511-518, week 9 date 0,
title "Orchestration and Multi-Agent Patterns", link `Activities/liascript-orchestrationworkshop.md`,
readings "Agent Frameworks" and "Measuring Multi-Agent Patterns". The next meeting (week 9 date 1,
lines 520-526) is *Critique, Consensus, and the LLM Judge*.

| Minutes | Rows | Why it belongs in class |
|---|---|---|
| 0-10 | 1 (intro), 2 (directions), 4 (before you start), 5 (today's plan) | Sets the digest task, the roles, and the day's shape |
| 10-25 | 6 (three patterns) + 7 (Model 1) | The vocabulary and the first POGIL model |
| 25-40 | 8 + 9 (Part II cell) + 10 (Model 2) | Students run the pipeline and router and read the seams |
| 40-55 | 11 (four loops) + 12 + 13 (ReAct trace) + 14 | The loop vocabulary and the worked trace |
| 55-70 | 20 (two families) + 22 (supervisor cell) + 23 (3b herdr) + 24 (Model 4) | The supervisor loop and Bill's running setup |
| 70-75 | 29 (cost table) + 33 (lab map) + 37 (reflection) | The measured wrap-up and the hand-off to the lab |

Rows 15-18 (safety controls and termination), 19, 25-28 (the Part V build-along), 30-32 (real
model and no-code), 34-36 (synthesis and exercises), and 38-45 (further reading and Going
Deeper) are take-home reading and extension, exactly as Today's Plan says. A 75-minute meeting
cannot hold the whole page; the in-class rows above are the core, and the Part V cells can run
in class or be assigned as the reading's hands-on part. claude to choose the split.
