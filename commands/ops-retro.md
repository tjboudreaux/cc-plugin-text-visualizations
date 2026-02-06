---
name: ops-retro
description: Run weekly product ops retrospective using bv diff for velocity analysis and health trending
argument-hint: [--since "7 days ago"] [--output markdown|json]
---

# Weekly Ops Retrospective

Run a structured retrospective using bd/bv to analyze velocity, health trends, and identify improvement opportunities.

## Arguments: $ARGUMENTS

Parse arguments:
- `--since`: Time period to analyze (default: "7 days ago")
- `--output`: Output format (default: markdown)

---

## Retrospective Agenda

### 1. Period Summary

Get the diff for the analysis period:

```bash
SINCE="${SINCE:-7 days ago}"

# Full diff
DIFF=$(bv --robot-diff --diff-since "$SINCE" --json)

echo "=== Retrospective: $SINCE to now ==="
echo "$DIFF" | jq '{
  period: .period,
  closed: (.closed_issues | length),
  opened: (.new_issues | length),
  net_change: ((.closed_issues | length) - (.new_issues | length))
}'
```

### 2. Velocity Analysis

```bash
# Velocity metrics
CLOSED=$(echo "$DIFF" | jq '.closed_issues | length')
OPENED=$(echo "$DIFF" | jq '.new_issues | length')
VELOCITY=$(echo "scale=2; $CLOSED / ($OPENED + 0.001)" | bc)

echo "## Velocity"
echo "- Closed: $CLOSED"
echo "- Opened: $OPENED"
echo "- Ratio: $VELOCITY (>1.0 is good, reducing backlog)"

# Breakdown by type
echo "\n### By Type"
echo "$DIFF" | jq '.closed_issues | group_by(.type) | .[] | {type: .[0].type, count: length}'
echo "$DIFF" | jq '.new_issues | group_by(.type) | .[] | {type: .[0].type, count: length}'
```

**Interpret:**
- Velocity > 1.0: Reducing backlog (healthy)
- Velocity < 1.0: Growing backlog (may need intervention)
- Velocity ~ 1.0: Maintaining (sustainable)

### 3. What We Accomplished

```bash
# Completed work
echo "## Completed"
echo "$DIFF" | jq -r '.closed_issues[] | "- [\(.id)] \(.title) (P\(.priority))"'

# Group by priority
echo "\n### By Priority"
echo "$DIFF" | jq '.closed_issues | group_by(.priority) | .[] | {priority: .[0].priority, count: length, issues: [.[].id]}'
```

### 4. What We Started

```bash
# New issues created
echo "## New Issues"
echo "$DIFF" | jq -r '.new_issues[] | "- [\(.id)] \(.title) (P\(.priority), \(.type))"'

# Discovered work (scope creep indicator)
echo "\n### Discovered During Work"
bd list --json | jq -r '[.[] | select(.notes != null and (.notes | contains("discovered-from")))] | .[] | "- [\(.id)] \(.title)"'
```

**Watch for:**
- High ratio of discovered work = unexpected complexity
- Many P0/P1 new issues = potential scope creep

### 5. Cycle Health

```bash
# Cycle changes
echo "## Dependency Cycles"
echo "$DIFF" | jq '{
  cycles_introduced: (.cycles_introduced | length),
  cycles_resolved: (.cycles_resolved | length),
  net_cycle_change: ((.cycles_resolved | length) - (.cycles_introduced | length))
}'

# Current cycles (if any)
CURRENT_CYCLES=$(bv --robot-insights --json | jq '.cycles | length')
if [ "$CURRENT_CYCLES" -gt 0 ]; then
  echo "\n### Active Cycles (NEEDS ATTENTION)"
  bv --robot-insights --json | jq '.cycles'
fi
```

**Action items:**
- Cycles introduced > resolved: Investigate dependency decisions
- Any active cycles: Create task to resolve

### 6. Critical Path Evolution

```bash
# Current critical path
echo "## Critical Path"
bv --robot-insights --json | jq '{
  length: .critical_path.length,
  path: [.critical_path.issues[].id]
}'

# Compare to previous (if available from previous retro)
```

**Watch for:**
- Critical path growing = increasing sequential bottleneck
- Same issues on critical path for weeks = stuck work

### 7. Blocked Work Analysis

```bash
# Currently blocked
echo "## Blocked Analysis"
BLOCKED=$(bd blocked --json)
BLOCKED_COUNT=$(echo "$BLOCKED" | jq 'length')

echo "Currently blocked: $BLOCKED_COUNT issues"

if [ "$BLOCKED_COUNT" -gt 0 ]; then
  echo "\n### Blocked Issues"
  echo "$BLOCKED" | jq -r '.[] | "- [\(.id)] \(.title) - blocked by: \(.blocked_by | join(", "))"'
  
  echo "\n### Top Blockers (resolve these to unblock most)"
  bv --robot-plan --json | jq -r '[.unblocks | to_entries | sort_by(.value | length) | reverse | .[0:5] | .[]] | "- \(.key): unblocks \(.value | length) issues"'
fi
```

### 8. Stale Work

```bash
# Issues untouched for 14+ days
echo "## Stale Issues (14+ days)"
bd stale --days 14 --json | jq -r '.[] | "- [\(.id)] \(.title) - last updated: \(.updated_at)"'

# In-progress but no activity
echo "\n### Stale In-Progress"
bd list --status in_progress --json | jq -r '[.[] | select(
  (.updated_at | fromdateiso8601) < (now - 604800)
)] | .[] | "- [\(.id)] \(.title) - \(((now - (.updated_at | fromdateiso8601)) / 86400 | floor)) days"'
```

### 9. Team Distribution (if applicable)

```bash
# Work by assignee
echo "## Work Distribution"
echo "\n### Closed by Assignee"
echo "$DIFF" | jq '.closed_issues | group_by(.assignee) | .[] | {assignee: (.[0].assignee // "unassigned"), count: length}'

echo "\n### Currently Assigned"
bd list --status in_progress --json | jq 'group_by(.assignee) | .[] | {assignee: (.[0].assignee // "unassigned"), count: length}'
```

### 10. Improvement Opportunities

Based on the data, identify improvements:

```bash
echo "## Improvement Opportunities"

# Check velocity
if [ "$(echo "$VELOCITY < 1.0" | bc)" -eq 1 ]; then
  echo "- [ ] VELOCITY: Backlog growing. Consider scope reduction or capacity increase."
fi

# Check cycles
if [ "$CURRENT_CYCLES" -gt 0 ]; then
  echo "- [ ] CYCLES: $CURRENT_CYCLES active cycles. Schedule cycle-breaking session."
fi

# Check stale
STALE_COUNT=$(bd stale --days 14 --json | jq 'length')
if [ "$STALE_COUNT" -gt 5 ]; then
  echo "- [ ] STALE: $STALE_COUNT issues untouched for 14+ days. Review and close/reprioritize."
fi

# Check blocked
if [ "$BLOCKED_COUNT" -gt 5 ]; then
  echo "- [ ] BLOCKED: $BLOCKED_COUNT issues blocked. Focus on unblocking high-impact items."
fi
```

---

## Output Format

### Markdown Summary

```markdown
# Ops Retrospective: [DATE RANGE]

## Key Metrics
| Metric | Value | Trend |
|--------|-------|-------|
| Closed | [N] | [up/down/flat] |
| Opened | [N] | [up/down/flat] |
| Velocity | [ratio] | [healthy/warning/critical] |
| Blocked | [N] | - |
| Cycles | [N] | - |
| Stale | [N] | - |

## Wins
- [Completed P0/P1 issues]
- [Cycles resolved]
- [Blockers cleared]

## Concerns
- [Growing backlog]
- [New cycles]
- [Stale work]

## Action Items
- [ ] [Specific action]
- [ ] [Specific action]

## Next Week Focus
1. [Priority 1]
2. [Priority 2]
3. [Priority 3]
```

### JSON Output (for automation)

```bash
# Generate JSON retro report
bv --robot-diff --diff-since "$SINCE" --json | jq '. + {
  current_state: {
    blocked: ('$(bd blocked --json | jq 'length')'),
    cycles: ('$(bv --robot-insights --json | jq '.cycles | length')'),
    stale: ('$(bd stale --days 14 --json | jq 'length')')
  }
}'
```

---

## Automation

### Save retro to file
```bash
factory /ops-retro --since "7 days ago" > docs/retros/$(date +%Y%m%d).md
git add docs/retros/
git commit -m "Weekly retro $(date +%Y-%m-%d)"
```

### Compare to previous retro
```bash
# Diff current vs last week
diff docs/retros/$(date -d "7 days ago" +%Y%m%d).md docs/retros/$(date +%Y%m%d).md
```
