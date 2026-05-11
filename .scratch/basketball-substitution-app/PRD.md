# PRD: Basketball Substitution App

**Status:** needs-triage
**Date:** 2026-05-11

---

## Problem Statement

Coaches managing youth and recreational basketball teams struggle to give every player equal court time. Tracking substitutions manually during a fast-moving game is error-prone — coaches lose count, forget who's been on the longest, or unintentionally leave bench players sitting for entire quarters. There is no simple tool that handles the scheduling automatically and tells the coach exactly when and who to swap, in real time, on the sideline.

---

## Solution

A mobile-first Progressive Web App that coaches configure before the game and use on the sideline during play. The coach enters the roster, assigns a rotation order, and sets the period format. The app calculates a substitution schedule that guarantees every player equal court time within each period, then drives a live screen showing a countdown to each substitution and exactly who swaps. The coach confirms each swap when the moment is right; if a sub runs late, the schedule recalculates automatically to restore equal time for the remainder of the period.

---

## User Stories

### Setup

1. As a coach, I want to enter my team name so that the app feels personalised to my squad.
2. As a coach, I want to choose between quarters and halves so that the app matches my league's format.
3. As a coach, I want to set the duration of each period in minutes so that the schedule is accurate to my game.
4. As a coach, I want to set how many timeouts my team has so that I can track them during the game.
5. As a coach, I want to add players by name so that the app knows my roster.
6. As a coach, I want to give each player an optional jersey number so that I can identify them quickly on the sideline.
7. As a coach, I want to assign each player an optional custom label (e.g. "T-Rex", "Runner") so that I can refer to players by their nicknames.
8. As a coach, I want to reorder players in a single ranked list so that the first five become my Starting Five and the rest become my Sub Queue.
9. As a coach, I want a clear visual divider between "Starting Five" and "Subs" in the rotation list so that I always know who starts and who comes off the bench.
10. As a coach, I want to drag a bench player above the divider (or a starter below it) so that I can swap a starter and a bench player in the rotation.
11. As a coach, I want to see a preview of the sub schedule ("T-Rex OUT → Runner IN at 1:15") on the rotation screen so that I understand what the app will do before the game starts.
12. As a coach, I want a review screen summarising my game config and rotation before I start so that I can catch any mistakes.
13. As a coach, I want my previous game's config to pre-fill the setup screens so that I spend less time re-entering the same roster each session.
14. As a coach, I want to be warned on the review screen if I have exactly 5 players so that I know no substitutions will occur.
15. As a coach, I want the app to block me from proceeding with fewer than 5 players so that I can't start an invalid game.

### Live Game

16. As a coach, I want to see the current period and time remaining in small text at the top of the screen so that I always know where I am in the game.
17. As a coach, I want a large countdown showing how many seconds until the next substitution so that I can mentally prepare.
18. As a coach, I want the sub alert to show exactly who comes off and who comes on — using their label when set — so that I can act immediately without thinking.
19. As a coach, I want a full-screen flash when a substitution is due so that I don't miss it when glancing at the screen.
20. As a coach, I want to tap "Confirm" on the sub alert when I've made the swap so that the app knows the actual swap time and can recalculate the schedule.
21. As a coach, I want a "Skip" option on the sub alert so that I can deliberately bypass a substitution without the app getting stuck.
22. As a coach, I want the schedule to recalculate from the actual confirmed swap time so that equal time is restored for the remainder of the period even when a sub runs late.
23. As a coach, I want to see the 5 players currently on court with their number and label so that I always know who's playing.
24. As a coach, I want to see a time-played bar for every player so that I can verify fairness at a glance.
25. As a coach, I want to pause the game so that the countdown and clock stop during any unofficial stoppage.
26. As a coach, I want to resume the game with a single tap so that I lose as little time as possible.
27. As a coach, I want to tap a player during a pause and mark them as injured so that they are removed from the rotation immediately.
28. As a coach, I want the schedule to recalculate after an injury removal so that the remaining players still get equal time.
29. As a coach, I want to reorder the remaining sub queue while the game is paused so that I can adjust the plan mid-period.
30. As a coach, I want a timeout counter displayed on the live screen so that I never lose track of how many timeouts I have left.
31. As a coach, I want to tap the timeout counter to decrement it so that it stays accurate during the game.
32. As a coach, I want the live screen to hide the sub countdown entirely when I have exactly 5 players so that the interface isn't cluttered with irrelevant information.

### Between Periods

33. As a coach, I want the game to pause automatically when a period clock hits zero so that I have time to make adjustments.
34. As a coach, I want to see each player's cumulative time played on the between-period screen so that I can verify the quarter was fair.
35. As a coach, I want to reorder the rotation on the between-period screen so that I can adjust who starts and who benches in the next period.
36. As a coach, I want the rotation editor to default to my original predefined order so that I always start from a known baseline.
37. As a coach, I want a "Start Q[N]" button on the between-period screen so that I control exactly when the next period begins.

### End of Game

38. As a coach, I want a summary screen when the final period ends showing every player's total time played so that I can confirm fairness across the game.
39. As a coach, I want the summary to flag any player whose time deviated significantly from the equal-time target so that I know if a skip or injury caused drift.
40. As a coach, I want a "New Game" button on the summary screen so that I can quickly start a fresh game with my saved config.

### PWA / Reliability

41. As a coach, I want to install the app to my phone's home screen so that it launches instantly without a browser URL bar.
42. As a coach, I want the app to work offline so that a patchy gym Wi-Fi signal doesn't interrupt the game.
43. As a coach, I want my game config to survive a browser refresh so that an accidental tab close doesn't lose my setup.

---

## Implementation Decisions

### Modules

**Sub Calculator** — the deepest module in the system. A pure, stateless function that takes period duration, active rotation, and a start index, and returns a sequence of Sub Events. Also exposes a recalculate variant that accepts elapsed time and current court state. No DOM dependencies; fully portable to React Native.

**Game Store** — Zustand store with localStorage persistence. Holds all game state: config, roster, rotation, runtime status, live schedule, time-played ledger, and timeout count. Exposes discrete actions: `startPeriod`, `pauseGame`, `resumeGame`, `confirmSub`, `skipSub`, `removeInjuredPlayer`, `reorderQueue`, `decrementTimeout`, `endPeriod`, `endGame`. The store is the single source of truth; all screens are derived views.

**Timer Engine** — drift-safe wall-clock tracker using `Date.now()` deltas rather than cumulative `setInterval` ticks. Lives in a React `useEffect` on the live screen. Records `periodStartedAt` as an epoch timestamp; elapsed seconds are always computed as `Date.now() - periodStartedAt`.

**Rotation Editor** — a drag-and-drop list component (dnd-kit) shared between the setup rotation screen and the between-period screen. Renders a visual divider with "Starting Five" / "Subs" labels. Crossing the divider promotes or demotes a player. Accepts the current rotation and emits a new ordered array on change.

**Sub Alert Overlay** — a full-screen React component rendered above the live screen when `subSecondsLeft === 0`. Shows player names/labels, Confirm (primary) and Skip (secondary) actions. Dismisses on either action.

**Setup Flow** — four sequential pages with a shared progress stepper. Each page validates before allowing navigation to the next. Game config → Roster → Rotation → Review.

**Between-Period Screen** — composite screen shown when `status === 'between-periods'`. Composes the time-played list, Rotation Editor (editable), and Start button.

**End-of-Game Summary** — read-only screen. Derives per-player actual time and equal-time target from the store. Flags drift > 10 seconds.

### Architecture Decisions

- All business logic (`subCalculator`, store actions) lives in pure TypeScript files with no DOM or React imports — enabling future React Native portability.
- The Live Schedule is always recalculated from scratch on each Sub Event confirmation or injury removal — no incremental mutation. The calculator is cheap enough to re-run on every change.
- The base rotation (from setup) is never mutated. Per-period edits are stored separately in `periodRotation`. Between periods, `periodRotation` is reset to `baseRotation` before opening the editor.
- Player identification uses a stable UUID (`id`). Name, number, and label are display fields only — the schedule and store operate on IDs throughout.
- Jersey numbers are stored as strings to preserve leading zeros ("00", "0").
- Equal-time target per player per period: `(5 × periodDuration) / N` seconds, where N excludes injured players.
- The circular rotation algorithm guarantees exactly N−1 sub events per period (one per slot boundary), with each player playing exactly `5 × (periodDuration / N)` seconds. Players may have multiple non-contiguous stints per period.

### Data Decisions

- All state persisted to `localStorage` via Zustand persist middleware.
- One saved config at a time (no named team profiles). Pre-fills setup on next open.
- No backend, no user accounts, no network calls.

---

## Testing Decisions

Good tests verify external behaviour, not implementation details. Tests should call public interfaces (exported functions, store actions) and assert on outputs and resulting state — never on internal variables or intermediate calculations.

**Sub Calculator** — the highest priority for tests. Pure function with well-defined inputs and outputs. Test cases should cover: exact equal time for N = 5 (no events), N = 6, N = 8, N = 10; recalculation after a late confirm; recalculation after an injury removal; edge case where N = 6 and a sub is skipped; a period with only 1 second remaining.

**Game Store actions** — integration-style tests using Zustand's store directly (no React). Test the full action sequence: configure game → start period → confirm sub → verify timePlayed and new live schedule → skip sub → verify no recalculation.

**Rotation Editor** — component tests (React Testing Library) verifying that dragging a player across the divider updates the output rotation correctly and that the sub schedule preview reflects the new order.

No tests are required for: page-level setup flow (covered by e2e), the timer engine (time-dependent, test manually), the Sub Alert overlay (trivial rendering).

---

## Out of Scope

- Cloud sync or user accounts
- Sound or haptic alerts on substitution
- Game history or stats export
- Named team profiles (multiple saved rosters)
- Adding a new player mid-game (injury removal is in scope; roster additions are not)
- Opponent score tracking
- React Native build
- Formal timeout timer (timeouts are a counter only — no countdown)

---

## Further Notes

- The circular rotation algorithm produces non-contiguous player stints (a player may go on, come off, and return in the same period). This is a deliberate trade-off for equal time and is surfaced to the coach via the sub schedule preview in setup.
- "Position" as a basketball role is explicitly absent from the data model. The `label` field (e.g. "T-Rex", "Runner") replaces it. See `CONTEXT.md` for the canonical vocabulary.
- The Sub Alert uses the player's label when set, falling back to name: "T-Rex OUT → Runner IN". Number is not used in alert text (too terse for a first glance).
- The between-period screen rotation editor always resets to `baseRotation` as its default — edits are per-period only and do not persist back to setup.
- Timeout counter reflects the coach's team timeouts only. No tracking of the opposing team's timeouts.
