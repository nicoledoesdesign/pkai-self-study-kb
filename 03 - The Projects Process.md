# 03 - The Projects Process

_AI generated in dialogue with humans. Not fully reviewed._

One of the most practical things Pete teaches: **how to work with Claude Code on a real project.** The process is simple — Setup → Plan → Execute — and it applies to projects of any size, from "fix a broken link" to "build and deploy an agent."

---

## Why a Process Matters

Without a process, most people use Claude Code like a chatbot — they ask a question, get an answer, ask another question. This works for small things but breaks down for anything complex. The projects process gives Claude Code enough context to work autonomously without constant supervision.

The small projects process is the foundation of effective agentic AI use. An "agent" in the abstract is less useful than you might think until you understand how to scope and hand off work.

---

## The Three-Step Process

### Step 1: Setup

Create a project folder. Write (or dictate) a rough description of what you're trying to do.

The description doesn't need to be polished. Rough notes, bullet points, or even a voice memo transcription is fine. The goal is to get *your* intent into text that Claude Code can work with.

**Example:** Create `Projects/My Marketing Agent/` and drop in a file called `Project Description.md` with something like:

```
I want an agent that:
- monitors my LinkedIn notifications daily
- drafts response ideas for comments worth engaging with  
- suggests 2-3 original posts per week based on topics I care about
- knows my voice (informal, evidence-based, no corporate speak)

Topics: climate adaptation, local food systems, community resilience
Audience: local government, NGOs, small farms
```

That's enough to start.

### Step 2: Plan

Ask Claude Code to turn your rough description into a structured project plan:

> "Read my project description and turn it into a step-by-step plan I can hand back to you to execute."

Claude Code will:
- Break the work into sequenced steps
- Identify dependencies ("can't do step 3 until step 2 is done")
- Flag decisions you need to make
- Ask clarifying questions if something's ambiguous

Review the plan. Anything with more than 3 steps deserves a written plan — Pete learned this the hard way. Plans also serve as safety protocols: a good plan has a "definitely not" section listing non-negotiable constraints (don't delete source files, don't make anything public without my approval, etc.).

**Real example from Session 10:** Pete described the Wiki Children project in rough bullets, then asked Claude Code to flesh it out into sequenced steps. The plan included safety protocols like "create new repo as private by default" — and later, when a repo was accidentally created as public, the plan's safety section helped catch and correct it immediately.

### Step 3: Execute

Hand the plan back to Claude Code and let it work.

Check in at natural breakpoints. Claude Code will check in with you roughly every 5 minutes of autonomous work — it can complete a feature with subtasks, but it won't chain 5 features together without asking.

When execution is going well: **get out of the way.** Resist the urge to supervise every step.

---

## CLAUDE.md: Teaching Claude About Your Context

Every project can have a `CLAUDE.md` file in its root folder. This is the most powerful thing you can do to make Claude Code work well in a specific context.

CLAUDE.md is read automatically every time Claude Code starts in that directory. It's where you put:

- **Who you are** and what this project is for
- **Conventions** — how files are named, how content is formatted, what not to do
- **Authority** — what Claude can do autonomously vs. what needs your approval
- **Context** — links to relevant files, glossaries, how this project fits into the bigger picture

Pete's CLAUDE.md files are detailed and specific. The course wiki's `CLAUDE.md` (at the root of this vault) is a good example to read.

A well-written CLAUDE.md is the difference between an agent that "gets" your work and one that keeps asking the same clarifying questions.

---

## Small Projects vs. Large Projects

"Project" in this course means anything with more than 3 steps. Projects can be:

- **Tiny:** Fix the broken links in the Glossary. (15 minutes)
- **Small:** Write a skill that formats meeting transcripts. (2 hours)
- **Medium:** Set up a personal vault with Obsidian, Git, and GitHub connected. (half a day)
- **Large:** Build and deploy a chief-of-staff agent with a heartbeat system. (weeks)

The same process applies to all of them. The difference is how much you invest in the plan step and how often you check in during execute.

---

## The Projects Landscape

The course wiki has a `Projects/` folder where participants create their project folders. Each project folder contains:

- A description file (what you're building)
- A plan (Claude-generated, reviewed by you)
- Work product (files, notes, artifacts)
- A folder README (brief description of what's in the folder)

This isn't just filing — it's giving Claude Code a stable home base to work from. When you come back to a project after a week away, Claude can read the folder and get up to speed without you re-explaining everything.

---

## Agile Lingo You'll Hear

Pete uses agile methodology for the course itself. The vocabulary:

| Term | Meaning |
|------|---------|
| **Backlog** | Prioritized list of things to do, not yet started |
| **Sprint** | A fixed time period (1 week in this course) |
| **Done artifact** | A tangible output — something you can point to and say "I built that" |
| **Stand-up** | Quick daily sync: what did you do, what are you doing, any blockers |
| **Velocity** | How much work you're getting done per sprint |

The agile framing matters because the course curriculum itself is a backlog — Pete pulls from it each session based on what participants actually need, rather than following a fixed syllabus.

---

Next: [[04 - Building Agents]]
