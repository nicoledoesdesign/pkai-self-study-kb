# Self-Study Course

Here’s the initial prompt I used to create this section:

> OK, inside this vault is contained the materials, notes, transcripts, etc. of five weeks worth of activities in a study group on agentic AI. I would like to generate a concise summary as it relates to how to actually design and build AI agents. However, the other (related) topics should also be summarized, namely:
> 
> Use of GitHub
> Use of Obsidian
> Glossary (explanation of any relevant terms)
> Resources (any external sources of information/knowledge that were mentioned)
> 
> Right now, everything is all over the place and very difficult to find and digest.
>
> Another way to frame this task: go through the content of this Obsidian vault and create a self-study course on agentic AI.
>
> Let me know if you have any questions. There is no particular rush, this could run in the background and work through the materials iteratively.

---

_AI generated in dialogue with humans. Not fully reviewed._

A self-paced catch-up course synthesized from five weeks of sessions, field trips, and participant work in the PKAI Founders cohort on agentic AI. Designed for someone who needs to get up to speed quickly and actually build and deploy agents.

## How to Use This

Read the modules in order if you're starting from scratch. If you're partly caught up, skip to what you need. Each module is self-contained.

**If you only have 2 hours:** Read [[01 - What is Agentic AI]], then [[04 - Building Agents]], then [[06 - Running Agents in Production]]. That gets you to "can build and deploy."

**If you have 4 hours:** The 2-hour set above, plus [[10 - Prompting and Context Engineering]] (the discipline behind everything else) and [[11 - Operations]] (what to do when things break). That gets you to "can build, deploy, and recover."

**If you have a day:** Read everything in order.

**If you're building web/data agents** (agents that crawl the web, collect data, write to a database): read modules 04, 06, and 11 first, then jump to [[09 - Web and Data Agents]].

**If you're adapting someone else's agent rather than building from scratch:** read 01, 04, 05, then go to [[12 - Adapting and Extending Agents]].

## Modules

1. [[01 - What is Agentic AI]] — The core concept. Chat AI vs. agentic AI. The spectrum from skills to full agents.
2. [[02 - Your Toolchain]] — Obsidian, Claude Code, Git, GitHub, MCP. How the pieces fit together.
3. [[03 - The Projects Process]] — How to work with Claude Code on real projects. Setup → Plan → Execute.
4. [[04 - Building Agents]] — Hands-on: from Custom GPT to skill to agent. The anatomy of an agent. Step-by-step.
5. [[05 - Agent Architecture Deep Dive]] — Memory, continuity, authority. Freya as a full case study.
6. [[06 - Running Agents in Production]] — Cron, CLI auth, non-interactive mode. Getting agents running 24/7.
7. [[07 - Using GitHub]] — Git basics, daily workflow, collaboration.
8. [[08 - Using Obsidian]] — Setup, navigation, key tips, cross-project context via CLAUDE.md and memory.
9. [[09 - Web and Data Agents]] — Agents that crawl the web, collect data, and write to a database. Hosting, queues, rate limiting. Schlagerwolke as a worked example.
10. [[10 - Prompting and Context Engineering]] — The foundational discipline. Description quality, what goes in CLAUDE.md, getting Claude to push back.
11. [[11 - Operations]] — Debugging and recovery, cost and token budgeting, context windows and compaction, safety protocols.
12. [[12 - Adapting and Extending Agents]] — Forking someone else's agent, sub-agents and delegation, MCP servers as capability extensions.
13. [[Glossary]] — Key terms defined.
14. [[Resources]] — External tools, links, and references mentioned in the course.

## Source Materials

This course is synthesized from:

- Session transcripts and agendas (Sessions 1–13)
- Field Trip 5: Agentic AI — What It Is and How to Work With It
- Field Trip 14: Philosophy of Agents
- Session 9: Skills to Agents
- Session 11: Adapting agents, harnesses, multi-agent systems
- Pete Kaminski's agent documentation (Freya, Problem Framing Expert)
- Q&A pages (Git Basics, Git Phrasebook, Obsidian Tips and Tricks, Really Good Questions)
- Participant journals and notes (Tim Bonnemann, Nancy White, Sebastian Hassinger, Wendy Elford, Mark Trexler, and others)

#folder-readme
