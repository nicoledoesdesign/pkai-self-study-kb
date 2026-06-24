# 02 - Your Toolchain

_AI generated in dialogue with humans. Not fully reviewed._

Four tools. They work together. Here's what each does and how they connect.

---

## The Four Tools

| Tool | What it is | What it does for you |
|------|-----------|---------------------|
| **Obsidian** | A markdown note editor | Where you read and write everything. Your working surface. |
| **Claude Code** | Anthropic's CLI for Claude | Your AI collaborator. Runs inside Obsidian or a terminal. Reads and writes your files. |
| **Git** | Version control software | Tracks every change, lets you go back, merges changes from multiple people. |
| **GitHub** | Cloud hosting for Git repos | Backs up your vault to the cloud. Lets collaborators share the same vault. |

The vault lives on your computer as a folder of markdown files. Git tracks every change. GitHub keeps a copy in the cloud and syncs everyone's changes. Obsidian is the lens you read it through. Claude Code is the assistant that works inside it.

---

## Setup Checklist

### 1. Get a Claude account

Sign up at https://claude.ai/ ($20/month Pro plan minimum). Start with the chatbot — get comfortable with it before adding Claude Code.

For heavy agent work, Pete uses the **Claude Max plan ($200/month)** which gives more capacity. For getting started, Pro is fine.

### 2. Install Obsidian

Download from https://obsidian.md/ (free).

**Important:** If you use OneDrive, iCloud, or Obsidian Sync, store your vaults in a folder that is **not** synced by those services. Two sync systems on the same folder causes conflicts.

Recommended intro: *"Give Me 15 Minutes. I'll Teach You 80% of Obsidian"* by Nick Milo on YouTube.

### 3. Create a GitHub account

Free at https://github.com/. You just need the account to start.

### 4. Install Claude Code inside Obsidian (Mac)

The Claude Code sidebar plugin gives you a terminal with Claude Code running directly inside Obsidian:

1. Go to **Settings → Community Plugins → Browse**, search for **BRAT**, install and enable it
2. Go to **Settings → Community Plugins → BRAT** (gear icon) → **Add Beta Plugin**
3. Paste `derek-larson14/obsidian-claude-sidebar` → **Add Plugin**
4. Enable under **Settings → Community Plugins**
5. Open the sidebar — it's a terminal with Claude Code running inside

Alternatively, run Claude Code in VS Code or any terminal (iTerm2, etc.). The sidebar plugin is just convenience.

### 5. Clone or set up a vault

If you're joining a shared vault (like the course wiki), Pete or a collaborator will walk you through cloning it from GitHub. Once it's on your machine, open the folder in Obsidian.

For your own personal vault:
- Create a new folder on your computer
- Open it in Obsidian (File → Open Vault → Open folder as vault)
- Ask Claude Code to initialize Git and connect it to a GitHub repo

---

## How They Connect

```
Your computer:
┌─────────────────────────────────────────┐
│  Obsidian (reads/writes .md files)      │
│  Claude Code (reads/writes same files)  │
│  Git (tracks changes to those files)    │
└───────────────────┬─────────────────────┘
                    │ push/pull
            ┌───────▼───────┐
            │   GitHub      │
            │  (cloud copy) │
            └───────────────┘
                    │ clone/pull
            ┌───────▼───────┐
            │  Collaborator │
            │  computers    │
            └───────────────┘
```

Claude Code runs in the same directory as your vault, so it can read and write all your notes directly. This is what makes it agentic — it's not just advising you, it's *working in your files*.

---

## The Daily Habit

Start every session by pulling the latest changes:

```
git pull
```

Or just tell Claude Code: "pull latest" or "grab the latest changes."

End every work session by committing and pushing:

```
git commit -am "what I did" && git push
```

Or tell Claude Code: "commit and push — [brief description]."

---

## Beyond the Four Tools: MCP

The four tools above cover most of what you need. But agents quickly want to reach beyond your filesystem — into your email, calendar, GitHub repos, Notion workspace, and so on. That's where **MCP (Model Context Protocol)** comes in.

MCP is a standard from Anthropic for connecting Claude to external tools and data sources. An **MCP server** is a small program that exposes a service (Gmail, Fastmail, Calendar, Drive, Linear, Slack, GitHub, etc.) to Claude in a way Claude can use. Once configured, Claude can read your email, send messages, look up calendar events, or query a database — without you copying anything by hand.

You don't need MCP to start the course. You will want it the moment you build an agent that needs to reach out into the world. Freya (Pete's agent, see [[05 - Agent Architecture Deep Dive]]) uses an MCP server to reach Fastmail; that's the bridge between "Claude is talking to me" and "Claude is reading my unread mail and drafting replies."

For now, just know the term exists and what it does. [[12 - Adapting and Extending Agents]] covers when to set MCP servers up and how to think about which ones to use.

---

## A Note on Surfaces

As your work grows, you'll end up with multiple "surfaces" — different vaults, different project folders, different terminal windows. This can feel overwhelming.

Pete's solution: **Freya**. One central agent that has access to everything and can reach across all your different spaces. Instead of juggling 10 surfaces, you talk to one agent and it handles the coordination.

This is the end goal. You don't have to start there — start with one vault, one terminal, one project. The centralization comes naturally as you build.

---

## Three Ways to Set Up a Vault

From Session 7 (Pete's session on vault architecture):

1. **Simple personal vault** — A folder on your computer with Obsidian + Git. No collaboration. Good for personal notes and experiments.

2. **Shared collaboration vault** — Like the course wiki. Everyone clones the same GitHub repo and uses it together. Requires good Git hygiene (pull before you edit, commit often, small focused changes).

3. **Project vault** — A vault spun up specifically for a project. Can be personal or shared. Often the output is the vault itself (a knowledge base, a course, a documentation site).

Session 7 also introduced the concept of Pete's "v5+ standalone instructional wiki" — a template vault that can be cloned and customized, so you can give someone a working knowledge base to start from rather than a blank folder.

---

Next: [[03 - The Projects Process]]
