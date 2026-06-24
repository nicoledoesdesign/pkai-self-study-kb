# 08 - Using Obsidian

_AI generated in dialogue with humans. Not fully reviewed._

Obsidian is where you read and write everything. It's a markdown editor, but the key feature is **bidirectional linking** — notes can link to each other, and you can see what links to any given note. Combined with Claude Code working in the same folder, it becomes a powerful knowledge environment.

Source: [[Obsidian Tips and Tricks]], [[The Usual Obsidian Settings]], and [[Getting Set Up]] in the course wiki.

---

## Core Concepts

**Vault:** A folder on your computer containing markdown files. Obsidian opens a folder as a vault — there's nothing special about it, it's just files.

**Note:** Any `.md` file in the vault. Can contain text, headings, bullet lists, tables, links, images, code blocks.

**Wiki links:** `[[Note Name]]` creates a clickable link to another note. When you type `[[` Obsidian suggests matching note names. These links are bidirectional — you can always see what links to the current note.

**Frontmatter:** YAML metadata at the top of a note, between `---` delimiters:
```yaml
---
title: My Note
tags: [agentic-ai, course]
date: 2026-04-10
---
```

Frontmatter makes notes queryable with tools like Dataview.

---

## Recommended Settings

From Pete's "Usual Obsidian Settings":

- **Default editing mode:** Live Preview (not Source mode) — you see formatting as you type
- **Spell check:** On
- **Auto-save:** On (it's on by default)
- **Readable line length:** On — keeps long lines from stretching edge-to-edge
- **Strict line breaks:** Off — lets single newlines create visual breaks without needing two

---

## Connecting Claude Code to Obsidian

The Claude Code sidebar plugin gives you a terminal running Claude Code inside Obsidian:

1. Install **BRAT** community plugin (Settings → Community Plugins → Browse → BRAT)
2. Use BRAT to add: `derek-larson14/obsidian-claude-sidebar`
3. Enable the plugin

The sidebar is a terminal. Claude Code runs in your vault's root directory, so it can read and write all your notes. Type commands or questions directly.

You can also run Claude Code in a separate terminal or in VS Code — whichever you prefer.

---

## Solving the Cross-Project Context Problem

Every time you start a new Claude conversation, it knows nothing — not what you worked on yesterday, not what you built last week, not what decisions you've made in another project. This is the default behavior, and it's the single most common source of friction when using Claude for ongoing work.

The Obsidian + Claude Code setup addresses this directly, through two layers.

### Layer 1: The vault as Claude's file system

When Claude Code runs inside your Obsidian vault (via the sidebar plugin), it has read and write access to every file in the vault. This means:

- Your notes, project docs, reference materials, and previous conversations are all reachable
- Claude can find context on its own, without you having to paste things in manually
- Multiple projects can live in the same vault and share context with each other

This is the structural fix: instead of copying and pasting context into every new conversation, you store context as files and let Claude read them.

### Layer 2: CLAUDE.md + memory files for persistence

File access alone isn't enough — Claude still starts each conversation blank, and has to rediscover what it needs. The solution is to structure your project so that context is *always ready to load*:

**`CLAUDE.md`** — A file Claude reads automatically at the start of every session in that directory. Put your standing instructions, project background, architectural decisions, and any "don't do X" rules here. This is the most powerful single file in any project.

**`memory/`** — A folder of short markdown files Claude writes to as it learns things. On the next run, it reads them back. Think of it as a structured scratchpad that persists across sessions. Claude updates these files itself — you don't have to maintain them manually.

**Work logs** — Dated session files (`worklog-YYYY-MM-DD-NNN.md`) that capture what happened. Not always needed, but invaluable when you need to reconstruct a decision or find a file from three weeks ago. Pete's pattern: one file per session, named with a four-digit year, two-digit month, two-digit day, and a three-digit serial number.

**"Prep for clear" workflow** — When you're about to end a session or clear the context window, tell Claude: *"prep for clear"* (or similar). Claude saves whatever open threads, decisions, and to-dos exist to its memory files before the context is wiped. The next session starts fresh but informed.

### Applying this to a new project

If you start a project outside your Obsidian vault, Claude will have no persistent access to it. To get the same behavior:

1. Create a folder for the project inside your vault (or open the project directory with Claude Code)
2. Add a `CLAUDE.md` at the root with project background and instructions
3. Create a `memory/` subfolder with a `MEMORY.md` index file
4. Run Claude Code from that directory — it picks up `CLAUDE.md` automatically

The Schlagerwolke project (see [[09 - Web and Data Agents]]) uses this exact pattern: each agent (`agents/crawler/`, `agents/sherlock/`) has its own `CLAUDE.md` with its identity and instructions, and a `memory/` folder for what it has learned. The agents are stateless between runs, but the memory files make them effectively persistent.

### The sidebar plugin

Install once per vault via BRAT (`derek-larson14/obsidian-claude-sidebar`). It docks Claude Code as a terminal in the Obsidian sidebar. You interact with it like a terminal — no separate window needed, and Claude sees all your vault files as its working directory.

See [[Obsidian Claude Sidebar Plugin]] for install steps.

---

## Key Navigation Features

### Outline panel
Shows all headings in the current note as a clickable table of contents. Open it from the right sidebar (bulleted list icon) or via Command Palette → "Outline: Show outline."

Especially useful for long notes like session transcripts.

### Backlinks
Every note has a Backlinks panel showing:
- **Linked mentions** — notes that link to this note with `[[wiki-link]]`
- **Unlinked mentions** — notes that mention this note's name as plain text

Open it: chain-link icon in right sidebar, or Command Palette → "Backlinks: Show backlinks."

Backlinks are how you discover connections you didn't know existed. If someone mentioned your project in their journal, the backlinks panel will show you.

### Graph view
Visualizes all notes and their connections:
- **Full graph:** Command Palette → "Graph view: Open graph view"
- **Local graph:** Command Palette → "Graph view: Open local graph" — shows only connections for the current note

The local graph is useful when exploring a new area of the vault.

### Bookmarks
Pin frequently-used notes for quick access. Three-dot menu → Bookmark, or Command Palette → "Bookmarks: Bookmark current file." Bookmarks are personal — stored in `.obsidian/` and not synced to the repo.

---

## Useful Plugins

### Core plugins (built-in, enable if needed)

| Plugin | What it does |
|--------|-------------|
| **Templates** | Insert today's date, standard note headers |
| **Bookmarks** | Pin favorite notes |
| **Backlinks** | See what links to a note |
| **Outline** | Navigation panel for headings |
| **Graph view** | Visualize connections |
| **Tags** | Browse notes by tag |

### Community plugins (install via Settings → Community Plugins → Browse)

| Plugin | What it does |
|--------|-------------|
| **BRAT** | Install beta plugins (including Claude Code sidebar) |
| **Obsidian Git** | Push/pull directly from Obsidian interface (alternative to terminal) |
| **Folder Notes** | Turn a note into a folder with sub-notes |
| **Dataview** | Query notes like a database using frontmatter fields |

---

## Vault Organization Patterns

**Single file vs. folder:** Simple notes are single `.md` files. When a note grows to need sub-notes, upgrade it to a folder. The folder has the same name as the original note, and contains the original file (renamed to match the folder) as its README.

Example:
```
Before: Notes/My Project.md

After:  Notes/My Project/
          My Project.md    ← folder README
          Architecture.md
          Meeting Notes.md
```

**Folder READMEs:** Every folder has a file with the same name as the folder. It's a brief description of the folder's purpose — not a content document. Tagged `#folder-readme`.

**Wiki links over file paths:** Always link between notes using `[[Note Name]]` rather than file paths. Obsidian handles refactoring (renaming, moving) by updating links automatically.

---

## Turning a Note into a Folder

When a note outgrows being a single file:

**Using the Folder Notes plugin:**
1. Open the note
2. Command Palette → "Folder Notes: Create Folder Note"

This creates a folder with the same name and moves the note inside it.

**Manually:**
1. Create the folder
2. Move the original note inside it
3. Rename it to match the folder name (e.g., `My Project.md` inside `My Project/`)

---

## Inserting Dates

Settings → Core Plugins → Templates (configure date format, e.g., `YYYY-MM-DD`). Then: Command Palette → "Templates: Insert current date."

Or just ask Claude Code: "insert today's date here."

---

## Important: Don't Sync to Cloud AND Git

If your vault is inside a OneDrive, iCloud, or Dropbox folder, you'll have two sync systems fighting each other. This causes file conflicts, corruption, and general chaos.

Store your vault in a folder that is **not** synced by cloud storage. Git is your sync system.

---

Next: [[Glossary]]
