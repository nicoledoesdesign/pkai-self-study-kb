# 10 - Prompting and Context Engineering

_AI generated in dialogue with humans. Not fully reviewed._

This module is the foundational discipline that runs through every other module. If you remember one thing from the course, make it this: **the quality of an agent's output is mostly determined by what's in its context, not by how clever its instructions are.**

If you've used ChatGPT, you already know "prompt engineering" — phrasing your question carefully to get a better answer. Agentic AI is different in important ways. This module covers what changes.

---

## Two Disciplines, Not One

Victoria Gracia drew this distinction sharply in Session 8:

| | Prompt Engineering | Context Engineering |
|---|---|---|
| **What it is** | Crafting a single instruction that gets Claude to do the right thing | Designing what information is available to Claude when it works |
| **Where it lives** | The text you type into the chat | `CLAUDE.md`, `memory/`, `docs/`, the surrounding files |
| **Time horizon** | One conversation | Across sessions, weeks, months |
| **Failure mode** | Claude misunderstands the task | Claude does the right task with wrong assumptions |
| **Fix when wrong** | Rephrase | Rewrite the structure of what Claude can see |

Prompt engineering is what you do in one conversation. Context engineering is what you design before the conversation starts. Both matter. Context engineering matters more for agents.

---

## The Description Is Doing More Work Than You Think

When you have multiple skills or sub-agents available, Claude doesn't load all of them at once. It scans their **descriptions** — the short blurbs at the top of `skill.md` or in the agent's frontmatter — and picks the relevant one.

This means: **the description is read by Claude, for Claude, to decide whether to invoke this skill.** It is not marketing copy. It is not for humans browsing a list.

A bad description:
> "Helps with writing tasks."

A good description:
> "Drafts LinkedIn posts on climate adaptation, local food systems, or community resilience. Use when the user asks for social-media content for Mark Trexler's professional audience (local government, NGOs, regenerative-ag practitioners). Don't use for academic writing or internal documents."

The good one tells Claude:
- *What* the skill does (drafts posts)
- *On what topics* (specific list)
- *For whom* (specific audience)
- *When to use it* (the trigger)
- *When not to use it* (the negative case)

If your skill or sub-agent isn't getting picked up when you'd expect, the first thing to check is the description. This is the single most common failure mode the cohort hit. Gil, Nancy, and Wendy all ran into versions of "why isn't my skill being invoked?" — and the fix was always description quality.

---

## Context Engineering: What Goes Where

Claude Code reads files in a specific order at session start. Knowing this lets you put the right things in the right places.

### The hierarchy

1. **`~/.claude/CLAUDE.md`** — your global preferences (read in every session, every project)
2. **Project `CLAUDE.md`** — instructions specific to this project
3. **`CLAUDE-<email>.md`** — per-user overrides in shared repos (this vault uses this pattern)
4. **`memory/MEMORY.md`** — index of accumulated knowledge, loaded into context
5. **Individual memory files** — loaded on demand when their description matches
6. **The current conversation** — what you've said in this session

### What belongs in CLAUDE.md

- Project background and purpose (so Claude isn't guessing)
- Conventions specific to this project ("we use Postgres, not MySQL")
- Standing instructions ("always run `pnpm test` before claiming a task is done")
- Authority boundaries ("don't push to remote without asking")
- Pointers to where deeper docs live

### What belongs in `memory/`

- Things Claude has learned about you that should persist
- Project decisions and their rationale
- Corrections you've given (so Claude doesn't repeat the mistake)
- References to external systems

### What belongs in `docs/`

- Reference material the agent draws on but doesn't read every time (style guides, methodology docs, sample outputs)

The principle: **conversation context is ephemeral. Files are forever.** If you want Claude to know something next week, write it to a file.

---

## The Most Powerful Pattern: Write Less, Reference More

A common mistake in CLAUDE.md is writing a 2,000-word essay on every aspect of the project. This works for the first session and degrades from there — the essay eats context budget that could be carrying useful state.

Better pattern:
- A short, scannable CLAUDE.md (under 200 lines is plenty for most projects)
- Linked references for depth: "See [[Architecture Overview]] for the full design"
- Memory files Claude loads on demand based on relevance

Claude is good at finding relevant files when they're well-named and well-described. Trust it; don't pre-load everything.

---

## Getting Claude to Push Back

By default, Claude is an enthusiastic collaborator. It will agree with your premise, build what you asked for, and rarely tell you the idea is bad. For real work, this isn't always what you want.

You have to ask for disagreement explicitly. Three patterns that work:

### 1. Ask for the strongest objection

> "Before we build this, what's the strongest case *against* this design? Steelman it."

Notice: not "are there any concerns" (Claude will list mild ones to be polite). The word "steelman" specifically asks for the best version of the opposing argument.

### 2. Ask Claude to find the bug in your reasoning

> "I want to do X because Y. Where is my reasoning weakest? What am I likely wrong about?"

This works better than "is this a good idea?" because it presupposes there *is* a weakness — Claude's job is to find it, not to issue a verdict.

### 3. Run a specialist sub-agent as critic

For high-stakes decisions, build (or reuse) a sub-agent whose job is criticism, not collaboration. Pete has done this for design reviews. The sub-agent has different instructions: assume the proposal is flawed, find the flaws, report them.

This is more powerful than asking the same Claude to play both author and critic — once Claude has helped you build something, it's psychologically invested in defending it. A fresh sub-agent isn't.

### What doesn't work

- "Be honest with me" — Claude already thinks it's being honest. This adds nothing.
- "Don't be sycophantic" — too vague. Tell it what to do, not what to stop doing.
- Just asking "is this good?" — too open-ended. Claude rounds toward agreement.

---

## Prompting Patterns Worth Knowing

### Front-load the constraints

Put hard requirements at the top of the message, soft preferences below. Claude weights early instructions more than late ones.

> "**Constraint: this must work without external API calls.** I want to build a tool that…"

…works better than burying the constraint in paragraph three.

### Show, don't (only) tell

If you want a particular output style, paste an example of it. Two lines of "here's what I want it to look like" beats two paragraphs of describing what it should look like.

### Name the role

"You are a sustainability strategist reviewing this proposal" sets a frame Claude can work in. "Review this proposal" leaves Claude guessing what lens to use. Be deliberate about which voice you're invoking.

### End with a "what would you change?"

After Claude produces something, ask: "If you were going to do this again from scratch, what would you do differently?" This often surfaces insights Claude won't volunteer in the first pass.

### Use the plan mode

Claude Code has a plan mode (toggle with `Shift+Tab`). It surfaces what Claude *intends* to do before it does it. For non-trivial work, use it — catching a flawed plan is much cheaper than catching flawed execution.

---

## The Emotional State Trap

Wendy Elford observed a non-obvious failure mode in Session 9:

> "If you build an adversarial skill while you're frustrated, the skill will be adversarial. Your emotional state at build time biases the design."

This isn't mysticism. When you're frustrated, you write more constraints, more "don't do X" rules, more sharp edges. That tone gets baked into the skill and shows up in every future invocation. The same is true in reverse: skills built when you're rushed tend to be too loose; skills built when you're anxious tend to be too rigid.

The fix: build skills when you have the headspace to think about who you want the skill to be, not just what you want it to do.

---

## Common Mistakes

**Vague descriptions.** "Helps with writing." → never gets invoked, or invoked wrongly.

**Telling instead of showing.** Describing your voice in five paragraphs vs. pasting three samples. Samples win.

**The kitchen-sink CLAUDE.md.** Every concern, every edge case, every preference, all in one file. Claude can't hold it all and starts skipping. Trim ruthlessly; link to depth.

**Asking yes/no questions about ideas.** "Is this a good idea?" produces a polite "yes, with caveats." Ask "what's wrong with this?" instead.

**Forgetting the negative case.** Good descriptions say what to use the skill for *and* what not to use it for. The negative case is what prevents over-invocation.

**Treating CLAUDE.md as documentation.** It's not for humans (mostly). It's instructions Claude reads at session start. Write it like you're briefing a smart contractor on day one, not like you're documenting a system for a wiki.

**Burying the lede.** Constraints buried in paragraph three get ignored. Constraints in line one shape everything.

---

## What to Practice First

1. **Audit your existing skill descriptions.** Find one of your skills that doesn't get invoked when you'd expect. Rewrite the description with: what it does, on what topics, for whom, when to use, when not to use. Test.

2. **Try the steelman move.** Pick something you're about to build. Before you start, ask Claude: "Steelman the case against doing this." See what you get.

3. **Write one memory file deliberately.** Pick a preference you've corrected Claude on more than twice. Write it as a memory file with frontmatter. Watch what changes in the next session.

4. **Trim a CLAUDE.md.** Take any CLAUDE.md you have and cut it by 30%. Notice what you cut and what you kept. The thing you kept is what mattered.

---

## If You Only Learn One Thing

The description in your skill or sub-agent is read by Claude, for Claude, to decide whether to invoke it. Treat it as the most important sentence in the whole package, not as a label on a folder. Specific triggers, specific audiences, specific exclusions. That single discipline will fix more "Claude isn't doing what I want" problems than any other.

---

Next: [[11 - Operations]]
