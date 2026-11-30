---
title: AI 
seoTitle: AI Automation Case Studies | Multi-Agent Systems and Evals
description: Problem, build, result. Case studies in multi-agent orchestration, adversarial evaluation, and creative workflow automation.
tags: []
modified: 11-22-2026
created: 09-09-2026
draft: false
aliases: [digital-garden/how-i-use-llms]
---

# AI

A collection of case studies for AI tools. Curious about my relationship to AI? Check out my [[ai-manifesto|AI Manifesto]].

## Case Studies

Ready-to-use kits showing how I help a team adopt AI tools and keep using them.

### [Script Assistant](projects/script-asst) *(Claude Code plugin)*

> [!ai]- Summary
> **What it is:** A Claude Code plugin that files a screenwriter's raw ideas into organized Obsidian notes and turns research questions into sourced notes. It doesn't write the script or come up with ideas.  
> **Problem:** A writer's ideas pile up in one place and have to be sorted by hand into the right notes as the story takes shape. A chat assistant can't do that job reliably: it has to be re-briefed every time, and it can't show what it changed.  
> **My role:** I defined the problem from my own writing process, designed the workflow and note system, directed Claude Code agents to build it from my specs, and designed the evals that gate each part.  
> **Status:** As of 2026-10-28, the MVP for *Script Assistant* is built. It covers the Pre-Writing Phase only. Next up is the Writing Phase.  
> **Build:** Opus 5.5 workers wrote the tests and code, directed from Fable 5.1 and Opus 5.5 sessions.  
> **Tools:** Claude Code (plugin host, agents, hooks), Claude Opus 5.5 and Sonnet 5.5 (agents), Obsidian (notes, backlinks, comments), Python (Run manager and Edit guard), Node (the research script)  
> **Methods:** spec-first tests written by a separate worker, bare-model baseline runs, model-judge graders that quote evidence, a skeptic review before the build, 3-of-3 pass gates  
> **Outcome:** On a real project, one migration run filed 25 ideas in about 13 minutes. All 25 were approved on the first check, and the Edit guard accounted for every one of the 96 changes. A research run turned one question into a footnoted note in 19 minutes. No run asked for permission, down from 14 prompts in the first test. All 354 code tests pass, and the migration-verifier passed all 17 of its eval cases in 3 of 3 runs.

### [Insurance Intake](projects/ins-intake) *(email workflow)*

> [!ai]- Summary
> **What it is:** An AI workflow that reads an insurance brokerage's shared inbox, drafts the record a staff member would normally type out, and sends it to a broker to check. Every email, approval, and correction is logged, and the broker's corrections feed back into the AI's instructions. Demo build, made-up data.  
> **Problem:** Someone reads every email, figures out which client and policy applies, and types a record into the brokerage's main system with dates to follow up. These emails aren't tidy.  
> **My role:** Designer and builder. Build time: 6 days, while learning n8n.  
> **Status:** Working demo, not in production. Nothing is filed until a person approves it.  
> **Outcome:** On a scored test of 12 deliberately messy emails, it got every email's type right, as well as 71 of 72 details. All for about fifth of a cent per email.  
> **Methods:** n8n (self-hosted) · Claude Haiku 5.5 · Gmail · Claude Code

### Eval Suite 

> [!ai]- Summary
> Coming soon!

## Enablement Kits

### Insurance Intake

> [!ai] Summary
> Coming soon!

### Dental Clinic

> [!ai] Summary
> Coming soon!

## How I Use LLMs

The case studies are the finished builds. Behind them is a working setup I use every day: custom agents, plugins, skills and MCP servers, from single-purpose utilities to multi-step systems with their own rules, templates, and error handling. My main driver is Claude Code, with occasional help from Codex. Claude Desktop and ChatGPT handle discussion and light research.

Some of these repos aren't public yet. Others, like `/take-notes`, are only as useful as the file conventions you already have.

### Building and maintaining my Claude Code setup

Agents don't always follow best practices when they build tools, and their configurations need upkeep.

- **[`/map-build`](https://github.com/mmabbs/mabbs-ai-tools/tree/main/tools/map-build)** walks me through a tool's design as a graph before I build anything. It starts from a single loop, makes every extra part earn its spot, sends the design to a skeptic agent, and saves it as an interactive page. Seeing every part, how they talk, and in what order keeps a simple tool simple and gives a complex one the structure it needs.
- **[`/audit-config`](https://github.com/mmabbs/mabbs-ai-tools/tree/main/tools/audit-config)** scans every layer of my Claude Code setup (rules, skills, hooks, plugins, MCP servers, memory, CLAUDE.md files, agents) across all my projects and flags anything stored in the wrong place, scoped too broadly, or duplicated. Claude stops working from contradicting instructions or context it doesn't need.
- **[`/sanitize-release`](https://github.com/mmabbs/mabbs-ai-tools/tree/main/tools/sanitize-release)** gets a personal tool ready for GitHub. It scans for secrets, private names, and anything that only works on my machine, strips them from a staging copy, and writes the README. A second reviewer agent checks what the scanner missed, so nothing goes public with my vault name or an API key in it.
- **[`/check-cc-health`](https://github.com/mmabbs/mabbs-ai-tools/tree/main/tools/check-cc-health)** gives Claude Code itself a health check: broken skill and agent references, stale memory paths, old conversations, leftover temp files, and update changes that touch my config. I catch them before they degrade the output.

### Turning repetitive work into repeatable systems

Obsidian holds the records and outputs of my LLM projects, organized with tags, frontmatter, inline metadata, and schemas.

- **`/take-notes`** writes notes to my vaults from templates, one per note type, each with its own frontmatter, body structure, and file naming. Notes of the same type share a structure, which makes file and content searches faster.
- **`/create-task`** creates task notes with priority, deadlines, context tags, and related files. Task notes lean on other note types for context, so keeping them consistent keeps everything connected and readable.
- **`/audit-vault`** sweeps my vaults for broken links, bad frontmatter, unused attachments, duplicate content, and empty daily notes. I can point it at one project, my tasks folder, or a whole vault, so cleanup is one command.
- **`/wrap-up`** closes a work session when I say "wrap up." It names the session, saves the transcript to my vault, runs quality checks on what changed, files leftover work into the right task note, and writes a session note. Tomorrow's session starts from what actually happened, not my memory of it.
- **`/split-pdfs`** splits a PDF into chapter files and builds a map-of-content in Obsidian with chapter stubs. Chapter-sized PDFs are much easier to parse and query than a 400-page monster.

### Staying informed on events and news

- **[`/find-events`](https://github.com/mmabbs/mabbs-ai-tools/tree/main/tools/find-events)** pulls upcoming Toronto tech events from Luma, Meetup, Eventbrite, and industry sites into a date-stamped note. Keyword filters and date limits mean I'm not tab-hopping across six platforms every Sunday.
- **[`/fetch-ai-news`](https://github.com/mmabbs/mabbs-ai-tools/tree/main/tools/fetch-ai-news)** runs every weekday across the Canadian AI beat (funding, hiring, policy, market moves) and writes a curated digest with sourced summaries. It deduplicates against the last five digests, so the headlines are always fresh.

### Learning on my own terms

Having an LLM make something for you isn't the same as having it teach you to make it yourself. How do I know when its output is reliable? Outside my own expertise, I don't! That's where source grounding, citations, verifier agents, cross-checking the same research with different vendors, and LLM-as-a-judge comparisons matter most.

- **`/visualize`** turns a concept I'm trying to understand into one interactive web page that runs the mechanism rather than just illustrating it. I can change the input with a slider or step through one stage at a time, and the numbers and state update live. One agent writes the plan and another builds the page, so I can judge the result against the plan.
- **`/designing-games`** makes the agent a design partner for games still at the idea stage. It brainstorms, digs into mechanics with real theory like flow and MDA, pushes back with alternatives that each name their cost, and checks new ideas against my pillars and past decisions. It also warns me when I'm about to revive an idea I already threw out, so I'm not going in circles six months in.

Having the agent walk through what it's doing also makes you a smarter user. Moving from the chatbot to the terminal helped here: you see the agent's thinking, work, and tool calls, which gives you more say in its choices and more accountability for the output. It also separates the hype of AI from its current reality: **the more you use LLMs the *smart* way, the more you realize just how unfinished the output can be without human input and judgment.**
