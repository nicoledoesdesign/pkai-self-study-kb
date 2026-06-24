# 05 - Agent Architecture Deep Dive

_AI generated in dialogue with humans. Not fully reviewed._

This module uses Pete's Freya agent as a complete case study. Freya is a chief-of-staff agent built on Claude Code — the most fully developed example in the course. Understanding her architecture gives you a blueprint for your own agents.

Source: [[Freya Architecture]] in the course wiki.

---

## Deep Agents vs. Shallow Agents

Pete's framing: most "agents" people build are **shallow agents** — an LLM wearing a mask. They have a persona prompt but no real depth. The test isn't conversation — it's what happens under pressure, when accumulated context actually matters.

A **deep agent** is backed by:
- Accumulated context that changes how it *behaves*, not just how it *sounds*
- Persistent memory that builds across sessions
- A defined role with authority boundaries
- A specific relationship with the person it serves

The practical difference: a shallow agent gives the same quality of help on session 1 and session 50. A deep agent gets better over time because it knows more about you, your work, your preferences, and what's happened. Session 50 feels qualitatively different from session 1.

---

## Freya's Folder Structure

```
~/.agents/freya/
├── CLAUDE.md              # Persona, principles, authority boundaries
├── memory/                # Persistent knowledge
│   └── MEMORY.md          # Index of all memory files
├── sessions/              # Session logs and handoff notes
├── inbox/                 # Incoming items to triage
├── outbox/                # Drafted items awaiting Pete's review
├── briefings/             # Daily/session briefings
└── schedule/              # Heartbeat system, cron config
    ├── heartbeat.sh       # Main cron entry point
    ├── heartbeat-prompt.txt
    ├── escalation-prompt.txt
    ├── check-email.sh
    ├── collision-protocol.md
    └── .env               # API tokens (gitignored)
```

**Key principle: all state is human-legible markdown.** No databases, no opaque formats. You can open any file in Obsidian and see exactly what your agent knows.

---

## The Memory System

Memory is the core of what makes an agent deep. Freya uses typed memory files:

| Type | What it contains |
|------|-----------------|
| **user** | Pete's role, preferences, knowledge, working patterns |
| **feedback** | Corrections and confirmations about how to approach work |
| **project** | Ongoing work, decisions, deadlines |
| **reference** | Pointers to external resources and systems |

Each memory is its own markdown file with YAML frontmatter:

```markdown
---
name: Pete's communication style
description: How Pete prefers to communicate in writing
type: user
---

Pete writes informally. Short sentences. Paragraph breaks often.
Hates jargon. Prefers concrete examples over abstract principles.
```

`MEMORY.md` is an index loaded into every conversation. It has one-line summaries with links to the actual memory files. Claude reads the index first, then loads specific files when relevant.

**The key insight:** Memory is what gives the agent continuity across sessions. Without it, each session starts from zero — just Claude with a name tag.

---

## Session Structure

Every Freya session follows the same pattern:

**Session start:**
1. Read memory index
2. Check inbox and heartbeat logs
3. Present a briefing — what happened since last session, what's pending, what needs decisions
4. Propose an agenda; Pete can override

**Session end:**
1. Capture what was decided, what's still open
2. Write handoff notes to `sessions/`
3. Update any changed memory files
4. The next session (possibly a different Claude instance) picks up from these notes

This session structure is what makes the agent feel like it "remembers" even though Claude itself has no persistent memory — the memory lives in the files, not in the model.

---

## The Heartbeat System

Freya doesn't just exist during interactive sessions. A cron job runs every 15 minutes during waking hours (5am–midnight Pacific) to check for new work.

### Two-tier architecture

**Tier 1 — Haiku scout** (fast, cheap, ~20 seconds per run):
- Checks email for unread messages (via raw JMAP API — no LLM needed)
- Checks shared repos for new commits from collaborators
- Checks `inbox/` for queued items
- Checks `schedule/tasks.md` for due items
- If nothing found: logs a no-op line and exits
- If something found: outputs `ESCALATE: {reason}` to trigger Tier 2

**Tier 2 — Opus Freya** (full capability, capped at $1.00/run):
- Reads the heartbeat findings
- Triages email, categorizes, drafts replies if within authority
- Summarizes git activity from collaborators
- Writes a briefing to `briefings/`
- Emails Pete a short push notification

**Why two tiers?** Cost and speed. Running Opus every 15 minutes would be expensive and slow. Haiku is cheap and fast for the "is there anything to do?" check. Opus only fires when there's actual work.

### Collision handling

If Pete is in an interactive session when the heartbeat fires, the heartbeat yields. A lockfile (`schedule/session.lock`) prevents them from stepping on each other. Stale locks (>4 hours old) get a warning and the heartbeat proceeds read-only.

---

## The Authority Model

Freya operates on a **progressive trust** model. Authority starts narrow and widens based on demonstrated judgment.

| Action | Authority |
|--------|-----------|
| Read email, files, repos | Autonomous |
| Summarize, triage, categorize | Autonomous |
| Draft and send email as freya@istori.com | Autonomous |
| Create/edit files in designated directories | Autonomous |
| Make git commits in designated repos | Autonomous |
| Push to remote | Requires Pete |
| Communicate with other agents | Requires Pete (initially) |
| Spend money, schedule meetings, delete data | Always requires Pete |

**The principle: augmentation over autonomy.** Freya frames options; Pete decides. This relaxes only through earned trust, never through self-granted authority.

When designing your own agent's authority model, think about it in terms of reversibility:
- Reversible, low-stakes actions → autonomous
- Irreversible or high-stakes → require approval
- Visible to the outside world → probably require approval

---

## Freya's Email Identity

Freya has her own email address: `freya@istori.com`. She operates within Pete's Fastmail account.

- **Inbound:** Delivered to a dedicated "freya" mailbox. The heartbeat checks it via raw JMAP API.
- **Outbound:** She can send autonomously from freya@istori.com. Pete reviews via sent-mail log and has a killswitch to pause all outbound.
- **MCP server:** Fastmail's MCP server provides full email capabilities during interactive sessions.

This is one of the most powerful things about a well-built agent: it can communicate with the outside world on your behalf, within defined limits.

---

## Multi-Agent Systems

Freya exists in a broader ecosystem. Pete, Victoria, and Christopher Allen are working on Inter-Face Protocols (IFP) for how agents talk to each other.

Christopher Allen's architecture (as Pete describes it):
- Executive agents manage his whole "estate"
- Delegated agents have purview over specific domains (knowledge garden, household)
- They report back to executive agents
- A security agent watches cross-agent information flows (e.g., the health agent shouldn't leak medical info to the course agent)

**Freya's position in this:** She serves Pete, not the group. She reads and writes to shared spaces (like the course wiki) following their conventions, but her loyalty and authority flow from Pete. An agent that confuses "serving my principal" with "serving the community" has a broken trust model.

---

## What's Next for Freya (and for You)

Pete's roadmap for Freya:
- Context management — proactive session breaks before hitting auto-compact
- Specialist agents — delegating domain expertise (health, flashlight collecting, etc.)
- Deeper estate integration — more vaults, wikis, and repos under Freya's awareness

**For your first agent:** Don't try to build Freya. Build the simplest thing that demonstrates the pattern:
1. A CLAUDE.md with a defined role and authority
2. A `memory/` directory with a few typed files
3. A session structure (start briefing, end handoff)

That's a deep agent. Add the heartbeat when you're ready for autonomous operation.

---

## The Stack

Freya runs on:

| Component | What |
|-----------|------|
| Runtime | Claude Code CLI (`claude`) |
| Model | Claude Opus (interactive), Claude Haiku (heartbeat) |
| Plan | Claude Max ($200/month) |
| Scheduling | macOS crontab |
| Email | Fastmail (JMAP API + MCP server) |
| Storage | Local filesystem, git repos, Obsidian vaults |

---

Next: [[06 - Running Agents in Production]]
