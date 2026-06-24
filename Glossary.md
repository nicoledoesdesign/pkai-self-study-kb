# Glossary

_AI generated in dialogue with humans. Not fully reviewed._

Key terms from the course, defined in the context of how they're actually used here. Where the vault has a more detailed entry, it's linked.

---

## Agent

An AI system that does work on your behalf, autonomously, with persistent memory, within defined authority limits. An agent:
- Has a defined role (not just "do whatever I ask")
- Maintains memory across sessions
- Can take actions without you present
- Reports back rather than just responding to prompts

An agent is a skill that has graduated to having a three-piece suit. The line isn't sharp — there's a spectrum.

See also: [[Agent]] in the course glossary.

---

## Agent Skills (agentskills.io format)

The cross-platform open standard for packaging expertise as reusable skills. A skill is a folder containing `skill.md` (name, description, instructions) plus optional `docs/` and `scripts/`. Zipped and renamed `.skill`, it's installable in Claude Desktop, Claude Code, or ChatGPT.

Not to be confused with the older Anthropic usage of "skills" for built-in Claude features.

---

## Agentic AI

AI that doesn't just give you advice — it actually does stuff. Claude Code is agentic. Claude Chat is not. The key property: it takes multi-step actions, uses tools, works on files, checks its own output, and can iterate without you in the loop for each step.

See also: [[Agentic AI]] in the course glossary.

---

## Authority Model

The explicit definition of what an agent can do autonomously vs. what requires human approval. A well-designed authority model follows the **progressive trust** principle: start narrow, expand as trust is earned. Never self-grant authority.

Good heuristic: reversible/low-stakes → autonomous. Irreversible/high-stakes or visible-to-others → require approval.

---

## Backlog

In agile methodology, a prioritized list of work items not yet started. Pete runs the course curriculum as a backlog — he pulls from the top based on what's needed, rather than following a fixed syllabus.

---

## Briefing

What an agent produces at the start of a session: a summary of what happened since the last session, what's pending, and what needs decisions. Analogous to a chief-of-staff's morning briefing.

---

## Claude Code

Anthropic's CLI tool that lets you work with Claude as an agentic assistant that can read and write files, run commands, and work autonomously in a directory. The primary tool used in this course. Runs inside a terminal, VS Code, or the Obsidian sidebar plugin.

---

## CLAUDE.md

The configuration file that Claude Code reads automatically at the start of every session in a directory. It defines:
- What this project/agent is for
- Conventions (naming, formatting, organization)
- Authority boundaries (what Claude can do autonomously)
- Context (links to relevant files, background)

Writing a good CLAUDE.md is the most leverage-per-hour investment you can make. An agent without a CLAUDE.md is just Claude with a name tag.

---

## Cron

A Unix job scheduler that runs scripts on a schedule. Used to run agent heartbeat systems. Basic syntax: `*/15 5-23 * * *` means "every 15 minutes, between 5am and 11pm."

Cron gotchas: minimal PATH (set it explicitly), no keychain access (use `CLAUDE_CODE_OAUTH_TOKEN`), machine sleep means missed jobs.

---

## Compaction

The process of summarizing the older portion of a conversation to free space in the context window. Triggered automatically when approaching the limit, or manually with `/compact`. **Compaction is lossy** — the summary captures the gist but blurs specifics (file paths, exact decisions, intermediate reasoning). The discipline: write important information to memory files *before* compacting so it survives.

See also: [[11 - Operations]] for the "prep for clear" pattern.

---

## Context Engineering

The discipline of designing what information is available to Claude when it works — distinct from prompt engineering (one conversation) and operating across `CLAUDE.md`, `memory/`, `docs/`, and the surrounding files. Failure mode: Claude does the right task with the wrong assumptions because the relevant context wasn't loaded. See [[10 - Prompting and Context Engineering]].

---

## Context Window

The amount of text a language model can "see" at once. Claude Opus has a large context window (several hundred thousand tokens), but it still has a limit. Long-running sessions eventually hit it and trigger compaction (automatic summarization of older content). Design your memory system so important information lives in files, not just in the conversation.

---

## Custom GPT

OpenAI's equivalent of a skill, available in ChatGPT. Locked to the OpenAI platform. Conceptually similar to Agent Skills — a persona, instructions, and optional reference material — but not portable. The 2023 launch was botched. Historically important as where many people first encountered the concept of packaged AI expertise.

---

## Description-Driven Loading

Claude's mechanism for choosing which skill or sub-agent to invoke. Instead of loading everything at once, Claude scans the *description* fields and picks the relevant one. This means the description is the single most important piece of text in any skill or sub-agent — it's read by Claude, for Claude, to decide whether to invoke this thing. See [[10 - Prompting and Context Engineering]].

---

## Deep Agent vs. Shallow Agent

**Shallow agent:** An LLM with a persona prompt. Sounds different but behaves the same as baseline Claude. Starts from zero every session.

**Deep agent:** Backed by accumulated context, domain knowledge, and persistent memory that changes how it behaves (not just how it sounds). Gets better over time. Session 50 is qualitatively different from session 1.

---

## Done Artifact

A tangible output from a learning activity — something you can point to and say "I built that." The course curriculum is designed so every activity produces a done artifact.

---

## Escalation (heartbeat context)

When a heartbeat Tier 1 (cheap triage) finds something worth acting on, it outputs `ESCALATE: {reason}` to trigger a Tier 2 (full-capability) run. The two-tier pattern keeps costs low by only invoking expensive models when there's actual work.

---

## Freya

Pete Kaminski's chief-of-staff agent, built on Claude Code. Manages his digital estate: triaging email, maintaining knowledge infrastructure, monitoring collaborative spaces, and keeping continuity between sessions. The most complete example of a deep agent in the course.

See: [[Freya Architecture]], [[05 - Agent Architecture Deep Dive]].

---

## Frontmatter

YAML metadata at the top of a markdown file, between `---` delimiters. Makes notes queryable with tools like Dataview. Used in Obsidian for tags, dates, types, etc.

```yaml
---
name: Example
type: project
date: 2026-04-10
---
```

---

## Git

Version control software that tracks every change to every file in a directory, lets you go back to any previous state, and merges changes from multiple people. The technical backbone of vault collaboration.

See: [[07 - Using GitHub]], [[Git Basics]].

---

## GitHub

Cloud hosting for Git repositories. Backs up your vault, enables collaboration, and provides web-based tools for managing repos and organizations.

---

## Handoff Note

A document written at the end of an agent session that summarizes decisions made, work done, and what's still open — so the next session (possibly a different Claude instance) can pick up without re-explanation.

---

## Heartbeat System

A scheduled (cron-based) background process that runs your agent on a regular interval to check for new work, even when you're not present. Freya's heartbeat runs every 15 minutes during waking hours. See [[06 - Running Agents in Production]].

---

## IFP (Inter-Face Protocol)

A draft standard Pete Kaminski, Victoria Gracia, and Christopher Allen are developing for how agents communicate with each other on behalf of their humans. The goal: agent-mediated coordination that serves the principals (humans) rather than centralized platforms.

Reference: [A Garden Patch for Inter-Face Protocol](https://christophera.github.io/ifp/garden/)

---

## Killswitch

A fast way to stop an autonomous agent. Common implementations: a flag file the agent checks at the start of every cron run (`if [ -f STOP ]; then exit 0; fi`); an environment variable the agent reads; a "pause outbound" toggle in CLAUDE.md. You don't need a killswitch in normal operation — you need it the day something goes wrong. See [[11 - Operations]].

---

## JMAP

The API protocol used by Fastmail (and other email providers) for email access. Freya uses raw JMAP to check email in her heartbeat without invoking an LLM — it's cheaper and faster than going through an MCP server for the simple "is there new email?" check.

---

## Lockfile

A file whose presence signals that a process is running. Freya uses `session.lock` to tell the heartbeat system that an interactive session is active, preventing the heartbeat from running simultaneously.

---

## MCP (Model Context Protocol)

Anthropic's protocol for giving Claude Code access to external tools and services — email, calendars, databases, APIs, etc. An "MCP server" is a lightweight service that exposes a tool. Fastmail has an MCP server that gives Freya full email capabilities during interactive sessions.

---

## Memory (agent context)

Typed markdown files that accumulate knowledge across sessions. The four types used in Freya's architecture: **user** (who the principal is, their preferences), **feedback** (corrections and confirmed approaches), **project** (ongoing work, decisions, deadlines), **reference** (pointers to external resources).

MEMORY.md is an index of all memory files, loaded into every session.

---

## NanoClaw

A lightweight, security-focused agent framework (~3,900 lines of code) built on the Anthropic Claude Agent SDK. Runs each agent in an isolated Linux container. ~20K GitHub stars. Simpler than OpenClaw but less configurable.

See also: [[OpenClaw and NanoClaw Context Window Management]].

---

## Obsidian

A markdown note editor that opens a folder of `.md` files as an interconnected knowledge base. The reading and writing environment for the course vault. Key feature: bidirectional wiki links. Free.

---

## OpenClaw

A large open-source personal AI assistant framework (~500K lines of code) that connects to messaging platforms (WhatsApp, Telegram, Slack, Discord, etc.). The "let it run overnight" approach to autonomous agents. Pete's metaphor: "an AR-15 from Walmart with infinite ammo and the trigger jammed open." Powerful but requires care.

---

## Plan Mode

A Claude Code mode (toggle with `Shift+Tab`) where Claude surfaces what it intends to do before doing it. Useful for non-trivial work: catching a flawed plan is much cheaper than catching flawed execution. See [[10 - Prompting and Context Engineering]].

---

## Prep for Clear

A discipline (and literal phrase) used in long Claude Code sessions: tell Claude *"prep for clear"* before ending the session or compacting. Claude saves open threads, decisions, and to-dos to memory files so the next session picks up coherently. Can be built into CLAUDE.md as an automatic session-end behavior. See [[11 - Operations]].

---

## Problem Framing Expert

Victoria Gracia's agent for defining problems before solving them. A clean, well-documented example of an agent built on Claude Code. Available at [github.com/vgracian/problem-framing-expert](https://github.com/vgracian/problem-framing-expert). Demonstrated in Session 9 as the canonical skill→agent example.

---

## Progressive Trust

Pete's principle for agent authority: start narrow, expand as trust is earned. Never self-grant authority. The agent frames options; the human decides. This relaxes over time through demonstrated judgment, not through assumption.

---

## Prompt Engineering

The craft of phrasing instructions to Claude in a single conversation to get a better result. Distinct from *context engineering* (designing what's available to Claude across sessions). Both matter. See [[10 - Prompting and Context Engineering]].

---

## Remote Control (/rc, /remote-control)

A Claude Code feature mentioned in Session 9 for interacting with a running Claude Code instance from another device (e.g., your phone). Allows you to send messages to and receive responses from your agent while away from your computer.

---

## Safety Protocols

Documented "definitely not" constraints for an agent that takes autonomous actions — what it can't delete, where it can't push, what it can't say or send. Should be written *before* deployment. The mental model: clicking an approval prompt isn't granting permission, it's *performing trust*. For an autonomous agent (no human at the keyboard), trust is performed once in the safety protocols. See [[11 - Operations]].

---

## Satisfice

To accept a "good enough" solution rather than optimizing for the best. Useful framing for agent design: don't build a perfect agent, build one that's good enough and iterate.

See: [[Satisfice]] in the course glossary.

---

## Session (agent context)

One conversation with an agent, with a defined start and end. Sessions have structure: briefing at the start, handoff note at the end. Each session picks up from where the previous one left off via memory files and handoff notes.

---

## Skill

A packaged, reusable AI capability in the [[Agent Skills]] format. The minimum viable version: a `skill.md` with name, description, and instructions. The maximum: a folder with reference docs, scripts, memory, and session tracking — at which point it's an agent.

---

## Steelman

A version of the strongest possible argument *against* what you're about to do — not a weak version (strawman) you can easily knock down. Asking Claude to "steelman the case against this design" is one of the more reliable ways to get genuine pushback rather than polite caveats. See [[10 - Prompting and Context Engineering]].

---

## Sprint

In agile methodology, a fixed time period for completing a defined set of work. In this course, one sprint = one week = two sessions.

---

## Sub-Agent

A specialist agent invoked by a primary ("executive") agent or by you, scoped to a specific domain — health, finance, writing, research, etc. Why delegate: specialization beats generalization, context isolation, different authority models per specialist, independent updates. In Claude Code, sub-agents live in `.claude/agents/<name>.md` (project) or `~/.claude/agents/<name>.md` (global). See [[12 - Adapting and Extending Agents]].

---

## Vault

An Obsidian term for a folder of markdown files opened as a knowledge base. A vault is just a folder — there's nothing special about it technically. The "vault" framing emphasizes that it's a curated, linked collection rather than a dump of files.

---

## Wiki Link

`[[Note Name]]` — Obsidian's syntax for linking between notes. Bidirectional: every note shows what other notes link to it. This is what makes a collection of markdown files into an interconnected knowledge base rather than a folder of documents.

---

Next: [[Resources]]
