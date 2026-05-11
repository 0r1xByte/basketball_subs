# Basketball Substitution App

A sideline tool for coaches to manage equal playing time across their roster during a basketball game.

## Language

### Roster & Players

**Player**:
A member of the team, identified by name, an optional jersey number, and an optional custom label.
_Avoid_: athlete, kid, member

**Label**:
A coach-assigned nickname for a player (e.g. "T-Rex", "Runner", "Hybrid"). Optional. Shown alongside the player's name on the live screen and used in sub alerts when present.
_Avoid_: position, title, role, nickname

**Jersey Number**:
An optional numeric identifier for a player. Displayed as `#11` before the player's name. Stored as a string to allow "00" and "0".
_Avoid_: number, shirt number

**Roster**:
The complete list of players available for a game. Minimum 5.
_Avoid_: squad, team list, lineup

### Game Structure

**Game**:
A single match consisting of one or more **Periods** of equal duration.
_Avoid_: match, session

**Period**:
One quarter or half of a game — a fixed-duration unit of play. The sub schedule resets at the start of every period.
_Avoid_: quarter, half (use Period; the coach configures whether periods are quarters or halves)

**Period Duration**:
The length of a period in seconds, configured by the coach before the game.

**Break**:
The pause between two periods. Coach-controlled — the app waits for the coach to tap "Start [Period]" before the next period begins.
_Avoid_: half-time, interval, rest

**Timeout**:
A formal stoppage called by the coach. Tracked as a decrementing counter configured in setup. Not timed by the app.
_Avoid_: pause (pause is a generic stoppage; timeout is a formal, counted one)

### Substitution

**Rotation**:
The ordered list of all players for a period — first 5 are the **Starting Five**, the rest are the **Sub Queue**. Determines both who plays at tip-off and the order in which players are swapped in and out.
_Avoid_: lineup, order, sub order

**Starting Five**:
The first 5 players in the **Rotation**. They are on court at the start of the period. Their order within the five determines who sits first.
_Avoid_: starters, starting lineup

**Sub Queue**:
The players in the **Rotation** after position 5, in the order they will enter the court.
_Avoid_: bench, bench order, substitutes

**Sub Event**:
A scheduled substitution — one player coming off, one coming on — at a calculated time within a period.

**Sub Alert**:
The full-screen notification shown when a **Sub Event** countdown reaches zero. Displays "OUT → IN" with names/labels. Coach confirms when the swap is made.
_Avoid_: notification, substitution prompt

**Equal Time**:
The goal that every active player in the **Rotation** plays the same total number of seconds within each period. Calculated as `(5 × periodDuration) / N` where N is the number of active players.
_Avoid_: fair time, balanced time

**Live Schedule**:
The recalculated sequence of **Sub Events** based on actual confirmed swap times. Recalculates after every confirmed sub or injury removal to restore **Equal Time** for the remainder of the period.
_Avoid_: fixed schedule, sub plan

**Stint**:
A single continuous block of time a player spends on court within a period. A player may have more than one stint per period.

**No-Sub Mode**:
Active when the roster has exactly 5 players. No sub events are generated; the sub countdown panel is hidden.

**Skip**:
A coach action on the **Sub Alert** that dismisses the swap without recording it. The skipped sub is removed from the **Live Schedule**; the affected player's time becomes unequal.

**Injury Removal**:
A mid-game action marking a player as unable to continue. Removes them from the **Live Schedule** and triggers a recalculation with N-1 active players and remaining period time.

### Screens

**Setup Flow**:
The multi-step configuration screens before a game: game config → roster → rotation → review.

**Live Screen**:
The primary coach interface during an active game. Shows the game clock, sub countdown, current court, per-player time played, and timeout counter.

**Between-Period Screen**:
Shown when a period ends. Displays time played, a **Rotation** editor for the next period, and a "Start [Period]" button.

**End-of-Game Summary**:
Shown when the final period ends. Displays total time played per player and flags any drift from **Equal Time**.

## Relationships

- A **Game** has one or more **Periods**
- A **Period** has one **Rotation** (which may be edited on the **Between-Period Screen**)
- A **Rotation** contains exactly one **Starting Five** and one **Sub Queue**
- A **Rotation** produces a **Live Schedule** of **Sub Events**
- Each **Sub Event** triggers a **Sub Alert** on the **Live Screen**
- A **Player** may have zero or more **Stints** per **Period**
- **Equal Time** is calculated and enforced per **Period**, not per game

## Example dialogue

> **Dev:** "When the coach skips a sub, does the Live Schedule adjust to give that player their time back later?"
> **Coach:** "No — a Skip is a deliberate choice. The player just loses that time. Only a confirmed late swap triggers a recalculation."

> **Dev:** "If I edit the Rotation on the Between-Period Screen, does it change Q1's rotation too?"
> **Coach:** "No — each Period has its own Rotation. Editing before Q2 only affects Q2. The setup defaults are always the starting point."

> **Dev:** "Does a player's Label replace their name in the data model?"
> **Coach:** "No — Label is display-only. The player's name is always stored; the label is shown alongside it when present."

## Flagged ambiguities

- "position" was used in the plan to mean a basketball role — resolved: the field is a coach-assigned **Label** (e.g. "T-Rex"), not a positional role. The word "position" is avoided in the codebase.
- "sub queue" in the original plan was a separate concept from "starting five" — resolved: both are part of a single **Rotation** list, visually divided by a labelled separator in the UI.
- "pause" was used for both generic stoppages and formal timeouts — resolved: **Pause** is a generic game stoppage (ball live, coach needs a moment); **Timeout** is a formal counted stoppage with a decrement counter.
