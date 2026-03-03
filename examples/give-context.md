# Give Context: Before → After

## Before (No Context)
"Fix the date parsing in the garden calendar"

## After (With Context)
"Fix the date parsing in the garden calendar. Currently failing on:
- Input: 'March 1' → Error: 'Invalid date'
- Expected: Parse 'March 1' as March 1, 2026 (current year)
- Edge case: 'Feb 29' should work in 2024 but error in 2026 (non-leap year)

See zone6a-garden-calendar.js line 87 for current implementation.
Related: Pepper indoor start is Feb 14, now 3 days overdue."

## Why It's Better
- Shows exact failing input
- Specifies expected output
- Mentions edge case
- Points to exact file/line
- Gives context (peppers are overdue = this matters)
