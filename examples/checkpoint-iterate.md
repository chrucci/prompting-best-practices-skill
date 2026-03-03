# Checkpoint + Iterate: Before → After

## Before (Dive Right In)
"Refactor the todo API to use SQLite instead of JSON"

## After (Checkpoint First)
"I want to refactor the todo API from JSON to SQLite. Before writing any code:

**Step 1: Plan**
Write a 5-step migration plan covering:
- Schema design (tables, indexes, constraints)
- Data migration from existing todos.json
- API endpoint changes needed
- Backward compatibility (can we read old JSON as fallback?)
- Rollback strategy if SQLite causes issues

**Step 2: Review**
- Does the plan handle concurrent writes (multiple agents updating todos)?
- Does it preserve all existing fields (id, title, date, category, completed, archivedAt)?
- What's the disk space impact?

**Step 3: Confirm**
Show me the plan before writing any code. I'll approve or adjust.

**Step 4: Build incrementally**
- Implement schema + migration first, test it
- Then swap API endpoints, test again
- Then remove JSON fallback (only after 48h of SQLite working)

**Step 5: Verify**
- Run existing test suite — all tests must pass
- Manually test: add todo, complete todo, change date, change category
- Confirm data survived migration (count before = count after)"

## Why It's Better
- Explicit planning phase before any code changes
- Review step catches risks (concurrency, field preservation)
- Human approval gate before building
- Incremental implementation reduces blast radius
- Verification step ensures nothing broke
