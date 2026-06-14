---
name: update-dashboard
description: Refresh dashboard.yaml with current metrics from chief of staff agent data
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
user-invocable: true
metadata:
  version: "1.0"
  created: 2026-06-14
  author: chiefofstaff
---

# Update Dashboard

Refresh `dashboard.yaml` with current metrics from local agent data.

## Process

### Step 1: Count Metrics

```bash
ls decisions/ 2>/dev/null | grep '\.md$' | wc -l
ls briefings/ 2>/dev/null | sort | tail -1
date -u +"%Y-%m-%dT%H:%M:%SZ"
```

Calculate: total decision files, last briefing date, open follow-up count (Status: Open rows), overdue count (Open + past due), meeting prep count this week.

### Step 2: Update dashboard.yaml

Read current `dashboard.yaml`. Update widget values:
- "Last Briefing" value → last briefing date (or "—" if none)
- "Decisions Tracked" value → total count
- "Pending Decisions" value → open follow-up count
- "Open Blockers" value → overdue count; color: red if >0, color: gray if 0
- "Upcoming Meetings" value → meeting prep count this week
- `updated` field → current ISO timestamp

Write updated file back to `dashboard.yaml`.

### Step 3: Confirm

```
Dashboard refreshed:
- Decisions tracked: N
- Pending decisions: N
- Open blockers: N
- Last updated: TIMESTAMP
```

## Notes

- On Trinity remote, the dashboard path is `/home/developer/dashboard.yaml`
- Designed to run on a schedule (every 6 hours recommended via Trinity)
- Read local files only — no web searches

## Outputs

- Updated `dashboard.yaml` with current metrics
