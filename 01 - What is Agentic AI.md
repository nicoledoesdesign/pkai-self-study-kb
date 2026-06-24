# 01 - What is Agentic AI

_AI generated in dialogue with humans. Not fully reviewed._

## The One-Sentence Version

**Agentic AI doesn't just give you advice — it actually does stuff.**

Regular Claude Chat (or ChatGPT) is a conversation partner. It helps you think, draft, and decide — but *you* do the work. Claude Code is agentic: it writes code, reads files, runs tests, checks its own output, and iterates — sometimes without you in the loop at all.

Pete's analogy: working with agentic AI is like managing a talented employee — a thoughtful grad student with access to enormous amounts of information, who makes some mistakes, but who you can delegate to. Unlike a human employee, Claude doesn't have self-esteem to bruise, so you can push harder and recover faster from mistakes.

---

## The Spectrum: From Skill to Agent

There's a continuum, not a hard line. Pete describes it this way:

### Skill (simple end)
A packaged recipe that Claude follows. At its simplest: a name, a short description, a system prompt, and maybe some reference files. Think of it as "a sophisticated macro" — it bundles steps you'd otherwise do by hand every time.

The [[Agent Skills]] standard (agentskills.io) defines the format: a folder containing `skill.md`, optional scripts, and documentation. Zip it up as a `.skill` file and it's loadable in Claude Desktop, Claude Code, or ChatGPT.

### Skill (application level)
As you add more reference material, scripts, and sophisticated instructions, a skill starts acting like a mini-application. It can generate files, call APIs, run Python, produce PDFs — whatever its recipe calls for.

### Agent
A skill graduates to being an agent when it:
- Does work **on its own**, without you supervising every step
- Has **persistent memory** that accumulates across sessions
- **Reports back** rather than waiting for prompts
- Has a **defined role** with authority boundaries

Pete's shorthand: *"agents are basically skills with a three-piece suit."*

---

## A Key Design Insight: Description-Based Loading

When you have multiple skills/agents enabled, Claude doesn't load them all into context at once (that would be like walking into a room of 100 experts all shouting). Instead, each skill has a short **description** — like a name badge. When you ask a question, Claude scans the descriptions, picks the relevant skill, and loads just that one.

The description is written in plain English, but its most important audience is Claude itself. Write it precisely.

---

## The Naming Mess (Historical Context)

The terminology has a "historical smear" — different platforms used the same words for slightly different things:

| Term | What it meant | Platform |
|------|--------------|----------|
| **Custom GPTs** | Packaged expertise for ChatGPT | OpenAI (~2023) |
| **Skills** | Original Anthropic term for `/skillname` features | Claude |
| **Agent Skills** | Open cross-platform standard (.skill file format) | agentskills.io |
| **Agentic AI** | AI that autonomously plans, executes, and iterates | General |
| **OpenClaw / NanoClaw** | "Let it run overnight" autonomous agent frameworks | Third-party |

Don't get hung up on the names. Understand what the thing *does*, then figure out what to call it.

---

## The Feedback Loop

Claude Code is designed to check in roughly every 5 minutes of work — it can do a feature with subtasks (plan, code, fix bugs, run tests) autonomously, but it won't do 5 features in a row without asking. This is intentional: human discernment keeps it on a desirable path.

One of the key "unlocks" Pete describes: taking yourself out of the loop when you can. Example — Claude Code can build and run code, but can't *see* the result in a browser. Solution: have Claude install Playwright (a headless browser), take screenshots, and check its own visual output. That closes the loop — Claude can iterate without Pete in the middle.

Look for these "closing the loop" opportunities in your own work.

---

## When Do You Need an Agent vs. a Skill?

Pete's practical test from Field Trip 5:

> "Could I give this job to a college junior or second-year grad student who has access to a lot of information, is thoughtful, and will make some mistakes? Could I delegate it to them?"

If yes → good application of Claude Code or an agent.

If no (requires special cultural sensitivity, judgment you haven't explained, etc.) → draw a box around what *can* be delegated, and tell the agent: "stay in this box, and when you get out of it, come talk to me."

**Skill is usually enough when:**
- The task is repetitive and well-defined
- It doesn't need to remember anything between sessions
- It doesn't need to run semi-continuously
- You don't need personality or accumulated context

**You need an agent when:**
- The task requires judgment, not just execution
- You want it to proactively notice things and report back
- You want accumulated context (it gets better over time as it learns how you work)
- You want it running on a schedule without you present

Think of it like hiring: where you'd hire a contractor (rote task), a skill is enough. Where you'd hire an employee with judgment and growing context (calendar management, email triage, ongoing knowledge work), you want an agent.

---

## The Bigger Picture: Human-Agent-Agent-Human

Today, when you want to coordinate with someone — schedule a meeting, share a document, ask a question — the path usually runs through a centralized platform: email through Gmail, scheduling through Calendly, messages through Slack. The platform sits in the middle and mediates the connection. The platform is also incentivized against your interests in subtle ways (engagement metrics, ad inventory, lock-in).

**Inter-Face Protocols (IFP)** are an emerging set of draft standards Pete, Victoria Gracia, and Christopher Allen are working on for a different model: each person has their own team of agents that understand them deeply (their schedule, voice, preferences, neurology, current state), and *those agents talk to each other* on their humans' behalf. When you want to set up a meeting with a friend, your agent and their agent negotiate the time directly. When you want to share a document, your agent and theirs handle the handoff. The humans connect when (and only when) the agents have figured out it's worth connecting.

This is **human-agent-agent-human** communication, replacing **human-platform-human**. The protocol matters because without standards, you'd need a different integration for every pair of agents that wanted to talk. With standards, any IFP-compliant agent can negotiate with any other one.

A worked sketch (Pete's tree-IFP thought experiment, Session 11): you tell your agent "I want to reconnect with Sarah." Your agent reaches out to Sarah's agent. Sarah's agent checks her preferences and current state ("she's heads-down on a deadline this week, but happy to talk after"). The agents propose a slot. Both humans see only the final proposal — they didn't have to scrub calendars or exchange six messages.

The stakes: if individuals don't build (or own) their own agents, Apple/Google/Meta will provide hosted ones that serve the platform's interests, not the user's. Pete's mission with this course is getting people capable of building agents from scratch so they **own the relationship** with their own AI — and so the IFP-style future stays open rather than closing into another platform-mediated layer.

For more depth, see Pete's writing on IFP and the [[Human Agent Agent Tree Proposal]] note in the wiki.

---

## What This Means for You

By the end of this course, you should be able to:

1. Build a skill from scratch — package your expertise for repeatable use
2. Upgrade a skill to an agent — add memory, session continuity, and proactive behavior
3. Run an agent on a schedule — heartbeat cron jobs, background monitoring
4. Design the authority model — know what your agent can do autonomously vs. what needs your approval

Next: [[02 - Your Toolchain]]
