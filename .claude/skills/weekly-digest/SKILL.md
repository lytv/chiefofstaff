---
name: weekly-digest
description: End-of-week summary — decisions made, commitments tracked, and priorities for next week
allowed-tools: Read, Write, Bash, Glob, Grep, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-14
  author: chiefofstaff
---

# Weekly Digest

## Purpose

Week-closing summary: what was decided, what's tracked, what's overdue, and what to focus on next week.

## Process

### Step 1: Get Week Range

```bash
date
```

Calculate Mon–Fri of current/just-ended week.

### Step 2: Gather Week Data

- `decisions/` — files created this week; summarize each in one line
- `briefings/` — files from this week; extract recurring themes and escalations
- `meetings/` — files from this week; note key meetings

### Step 3: Compile Commitments

From all `decisions/` files:
- Done this week (Status: Done)
- Open this week (Status: Open, in range)
- Overdue from prior weeks (Status: Open, due past)
- Due next week

### Step 4: Produce Digest

```
## Weekly Digest — Week of MONDAY DATE

### Decisions Made (COUNT)
- DAY — One-line summary

### Commitments Tracker
Completed: N | Open: N | Overdue: N  <- flag if >0

### This Week's Themes
2-3 bullets.

### Team Pulse (3-5 Directs)
One line per person — only if notable.

### Next Week Preview
Key meetings: ...
Decisions needed: ...
Follow-ups due: ...

### Recommendation
One paragraph — what to focus on and why. Be direct.
```

### Step 5: Save

```bash
mkdir -p digests
```

Write to `digests/week-YYYY-WNN.md` (e.g. `digests/week-2026-W24.md`).

## Outputs

- Weekly digest displayed in conversation
- Saved to `digests/week-YYYY-WNN.md`
