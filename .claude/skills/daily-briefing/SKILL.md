---
name: daily-briefing
description: Morning executive briefing — synthesizes your calendar, messages, and team status into an actionable summary
allowed-tools: Read, Write, Bash, WebSearch, WebFetch, Glob, Grep, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-14
  author: chiefofstaff
---

# Daily Briefing

## Purpose

Produce a concise morning briefing — Calendar & meetings today first, then everything else in order of urgency.

## Process

### Step 1: Check Date and Prior Context

```bash
date
ls briefings/ 2>/dev/null | sort | tail -3
```

Read yesterday's briefing if it exists to spot carry-over items.

### Step 2: Gather Data

**Google Workspace — Calendar:**
If Google Calendar MCP is connected, pull today's events. Otherwise ask:
"Paste today's calendar or share your schedule."

**Google Workspace — Gmail:**
If Gmail MCP is connected, pull threads awaiting reply. Otherwise ask:
"Any emails or messages that need a response today?"

**Linear / Jira:**
If Linear/Jira MCP is connected, pull blocked items and overdue tasks. Otherwise ask:
"Any blocked items or sprint issues I should flag?"

If no tools connected yet, use AskUserQuestion:
- **Question:** "Paste anything for today's briefing — calendar, emails, Linear updates, notes."
- **Header:** "Today's Input"

### Step 3: Check Decision Log

```bash
ls decisions/ 2>/dev/null
```

Read recent decisions and surface: follow-ups due today or this week, overdue commitments.

### Step 4: Synthesize Briefing

Produce a structured briefing starting with today's calendar (the priority), then supporting context:

```
## Daily Briefing — DATE, DAY

### Today's Calendar [LEAD]
- TIME — Meeting with Person — context + what to prep
Flag back-to-backs; mark 1:1s that need prep.

### Needs Your Response
- Source: Summary — Recommended action

### Team (3-5 Direct Reports)
One line per person — only if something notable; skip otherwise.
- Name: open item or status

### Decisions Due
From decisions/ — flag anything overdue.

### Linear / Jira Flags
Blockers or items needing CEO unblocking.

### FYI
Worth knowing, no action needed.
```

### Step 5: Save

```bash
mkdir -p briefings
```

Write to `briefings/YYYY-MM-DD.md`.

## Outputs

- Briefing displayed in conversation
- Saved to `briefings/YYYY-MM-DD.md`
