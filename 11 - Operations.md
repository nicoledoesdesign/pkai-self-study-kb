# 11 - Operations: Debugging, Cost, and Context

_AI generated in dialogue with humans. Not fully reviewed._

The first six modules are about *building* agents. This one is about *running* them — the operational discipline that turns "I built a thing once" into "I have something I can rely on." Most cohort members hit these issues sooner than they expected.

If [[06 - Running Agents in Production]] covers the mechanics of cron and CLI auth, this module covers the day-to-day questions: what do I do when it breaks? how much is this costing me? what happens when context runs out? what should never run autonomously?

---

## Debugging and Recovery

### What "broken" looks like

Claude Code can fail in ways that aren't obvious. Watch for:

- **Loops.** Claude makes a change, runs tests, the tests fail, it makes another change, tests fail again, it tries a third thing — without ever stepping back to ask whether the approach is wrong. Several cohort journals (Sebastian Hassinger, Nancy White) describe spending hours watching Claude chase its own tail before they intervened.
- **Lost work.** A session ends, the next one starts, and the new Claude doesn't know what the previous one did. Often a sign that handoff to memory wasn't clean.
- **Corrupted state.** Git objects, working directory, or memory files that have gotten into a bad state. Nancy White's journal has a memorable account of this.
- **Drift.** Claude does something *adjacent* to what you asked but not what you asked. Usually a sign that context isn't pointing where you think it is.
- **Quiet wrong.** Claude reports a task as done. The diff says it isn't. Always check the diff, not the summary.

### The first move when something is wrong

**Stop.** The temptation is to keep prompting Claude to fix it. Often this digs the hole deeper, especially if Claude is in a loop. End the session. Read what just happened (the conversation log, the diff, the file changes). *Then* decide what to do.

### Recovery toolkit

| Situation | First thing to try |
|-----------|-------------------|
| Claude is in a loop | End the session. Re-read the original goal. Start a fresh session with a more specific prompt. |
| Bad commit | `git log` to see what happened. `git revert <hash>` for a published commit; `git reset` for an unpushed one. |
| Broken working directory | `git status` first. `git stash` to set aside changes; `git restore` for specific files. Don't `git clean -fd` until you're sure. |
| Corrupted memory file | Check `git log -p memory/` to see what changed and when. Memory files are versioned in git for exactly this reason. |
| Claude says it's done but isn't | Always `git diff` after Claude claims completion. If the diff is empty, the work didn't happen. |
| Context window full / Claude getting confused | End session, save state, restart. Don't try to power through — quality degrades fast. |

### When you don't know what just happened

Ask Claude. Specifically:
> "Walk me through everything you just did, file by file. Don't summarize — list the changes."

This is more reliable than reading the conversation log because Claude will actually inspect the working tree as it answers.

### When Claude is stuck

If Claude is failing the same way repeatedly:

1. **Check what's in context.** Is the right CLAUDE.md loaded? Are the relevant memory files surfaced? Is Claude looking at the wrong file?
2. **Try a fresh session.** Some failures are context-pollution failures. A clean slate fixes them.
3. **Reduce the scope.** If "implement feature X" keeps failing, try "list the steps to implement X" first. Sometimes the planning is what's stuck.
4. **Use plan mode.** Toggle with `Shift+Tab`. If Claude can't even produce a sensible plan, the prompt or context is the problem, not the execution.
5. **Ask what's missing.** "What information would help you do this correctly?" Often Claude knows exactly what context it lacks.

### What not to do

- **Don't `--no-verify` your way past failing hooks.** Pre-commit hooks exist for reasons. Bypassing them is how broken code gets committed.
- **Don't force-push to fix history.** You'll either lose work or break things for collaborators.
- **Don't delete state to "start fresh"** without backups. Memory files, session logs, and `.git` are not disposable.
- **Don't ignore the warning signs.** If Claude starts apologizing repeatedly, asking the same questions, or producing increasingly weird output — stop. Something is wrong with context.

---

## Cost and Token Budgeting

If you're on Claude Pro ($20/month), token costs aren't really a thing for interactive use — your usage is included up to the plan's limits. If you're on Max ($100 or $200/month), same story but with much higher limits. Where costs become real:

- **Cron-based heartbeats** running 24/7 (every 15 minutes adds up)
- **Long autonomous runs** (let-it-run-overnight style)
- **API access** for tools and integrations (charged per token, not flat-rate)
- **Multi-agent systems** where you're paying for several models in parallel

### The cost mental model

Three knobs determine cost:

1. **Which model.** Haiku is roughly 10x cheaper than Sonnet, which is roughly 5x cheaper than Opus. Order-of-magnitude differences.
2. **How much context.** A 100K-token context costs more per call than a 10K context. This is why `/compact` matters and why bloated CLAUDE.md files are expensive.
3. **How many calls.** A heartbeat that fires every 15 minutes makes ~96 calls per waking-hour day. Per-call cost matters at scale.

### The two-tier pattern (revisited)

The pattern from [[05 - Agent Architecture Deep Dive]] is the most important cost discipline:

- **Tier 1 — cheap scout (Haiku).** Runs frequently. Job: "is there anything to do?" If no, exit immediately. If yes, signal escalation.
- **Tier 2 — expensive actor (Opus or Sonnet).** Only fires when the scout says so. Capped per-run with `--max-budget-usd`.

Most heartbeat invocations are no-ops. Paying Haiku rates for no-ops keeps costs sane.

### Real numbers from Freya

Pete shared rough costs in Session 11:

| Workload | Approximate monthly cost |
|----------|-------------------------|
| Haiku heartbeat (every 15 min, 5am–midnight) | $5–10 |
| Opus escalations (when there's actual work) | Variable, capped per run |
| Interactive Claude Code (Pete uses Max) | Included in $200/month plan |

For someone on Pro starting out: budget your interactive sessions, run heartbeats with Haiku, cap Opus escalations at $0.50–$1.00 per run.

### Cost-aware design

When you're designing an agent, ask:

- Does this run on a schedule, or only when I'm at the keyboard?
- If on a schedule, can the common case (nothing to do) be handled by a cheap model?
- Is my CLAUDE.md doing useful work, or just bloating context?
- Can `memory/` files be loaded on demand instead of always?
- Is there a per-run budget cap?

### Monitoring

Keep a log file for every cron invocation. Include start time, end time, model used, and (if available) token counts. This is how you catch a runaway agent before the bill arrives.

```bash
echo "$(date): heartbeat start, model=haiku" >> heartbeat.log
# ...
echo "$(date): heartbeat end, status=$?" >> heartbeat.log
```

The Anthropic console shows usage by API key. Check it weekly when you're getting started.

---

## Context Windows and Compaction

Every Claude session has a context limit. When you hit it, the session degrades — Claude starts forgetting things, repeating itself, or making increasingly weird decisions. Wendy Elford described this as "fraying at the edges." Sebastian Hassinger and Pete have both run into it on long-running projects.

### What context contains

At any moment, the context window holds:
- The system prompt (CLAUDE.md, etc.)
- Loaded memory files
- The conversation so far (every message, both yours and Claude's)
- Tool-call results (file contents, command outputs)

Tool results are usually the biggest item. A single `Read` of a 2,000-line file can eat 10K tokens.

### What compaction does

When you (or the system) trigger `/compact`, Claude summarizes the older portion of the conversation into a shorter version, freeing space. **Compaction is lossy.** The summary captures the gist, but specific details — file paths, exact decisions, intermediate reasoning — get blurred or lost.

This is why Wendy's warning matters: **if you want Claude to remember something past compaction, write it to a file before compacting.**

### The "prep for clear" pattern

A discipline that several cohort members have adopted:

> "Prep for clear."

Tell Claude this when you're approaching a context limit or about to end a long session. Claude saves open threads, decisions, and to-dos to memory files before context is wiped or compacted. The next session reads those files and picks up coherently.

You can build this into CLAUDE.md as a session-end instruction so Claude does it automatically.

### Manual session breaks

For long projects, a more reliable approach than waiting for auto-compact: **end sessions deliberately.** Write a handoff note (`sessions/handoff-YYYY-MM-DD.md`), then start fresh. The handoff is denser and more useful than a compaction summary because *you* wrote it (or supervised Claude writing it), not the model under duress.

### Context as a finite resource

The mental shift: **context is not free, and it's not infinite.** Treat it the way you'd treat working memory in your own head — be deliberate about what you load in, evict what's no longer needed, and write important things down so you don't have to remember them.

This is the underlying discipline behind:
- Trimming CLAUDE.md
- Loading memory files on demand instead of always
- Reading parts of files instead of whole files when you can
- Compacting proactively rather than waiting to hit the limit

---

## Safety Protocols

### "Clicking 2 isn't granting permission, it's performing trust."

That line — from one of the Session 3 reflections — is the sharpest thing said about agent permissions in the cohort. The permission prompt asks "should I do X?" and you click yes. But what you've actually done isn't a security check. It's a trust ritual. You're trusting that Claude understands the consequences of X, and that the consequences are what you think they are.

For an agent operating autonomously (no human at the keyboard), there's no permission prompt. Trust is performed once, in the safety protocols you write before deployment.

### What to write before deployment

For any agent that takes autonomous actions, document — in CLAUDE.md or a dedicated `safety.md` — what it can and can't do. Wendy Elford's suggestion (Session 10): write the "definitely not" list before the agent goes live. It's much harder to add boundaries after an incident.

A starter template:

```markdown
## Safety Protocols

### Filesystem
- Never delete files without first creating a `.bak` copy
- Always prefer renaming to deleting
- Log every destructive action to `logs/destructive-actions.log`

### Git
- Never `git push --force` to any branch
- Never `git reset --hard` without an explicit human request
- Always create new repos as private
- Never push to a repo not explicitly named in CLAUDE.md

### External communication
- All outbound email goes to `outbox/` first
- Nothing is sent without my review [or: autonomous send authorized only for agent@example.com]
- Never communicate about personal/health/financial topics on public channels
- Never sign me up for services or accept terms of service

### Money and identity
- Never make purchases
- Never enter payment information
- Never authenticate as me to a new service
```

### The reversibility test

When deciding whether something should be autonomous or require approval, ask: **how reversible is this if it's wrong?**

| Action | Reversibility | Default |
|--------|--------------|---------|
| Read files | Trivial | Autonomous |
| Edit files in working tree | Easy (git) | Autonomous |
| Local commit | Easy (git revert) | Autonomous |
| Push to private repo | Medium (force-push if needed) | Usually OK |
| Push to public repo | Hard (visible publicly, may be cached/forked) | Approval |
| Send email | Hard (recipient has it) | Approval (unless dedicated agent identity) |
| Schedule a meeting | Medium (cancel + apologize) | Approval |
| Make a purchase | Hard | Always approval |
| Delete data with no backup | Impossible | Always approval |

The general rule: visible to the outside world or hard to undo → approval.

### The killswitch

Every autonomous agent should have a way to stop it fast. Options:

- A flag file Claude checks at the start of every cron run (`if [ -f ~/.agents/freya/STOP ]; then exit 0; fi`)
- A `crontab -r` to clear all cron jobs (last resort — wipes others too)
- An environment variable the agent checks
- For email-sending: a "pause outbound" flag in CLAUDE.md the agent checks before sending

You don't need a killswitch in normal operation. You need it the day something goes wrong — and the time you'll spend building it now is much less than the time you'll spend regretting not having it.

---

## Common Mistakes

**Treating Claude's summary as ground truth.** Always check the diff, the file, the actual state. Claude can be confidently wrong about whether something happened.

**Powering through context exhaustion.** Quality degrades exponentially as the window fills. End and restart, don't push through.

**No budget caps on autonomous runs.** Eventually something will loop or run away. `--max-budget-usd` is your seatbelt.

**Skipping safety protocols because "I'll add them later."** You won't. Add them at deployment, even minimal ones.

**Using `bypassPermissions` interactively.** That flag is for cron. In interactive mode, the permission prompts are useful — they're how you catch the agent before it does the wrong thing.

**Letting the agent fix its own mess.** When something is broken, intervene. Don't ask Claude "can you fix it?" while it's already in a confused state.

**No logs.** If you don't have logs, you can't debug. Log everything cron-related to a file.

---

## What to Practice First

1. **Build a killswitch for any agent you have.** Even a flag file. Make sure you can stop it within 30 seconds.

2. **Set up logging on any cron job.** Redirect both stdout and stderr to a dated log file. Read the log after a day of runs.

3. **Practice "prep for clear."** Next time you're in a long session, tell Claude "prep for clear" before you stop. See what it writes. Refine the instructions in CLAUDE.md until the handoff is good enough that the next session starts cleanly.

4. **Write a minimal `safety.md`.** Even three rules ("never push without asking," "never send email without review," "never delete without backup"). Add it to CLAUDE.md.

5. **Review the cost dashboard.** Open the Anthropic console once a week for the next month. Notice what costs what. Build intuition.

---

## If You Only Learn One Thing

Build the operational discipline before you need it. Killswitches, logs, safety protocols, prep-for-clear — none of these matter until they suddenly matter a lot. The cohort members who hit serious trouble (lost work, runaway loops, corrupted state) are not less competent than anyone else. They just hadn't built the discipline yet. The five-minute version of each practice in this module is much better than the zero-minute version, and you can refine from there.

---

Next: [[12 - Adapting and Extending Agents]]
