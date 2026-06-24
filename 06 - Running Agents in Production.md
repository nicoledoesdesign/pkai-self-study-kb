# 06 - Running Agents in Production

_AI generated in dialogue with humans. Not fully reviewed._

"Production" for a personal agent means: running reliably without you present, on a schedule, making decisions within its authority. This module covers the *deployment mechanics* — getting an agent running on cron, authenticating without a keychain, handling collisions. For the *operational discipline* of running agents over time (debugging, cost, context, safety protocols), see [[11 - Operations]].

Source: [[Claude Code CLI Auth for Cron]] and [[Freya Architecture]] in the course wiki.

---

## The Core Problem: CLI Auth and Cron

Claude Code's CLI (`claude`) normally authenticates via OAuth tokens stored in the macOS keychain. When invoked from cron (or any non-interactive context), the keychain is inaccessible — there's no GUI session to unlock it. `claude -p "..."` fails silently or with an auth error.

**The fix:** Claude Code supports a `CLAUDE_CODE_OAUTH_TOKEN` environment variable that bypasses the keychain entirely.

---

## Step-by-Step: CLI Auth for Non-Interactive Use

### Step 1: Generate a long-lived token

```bash
claude setup-token
```

This walks you through generating an OAuth token and prints it to stdout. Copy it.

### Step 2: Store the token securely

Create an `.env` file in your agent's schedule directory:

```bash
# ~/.agents/freya/schedule/.env
CLAUDE_CODE_OAUTH_TOKEN="your-token-here"
```

**Critical:** Add this file to `.gitignore`. The token grants full access to your Claude account. Never commit it.

### Step 3: Export in your cron script

```bash
#!/bin/bash

# Load environment
SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
if [ -f "$SCRIPT_DIR/.env" ]; then
    source "$SCRIPT_DIR/.env"
fi
export CLAUDE_CODE_OAUTH_TOKEN="${CLAUDE_CODE_OAUTH_TOKEN:-}"

# Always set PATH explicitly in cron
export PATH="$HOME/.local/bin:/usr/local/bin:/usr/bin:/bin:$PATH"

# Always cd to project directory so CLAUDE.md loads
cd "$HOME/.agents/freya" || exit 1

# Your claude invocation here
echo "check inbox and send briefing" | claude \
    --model haiku \
    -p \
    --permission-mode bypassPermissions \
    --max-budget-usd 0.10
```

### Step 4: Set up the cron job

```bash
crontab -e
```

Example — run every 15 minutes during waking hours:

```
*/15 5-23 * * * /Users/yourname/.agents/freya/schedule/heartbeat.sh >> /Users/yourname/.agents/freya/logs/heartbeat.log 2>&1
```

---

## Key Flags for Non-Interactive Mode

| Flag | Purpose |
|------|---------|
| `-p` | Print mode — run non-interactively, output to stdout |
| `--permission-mode bypassPermissions` | Skip tool approval prompts (no human to approve) |
| `--max-budget-usd 0.10` | Cap spending per invocation |
| `--model haiku` | Use cheaper/faster model for triage runs |

Without `--permission-mode bypassPermissions`, the agent will hang waiting for a human to approve tool calls. Always set this for non-interactive use — and choose it deliberately: this means the agent will take file-system and other actions without asking you.

---

## Cron Gotchas

**PATH:** Cron runs with a minimal PATH. Explicitly set it in every cron script. Otherwise `claude` won't be found.

**Working directory:** Always `cd` to your project directory before invoking Claude. This is what causes CLAUDE.md and project context to load. Without it, you're running a context-free Claude.

**Machine sleep:** If your Mac is asleep, cron jobs don't fire — they don't queue up, they skip. This is fine for heartbeat-style checks; just accept occasional gaps. If you need guaranteed execution, run on a VPS instead.

**MCP servers:** MCP tools (like Fastmail) work in non-interactive mode as long as the MCP server config is in place and required API tokens are available.

**Logs:** Always redirect output to a log file (as shown above). You won't see output otherwise and debugging is very hard.

---

## Collision Protocol: When Cron and Interactive Sessions Overlap

If you're in an active session with your agent and the heartbeat fires, you don't want them stepping on each other. Freya handles this with a lockfile:

```bash
# In heartbeat.sh — check for active session
LOCKFILE="$HOME/.agents/freya/schedule/session.lock"

if [ -f "$LOCKFILE" ]; then
    LOCK_AGE=$(( $(date +%s) - $(stat -f %m "$LOCKFILE") ))
    if [ "$LOCK_AGE" -lt 14400 ]; then  # 4 hours
        echo "Active session detected, heartbeat yielding"
        exit 0
    else
        echo "Stale lock (>4h), proceeding read-only"
    fi
fi
```

In your interactive CLAUDE.md, add instructions to create/remove the lockfile:

```markdown
## Session Management
- At the start of each interactive session: create `schedule/session.lock`
- At the end of each session: delete `schedule/session.lock`
```

---

## Context Window Management in Production

Long-running agents hit context limits. The short version: design so that the persistent memory files contain the important stuff and the conversation context is ephemeral. Use manual session breaks with handoff notes rather than waiting for auto-compaction.

For the full operational discipline — what compaction loses, the "prep for clear" pattern, when to compact vs. break the session, how to design CLAUDE.md to survive context pressure — see [[11 - Operations]].

---

## Two Tiers of Autonomy

For a heartbeat-style system, the two-tier model (cheap scout + expensive actor) is worth adopting:

**Tier 1 — cheap triage** (Haiku or similar):
- Fast (20 seconds per run)
- Checks: is there new email? new commits? anything in the inbox? any scheduled tasks due?
- If nothing: log "no-op" and exit
- If something: output `ESCALATE: {reason}` to trigger Tier 2

**Tier 2 — full capability** (Opus or similar):
- Only fires when Tier 1 found something
- Cap per-run budget (Pete uses $1.00)
- Does the actual work: triage, draft, summarize, log

This keeps costs low and execution fast on the common case (nothing to do).

---

## Remote Control

Session 9 mentioned `/remote-control` (also `/rc`) as a way to interact with Claude Code remotely — from your phone, for instance. Pete uses this to interact with Freya when away from his desk.

For your purposes: `claude` running on your local machine can be accessed via the remote-control feature. Ask Pete or check the course wiki for current setup instructions.

---

## Hosting Options

| Option | Pros | Cons |
|--------|------|------|
| **Mac (personal machine)** | Easy setup, no extra cost | Sleeps, goes offline, tied to one machine |
| **Mac Mini** | Stays on, dedicated | Upfront cost, still home network |
| **VPS (DigitalOcean, Linode, etc.)** | Always on, accessible anywhere | Monthly cost, Linux setup required |
| **Raspberry Pi** | Cheap, always on at home | Limited compute for heavy tasks |

For getting started: your personal Mac is fine. Freya runs on Pete's personal Mac. When reliability matters more, consider a Mac Mini or VPS.

---

## Safety Protocols in Production

Before deploying an agent that takes autonomous actions, document its "definitely not" constraints. Write the safety protocols *before* the agent touches production systems — it's much harder to add them after an incident.

[[11 - Operations]] has a full template (filesystem, git, communication, money/identity) plus the underlying mental model — *"clicking 2 isn't granting permission, it's performing trust"* — and a discussion of killswitches. Read that section before deploying any cron-driven agent.

---

## Cost Management

For cron-driven agents, the two-tier pattern (cheap Haiku scout + expensive Opus escalation, capped per run) is the most important cost discipline. Rough numbers from Freya: Haiku heartbeat ~$5–10/month; Opus escalations variable but capped per run; interactive Claude Code included in your plan.

[[11 - Operations]] has the full cost mental model, monitoring patterns, and budget caps.

---

Next: [[07 - Using GitHub]]
