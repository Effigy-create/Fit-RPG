# Summary

Implemented Mission Focus v1 for Fit RPG.

The home screen now feels more like a modern sports product command center: it shows the current focus, 7-day rhythm, next reward, and a short action path inside today's mission card.

# Motivation

Fit RPG already had many screens, but the highest-value improvement was making the primary loop clearer:

open app -> understand today's mission -> start workout -> save result -> see progress.

This follows the project vision: fewer distractions, clearer action, better product feel.

# Technical Changes

Changed:

- `Index.html`

Added:

- `performance-strip`
- `performance-chip`
- `mission-primer`
- `formatWorkoutCountRu()`
- mission state flags returned from `getTodayMission()`

Architecture decisions:

- Reused existing mission/workout/progress logic.
- Did not create a second mission system.
- Did not add dependencies.
- Did not change localStorage schema.

# Testing

Passed:

- JavaScript syntax check with bundled Node.
- Mission start smoke test.
- Workout completion smoke test.
- Desktop screenshot check at 1365x900.
- Mobile screenshot check at 390x844.

Generated screenshots:

- `work/modern-home-1365b.png`
- `work/modern-home-390b.png`

# Risks

- `Index.html` continues to grow as a single-file prototype.
- The home screen is improved, but broader visual consistency across all screens still needs staged work.
- No real git repository exists, so this is a PR-ready description rather than an actual branch/PR.

# Future Improvements

- Initialize a real git repository after explicit approval.
- Extract UI/state/domain logic when the product core stabilizes.
- Add a proper active workout state only if the app needs pause/resume.
- Continue visual polish across training, stats, and calendar screens in small increments.
