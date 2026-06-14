---
name: prep-meeting
description: Prepare a pre-meeting brief — who you're meeting, context, open items, and suggested talking points
argument-hint: "<person-name or meeting-title>"
allowed-tools: Read, Write, Bash, WebSearch, WebFetch, Glob, Grep, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-14
  author: chiefofstaff
---

# Prep Meeting

## Purpose

Prepare an executive for a meeting — who's in the room, what's the context, what's unresolved, and what to bring up.

## Process

### Step 1: Identify the Meeting

If name or title provided as argument, use it. Otherwise AskUserQuestion:
- **Question:** "Which meeting should I prep you for? Name the person or meeting title."
- **Header:** "Meeting"

### Step 2: Gather Context

- Search web for recent news on person / company
- Search `decisions/` for any items involving this person
- Search `briefings/` for prior mentions
- Check for open follow-ups assigned to or from them

### Step 3: Compile Brief

```
## Meeting Prep: NAME OR TITLE

When: DATE/TIME
With: ATTENDEES — one line each with role
Purpose: One sentence.

### Context
2-3 bullets: what's happening, why now.

### Open Items
- Item — Status — Owner

### Their Likely Priorities
What they probably want to discuss or decide.

### Suggested Talking Points
1. Topic — reason
2. Topic — reason
3. Question to ask

### Decisions to Make
Flag any decisions that should happen in this meeting.
```

### Step 4: Save

```bash
mkdir -p meetings
```

Write to `meetings/YYYY-MM-DD-slug.md`.

## Outputs

- Meeting prep brief displayed in conversation
- Saved to `meetings/YYYY-MM-DD-slug.md`
