---
name: onboarding
description: Setup progress tracker — walk through connecting tools, running first skills, and deploying to Trinity
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-14
  author: chiefofstaff
---

# Onboarding

## Purpose

Guide setup: connect Google Workspace and Linear/Jira, run first skills, deploy to Trinity for scheduled briefings.

## Process

### Step 1: Read State

```bash
cat onboarding.json
```

Parse to determine current phase and which steps are done.

### Step 2: Show Checklist

Display progress for all phases:

```
## Chief of Staff — Setup Progress

### Local Setup
DONE/PENDING Configure .env (Google Workspace + Linear/Jira credentials)
DONE/PENDING Run first /daily-briefing
DONE/PENDING Log first decision (/track-decision)
DONE/PENDING Install plugins (agent-dev, trinity)

### Trinity Deployment
DONE/PENDING Deploy to Trinity (/trinity:onboard)
DONE/PENDING Run a skill remotely via MCP

### Schedules
DONE/PENDING Schedule daily briefing (7am weekdays)
DONE/PENDING Schedule weekly digest (Friday 4pm)
DONE/PENDING Verify first scheduled run
```

### Step 3: Guide Next Incomplete Step

**env_configured:**
Copy `.env.example` to `.env` and fill in:
- GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GOOGLE_REFRESH_TOKEN
- LINEAR_API_KEY (for Linear) or JIRA_BASE_URL, JIRA_EMAIL, JIRA_API_TOKEN (for Jira)
Say "env configured" when done.

**first_briefing:**
Run `/daily-briefing` — works even without tools connected (manual paste mode).

**first_decision:**
Run `/track-decision` with any recent decision to test the log.

**plugins_installed:**
Run `/plugin install agent-dev@abilityai` and `/plugin install trinity@abilityai`.
Say "plugins done" when complete.

**onboarded:**
Run `/trinity:onboard` to deploy Chief of Staff to Trinity.

**schedules_configured:**
Use `mcp__trinity__create_agent_schedule` with cron `0 7 * * 1-5` and message "Prepare today's briefing."

**weekly_digest_scheduled:**
Use `mcp__trinity__create_agent_schedule` with cron `0 16 * * 5` and message "Produce the weekly digest."

**first_scheduled_run:**
Check Trinity that a scheduled briefing has run. Verify it arrived.

### Step 4: Mark Steps Complete

When user reports completion, read `onboarding.json`, set the step's `"done": true`, write back. Show updated checklist.

### Phase Transitions

All local steps done:
"Local setup complete. Run `/trinity:onboard` to go live and unlock scheduled morning briefings."

All trinity steps done:
"Trinity deployed. Set up your schedules so briefings run automatically."

All done:
"You're all set. Daily briefings at 7am weekdays, weekly digest Friday at 4pm."

## Outputs

- Progress checklist displayed
- Guidance for next incomplete step
- Updated `onboarding.json` when steps marked complete
