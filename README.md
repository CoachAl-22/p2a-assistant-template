# Getting Started with Your AI Assistant

Welcome to your AI executive assistant, powered by **Claude Code** and **VS Code**.

This system acts as your second brain -- it remembers decisions, drafts communications, manages workflows, and gets smarter the more you use it.

---

## What You'll Need

Install these before your first session:

| Tool | Purpose | Link |
|------|---------|------|
| VS Code | Code editor (your workspace) | [code.visualstudio.com](https://code.visualstudio.com) |
| Claude Code CLI | The AI engine | See install steps below |
| Claude Code VS Code Extension | Connects the editor to the AI | VS Code Extensions panel |
| Git | Version control (keeps your files safe) | [git-scm.com](https://git-scm.com) |
| GitHub account | Stores your files online | [github.com](https://github.com) |
| Anthropic account | Required for Claude Code | [console.anthropic.com](https://console.anthropic.com) |

---

## Install Claude Code CLI

Open a terminal (or VS Code integrated terminal) and run:

```bash
npm install -g @anthropic-ai/claude-code
```

Then authenticate:

```bash
claude
```

Follow the prompts to log in with your Anthropic account.

---

## First-Time Setup

### 1. Clone this repo

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

### 2. Open in VS Code

```bash
code .
```

### 3. Open the integrated terminal

`View > Terminal` or press `` Ctrl+` ``

### 4. Start Claude Code

```bash
claude
```

You're now in a conversation with your assistant. It has read your CLAUDE.md and knows the context of your project.

---

## Configure Your Context Files

Before your first real session, fill in these files -- they are what the assistant reads to understand your business:

| File | What to fill in |
|------|----------------|
| `context/practice.md` | Your organisation, what you do, your role |
| `context/team.md` | Who's on your team and when to involve them |
| `context/current-priorities.md` | What you're focused on right now |
| `context/goals.md` | Quarterly goals |
| `CLAUDE.md` | Tool integrations, skills backlog, any custom instructions |

You don't need to fill everything in at once. Start with `context/practice.md` and `CLAUDE.md` -- the rest can grow over time.

---

## How to Work with Your Assistant

- **Ask it to do things:** "Draft a follow-up email to [client name]"
- **Give it context:** "We use [tool] for scheduling -- remember that"
- **Build skills:** "Let's turn this into a repeatable skill"
- **Log decisions:** "Add to the decision log: we decided to use SQLite because..."
- **Review what it knows:** "What do you know about my current priorities?"

At the end of each session, use the session summary template:

```
Please fill in templates/session-summary.md for today's session
```

---

## Folder Structure

```
CLAUDE.md                  -- Main instructions for your assistant
CLAUDE.local.md            -- Your personal/private overrides (not shared)
context/                   -- Who you are, what you do, what matters now
decisions/log.md           -- Append-only record of important decisions
projects/                  -- Active workstreams (one folder each)
templates/                 -- Reusable templates for recurring outputs
references/                -- SOPs, examples, compliance notes
archives/                  -- Completed or paused work (never delete)
.claude/
  rules/                   -- Style and behaviour rules for the assistant
  skills/                  -- Automated workflows (skill-name/SKILL.md)
```

---

## Tips

- The assistant gets smarter over time. The more context you give it, the better it performs.
- Don't delete files -- move them to `archives/` instead.
- If something isn't working, describe what you expected vs what happened.
- You can always ask: "What should I fill in next to help you work better?"

---

## Support

This repo was set up with the help of Power2ADAPT. Reach out if you get stuck.
