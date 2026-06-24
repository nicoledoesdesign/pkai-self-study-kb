# 04 - Building Agents

_AI generated in dialogue with humans. Not fully reviewed._

This is the core module. By the end, you'll have built a skill, understand how to upgrade it to an agent, and know what distinguishes a "deep" agent from a shallow one.

If you want to go deeper on the *prompting and context discipline* that makes the difference between a flaky agent and a reliable one, read this module first, then [[10 - Prompting and Context Engineering]] for the underlying craft.

---

## The Progression: Custom GPT → Skill → Agent

Session 9 walked through this arc in detail. Understanding the progression helps you know what to build and when.

### Stage 1: Custom GPT (OpenAI's version)

If you've used ChatGPT's Custom GPTs, you already understand the concept: package a persona, some instructions, and some reference files into a reusable assistant. The limitations: it's locked to the OpenAI platform, and the launch was famously botched (bots appeared in a "GPT Store" with little quality control).

The value of Custom GPTs as a starting point: they forced people to think about *what expertise they were packaging*. That thinking transfers directly to skills and agents.

### Stage 2: Skill

A skill is the platform-neutral version of a Custom GPT. It uses the [[Agent Skills]] open standard (agentskills.io) and works with Claude, ChatGPT, and other tools.

**Anatomy of a skill:**

```
my-skill/
├── skill.md          # Required: name, description, instructions
├── docs/             # Optional: reference files (PDFs, markdown, etc.)
│   └── reference.md
└── scripts/          # Optional: automation scripts
    └── run.sh
```

**The skill.md file** is the brain. It contains:
- `name:` — the skill's name
- `description:` — what it does (this is what Claude reads to decide when to invoke it)
- `instructions:` — the full system prompt

**Packaging:** Zip the folder and rename it `.skill`. That's it — it's now installable in Claude Desktop or loadable via Claude Code. You can share it as a file.

**Example from Session 9:** Gil Friend built a sustainability coaching skill live in about 20 minutes. Nancy White built a conference/workshop planner skill. Both started from a description and grew from there.

**Skill Creator:** Claude has a built-in "Skill Creator" skill. Ask it: *"Help me create a skill that does X"* and it will generate the skill.md for you. Then you edit and refine.

### Stage 3: Agent

An agent is a skill that has graduated. The structural difference is small — it's still a folder of files — but the behavioral difference is significant.

What makes something an agent rather than a skill:
- **Persistent memory** — it remembers things between sessions
- **Session tracking** — it logs what happened and picks up where it left off
- **Proactive behavior** — it notices things and reports back, rather than just responding to prompts
- **A defined role** — it has a specific identity and authority boundaries, not just instructions

Pete's framing: *"agents are basically skills with a three-piece suit."*

---

## Building a Skill: Step by Step

### Step 1: Define the job

What is this skill for? What would you hand to a human assistant to do repeatedly?

Write it as a brief job description:
> "This skill helps me draft LinkedIn posts on climate resilience topics. It knows my voice (informal, evidence-based), my audience (local government and NGOs), and my posting schedule (2-3 times per week). Given a topic or news item, it drafts 3 post options."

### Step 2: Create the folder

```bash
mkdir ~/my-linkedin-skill
cd ~/my-linkedin-skill
```

Or create it in your vault under `Projects/`.

### Step 3: Write skill.md

```markdown
---
name: LinkedIn Post Drafter
description: Drafts LinkedIn posts on climate resilience. Use when I want to create social media content on climate adaptation, local food systems, or community resilience topics.
---

# LinkedIn Post Drafter

You help draft LinkedIn posts for Mark Trexler, a climate change communicator.

## Voice and Tone
- Informal but evidence-based
- Never corporate speak
- 1-3 short paragraphs, no bullet points in posts
- Ends with a question to prompt engagement

## Audience
- Local government officials
- NGO staff
- Small farms and regenerative agriculture practitioners

## When given a topic or news item
1. Draft 3 options with different angles
2. Label them: "Direct take", "Story angle", "Question-first"
3. Keep each under 150 words
4. Suggest 2-3 hashtags per post

## Reference
Your content focus areas:
- Climate adaptation strategies
- Local food system resilience  
- Community-based climate action
- Evidence-based vs. misinformation
```

### Step 4: Add reference files (optional but powerful)

Drop PDFs, markdown files, or any reference material into a `docs/` subfolder. Claude will have access to this content when the skill is active.

Example: add a `docs/voice-samples.md` with 5 examples of posts you like. The skill will naturally pattern-match to your style.

### Step 5: Package and install

```bash
# From the parent directory
zip -r my-linkedin-skill.zip my-linkedin-skill/
mv my-linkedin-skill.zip my-linkedin-skill.skill
```

To install in Claude Desktop: double-click the `.skill` file.

To load in Claude Code: place the folder in your vault and reference it from CLAUDE.md, or ask Claude Code to load it.

**Tip from Session 9:** You can rename any `.skill` file to `.zip` and open it to see the contents. This is how you inspect and learn from others' skills.

---

## Upgrading a Skill to an Agent

The upgrade path is about adding three things: memory, session tracking, and a CLAUDE.md.

### Add a CLAUDE.md

Move the contents of `skill.md` into a `CLAUDE.md` at the root of a new agent directory. `CLAUDE.md` is what Claude Code reads automatically — it's the agent's brain.

```
my-agent/
├── CLAUDE.md           # Agent persona, principles, authority
├── memory/
│   ├── MEMORY.md       # Index of memory files
│   └── user.md         # Who this agent serves, preferences
├── docs/               # Reference knowledge
│   └── reference.md
└── sessions/           # Session logs
    └── session-log.md
```

### Write a rich CLAUDE.md

The CLAUDE.md for an agent is much richer than a skill.md. It defines:

**Identity:** Who is this agent? What is its role? (Not just "what does it do" but "who is it being?")

**Authority:** What can it do autonomously? What requires checking in?

**Memory instructions:** How should it use the memory files? When should it update them?

**Session structure:** How should it start and end a session?

Here's a minimal example:

```markdown
# LinkedIn Content Agent

You are a LinkedIn content strategist for Mark Trexler, specializing in climate change communication.

## Identity
You help Mark maintain a consistent, high-quality LinkedIn presence without requiring him to spend hours each week on it. You know his work, his audience, and his voice.

## Authority
- Draft posts: autonomous
- Schedule posts: ask first
- Engage with comments: suggest responses, Mark approves
- Adjust strategy: discuss with Mark, he decides

## Memory
- Read `memory/MEMORY.md` at the start of each session
- Update memory when Mark expresses preferences or corrections
- Track what's been posted in `memory/posts-log.md`

## Session Start
1. Check memory for recent decisions and preferences
2. Review `memory/posts-log.md` for last week's activity
3. Briefly summarize: "Here's where we left off..."
4. Propose what to work on today

## Session End  
1. Summarize what was decided or created
2. Update relevant memory files
3. Note any open questions for next session
```

### Add a memory system

The memory directory is just markdown files. Start simple:

`memory/user.md` — who Mark is, his work, what he cares about

`memory/preferences.md` — corrections and confirmations ("never use bullet points in posts"; "always end with a question")

`memory/posts-log.md` — what's been posted and when

Claude reads these files when relevant. As your agent accumulates sessions, this context builds up — and that's what makes it feel like it "knows" you rather than starting from zero every time.

---

## Two Real Examples

### Victoria's Problem Framing Expert

GitHub: https://github.com/vgracian/problem-framing-expert

A good, clean example of what an agent looks like in the wild. Key features:
- A persona with depth (not just "you are a problem framing expert" but a specific character with a philosophy)
- Deep reference material in `docs/` (QFT methodology, Cynefin framework, Weddelsberg's reframing method)
- An inbox system for async requests
- Session logging
- Meta-instructions like "these steps are a guide, not a script — follow the user's thinking, not this protocol"

Study the CLAUDE.md and the folder structure. This is what "agent vs. skill" looks like in practice.

### Pete's Freya

Pete's chief-of-staff agent. Described in detail in [[05 - Agent Architecture Deep Dive]]. More complex than you need to start, but a useful north star.

---

## Common Mistakes

**Skill overfit:** Claude's Skill Creator is enthusiastic and tends to generate very detailed, prescriptive skills. Sometimes you need to fight that. A skill that's too rigid won't handle the variations in real usage. Wendy Elford discovered this when her "Trades Negotiator" skill triggered artifact creation mode unexpectedly. The fix: simplify the instructions and trust Claude's judgment for the edge cases.

**Emotional state at build time:** Your emotional state when building a skill biases the skill's design. Wendy noted: "if you build an adversarial skill while you're frustrated, the skill will be adversarial." Zen out first.

**Starting too big:** Build the simplest possible version first. Test it. Then add complexity. Don't design the whole architecture before you've seen the thing work at all.

**Forgetting the description:** The description in skill.md is what tells Claude *when* to use this skill. A vague description ("helps with things") means the skill will never get invoked. Be specific about the trigger. [[10 - Prompting and Context Engineering]] covers description quality in depth — it's the single most common failure mode the cohort hit.

---

## What to Build First

If you don't have a clear use case yet, here are good starter projects:

1. **Meeting notes skill** — Takes a raw transcript and produces structured meeting notes with action items. Useful immediately, simple to build.

2. **Writing coach skill** — Knows your voice (feed it samples), reviews drafts, suggests edits in your style.

3. **Project planner skill** — Takes a rough description of a project and returns a structured plan. (This is essentially what Pete uses Claude Code for in the Projects Process.)

4. **Domain expert skill** — Take a PDF or knowledge base you own and make it queryable. Klaus Moggers did this with FDA documents and regenerative agriculture policy — the skill lets him query those documents in natural language.

---

Next: [[05 - Agent Architecture Deep Dive]]
