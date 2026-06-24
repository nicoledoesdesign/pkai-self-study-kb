# 09 - Web and Data Agents

_AI generated in dialogue with humans. Not fully reviewed._

Modules 04–06 cover personal assistant agents — agents that help *you* do work. This module covers a different animal: agents that go out into the world, collect data, and write it somewhere. The Schlagerwolke project ([[Schlagerwolke]]) is a worked example throughout.

---

## How This Type of Agent Is Different

A personal assistant agent (like Freya) has a human in the loop — it checks in, gets feedback, and evolves through conversation. A **data agent** runs largely unattended. Its job is a loop:

1. Pick an item from a queue
2. Go fetch data about it (web search, URL fetch, API call)
3. Write findings to a database
4. Discover new items and add them to the queue
5. Mark the current item done
6. Repeat

The human's role shifts: instead of collaborating with the agent, you're *supervising* it — reviewing a daily digest, checking for errors, and adjusting instructions.

---

## The Three-Agent Pattern

For data collection at scale, one agent usually isn't enough. The Schlagerwolke architecture is a useful template:

**Agent 1 — Crawler** ("go find things")
- Starts from seed entries (a handful of known songs/artists)
- Discovers new items (follows links, expands outward)
- Writes stubs to the database
- Adds newly discovered items to the queue
- Does *not* try to fill in all details — just find and log

**Agent 2 — Enricher** ("fill in the details")
- Pulls incomplete records from the database
- Searches multiple sources to fill in each field
- Writes findings as source rows (not directly as facts — see below)
- Marks records as "enrichment complete"

**Agent 3 — Referee** ("decide what's true")
- Reads the source rows for each record
- Assigns confidence scores
- Promotes the most reliable value per field to the public-facing record
- Flags conflicts and low-confidence fields for human review

Why separate them? Because they have different failure modes, different speeds, and different costs. Mixing them in one agent creates a mess.

---

## The Queue

The queue is where agents hand off work to each other. Keep it simple: a database table works well (especially if you're already on Supabase).

**Example `crawl_queue` table:**

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | |
| `item_type` | text | `song`, `person`, `url` |
| `item_value` | text | Song title, person name, or URL |
| `status` | text | `pending`, `in_progress`, `done`, `error` |
| `assigned_to` | text | `crawler`, `enricher` — which agent picks this up |
| `created_at` | timestamp | |
| `processed_at` | timestamp | |

Each agent run:
1. Pulls `WHERE status = 'pending' AND assigned_to = 'crawler' LIMIT 1`
2. Sets status to `in_progress`
3. Does the work
4. Sets status to `done` (or `error` if something went wrong)
5. Inserts new queue items for anything it discovered

---

## Tools Available to Web Agents

Claude Code has built-in tools that make web agents possible:

**`WebSearch`** — searches the web and returns results. Good for discovering that a song exists, finding Wikipedia articles, or checking if someone has a Discogs page.

**`WebFetch`** — fetches a URL and returns the page content. Good for extracting structured data from a known page (a Wikipedia article, a GEMA entry, a Discogs page).

**`Bash`** — run shell commands. Used to call external APIs (like Supabase's REST API via `curl`) or to write data to files.

For the Schlagerwolke agents, the typical call pattern is:

```
WebSearch("Udo Jürgens 17 Jahr blondes Haar Wikipedia")
→ finds URL
WebFetch(URL)
→ extracts: title, year, composer, lyricist
Bash(curl to Supabase REST API)
→ writes source row
```

---

## Writing to Supabase from an Agent

Supabase exposes a REST API you can call with `curl` from Bash. Your agent needs two things:

1. **Project URL:** `https://your-project.supabase.co`
2. **Service role key:** found in Supabase Dashboard → Settings → API. This key bypasses Row Level Security — keep it in `.env`, never commit it.

Example `curl` call to insert a source row:

```bash
curl -s -X POST \
  "https://your-project.supabase.co/rest/v1/sources" \
  -H "apikey: $SUPABASE_SERVICE_KEY" \
  -H "Authorization: Bearer $SUPABASE_SERVICE_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "song_id": "22222222-0000-0000-0000-000000000001",
    "field": "composer",
    "value": "Udo Jürgens",
    "source_url": "https://de.wikipedia.org/wiki/17_Jahr,_blondes_Haar",
    "source_type": "wikipedia",
    "confidence_score": 0.9,
    "last_verified": "2026-04-15"
  }'
```

Store credentials in your agent's `.env`:

```bash
SUPABASE_URL="https://your-project.supabase.co"
SUPABASE_SERVICE_KEY="your-service-role-key-here"
```

Add `.env` to `.gitignore`. Never commit it.

---

## Where Should These Agents Live?

This is the big hosting question. Short answer: **it depends on how reliably you need them to run.**

### Option A: Your Mac (simplest)

Set up a cron job as described in [[06 - Running Agents in Production]]. The agent runs on a schedule while your Mac is awake.

**Good for Schlagerwolke?** Yes, for now. Running at 4–6 songs/hour means a cron job every 10–15 minutes. Missing a few runs overnight when your Mac sleeps costs you maybe 50 songs — no big deal when you're targeting 100,000 over time.

**When it breaks down:** If you need guaranteed throughput (e.g., time-sensitive crawls, or you want to hit 150/day consistently), Mac sleep becomes a real problem.

### Option B: VPS — Virtual Private Server (most reliable)

A VPS is a small Linux server you rent by the month. It runs 24/7, never sleeps, and is accessible from anywhere.

| Provider | Starting price | Notes |
|---|---|---|
| DigitalOcean | ~$6/month | "Droplets" — beginner-friendly |
| Linode (now Akamai) | ~$5/month | Similar to DigitalOcean |
| Hetzner | ~$4/month | Cheaper, European data centres |
| Fly.io | Free tier available | Good for containerized apps |

Setup involves: create an account, spin up a small Ubuntu server, install Node.js + Claude Code, set up SSH access, copy your agent files over, set up cron.

**Good for Schlagerwolke?** Yes, when you're ready to run continuously. Not necessary on day one.

### Option C: Mac Mini (middle ground)

A dedicated Mac Mini that stays on 24/7 at home. No Linux setup needed — just leave it plugged in and let it run. More expensive upfront (~$600+), no monthly fee.

---

## Is Continuous Running a Hard Requirement?

**No — and you probably don't want it to be.**

Running continuously (e.g., every 5 minutes, 24/7) sounds appealing but has real costs:
- API costs add up fast if the agent is doing Opus-level work constantly
- Web sources (Wikipedia, Discogs) may rate-limit or block aggressive crawlers
- Bugs compound — a mistake running overnight can generate thousands of bad rows

**Recommended approach for Schlagerwolke:**

- Run the Crawler every 15 minutes during waking hours (Mac cron is fine)
- Let it process 1 item per run → 4/hour → ~60–80/day with normal Mac sleep
- Review the daily digest each morning; catch errors early
- Scale up to VPS when the data quality looks good and you're confident in the agents

This is Pete's approach with Freya: heartbeat every 15 minutes, waking hours only, personal Mac. It's a pragmatic starting point.

---

## Rate Limiting and Being a Good Citizen

Web agents can get IP-blocked if they hit sources too aggressively. Basic etiquette:

- **One request at a time** — no parallel fetching from the same domain
- **Delay between requests** — 2–5 seconds between hits on the same domain
- **Respect `robots.txt`** — though most Schlager sources (Wikipedia, GEMA, Discogs) explicitly allow crawling
- **Identify yourself** — add a user-agent string: `Schlagerwolke-Bot/1.0 (contact@your-email.com)`
- **Cache what you fetch** — don't re-fetch a page you already have

Wikipedia in particular has an explicit API (`en.wikipedia.org/w/api.php`) that's designed for programmatic access. Use that instead of scraping HTML where possible.

---

## Putting It Together: Schlagerwolke Agent Setup

Here's the recommended path to get the first agent running:

**Step 1:** Add a `crawl_queue` table to Supabase. Seed it with 5–10 starting items (e.g., "Udo Jürgens", "Griechischer Wein").

**Step 2:** Create the Crawler agent folder:
```
Projects/Schlagerwolke/agents/crawler/
├── CLAUDE.md        # Persona, instructions, Supabase credentials path
├── .env             # SUPABASE_URL, SUPABASE_SERVICE_KEY (gitignored)
├── schedule/
│   └── heartbeat.sh # Cron script (see Module 06)
└── memory/
    └── MEMORY.md
```

**Step 3:** Write `CLAUDE.md` with:
- What the agent is (Schlagerwolke Crawler)
- What one run does: pull 1 pending item from queue → search for it → write findings → add new items → mark done
- Which sources to check (Wikipedia first, then Discogs, then GEMA)
- Safety protocols: never delete, max 1 Supabase write per source found, add to queue don't process inline

**Step 4:** Test one run interactively (in Claude Code, not cron) with a single queue item. Verify the database row looks correct.

**Step 5:** Set up the cron job (Module 06). Start with every 30 minutes. Watch the logs for a day. Tighten from there.

**Step 6:** Once the Crawler is stable, build the Enricher using the same pattern. Then the Referee.

---

## Next Steps for Schlagerwolke

See the full execution plan in [[Phase 0 - Competitive Research]] and related files in the project folder.

The agents are Phase 2 (Crawler), Phase 3 (Enricher), and Phase 4 (Referee) of the plan.

---

Previous: [[08 - Using Obsidian]]
