# 12 - Adapting and Extending Agents

_AI generated in dialogue with humans. Not fully reviewed._

The previous modules walked through building agents from scratch. This module is about the pattern that's much more common in practice: **starting with someone else's agent, adapting it to your needs, and extending it with specialists and tools.**

Pete's metaphor in Session 11: agents right now are *artisanal hot rods*. There's no factory line, no app store with one-click updates, no standard way for "v2" to push out to everyone running v1. If you want a Downsizer Expert and someone else has built a Problem Framing Expert, you fork it, customize it, and live with your own copy.

That sounds limiting. It's actually the right model for the moment — agents are personal enough that "one canonical version" doesn't make sense. The discipline you need is the workflow for adapting them efficiently.

---

## Why Forking Beats Building From Scratch

Building an agent from a blank slate takes hours of thinking about authority, memory structure, persona, and references. Forking a working agent gives you all that for free. You're customizing the parts that need to be different, not redesigning the whole thing.

Mark Trexler put it sharply in Session 11:

> "I know Problem Framing Expert is great. How do I turn it into a Downsizer Expert in 5 minutes instead of 90?"

The answer is the workflow below. Pete has done this several times — branching Victoria's PFE into a personal-reflection version, a household-downsizing version, and others. Each took under an hour because the bones were already good.

---

## The Adaptation Workflow

### Step 1: Clone the source

If the agent is in a git repo, fork it (or clone if you have permission). If it's a folder, copy it. Keep the original intact — you may want to merge in upstream improvements later.

```bash
# Forking Victoria's Problem Framing Expert
git clone https://github.com/vgracian/problem-framing-expert downsizer-expert
cd downsizer-expert
```

### Step 2: Read the CLAUDE.md before changing anything

Don't dive in and edit. Read the source agent's CLAUDE.md end to end. Understand:

- What's the persona doing?
- What's the methodology? (PFE has a specific reframing protocol — that's the meat)
- What's the authority model?
- What `docs/` does it reference and why?
- What's in `memory/` (or the equivalent)?

If you don't understand a section, that's a signal to leave it alone for the first pass. Adapt the parts you understand; preserve the rest.

### Step 3: Identify what changes

For most adaptations, only a few things actually need to change:

| What | Usually changes | Usually stays the same |
|------|----------------|----------------------|
| Identity / name | ✓ | |
| Persona description | ✓ | |
| Domain knowledge (`docs/`) | ✓ | |
| Trigger description | ✓ | |
| Methodology / process | | ✓ |
| Authority model | | ✓ (usually) |
| Folder structure | | ✓ |
| Memory schema | | ✓ |

The methodology is usually the most valuable thing the original author worked out. Resist the urge to "improve" it on first pass. Customize the surface; preserve the structure.

### Step 4: Replace the domain knowledge

If you're going from "problem framing for organizational change" to "household downsizing," you need to swap out the docs:

- Remove or archive: PFE-specific references (Cynefin frameworks, organizational change literature)
- Add: downsizing-specific references (Marie Kondo, hoarding-disorder literature, your own notes on what you're letting go)

This is where most of the customization time should go. The docs are what shapes the agent's expertise.

### Step 5: Update the description and identity

This is where prompt/context engineering from [[10 - Prompting and Context Engineering]] matters most. The description determines when this agent gets invoked. Be specific.

Bad:
> "Helps with downsizing."

Good:
> "Coaches the user through household downsizing decisions: what to keep, what to let go, how to think about emotional vs. functional value of objects. Use when the user is working through a specific item, room, or category. Don't use for general life-coaching, financial planning, or estate logistics."

### Step 6: Test in a fresh session

Start a new Claude Code session. Invoke the adapted agent. Try three prompts that should hit, three that should miss. Notice:

- Does it pick up the right tone?
- Is the methodology still firing, or did you accidentally break it?
- Are the docs reachable?
- Does the description trigger correctly?

### Step 7: Refine based on the test

You'll always need a second pass. The test is for finding what's wrong, not confirming it's right.

---

## Sub-Agents and Delegation

Once you have multiple specialist agents (or specialist *skills*), you can build a parent agent that delegates to them. This is how Pete imagines Freya evolving and how Christopher Allen has structured his own setup.

### The pattern

A primary agent (your "executive") hands off domain-specific work to specialists:

```
Executive Agent
├── Health Specialist (medical questions, exercise plans)
├── Finance Specialist (taxes, investments)
├── Writing Specialist (drafts, edits)
└── Research Specialist (deep dives, summaries)
```

The executive doesn't try to do everything well. It triages incoming requests and routes them — or its own judgment — to the right specialist.

### Why delegate

- **Specialization beats generalization.** A Health Specialist with deep domain docs and a focused authority model performs better than a generalist with a vague mandate.
- **Context isolation.** Each specialist has its own context window. The executive doesn't blow its budget on health docs when working on finance.
- **Different authority models.** The Finance Specialist can have stricter "ask first" rules than the Writing Specialist, where autonomous drafting is fine.
- **Independent updates.** You can revise one specialist without disturbing the others.

### How to build it

In Claude Code, sub-agents are first-class. Create them in `.claude/agents/<name>.md` (project-level) or `~/.claude/agents/<name>.md` (global) with frontmatter describing what tools they have access to and what they do.

Minimal example:

```markdown
---
name: writing-coach
description: Reviews and edits drafts. Use when the user has a written draft and wants feedback on tone, clarity, or structure.
---

You are a writing coach focused on clarity and voice.

When given a draft:
1. Read it carefully
2. Identify the strongest 1-2 elements
3. Identify the weakest 1-2 elements
4. Suggest 2-3 specific edits, with rationale

Don't rewrite the draft yourself unless explicitly asked. Coach, don't ghostwrite.
```

The parent agent (or you, in interactive use) can invoke this sub-agent with `Agent` tool calls or `/agents` commands depending on the harness.

### When delegation makes sense

- The work has clearly distinct domains
- Each domain has substantial reference material
- You'd hire different humans for the work
- The specialists run independently more often than they collaborate

### When it doesn't

- You only have one or two domains — overhead exceeds benefit
- The specialists need to share a lot of state — you'll spend more time on plumbing than on work
- You're early in figuring out what you even need — premature factoring is worse than monolith

---

## MCP: The Other Way to Extend an Agent

**MCP (Model Context Protocol)** is a standard for connecting Claude to external tools and data sources. Where sub-agents extend Claude with more *judgment*, MCP servers extend Claude with more *capabilities*.

### The mental model

Think of MCP servers as plug-in adapters. Each one exposes:
- Some set of tools (e.g., "send_email," "list_calendar_events")
- Some resources (e.g., "the user's contact list," "this Notion workspace")

Claude can use the tools and read the resources without you copying anything by hand. Common MCP servers in the cohort:

- **Fastmail** — Pete uses this for Freya. Exposes email read, send, search, and contact lookup.
- **Google Calendar / Gmail** — equivalent for Google users
- **Google Drive** — read/write Drive documents
- **GitHub** — read repos, create issues, manage PRs
- **Notion, Linear, Slack** — task and communication tools

### When to use MCP vs. when to skip it

Use MCP when:
- You need Claude to read or write to an external system regularly
- You're using a service that has a maintained MCP server (don't roll your own first)
- The tool is mission-critical to the agent's job (Freya without Fastmail is a much weaker agent)

Skip MCP when:
- You can do the same thing with a one-off API call from a script
- The MCP server is buggy, abandoned, or not from a trusted source
- The integration is rare enough that copy-paste is fine

### Setup notes

MCP servers are configured in your Claude Code settings (`~/.claude/settings.json` or per-project). Each one has its own auth flow — usually OAuth — and you'll need to authenticate once per service. Once configured, the tools are available in any session, including cron-driven non-interactive ones.

For Freya, the Fastmail MCP server is the bridge between "Claude is talking to me" and "Claude is reading my unread mail." It's a small piece of infrastructure that unlocks a lot.

---

## A Worked Example: From PFE to a Personal Editor

Suppose you want a personal editing agent: someone who reviews your writing, knows your voice, pushes back on weak arguments. You could build from scratch (a few hours). Faster: fork PFE.

What you keep:
- The folder structure
- The session-start / session-end rhythm
- The "follow the user's thinking, not the script" meta-instruction (PFE's secret sauce)
- The memory schema

What you change:
- Identity: "You are a personal editor for Tim's writing."
- Description: triggers on "review this draft," "edit this," "is this any good?"
- Docs: replace QFT/Cynefin with style guides, voice samples, common-mistake lists
- Methodology: replace the reframing protocol with an editing protocol (read → identify thesis → check for weak claims → suggest edits)

What you add:
- A `voice-samples/` directory with 5–10 pieces in your voice
- A `common-mistakes.md` with patterns you tend to fall into
- A "reverse outline" tool — Claude reconstructs your argument from your draft, so you can see if it actually says what you think it says

Time to working v0.5: an hour or two if you're focused. Time to good v1: another hour after you test it on three real drafts and refine.

The point isn't that this exact agent is what you should build. The point is that the workflow — fork, read, customize the surface, preserve the structure, test, refine — is how to move fast without rebuilding the wheel.

---

## Common Mistakes

**Rewriting the methodology on first pass.** The methodology is the part the original author probably tuned the most. Customize the persona and docs first; touch the methodology last.

**Not reading the source.** Adapting an agent without understanding it produces a Frankenstein. Read the whole CLAUDE.md before editing.

**Forking too early.** If you don't yet know what specialization you want, building from scratch (or just using the source agent) teaches you more.

**Building specialists for specialties you don't have yet.** A Health Specialist when you're just starting is overkill. Wait until the generalist is straining; *then* split out a specialist.

**Treating MCP servers as magic.** They have auth, rate limits, and failure modes like any other integration. Read the README. Test the auth flow before relying on it.

**Mixing identities.** A specialist sub-agent should have its own persona, authority, and context — not a copy of the executive's. Confused identity produces confused output.

**No upgrade path.** Pete's "no factory" warning: when the source agent improves, your fork doesn't auto-update. Track upstream (e.g., star the repo, watch releases) so you can manually pull improvements.

---

## What to Practice First

1. **Fork an agent that already works.** Pick Victoria's PFE or any agent you've seen and admire. Adapt it minimally — even just changing the persona and one doc — and run it. Notice what breaks; that's where the agent's structure was load-bearing.

2. **Define one specialist.** Take a domain you keep doing in your generalist agent. Carve it out into a sub-agent with focused docs and a tighter authority model. Compare quality.

3. **Set up one MCP server.** Whichever one matches your workflow (Fastmail, Gmail, Calendar, GitHub). Get it working in interactive mode. Don't add cron until interactive works smoothly.

4. **Audit your folder for forking-readiness.** If someone else wanted to fork your agent, what would they have to figure out? Is your CLAUDE.md self-contained? Is the methodology documented? Is the authority model explicit? Make it forkable.

---

## If You Only Learn One Thing

The fastest way to build a useful agent is usually to fork a working one and customize the surface. The methodology, structure, and folder layout took the original author hours of careful thought; you don't need to redo that work. Adapt persona, docs, and triggers; preserve the bones. This is how agents will actually spread until factory-style update mechanisms exist.

---

Next: [[Glossary]]
