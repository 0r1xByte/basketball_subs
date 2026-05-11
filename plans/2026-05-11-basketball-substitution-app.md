# Basketball Substitution App

**Date:** 2026-05-11
**Status:** Approved (updated post grill-with-docs)

## Goal

Build a web-based basketball substitution manager for coaches. The coach configures the roster, period format, rotation order, and timeout count before the game. The app calculates equal court time per player within each period and drives a live game screen that counts down to each substitution and shows who swaps.

Built as a mobile-first PWA (Next.js) so it works in any browser today and can be ported to React Native later without restructuring core logic.

---

## Scope

**In scope:**
- Multi-step setup flow: game config → roster → rotation → review
- Substitution interval calculator (circular rotation — equal time within each period)
- Live game screen: game clock, sub countdown, current court, per-player time played, timeout counter
- Sub alert overlay with confirm + skip actions
- Live schedule recalculation on confirmed late swaps and injury removals
- Mid-period rotation reordering during pause
- Between-period screen: time played + rotation editor + Start button
- End-of-game summary: time played per player, drift flagged
- Pause / resume game
- No-sub mode when roster = exactly 5 players
- Local persistence (localStorage via Zustand persist) — last game config pre-fills setup
- PWA manifest + service worker for "Add to Home Screen"
- Dark, high-contrast UI (sideline-readable)

**Out of scope (phase 2):**
- Cloud sync / user accounts
- Sound / haptic alerts
- Game history / stats export
- React Native port
- Named team profiles (multiple saved rosters)
- Mid-game roster add (injury removal is in scope; adding new players is not)

---

## Tech Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Framework | Next.js 14 (App Router) + TypeScript | SSR-optional, file-based routing, easy PWA integration |
| Styling | Tailwind CSS + shadcn/ui | Rapid, consistent, accessible components |
| Animation | Framer Motion | Smooth countdown transitions and page moves |
| State | Zustand + persist middleware | Simple, serialisable, localStorage-ready |
| Sub logic | Pure TypeScript utility | Portable to React Native unchanged |
| Drag-and-drop | dnd-kit | Rotation editor on setup + between-period screen |
| PWA | next-pwa | Adds SW + manifest with minimal config |

---

## App Routes

```
/                        → Landing / "New Game" CTA
/setup/game              → Period format, duration, timeout count, team name
/setup/roster            → Add/edit players (name, optional jersey number, optional label)
/setup/rotation          → Single ordered rotation list (Starting Five + Sub Queue divider)
/setup/review            → Summary + sub schedule preview before start
/game                    → Live game screen
```

---

## Data Model

```typescript
interface GameConfig {
  teamName: string;
  periodType: 'quarters' | 'halves';
  periodDuration: number;   // seconds
  numPeriods: number;
  timeoutsPerTeam: number;
}

interface Player {
  id: string;
  name: string;
  number?: string;          // optional jersey number e.g. "00", "11"
  label?: string;           // optional coach-assigned label e.g. "T-Rex"
  status: 'active' | 'injured';
}

interface SubEvent {
  atSecond: number;         // seconds elapsed in period when sub fires
  playerOnId: string;
  playerOffId: string;
}

interface GameState {
  config: GameConfig;
  players: Player[];
  baseRotation: string[];   // player IDs — predefined order from setup, never mutated

  // runtime
  status: 'idle' | 'active' | 'paused' | 'between-periods' | 'finished';
  currentPeriod: number;
  periodRotation: string[]; // active rotation for current period (editable)
  periodSecondsElapsed: number;
  periodStartedAt: number | null;  // Date.now() when period started (for drift-safe timing)
  liveSchedule: SubEvent[];        // recalculated on each confirmed swap
  onCourt: string[];               // current 5 player IDs
  timePlayed: Record<string, number>;  // ID → seconds (cumulative across all periods)
  timeoutsRemaining: number;
}
```

Persisted to localStorage. Timer uses `Date.now()` deltas (not cumulative `setInterval` ticks) to prevent drift.

---

## Substitution Algorithm (`lib/subCalculator.ts`)

### Equal time within a period — circular rotation

```
inputs:
  periodDuration: number        // seconds remaining in period
  rotation: string[]            // ordered player IDs (active players only)
  startIndex: number            // position in rotation to begin from (default 0)

output: SubEvent[]

1. N = rotation.length (active players only — injured players excluded)
   If N === 5: return []  // no-sub mode

2. slotDuration = periodDuration / N
   (N slots, each of duration periodDuration/N)

3. For each slot boundary i = 0 to N-2:
   atSecond = (i + 1) * slotDuration
   playerOff = rotation[(startIndex + i) % N]
   playerOn  = rotation[(startIndex + i + 5) % N]
   → emit SubEvent { atSecond, playerOffId, playerOnId }

4. Equal time guarantee:
   Each player plays exactly 5 slots × slotDuration = 5 × (periodDuration/N) seconds
```

### Recalculation on confirmed late swap

```
inputs:
  confirmedAtSecond: number     // actual second the swap was confirmed
  currentRotation: string[]     // current court state reflected in rotation
  secondsRemainingInPeriod: number

→ re-run algorithm with secondsRemainingInPeriod and updated rotation from confirmedAtSecond
```

### Recalculation on injury removal

```
→ remove injured player from periodRotation
→ re-run algorithm with remaining secondsInPeriod and N-1 players
```

---

## Key Screens

### Setup — Rotation (`/setup/rotation`)
- Single drag-and-drop list of all players
- Visual divider + labels: **"Starting Five"** (positions 1–5) and **"Subs"** (positions 6–N)
- Drag across the divider swaps a starter and a bench player
- Preview below: "Q1: T-Rex OUT → Runner IN at 1:15, Runner OUT → Hybrid IN at 2:30…"

### Live Game (`/game`)
```
┌──────────────────────────────────────┐
│  Q2  •  08:42 remaining  ●●○  [II]  │  ← period, clock, timeouts, pause
│                                      │
│          NEXT SUB IN                 │
│             02:15                    │  ← big countdown
│      T-Rex OUT → Runner IN           │
│                                      │
│  ON COURT                            │
│  #4 Liam·Runner   #7 Noah            │
│  #11 Ethan·T-Rex  #2 Marcus  #9 Ava  │
│                                      │
│  TIME PLAYED                         │
│  Jordan   0:00  ░░░░░░               │
│  Marcus   4:21  ████░░               │
│  ...                                 │
└──────────────────────────────────────┘
```

Sub alert (countdown = 0): full-screen flash, player names/labels, **Confirm** (primary) + **Skip** (secondary).

### Between-Period Screen
- Time played per player (current game totals)
- Rotation editor (drag-to-reorder, resets to `baseRotation` as default)
- "Start Q[N]" button

### End-of-Game Summary
- Time played per player
- Equal time target shown alongside actual
- Drift flagged per player if > 10 seconds off target
- "New Game" button (returns to setup pre-filled from last config)

---

## Resolved Design Decisions

| Decision | Resolution |
|----------|-----------|
| Equal time scope | Within each period (not whole game) |
| Multiple stints | Allowed — a player may go on, off, and back on within a period |
| Period transitions | Rotation resets each period to the same Starting Five |
| Period start | Manual — coach taps "Start Q[N]" on between-period screen |
| Rotation UI | Single ordered list with "Starting Five" / "Subs" visual divider |
| Jersey number | Optional field, string type (allows "00"), displayed as `#11` |
| Minimum players | 5 — no-sub mode activates, countdown panel hidden |
| Late sub handling | Live schedule recalculates from actual confirmed swap time |
| Skip sub | Dismisses the alert; no recalculation; time drift accepted |
| Injury removal | Marks player injured, removes from rotation, recalculates |
| Config persistence | Last game config persisted to localStorage, pre-fills setup |
| End-of-game | Summary screen with per-player time played + drift |
| Player label | Custom coach-assigned label (e.g. "T-Rex") — optional, displayed alongside name |
| Live screen display | `#11 Ethan · T-Rex` — number + name + label when present |
| Sub alerts | Use label when set: "T-Rex OUT → Runner IN" |
| Mid-period reorder | Available during pause — drag to reorder remaining sub queue |
| Between-period edit | Rotation editor on between-period screen; defaults to baseRotation |
| Timeout counter | Configured in setup; tap to decrement on live screen |

---

## Implementation Steps

1. **Scaffold** — `npx create-next-app@latest`, add Tailwind, shadcn/ui, Framer Motion, Zustand, dnd-kit, next-pwa
2. **Types + store** — `types/index.ts`, `stores/gameStore.ts` with persist
3. **Sub calculator** — `lib/subCalculator.ts` (circular rotation + recalculation) + unit tests
4. **Setup flow** — four pages with form validation and progress stepper
5. **Live game screen** — timer engine (Date.now() delta), sub countdown, court display, time-played list, timeout counter
6. **Sub alert overlay** — full-screen on countdown = 0, Confirm + Skip actions, recalculation on confirm
7. **Between-period screen** — time summary + rotation editor + Start button
8. **End-of-game summary** — time played, drift flag, New Game button
9. **Injury removal** — tap player on live screen → mark injured → recalculate
10. **Mid-period reorder** — drag-to-reorder during pause → recalculate
11. **PWA config** — manifest, icons, service worker via next-pwa
12. **Polish** — dark theme tokens, responsive layout, Framer Motion page transitions, no-sub mode

---

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Timer drift over long games | Use `Date.now()` deltas, not cumulative `setInterval` ticks |
| Circular rotation produces non-contiguous stints | Expected and accepted — equal time is the priority; live schedule preview in setup makes this transparent to coach |
| Recalculation complexity after multiple skips/injuries | Recalculate always runs from current court state + seconds remaining — stateless function, no cumulative state |
| PWA caching stale JS | Use next-pwa `GenerateSW` with versioned cache names |
| React Native port later | All business logic in pure TS (`lib/`, `stores/`) — no DOM imports |
