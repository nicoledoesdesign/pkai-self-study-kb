# 07 - Using GitHub

_AI generated in dialogue with humans. Not fully reviewed._

You don't need to learn Git commands. Claude Code handles them for you. What you need is the mental model and the daily habits.

Source: [[Git Basics]], [[Git Phrasebook for Claude Code]], and [[Git Daily Cycle with Claude Code (Diagram)]] in the course wiki.

---

## The Mental Model

Think of Git like a shared Google Doc, but instead of auto-saving to the cloud, you decide when to save and sync. Three concepts cover 90% of what you'll do:

| Word | What it means | Analogy |
|------|--------------|---------|
| **commit** | Save a snapshot of your changes locally | Hitting "save" with a description |
| **push** | Upload your commits to GitHub | Syncing to the cloud |
| **pull** | Download others' changes from GitHub | Getting the latest version |

The usual order: **commit → pull → push**. Save your work first, grab anything new from others, then upload yours.

---

## Plain-English Phrases for Claude Code

You don't need to know `git add`, `git commit -m`, or `git push origin main`. Just tell Claude Code what you want:

**Saving work:**
- "commit and push — I updated the project description"
- "checkpoint this — finished the glossary entries"
- "commit but don't push yet"

**Syncing:**
- "pull latest"
- "grab the latest changes"
- "pull and push everything"

**Checking status:**
- "what's changed?"
- "what do we have that isn't pushed?"
- "anything untracked?"

**Seeing what others added:**
- "pull and tell me what's new"
- "what did people push this week?"

**Recovering from problems:**
- "what happened to [file]?" — Git tracks every change, so you can find anything
- "let's tag this as a stable version before we make changes"

---

## The Daily Habit

| When | What to say |
|------|------------|
| Starting work | "pull latest" |
| Finished a chunk of work | "commit and push — [what I did]" |
| Taking a break | "commit and push so nothing is lost" |
| Not sure of the state | "what's changed?" |

Pull before you edit. Commit often. Push before you stop.

---

## Setting Up a New Repo

To set up a new vault or project with Git and GitHub:

1. Create the folder on your computer
2. Open it in Claude Code / terminal
3. Tell Claude Code: "Initialize this as a Git repo and connect it to GitHub. Create a private repo called [name]."

Claude Code will:
- Run `git init`
- Create a `.gitignore` (ignoring `.obsidian/` and other clutter)
- Create the GitHub repo via `gh` (GitHub CLI)
- Connect local to remote
- Make an initial commit and push

If you downloaded a vault as a zip and want to connect it to GitHub:
> "This repo was downloaded as a zip from GitHub. I want to connect it to the live repo on GitHub. The organization is [org-name], repo name is [name]. Use gh and web auth if needed."

---

## GitHub Organizations

From Session 10: Pete walked through creating a free GitHub organization (`github.com/pkai-founders`), which lets multiple people own and manage repos collectively instead of through one person's account.

**When you need an org:**
- Multiple people need admin access
- You want to separate work repos from personal repos
- You're splitting one large repo into several smaller ones

**Setup:**
1. Go to GitHub → your profile → "Your organizations" → "New organization"
2. Choose the free plan
3. Invite members by their GitHub handles (verify profile photos to confirm identity before inviting — Pete's tip)
4. Set default repo visibility to **private** to avoid accidents

**Lesson learned:** Pete accidentally created a repo as public instead of private because he didn't specify. Caught and corrected it. Now it's in the project's safety protocol: always specify `--private` when creating repos.

---

## Collaboration Best Practices

From the course wiki CLAUDE.md:

**Check status before pulling.** Always run `git status` before `git pull --rebase` to see if there are uncommitted changes.

**Pull before pushing.** Always `git pull --rebase` before `git push`. If the push is rejected, pull and try again.

**Stash if needed.** If you have uncommitted changes and need to pull: `git stash`, then `git pull --rebase`, then `git stash pop`.

**Small, frequent commits.** Commit logical units of work rather than batching many unrelated changes. This makes the history readable and makes reverting easier.

**Pull at the start.** When beginning a new task, pull first.

**Commit messages matter.** Write a brief description of *what* you did and *why* (not just what files changed). Future you will be grateful.

---

## If Something Goes Wrong

Git keeps a full history of everything. Nothing is truly lost. If you see an error or something looks weird:

- Don't panic
- Run `git status` to see the current state
- Ask Claude Code to help diagnose and fix it
- If you need to find a deleted file: "what was in [file] before I deleted it?" — Git can show you

The worst case (accidentally corrupted history, force-pushed over someone's work) is rare and recoverable with help. Most "Git disasters" are minor misunderstandings.

---

## GitHub CLI (gh)

Claude Code uses the `gh` command-line tool to interact with GitHub (creating repos, inviting collaborators, etc.). It's usually installed alongside Claude Code. If you need to authenticate: `gh auth login` and follow the prompts.

---

Next: [[08 - Using Obsidian]]
