---
name: track-decision
description: Log a decision with follow-ups, owners, and deadlines — surfaces overdue commitments
argument-hint: "<decision-summary>"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-14
  author: chiefofstaff
---

# Track Decision

## Purpose

Log a decision with follow-ups and owners. Store as markdown in `decisions/`. Surface overdue commitments.

## Process

### Step 1: Capture

If summary provided as argument, use it. Otherwise AskUserQuestion:
- **Question:** "What was decided? Give me the short version."
- **Header:** "Decision"
- Options: (1) Describe the decision, (2) Paste from meeting notes or Slack

### Step 2: Gather Details

AskUserQuestion:
- **Question:** "Who owns follow-ups and when are they due?"
- **Header:** "Follow-ups"
- Options: (1) List items, (2) No follow-ups — record only, (3) Draft — fill in later

### Step 3: Write to decisions/

File: `decisions/YYYY-MM-DD-slug.md`

```markdown
# Decision Title

**Date:** YYYY-MM-DD
**Made by:** Who
**Context:** One sentence — why this came up.

## Decision

What was decided — clear and unambiguous.

## Follow-ups

| Action | Owner | Due | Status |
|--------|-------|-----|--------|
| action | person | YYYY-MM-DD | Open |

## Notes

Additional context.
```

Use lowercase kebab-case slug from decision title (e.g. `2026-06-14-hire-vp-engineering.md`).

### Step 4: Surface Overdue

Read all `decisions/` files. Show rows where Status=Open and Due < today:

```
## Overdue Commitments

| Decision | Action | Owner | Due | Days Overdue |
|----------|--------|-------|-----|-------------|
```

Skip if nothing is overdue.

## Outputs

- Decision logged to `decisions/YYYY-MM-DD-slug.md`
- Overdue commitments surfaced if any exist
