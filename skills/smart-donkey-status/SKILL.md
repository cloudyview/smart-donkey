---
name: smart-donkey-status
description: Show current Smart Donkey workflow status — plan phases, progress, brain file stats, and any blockers. Quick dashboard view.
user-invocable: true
allowed-tools: "Read, Bash, Glob"
---

# Smart Donkey Status

Show the user a quick status dashboard of the current Smart Donkey workflow.

## Steps

1. Check if planning files exist:

```bash
echo "=== Planning Files ===" && ls -la task_plan.md findings.md progress.md smart-donkey-brain.md 2>/dev/null || echo "(some files missing)"
```

2. If `task_plan.md` exists, read it and extract:
   - Current goal
   - Phase statuses (table format)
   - Any errors encountered

3. If `progress.md` exists, read the last 20 lines to show:
   - Most recent actions
   - Current blockers

4. If `smart-donkey-brain.md` exists, show:
   - Number of entries per section
   - Last updated date

5. Present a concise dashboard:

```
Smart Donkey Status
====================
Task: [task name from plan]
Phase: [current phase] / [total phases]
Progress: [completed] done, [in_progress] active, [not_started] remaining
Brain: [N] lessons learned
Blockers: [none / list]
Next Step: [what to do next]
```

6. If no planning files exist, say:
   > "No active Smart Donkey session. Use `/smart-donkey` to start one."
