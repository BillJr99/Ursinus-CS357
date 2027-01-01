---
layout: textbook
permalink: /Tutorials/FullStackWithAgents
redirect_from:
  - /Tutorials/GmailReadOnly
  - /Tutorials/Cloudflare
  - /Tutorials/Publishing
title: 'CS357: Foundations of Artificial Intelligence - From Requirements to Deployment with a Coding Agent'
info:
  coursenum: CS357
  purpose: "To take one small full-stack app from a conversation about requirements to a tested, reviewed, continuously integrated deployment on Cloudflare, built by a coding agent inside a container, with a human deciding at every gate."
  eyebrow: "Tutorial"
  numbering: false
tags:
- agentic-development
- opencode
- oh-my-pi
- cloudflare
- testing
- ci
- agent-skills
---

## About This Tutorial

Ask a coding agent to "build me a questions board for class" and it will. It will pick the database, the fields, the length limit, and what happens when two people vote at once, and it will hand you a working app that answers questions nobody asked it. The code is rarely the problem. The problem is that every decision got made without you.
{: .tb-lede}

This tutorial builds one small app the other way around. You decide what it should do, the agent asks you about everything you left out, the agent writes each piece test first while you watch, a reviewer skill checks the result, GitHub runs the tests on every push, and nothing reaches the internet until you approve it. The app is a **Questions Board**: students post a question during class, upvote the ones they want answered, and the most-wanted question rises to the top. Everything works with either of the two coding agents this course uses, **OpenCode** and **Oh My Pi**.

## Key Concepts

| Term | Plain-English Definition | Where You'll Meet It |
|---|---|---|
| **Human in the loop** | A person approves each step that matters before it happens | Deploy and teardown never run without your yes |
| **Project charter** | A one-page agreement on purpose, users, scope, and who decides | `CHARTER.md` |
| **`AGENTS.md`** | The always-on instructions both agents read every session | The loop, commands, and rules |
| **Grilling** | An interview in which the agent asks numbered questions until every decision has an answer | The `grilling` skill |
| **Seam** | The public boundary a test checks behavior at, without reaching inside | The Worker's `fetch` handler |
| **Red, then green** | Write one test, watch it fail, write the least code that passes, repeat | The `tdd` skill |
| **Continuous integration (CI)** | A service that runs your tests on every push and pull request | `.github/workflows/ci.yml` |
| **Environment protection** | A GitHub setting that pauses a workflow until a named reviewer approves it | The `production` environment |
| **Teardown** | Deleting everything a deployment created, in order | The `cloudflare-teardown` skill |
{: .tb-full}

---

# Part I: The Workbench

## 1.  One Folder, One Container

The project lives in one folder, under git from the first minute. The agent runs inside a container that sees that folder and nothing else on your machine. Save this as `devbox/devbox.sh`:

<!-- run: id=cs357-tut-fullstackwithagents-2 viz=show -->
```bash
#!/usr/bin/env bash
# devbox.sh: open the project in the dev container. Usage, from the project folder:
#   devbox/devbox.sh            a shell
#   devbox/devbox.sh opencode   OpenCode
#   devbox/devbox.sh omp        Oh My Pi
# The container sees only this folder (at /work). Pass a model key and, only when you
# mean to deploy, Cloudflare credentials, through the environment.
set -euo pipefail
cd "$(dirname "$0")/.."
docker build -q -t cs357-devbox devbox >/dev/null
pass=()
for v in OPENROUTER_API_KEY ANTHROPIC_API_KEY OPENAI_API_KEY CLOUDFLARE_API_TOKEN CLOUDFLARE_ACCOUNT_ID; do
  if [ -n "${!v:-}" ]; then pass+=(-e "$v"); fi
done
exec docker run --rm -it --read-only \
  --tmpfs /tmp:exec --tmpfs /home/dev:exec,mode=1777 \
  --cap-drop=ALL --security-opt no-new-privileges --pids-limit 512 --memory 2g \
  --user "$(id -u):$(id -g)" -e HOME=/home/dev \
  -e GIT_AUTHOR_NAME="$(git config user.name)" -e GIT_AUTHOR_EMAIL="$(git config user.email)" \
  -e GIT_COMMITTER_NAME="$(git config user.name)" -e GIT_COMMITTER_EMAIL="$(git config user.email)" \
  "${pass[@]}" -p 127.0.0.1:8787:8787 \
  -v "$PWD:/work" -w /work cs357-devbox "$@"
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-fullstackwithagents-2) <!-- code-viz link -->

A `devbox/Dockerfile` based on `node:22-bookworm` installs git, OpenCode, and Oh My Pi at pinned versions. Three properties matter: the container sees one folder, the agent runs as your user and cannot install system software, and secrets are forwarded only when you set them at launch. Leave the Cloudflare credentials out until you mean to deploy.

## 2.  Permissions: Git Yes, `rm` No

The agent may change files, but every move and delete has to go through git, so `git status` shows it and `git restore` can undo it. Save this as `opencode.json`:

<!-- run: id=cs357-tut-fullstackwithagents-3 viz=show -->
```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "*": "ask",
    "read": "allow",
    "edit": "ask",
    "external_directory": "deny",
    "skill": { "*": "allow" },
    "bash": {
      "*": "ask",
      "git *": "allow",
      "git push *": "ask",
      "git clean *": "ask",
      "git reset --hard*": "ask",
      "npm test*": "allow",
      "npx vitest *": "allow",
      "npm ci": "allow",
      "ls *": "allow",
      "cat *": "allow",
      "rm *": "deny",
      "mv *": "deny",
      "rmdir *": "deny",
      "npx wrangler deploy*": "ask",
      "npx wrangler delete*": "ask",
      "npx wrangler d1 delete*": "ask"
    }
  }
}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-fullstackwithagents-3) <!-- code-viz link -->

Oh My Pi's `.omp/config.yml` holds the same rules, but the **first** matching pattern wins there, while OpenCode uses the **last**. When you port a block from one agent to the other, reverse it and test it. A rule matches command text, not intent: `find . -delete` and `node -e "require('fs').rmSync(...)"` delete files without typing `rm`, so the catch-all `ask` and the container are what stop them.

---

# Part II: Requirements Before Code

## 3.  The Charter

Write the charter yourself, short on purpose: what the app is for, who it serves, what "done" means, what is out of scope, and who decides what. For the Questions Board: students post and upvote anonymously, no accounts, no editing, no real-time updates. The non-goals line is the one that saves the most time, because an agent that knows what is out of scope stops proposing it. The roles table is the agent's written job description: you decide what to build and whether to merge, deploy, or tear down; the agent decides how to make the next failing test pass.

## 4.  `AGENTS.md`: The Loop, Written Down

`AGENTS.md` turns the loop into instructions both agents read every session:

```markdown
# AGENTS.md: Questions Board

Read `CHARTER.md` first. It says what this app is for and what you may and may not decide.

## How we work: one slice at a time, a human at every gate

1. **Interview before building.** For a new feature, run the `grilling` skill. Write the agreed behavior into `docs/spec.md` and stop for the human to approve it.
2. **Agree the seams.** Propose which public interfaces get tested and wait for a yes.
3. **Red, then green, one slice at a time.** Write one failing test, run it and show it failing, write the least code that passes it, run the whole suite. Then stop and summarize the slice.
4. **Commit each green slice** with a message that says why.
5. **Review, then refactor.** Run the `code-review` skill against `main` before a pull request.
6. **CI decides.** Push a branch and open a pull request; `.github/workflows/ci.yml` must pass before merging. Never push to `main` yourself.
7. **Deploy and tear down only on an explicit yes.**

## Rules

- Move or delete a tracked file only with `git mv` or `git rm`. Plain `rm`, `mv`, and `rmdir` are denied; `git clean` and `git reset --hard` always ask.
- Never write a token, key, or password into any file, commit, or log. Cloudflare credentials arrive only as environment variables.
- Never weaken a test to make it pass. If a test is wrong, say so and ask.
- Stay inside this folder.
```

## 5.  The Interview and the Spec

Start the agent with the one-line idea and hand it to the interview. It asks numbered questions, each with a recommended answer, and the next round asks only what your answers unblocked. When it has nothing left to ask, it writes `docs/spec.md`. Read the spec before you approve it; it is the contract every test comes from. For this app the spec fixes five behaviors: list questions ordered by votes then age; post a trimmed question and answer `201`; refuse empty or over-280 text with `400`; upvote and answer the updated question or `404`; and answer `404` for any other `/api/` path. The seam under test is the Worker's `fetch` handler, called the way a browser would call it.

---

# Part III: One Slice at a Time

## 6.  Red, Then Green

The scaffold is configuration, not behavior: `package.json` pins Wrangler, Vitest, and the Cloudflare test plugin; `wrangler.jsonc` binds the Worker to a D1 database and serves `public/` as static assets; `migrations/0001_create_questions.sql` creates the table with the length rule in the database too. Then the agent builds behavior, one slice at a time.

The `tdd` skill sets the rhythm: propose the seams, wait for a yes, write one failing test, show it failing, write the least code that passes, run the whole suite, stop. Here is the test file after five slices:

<!-- run: id=cs357-tut-fullstackwithagents-13 viz=show -->
```js
import { env, exports } from "cloudflare:workers";
import { beforeEach, describe, it, expect } from "vitest";

const api = (path, init) => exports.default.fetch(`https://board.test${path}`, init);
const ask = (text) => api("/api/questions", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ text }),
});

describe("questions board API", () => {
  beforeEach(async () => {
    await env.DB.exec("DELETE FROM questions");
  });

  it("starts with no questions", async () => {
    const r = await api("/api/questions");
    expect(r.status).toBe(200);
    expect(await r.json()).toEqual([]);
  });

  it("adds a question and lists it", async () => {
    const created = await ask("  What is a Worker?  ");
    expect(created.status).toBe(201);
    expect(await created.json()).toMatchObject({ text: "What is a Worker?", votes: 0 });
    const listed = await (await api("/api/questions")).json();
    expect(listed.map((q) => q.text)).toEqual(["What is a Worker?"]);
  });

  it("refuses an empty question and one over 280 characters", async () => {
    expect((await ask("   ")).status).toBe(400);
    expect((await ask("x".repeat(281))).status).toBe(400);
    expect((await ask("x".repeat(280))).status).toBe(201);
  });

  it("lists the most upvoted question first", async () => {
    const first = await (await ask("first")).json();
    const second = await (await ask("second")).json();
    const voted = await api(`/api/questions/${second.id}/upvote`, { method: "POST" });
    expect((await voted.json()).votes).toBe(1);
    const listed = await (await api("/api/questions")).json();
    expect(listed.map((q) => q.id)).toEqual([second.id, first.id]);
  });

  it("answers 404 for a question that does not exist", async () => {
    expect((await api("/api/questions/999/upvote", { method: "POST" })).status).toBe(404);
  });
});
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-fullstackwithagents-13) <!-- code-viz link -->

Watch the last test. It passed *before* the upvote route existed, because any unknown path already answered 404. A test that has never been red has never shown that it can catch anything. The `beforeEach` that clears the table matters too: without it, the tests share one database and the ordering test fails on leftover rows.

The Worker that makes the suite green:

<!-- run: id=cs357-tut-fullstackwithagents-14 viz=show -->
```js
// The Questions Board API. Static files in public/ are served by Workers Assets; this code
// answers only /api/* (see "run_worker_first" in wrangler.jsonc).

const MAX_LENGTH = 280;

function json(body, status = 200) {
  return new Response(JSON.stringify(body), {
    status,
    headers: { "content-type": "application/json" },
  });
}

async function listQuestions(env) {
  const { results } = await env.DB.prepare(
    "SELECT id, text, votes, created_at FROM questions ORDER BY votes DESC, id ASC",
  ).all();
  return json(results);
}

async function addQuestion(request, env) {
  let body;
  try {
    body = await request.json();
  } catch {
    return json({ error: "send JSON like {\"text\": \"...\"}" }, 400);
  }
  const text = typeof body?.text === "string" ? body.text.trim() : "";
  if (text.length === 0 || text.length > MAX_LENGTH) {
    return json({ error: `text must be 1 to ${MAX_LENGTH} characters` }, 400);
  }
  const row = await env.DB.prepare(
    "INSERT INTO questions (text) VALUES (?) RETURNING id, text, votes, created_at",
  ).bind(text).first();
  return json(row, 201);
}

async function upvote(id, env) {
  const row = await env.DB.prepare(
    "UPDATE questions SET votes = votes + 1 WHERE id = ? RETURNING id, text, votes, created_at",
  ).bind(id).first();
  return row ? json(row) : json({ error: "no such question" }, 404);
}

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    if (url.pathname === "/api/questions") {
      if (request.method === "GET") return listQuestions(env);
      if (request.method === "POST") return addQuestion(request, env);
      return json({ error: "method not allowed" }, 405);
    }
    const vote = url.pathname.match(/^\/api\/questions\/(\d+)\/upvote$/);
    if (vote && request.method === "POST") return upvote(Number(vote[1]), env);
    return json({ error: "not found" }, 404);
  },
};
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-fullstackwithagents-14) <!-- code-viz link -->

The page is one static file that calls the API. It shows every question with `textContent`, never `innerHTML`, so a student who types `<img src=x onerror=...>` into the box cannot run script on someone else's browser.

## 7.  Review, Then Refactor

Refactoring gets its own step, with the suite green before and after. Run the `code-review` skill against `main`: it checks the code against your standards and the behavior against `docs/spec.md`, and reports findings without changing anything. Decide each finding yourself. A review is a list of options, not a list of orders.

---

# Part IV: Ship It

## 8.  A Clean Run and CI

A long working session hides things: a file you never committed, a package you installed by hand, leftover local data. Before anything leaves your machine, run the suite from a fresh copy of the committed code in a throwaway container. Then push a branch and open a pull request. Save this as `.github/workflows/ci.yml`:

<!-- run: id=cs357-tut-fullstackwithagents-17 viz=show -->
```yaml
name: CI
on:
  push:
  pull_request:
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm test
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-fullstackwithagents-17) <!-- code-viz link -->

Then add a branch protection rule for `main` that requires the `test` check to pass before merging. Neither you nor the agent can merge red code, and the agent never pushes to `main` at all.

## 9.  Deploy With a Gate

You need a Cloudflare account and an API token that can do exactly two things: edit Workers scripts and edit D1. Start from the **Edit Cloudflare Workers** template, add **D1: Edit**, limit it to your account, and give it an expiry. The first deploy creates the database and copies its id into `wrangler.jsonc`; every later deploy belongs in a pipeline where the token never touches your laptop or the agent. Add the token as a GitHub secret, create a `production` environment with yourself as a required reviewer, and save `.github/workflows/deploy.yml`:

{% raw %}

<!-- run: id=cs357-tut-fullstackwithagents-18 viz=show -->
```yaml
name: Deploy
on:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npx wrangler d1 migrations apply DB --remote
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
      - run: npx wrangler deploy
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```
[Explain this example](https://billjr99.github.io/Ursinus-CS357/viz/?mode=explain#cs357-tut-fullstackwithagents-18) <!-- code-viz link -->

{% endraw %}

Start it from the Actions tab. It runs the tests and then waits at "Waiting for review" until a required reviewer approves. That click is the human gate, and it is recorded with a name on it.

## 10.  Teardown and Publishing

A deployment you forget about is still on the internet. The `cloudflare-teardown` skill shows what exists, offers a backup, deletes the Worker and then the database after separate approvals, and resets the database id.

Publishing a package is the same discipline one step earlier. [ShipIt]({{ site.baseurl }}/Tutorials/ShipIt) walks GHCR, Docker Hub, npm, and PyPI: a registry stores versioned artifacts, a tag names one version, and you authenticate with a token, never a password. Run `npm pack --dry-run` before you publish, publish to TestPyPI before PyPI, and verify from a clean directory as a stranger would. The Final Project's Direction C requires a package on a public registry with a CI badge.

## 11.  Wire an External Tool

An agent that can only answer from its prompt is limited. [MCP, REST, and OAuth 2.0]({{ site.baseurl }}/Tutorials/MCPOAuth) teaches the protocol; the short version is that a tool server exposes named operations over stdio or HTTP, and the agent lists them and calls the one it needs. Give the server the smallest grant that works: a read-only Gmail scope, never a broad one, and a token scoped to one job. The three routes in the retired Gmail tutorial, a CLI, a self-hosted server, and a hosted server, differ only in which piece of software sits between the agent and the mailbox. Never give an agent a token, client secret, or callback URL in a prompt.

---

## Where the Two Agents Differ

| Concern | OpenCode | Oh My Pi |
|---|---|---|
| Context file | `AGENTS.md` | `AGENTS.md` (also reads `CLAUDE.md`) |
| Skills folder | `.agents/skills/` | `.agents/skills/` |
| Permissions file | `opencode.json` | `.omp/config.yml` |
| Rule order | Last match wins | First match wins |
| Compound commands | Test your own rules before you rely on them | Checks each part of `a && b` against deny and prompt rules |
{: .tb-full}

## Questions to Work Through

1. The `tdd` skill forbids tests that pass by construction. Write one for this app and explain why it can never fail.
2. `opencode.json` denies `rm *`. Name two commands that would still delete a file, and say what stops each one.
3. Why does the deploy workflow run the tests again, when CI already ran them on the pull request?
4. Swap D1 for Supabase. Which files change, which new secret appears, and what happens to the tests?

## Further Reading

- [Matt Pocock's skills](https://github.com/mattpocock/skills): `grilling`, `tdd`, `code-review`
- [Cloudflare D1](https://developers.cloudflare.com/d1/) and [Workers static assets](https://developers.cloudflare.com/workers/static-assets/)
- [Testing Workers with Vitest](https://developers.cloudflare.com/workers/testing/vitest-integration/)
- [OpenCode permissions](https://opencode.ai/docs/permissions/) and [Oh My Pi](https://www.npmjs.com/package/@oh-my-pi/pi-coding-agent)
- [ShipIt: Build, Test, CI, and Publish One Artifact]({{ site.baseurl }}/Tutorials/ShipIt)
- Kent Beck, *Test-Driven Development: By Example*

## Terminal Walkthrough

Follow the setup for the shared project folder and review a change through Git before starting the full stack.

[Watch: Check the agent container setup]({{ site.baseurl }}/viz/?mode=terminal#cs357-agent-containers-walkthrough) · [Inspect the simulator]({{ site.baseurl }}/viz/?mode=simulate#cs357-agent-containers-walkthrough)
