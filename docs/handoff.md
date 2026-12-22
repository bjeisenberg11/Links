# Handoff

_Rewrite this file at the end of every session. Keep it to what the next session needs: current state, anything half-done, known problems. Old detail belongs in git history, not here._

**Last updated:** 2026-12-21
**Live version:** 1.14

## Current state
- Latest change (v1.14): the Courses tab lists one row per course, combining all its tees. Row shows state, tee (or tee count), avg and best 18-hole score, and rounds played. Tapping opens the course detail sheet with every tee (played count, avg, HCP, Edit) and every round.
- Grouping uses `courseName()` / `courseGroup()`: GHIN sometimes repeats the course name after " - " ("Arboretum Club - Arboretum Club"), so duplicate segments are dropped before grouping. Genuinely different courses at one club keep separate rows (Tiburon Gold vs Tiburon Black, Heritage Oaks Classic 18 vs Legacy 9). Most played (Trends) uses the same grouping.
- Saved course records in Firestore are unchanged; grouping is display-only.
- `insights.json` last generated 2026-11-20 (255 rounds, last round 2026-10-25).

## In progress
- Nothing half-done.

## Known issues / watch-outs
- "The Country Club" (played 9/17/26) has no state, so its posting season isn't checked until the owner sets one.
