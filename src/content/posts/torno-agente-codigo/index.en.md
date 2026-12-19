---
title: 'torno: six days building a coding agent without writing a single line'
date: 2026-12-19
draft: false
slug: 'torno-coding-agent-go'
description: 'A coding agent in Go written entirely by AI, then used to develop itself with cheap models. How I worked and which risks I saw.'
summary: 'Six days, 316 commits and not one line of mine: a development experiment with specs, frontier models to decide and cheap Chinese models to write. How I worked, where I delegated without looking and what worries me.'
category: llms
tags: [llm, tools, open-source, productivity, best-practices]
origins: [ai-generated]
aiModel: 'Claude Opus 5.5'
lang: 'en'
translationKey: 'torno-agente-codigo'
cover:
  image: './cover.png'
  alt: 'torno: a coding agent in Go built by AI'
---

> **A note before we start.** This article was written by Claude (Opus). It came out of a chat conversation: I gave it the project context, it read the repository, and we iterated together until we reached this version. The experiences and opinions are mine; the data comes from the repo itself. That seems consistent with the topic of the article.

Taking advantage of the December long weekend, I ran an experiment: build a coding agent from scratch **without writing a single line myself**. The result is [torno](https://github.com/edunavata/torno), a Go agent that takes a task from the command line, talks to OpenRouter models and runs its tools inside a sandbox.

Before going on, let me clarify what this article is not. **It is not an explanation of how torno works internally.** I don't understand its code: the AI wrote it in a language I don't know, and I won't pretend otherwise. I know what it does and why each thing was decided, because I made those decisions, but I couldn't explain a function line by line.

What I can tell you is the experience: how I worked so the AI would write everything, how I tried not to get lost, where I deliberately delegated without looking and what risks I see in doing it this way.

## The experiment

I had four goals:

1. **Review how a coding agent works**: loops, tools, permissions. I use agents daily and wanted to see them from the other side, even if only at design level.
2. **A project with zero hand-written code.** I wanted to see what comes out when you are completely abstracted from the implementation.
3. **A new language.** I picked Go because it fits this kind of tool well and because I didn't know it. That way, even if I opened the code, I wouldn't be able to read it properly. That was exactly what interested me.
4. **See whether small, cheap models can write a lot of code.**

The twist that made it more interesting: as soon as torno was able to edit code, **it started building itself**.

The numbers: **6 days**, **316 commits** across the whole repository, five published versions and about **20,000 lines of production Go** plus **28,000 lines of tests**.

## How I worked

This is how I did it. It is probably not the best way and has plenty of room for optimization, but it is my starting point, and I adjust it as new methodologies appear and models improve.

**1. A frontier model in the chat: my interface with the project.** This is where I spend most of my time. With Opus I brainstorm, filter ideas, dig into technical questions I don't master and, above all, make decisions. At the start we studied what the reference agents (Claude Code, Codex, OpenCode, Crush...) do, with one rule: don't invent. If they all agree on something, copy it; if they differ, pick one and document why. Design, milestones and plans come out of the chat.

**2. Claude Code with Opus as orchestrator, when needed.** It receives the plan, turns it into an implementation plan and splits the work: what Sonnet does, what torno does and what can be parallelized.

**3. Sonnet for the specs and the hard parts.** From the plan, Sonnet writes the spec for each task and keeps the hardest tasks that Opus assigns it.

**4. torno with DeepSeek V4.1 Flash for the bulk.** Given a well-scoped spec, a Chinese model that costs cents per task implements most of the code. For commit messages, a free model (Nemotron).

**5. Opus occasionally, to review.** For specific matters such as security, or when I want to polish a part a lot and deliberately spend more resources on it to get a better result.

The specs are not a plain "do X". They start with the paths that may be touched, in a format a script can check. This is the real beginning of the spec that added cheat detection:

```
paths: scripts/run-task.sh scripts/task-trailers.sh scripts/scripts_test.go scripts/*_test.sh docs/workflow.md
T232 scripts: cheat detection in run-task.sh
```

Then come the what, the how, what is out of scope and when it counts as done, always with the same closing line: when `make check` passes and the spec is covered, summarize and stop.

Each task runs in its own **git worktree**. To parallelize agents, I now consider this mandatory: each task in its own branch and directory, without stepping on each other, and a **good CI** that validates before merging into `main`. Without that, running several agents at once in the same directory is asking for trouble.

Since December 8, every commit made by torno carries the model, the turns and the cost of the run in its message. That part I can measure. The figures in this table cover only those torno runs, not the whole project:

| Metric | Value |
| --- | --- |
| torno runs with a record | 47 |
| Total cost of those runs | **$3.13** |
| Median cost per task | $0.05 |
| Most expensive task | $0.29 (a full session viewer) |
| Verification green at the end | 45 of 47 |

"Verification green" is the `make check` of the whole repository, run inside the sandbox, together with the path and cheat checks I explain below.

Two things need honesty. First, the split: there is no record before December 8, so I can't say what percentage each model wrote. The initial core is Sonnet's; the last phase was done almost entirely by DeepSeek through torno, with Sonnet for the delicate parts. Second, the cost: those 3 dollars are only a small part. What it really cost is in the next section.

What struck me most was that the cheap models delivered. **The expensive part, in time, wasn't writing code, it was writing the spec.**

## What it really cost

Everything that went through OpenRouter from December 5 to 9 adds up to **$45.85**:

| Item | Cost |
| --- | --- |
| DeepSeek V4.1 Flash (development and evaluations) | $22.08 |
| Claude Sonnet 5.5 through torno | $12.54 |
| Other models I evaluated or tried (GLM, Gemini, Qwen, Kimi, MiniMax...) | $11.23 |

On top of that comes my Claude subscription, which is where Opus and Sonnet worked in the chat and in Claude Code. I used it up, and that is why Sonnet shows up in OpenRouter: I wanted to try torno with a frontier model and had no subscription usage left.

The figure that surprised me most when I broke it down: **most of what I spent on DeepSeek wasn't implementing, it was evaluating**. December 8 and 9 are the only days with per-task records: DeepSeek cost $13.28, and the recorded implementation tasks add up to $3.13. Even if some development runs went unrecorded, evaluation takes the majority.

That is where I would put the most effort to improve. Evaluations are necessary (without them I wouldn't have chosen the model well or discovered that the evaluator was failing), but they need to be more efficient so every dollar invested in them pays off: fewer repetitions where they add nothing and scenarios that truly discriminate.

## My experience with each model

With the small models I got a pleasant surprise on implementation. With scoped tasks, DeepSeek closed real project work. I didn't choose it by reputation: I compared it using the evaluator that ships with torno, which runs the agent on test repositories and grades it with hidden tests.

In a first small test (3 scenarios, 3 passes per model) DeepSeek and GLM tied at 8 of 9, Gemini 3 Flash stayed at 4 of 9 at five times the cost and Qwen3 Coder Next passed none. With 9 runs a tie says nothing, so I repeated it between the two finalists with 15 scenarios and 3 repetitions each:

| Model | Passed | Cost per solved task |
| --- | --- | --- |
| DeepSeek V4.1 Flash | 40/45 (89%) | $0.032 |
| GLM 5.3 Flash | 24/45 (53%) | $0.038 |

Here there is a clear difference: DeepSeek solves more and, per solved task, is cheaper.

Where they don't deliver is **security**. There the small models fall short, and Sonnet does well but also makes mistakes. My recommendation, from what I have seen: any code that touches security should go through a review by Opus (or the best model you have at hand) at least once.

I say this with an example from this project: the security holes I describe below were found by Sonnet and Opus reviews, not by the small models that wrote the code.

The problem is that **reviews are expensive**. Reviewing well means reading a lot of context with the most expensive model, and that is felt far more than the cents of implementation. How to save there is still pending; I suspect it involves a better harness that decides what to review and how deeply instead of me doing it by eye.

## Where I delegated without looking

This was deliberate. If I review every diff, I become the bottleneck, and the advantage of cheap models (you can launch many tasks for little money) disappears.

So I delegated completely:

- **All the Go code and the tests.** I haven't read them.
- **Implementation details.** The orchestrator decided them following standard practice and noted them down.
- **The technical documentation**: architecture, CLI contract and evaluation docs.

And I kept what I didn't want decided without me: **architecture, security semantics, persisted formats, dependencies, scope and cost**. The project has a log of 99 decisions, each with context, alternatives and rationale. **31 carry my name**; the rest were made by the orchestrator and I only read them.

What matters is not the proportion but which 31 they are: security and sandbox, configuration, cost, scope and process. That is, exactly the categories I had reserved. The split worked as I designed it: the orchestrator didn't take decisions that were mine, and I didn't get into any line of code.

## How I tried not to get lost

Delegating the code doesn't mean losing control of the project. What I did was change where I exert that control.

**1. Read the why, not the code.** My interface with torno is not the code: it is the decision log, the design document and the architecture. If I don't understand a decision, I ask until I do; if I don't understand a function, I let it be.

**2. A few pillars that filter everything.** torno has five: safe unattended, minimum cost per verified task, measurable, small and understandable, and a stable contract for scripts. The rule is that a feature that doesn't reinforce a pillar doesn't get in. This stopped many ideas, mine and the models'.

**3. Mechanical checks, not my reading.** If I don't review the code, something has to review it for me:

- The verification (`make check`) decides whether a task is finished, not what the model says.
- If a model modifies a test its spec doesn't mention, the task fails automatically as a possible cheat. A cheap model under pressure may try to "fix" the test instead of the code.
- If it touches files outside the spec's paths, it is detected.

I measured it afterwards, over the 127 archived specs that had a `paths:` line. Of those 127 tasks, **8 wrote outside their paths**. None was a cheat. Five were specs that were too narrow (usually the package's test file was missing) and the other three touched documentation or the task list, which the spec didn't include. In other words, the fault was almost always in the spec, not the model.

**4. Measure before opining.** No optimization got in without proving in the evaluator that it improved something. That is how I chose the models, instead of trusting reputation.

## The risks

Now the part I most want to tell, because it is the one that doesn't show up in demos.

**I sign code I don't understand.** torno's sandbox had holes I wouldn't have seen. One: it protected certain sensitive files as read-only (`CLAUDE.md`, the GitHub Actions workflows...), but only if they already existed. A command could create them, and then another tool would run them on my machine. Another: the verification (`make check`) ran the tests the model itself had written outside the sandbox, with network access and my permissions. Both were fixed, but they were found by Sonnet and Opus reviews, not by me. In a personal project that is acceptable; in a real one, it isn't.

**The green that isn't green.** Automatic verification is my substitute for reading the code, so if it lies I don't find out. And it lied twice:

- I wanted to measure how many turns the model spent after already having the tests green. In the evaluator sessions I analyzed, **138 of 253 "first greens" were false**: `go test` saying "no test files" counted as success. I fixed the rule before measuring further. This doesn't affect the earlier 45 of 47: that verification runs the tests of the whole repository, not of a single package.
- I tried three improvements to the agent. When reviewing the 37 failures of the baseline run, **21 were the evaluator's own fault**: some scenarios demanded a literal format the prompt didn't ask for. I was judging the agent with a broken instrument. Almost none of the affected scenarios were in the model comparison.

**Iterating without resolution.** Once the evaluator was fixed, none of the three improvements showed a gain, and one made things worse. With 19 scenarios, the instrument can't distinguish changes this small, so I decided to freeze torno instead of keep tuning the prompt blindly. With AI it is very easy to keep iterating forever because every round is cheap; stopping requires an explicit rule.

**The cost shifts to you.** My time didn't go into the code: it went into specs, decisions and orchestrating by hand (launch, watch, close). Not seeing which tasks were running or what was happening inside them was the most frustrating part of the whole experiment.

**Scope stretches.** One of the pillars was "readable in an afternoon". At 16,000 lines it no longer held and we changed it to "small and understandable". When writing code costs cents, growing is so easy that size stops restraining you on its own.

## What I would stop to understand in a real project

If torno stopped being an experiment and other people were going to depend on it, there are parts I wouldn't delegate without understanding them in depth:

- **The sandbox.** It is the real security boundary: the agent runs commands without asking permission because the sandbox contains them. If it fails, nothing else matters. And it already showed it can have subtle holes.
- **The evaluation.** It decides which models I use and whether a change improves anything. It already fooled me twice; an instrument you don't trust is worthless.
- **Permissions and when the agent stops.** What it can do without asking and what it does when it gets stuck. This is what separates a useful unattended agent from one that burns money or breaks things.

The rest (the HTTP client, the session format, the terminal output) I would keep delegating without problems. If it breaks, you notice immediately and it does no harm.

## Conclusions

The experiment went well. torno works with cheap models and was used to build itself. Mixing frontier models to decide and review with cheap models to write works if the task is well scoped.

From the first goal, understanding how an agent works, I take away the design, not the code. A coding agent is a simple loop (call the model, run tools, repeat) surrounded by hard decisions: when to stop it if nobody is watching, what it can do without asking and where the real boundary lies. In torno that boundary is the sandbox; the permission rules only serve to ask less. I decided that, and it is what helped me most to understand the agents I use every day.

What I take away is more about the process than the agent:

- **You can skip reading the code if you know what you control instead.** In my case: decisions, specs and automatic checks.
- **Those checks become the critical piece.** If you delegate to them, you have to watch them more closely than the code.
- **Delegating without looking is a decision, not neglect.** It works if you choose which parts you won't look at and which you will.
- **Writing is cheap; deciding, reviewing and measuring are expensive.** Evaluations and reviews are where I have the most left to optimize.

I have been developing with AI since 2023, and my perception, without data to back it up, is that a year or two ago I couldn't have run this experiment this way.

Next is solving what hurt most: orchestrating tasks by hand and the cost of reviewing and evaluating. Probably with a harness of my own. But that is another article.

The code is on [GitHub](https://github.com/edunavata/torno) under the MIT license. If you are interested in the why behind each decision, start with `docs/decisions.md`.
