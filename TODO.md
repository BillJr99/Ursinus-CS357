# TODO

- [ ] Break the assignments and labs into smaller, digestible steps, done one at a time rather than in large parts.  Explain the tools as they come up, including git, hooks, and permissions, instead of assuming them.  Build the charter files and the agent files (AGENTS.md and the rest) from scratch with the students rather than handing them a scaffold. (added 2026-09-22)
- [ ] Teach each concept in isolation first, one at a time: hooks, skills, MCP, permissions, and the rest, each one small enough to run on its own and see what it does.  Then write a tutorial that puts them together into one working system, so students see how the pieces compose only after each piece is already familiar. (added 2026-09-22)
- [ ] Break each assignment down the way the OpenCode Studio and Local Agent labs need to be broken down: into smaller pieces, each completed and checked in one iteration, so that students take one small step at a time rather than working through a large part before seeing any result. (added 2026-09-24)
- [ ] Improve materials and tutorials on using the shell and configuring applications. (added 2026-09-25)
- [ ] Eliminate "bring with you" items from the readings
- [ ] Slow down the first half of the course: spread the early units (workbench and coding agents, local AI, skills, prompt engineering, the Karpathy and Gauntlet loops, tool use, and MCP) across more meetings, and shift the first-half deliverable dates to match, so each concept gets its own small, runnable step before the next begins. (added 2026-09-30)
- [ ] Consider an assignment in which students fine-tune a small model with LoRA or build a RAG system over a corpus of their own, then compare the two on held-out questions (the Offline RAG and LoRA tutorial is a possible starting point). (added 2026-10-07)
- [ ] Consider an opencode only environment possibly with Docker for isolation; look into Docker Sandbox
- [ ] Restructure lecture and assignment topics to be more focused; consolidate material to "do less and be awesome"
- [ ] Have a separate dev docker container that runs as the root user and runs opencode in auto mode, but that is isolated to a workspace subdirectory of the current directory
- [ ] Simplify software environment setup to OpenCode and a docker container with the required software including TUI OpencCode
- [ ] Consider continued use of Jetstream2 (added 2026-10-19)
- [ ] Make sure we talk about specific skills at the project level: name the skills (the SKILL.md files, how they are scoped and triggered) that each team's final project uses, and discuss them explicitly when the project is introduced and at its checkpoints, not only in the Skills unit. (added 2026-10-22)
- [ ] Improve student accountability through firm deliverable schedules and clearer late policies: publish a deliverable calendar students can plan against, state the late penalty and any grace or extension mechanism in plain terms up front, and apply it consistently. (added 2026-10-22)

- [ ] Simplify the language across the course so each page is concise and easy to scan:
  - **Syllabus table:** shorten the wording in the schedule table (titles, reading entries, and deliverable descriptions) to the minimum a student needs; move any longer explanation to the linked page instead of the table.
  - **Assignments:** tighten the assignment pages' wording. Where an assignment has multiple parts or multiple options (for example, a choice of tracks, topics, or deliverables), give each part or option its own page and link to it from the parent assignment page, so no single page has to carry all of them.
  - **Lecture decks:** simplify the language in the LiaScript decks (shorter sentences, fewer asides per slide), and split any deck that covers several distinct topics into focused decks that the syllabus links to individually.
  - When splitting pages, keep the syllabus `dlink` / `rlink` entries, the Canvas deploy (`ursinus_canvas.py` and the inline-change script), and the rubric `rubricpath` references pointing at the right pages, and update the Canvas shell with a dry-run-first inline change if titles or links move.

- [ ] Instructional design pass on the notes and LiaScript templating: shift detailed explanations from the notes into fully worked tutorials, keep the notes concise for live in-class use, and link each tutorial from its notes page (and possibly from the syllabus); structure the notes for learning (objectives up front, short checks for understanding, consistent layout); incorporate Universal Design for Learning (UDL) principles (multiple means of engagement, representation, and action and expression); meet WCAG accessibility guidelines and check each page with the WebAIM WAVE evaluation tool; and improve the LiaScript templates (shared macros and reusable components, consistent deck structure) so new and existing decks stay consistent. (added 2026-10-29)
  - From the session "Access by Design: AI Strategies for Inclusive Course Design in Higher Education" by Loffert and Xie (2026 AAC&U Conference on AI and Higher Education), slide "AI-powered content organization": use AI to organize content clearly, logically, and in multiple formats, with a consistent, predictable layout for course materials and assignment deadlines. Starter prompt: "I am [role] teaching a [specific course, size, level, meeting lengths/times per week] and need help designing a consistent, predictable layout for my course materials and deadlines, with a focus on accessibility and Universal Design for Learning (UDL) principles. Please create a template that I can use for each week of the course. This template should include sections for the following: weekly overview, learning objectives, readings, assignments, etc."
  - From the session "Access by Design: AI Strategies for Inclusive Course Design in Higher Education" by Loffert and Xie (2026 AAC&U Conference on AI and Higher Education), slide "AI-powered scaffolding": use AI to provide clear, step-by-step instructions for existing assignments or projects. Starter prompt: "[copy and paste or attach existing assignment] Rewrite this assignment into a clear, student-facing brief that supports Universal Design for Learning (UDL). Focus on clarity, accessibility, and step-by-step guidance. Use plain, direct language that anticipates confusion and avoids jargon."
  - Consider an autoresearch loop: an agent that audits each notes page, tutorial, and LiaScript deck against WCAG (checked with WAVE) and the UDL principles, applies fixes, re-evaluates, and iterates until the pages pass. (added 2026-10-29)

- [ ] Investigate GitHub Codespaces as the course development environment (setup, devcontainer, cost and student quotas, fit with the OpenCode and Docker workflow). (added 2026-10-29)

- [ ] Consider proficiency-based grading standards (for example, standards- or specifications-based grading) that reward on-time submissions and consistent, sustained effort across the term. (added 2026-10-29)

- [ ] Consider LangChain Managed Deep Agents (LangSmith) for the course: https://docs.langchain.com/langsmith/python/managed-deep-agents-overview (added 2026-10-30)

- [ ] Consider building a tutoring agent for the course, from the session "Building AI Agents for Teaching and Learning: Purpose, Design, and Human Judgment" by Sen and Khodarahmi (2026 AAC&U Conference on AI and Higher Education), slide "How do we ensure effective learning and guardrails?": a tutor (Claude Code in the assignment repo, following a tutor's-rules CLAUDE.md that I write) talks with a simulated student (Claude playing a student from a persona sheet of who they are and what they get wrong); a grader (Claude reading the transcript against a rubric of what the tutor must and must not do) produces a scorecard, and I revise the tutor's rules and repeat. (added 2026-10-30)

- [ ] Grade the sprint boundaries: move points from the 75-point Demo Day submission onto the three sprint boundaries, or grade each boundary complete or not yet, in step with the accountability and proficiency-based grading entries above. (added 2026-10-31)

- [ ] Let a team marked not yet at a sprint check show the item by the next class meeting for credit, in step with the proficiency-based grading entry above. (added 2026-10-31)

- [ ] Put a recurring 20-minute project studio block on Thursdays in weeks 11 to 13, so the sprints have class time between the sprint checks. (added 2026-10-31)

- [ ] Rebalance the sprint boundaries: Sprint 2 runs only from the Project Sprint session to the gallery walk (two class days), yet it carries all agents implemented (Direction A) and a 4-6 page risk analysis (Direction B). (added 2026-10-31)


- [ ] Collapse the two role sets (Manager, Recorder, Presenter, Reflector in class; Coordinator, Builder, Evaluator, Scribe on the project) into one, and keep standups, decisions, and roles on one team board or PROJECT.md. (added 2026-10-31)

- [ ] Run the CATME-style peer pulse at every sprint boundary, not only at check-ins 2 and 3. (added 2026-10-31)


- [ ] Consider meeting minutes with attendance, and with one owner and a date on every action item, as an individual-participation record. (added 2026-10-31)

- [ ] Consider issue and pull-request ownership for project teams: every task an issue assigned to one person, and every pull request reviewed by a named teammate, so the repository history shows who did what (fits Directions A and C better than B). (added 2026-10-31)

- [ ] Align the lectures, tutorials, and activities with the assignments and labs, so that each one prepares students for the assignment it leads to.

- [ ] Simplify the assignments, break the code and no-code paths into separate linked pages, and have the notes cover both the code and no-code approaches for each topic.

- [ ] Make the project more defined and project-based, and more practical for groups to execute: clearer coordination (who does what, by when) and a focus on group accountability.

- [ ] Simplify the Overview assignment and streamline its software setup. Leave the Warmup syllabus survey assignment unchanged.

- [ ] Refine the rubrics and the assignment steps: make each rubric row match what the assignment steps ask students to do, and make each step concrete enough to check.
- [ ] Give each lab and assignment a component that relates directly to the team project, so the work students do in labs and assignments also moves their project forward. (added 2026-11-09)

- [ ] Add an ungraded interview with each student (a short one-on-one conversation about their work and progress).

- [ ] Add a grading component tied to on-time submissions.

- [ ] Have students submit any warmup survey in Canvas. This supersedes the earlier instruction to leave the warmup survey unchanged; the Overview assignment TODO is unaffected.
- [ ] Include an updated syllabus quiz based on the current syllabus.

- [ ] Break the AI Workbench lecture, tutorial, and Overview assignment into a gentler start. Teach only the shell, Git, and agent setup students need right away. Move Docker and agent isolation to a later meeting.

- [ ] Use a developer agent skill in a CS357 lab or project checkpoint. Choose one focused skill from [Matt Pocock’s skills](https://github.com/mattpocock/skills) or [Poteto’s Noodle skills](https://github.com/poteto/noodle/tree/main/skills), such as a testing or code-review workflow. Have students apply it to a small change and explain how they checked the result.

- [ ] Discuss AI in the software development lifecycle (AI SDLC): where AI can help with requirements, design, implementation, testing, and maintenance, and what people still need to review and verify.
- [ ] Consolidate the course goals and course objectives into one list. Preserve each distinct learning outcome and remove duplicates.
- [ ] Expire assignments automatically when the late penalty would bring the score to zero or on the last class day, whichever comes first: update the code/ scripts (Canvas deploy, syllabus tooling) and the course skills that set due and lock dates, and install the updated skills wherever they are used.
- [ ] Consider making the number of on-time submissions and attendance graded Gradebook elements (for example, Canvas assignment groups or columns that count toward the final grade), and update the syllabus grading section and the code/ scripts that build the Gradebook to match.
- [ ] Simplify the lectures so they build up the scaffolding the assignments need, which then lets the assignments carry less scaffolding themselves.
- [ ] Spread out the assignment types: add more written assignments and perhaps fewer lab and project submissions, or make the written assignment a lab and eliminate written assignments outright.

- [ ] Look at my own AI setups and structure the class lectures, labs, and assignments around them: the multi-agent workbench of terminal panes (several coding-agent harnesses side by side, each with its own model and quota), a shared rule book (AGENTS.md) that every agent reads, permission policies and hooks that ask before deleting, sudo, or touching secrets, a shared job board (kanban cards) that any agent can resume from, native subagents briefed with fresh context and a model chosen for each job, planned context resets with written handoffs, scheduled no-model checks (crons) that nudge agents, cross-model code reviews, and throwaway Docker containers for builds and tests. Map each piece to a unit (coding agents, skills, hooks and permissions, MCP and tool use, multi-agent orchestration, evaluation and evidence) and build a lab in which students assemble a small version of it step by step, one piece at a time. (added 2026-11-29)
- [ ] Consider consolidating the tutorial pages, including the ones the syllabus does not link, so that the course keeps only the tutorials that correspond to the course schedule.  Merge or retire the rest, and update the links to any page that moves, with a redirect from its old address. (added 2026-11-29)
- [ ] Break up assignment and project deliverables into smaller pieces, each with its own deadline, so students submit and get feedback on each piece in turn. (added 2026-11-29)
- [ ] Engage external partners (industry, nonprofit, campus offices or community organizations) as project clients, guest reviewers or sources of real problems and data for the course. (added 2026-11-29)

- [ ] Use ungrading, and have assignments expire early, with a limited-use alternative: an oral defense in place of an expired assignment. (added 2026-11-29)
- [ ] Use ungrading. (added 2026-11-29)
- [ ] Have teams establish themselves up front, and write a script that forms those groups. (added 2026-11-29)

- [ ] Organize and streamline the project process and team organization (added 2026-12-02). Things to tackle:
  - **Team formation and size:** settle how teams form and the team size (this semester is 4 teams of 4 per the syllabus), and whether the team survey (`asmt-teamsurvey.md`) drives formation.
  - **Roles:** collapse the two role sets into one (see the earlier entry) and write it once.
  - **Milestones and check-ins:** a short, predictable list of sprint boundaries and check-ins, each with one owner and one date, in step with the sprint-grading and rebalancing entries above.
  - **Demo Day order without drawing lots:** publish a deterministic presentation order (for example by team name or a fixed schedule) instead of drawing lots.
  - **Project page and rubric consolidation:** one place for the final project, proposal and project-thread instructions and one rubric, with the other pages linking to it.
  - **Duplicated or conflicting instructions to reconcile (pointers only):** `_pages/Projects/proj-finalproject.md`, `_pages/Projects/proj-finalprojectproposal.md` and `_pages/Projects/proj-pblthread.md` (sprint check, standups, roles), `_pages/syllabus.md` (team size and Demo Day: four teams, about fifteen minutes each), and the OneNote Class Agendas for the project sessions.
- [ ] Condense the course material and align it with the assignments: make class notes and tutorials concise and cohesive, put each example where students need it for an assignment, and replace repeated explanations with links. (added 2026-12-02)
- [ ] Canvas availability windows (Ursinus Boilerplate Code's Canvas deploy and any other assignment-creating scripts): unlock each assignment on its syllabus hand-out date instead of the term start, and lock it N days after its due date, where N = ceil(100 / late penalty percent per day) from the syllabus (10% per day gives 10 days). Inline updates and syncs move unlock_at and lock_at whenever the hand-out or due date changes.
- [ ] Make the LiaScript decks flow more like the teaching briefs (the order and pacing used in class), and move the other material into tutorials linked from the decks; add a speaker view in LiaScript if it supports one. (added 2026-12-07)
- [ ] Use my LiaScript renderer (http://www.billmongan.com/LiaScript/, the BillJr99/LiaScript fork) instead of the stock https://liascript.github.io/course/ renderer for every deck link. (added 2026-12-07)

- [ ] Consolidate the syllabus policies on attendance, late assignments, and generative AI. Revise them so students can more easily follow them, including by scheduling when assignments open and close. Update Ursinus Canvas and the related scripts to match.

- [ ] Assignments: add a first-draft due date before each final due date. Grade the first draft all-or-nothing on submission, with heavy written feedback. Grade the final draft partly on how well the student incorporated that feedback and reflected on it, including a short reflection on the changes.
- [ ] Arguing about a late penalty, asking to waive an applied late penalty, or inquiring about a zero or late grade assigned to late work shall result in a one letter final grade reduction on the first incident, and be reportable as a violation of academic integrity for fabrication of results on subsequent incidents, regardless of outcome. (added 2026-12-15)
- [ ] Require students who submit work more than halfway through the late period to present the assignment to the class to earn half credit. For example, with a 10% daily penalty over 10 days, this applies to work submitted more than 5 days late. (added 2026-12-15)
- [ ] Specify that the literature review is a survey paper. Give students a step-by-step guide to the required format, and consider providing a first draft. Make the bibliography an individual assignment, not a group assignment. (added 2026-12-15)
