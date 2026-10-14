# Scoreboard screen map

How the board decides what to show. Source: `src/nhl_scoreboard/app.py` (`select_scene`, `_favourite_scene`, `_followed_turns`, `_apply_goal_override`) and CLAUDE.md.

**Terms.** *Favourite* is `favourite_team`. *Followed* teams are the extra ones in `also_follow`. `R` is `rotate_seconds`.

## 1. Which screen wins

Each frame, `select_scene()` walks this list from the top and stops at the first screen that has something to show.

| # | Screen | When |
|---|--------|------|
| 1 | `wifi_join` | For 15 s after someone submits Wi-Fi credentials on the setup page |
| 2 | `ap_setup` | No default route: QR code to join the board's own Wi-Fi |
| 3 | Goal chain: `goal`, `goal_detail`, `three_stars` | Replaces a followed team's *game* screen only |
| 4 | Followed-team turns | Live followed games take the screen (see section 2) |
| 5 | Favourite's own flow | Live, then final (held), then today's pregame or next game: countdown or preview |
| 6 | Idle rotation | The `[[rotation]]` list, each entry with its own dwell time |
| 7 | Today's games | One at a time by `rotate_seconds`, or paged `scores` grids if `scores_grid` is on |
| 8 | Clock or no games | Nothing left to show |

Applied on top of whichever screen won: holiday decorations (never on goal, goal detail, three stars, setup or join screens), night mode dimming or blanking, and the physical button (tap mutes the horn, hold steps the all-games rotation).

```mermaid
flowchart TD
  A[select_scene] --> B{wifi join result?}
  B -- yes --> W[wifi_join]
  B -- no --> C{no network?}
  C -- yes --> S[ap_setup QR]
  C -- no --> D{followed game live?}
  D -- yes --> T[game turns, section 2]
  D -- no --> E{favourite flow has a screen?}
  E -- yes --> F[countdown / preview / final]
  E -- no --> G{rotation entry available?}
  G -- yes --> H[idle rotation]
  G -- no --> I[today's games or clock]
  T --> Z[goal override if a followed team scored]
```

## 2. Primary and secondary teams

Each cycle below repeats. Followed teams only take part while their game is live.

| Situation | What is on the panel |
|-----------|----------------------|
| **Off day, nobody live** | Idle rotation: next-game preview, standings, anything in `[[rotation]]`. With no favourite set, today's games cycle instead. |
| **Off day, followed team live** | Every live followed game gets an equal turn of `R`. The idle rotation steps aside. A followed game leaves the cycle when it ends; its final is not held. |
| **Game day, before puck drop** | Favourite's countdown or preview sits in the idle rotation. If a followed team is live, it takes the screen and the countdown disappears until that game ends. |
| **Live, puck in play** | Favourite's game holds the screen alone. Other followed teams appear only when they score: their goal screen cuts in, then the favourite returns. |
| **Live, intermission** | Other live followed games get a full turn of `R` each. The favourite drops in for `R/2` each cycle to keep its score visible. |
| **Final, held** | Same pattern as intermission. The favourite's three stars show first, even over a followed game. Held for `final_hold_minutes`, then back to the off-day rows. |

```mermaid
stateDiagram-v2
  [*] --> OffDay
  OffDay --> FollowedTurns: followed team live
  FollowedTurns --> OffDay: all followed games end
  OffDay --> PreGame: favourite game today
  PreGame --> LivePlay: puck drop
  LivePlay --> Intermission: period ends
  Intermission --> LivePlay: period starts
  LivePlay --> FinalHeld: game ends
  FinalHeld --> OffDay: hold over
```

### Who triggers a goal screen and the horn

Goals are only detected when a followed team's *own* score goes up, in a game that team plays.

| Event | Goal screen | Scorer screen | Horn |
|-------|-------------|---------------|------|
| Favourite scores | yes | yes | plays |
| Followed team scores in its own game | yes, cuts in over whatever followed game is up | yes | silent |
| Followed team scores *on* the favourite | no (it is the opponent there) | no | silent |
| Two followed teams play each other | both count | yes | silent unless one is the favourite |
| Unfollowed team scores | no | no | silent |
| Any goal during a countdown, preview or idle screen | never interrupts those | no | per the rows above |

**Favourite-only:** standings, team leaders, matchup, three stars, countdown and preview, holiday team colours, held finals. Power-play and shots indicators are fetched for followed teams' live games and the game on screen only.

## 3. A game day (favourite)

```mermaid
flowchart LR
  P[Preview] -->|within countdown_hours| C[Countdown]
  C -->|puck drop| L[Live game]
  L -->|game ends| F[Final, held]
  F -->|hold over| I[Idle rotation]
  F -.->|once, if watched live| S[Three stars]
  L <--> N[Intermission]
  L <--> G[Goal flash]
  L --> SO[Shootout grid]
```

## 4. Data flow

```mermaid
flowchart LR
  subgraph In[Inputs]
    A[score/now]
    B[gamecenter landing, right-rail]
    C[standings, schedule, club-stats]
    D[scoreboard.toml]
    E[button, light sensor, AP files]
  end
  subgraph Loop[ScoreboardApp.run, about 2x per second]
    R1[1 refresh] --> R2[2 select_scene] --> R3[3 draw_scene] --> R4[4 swap canvas]
  end
  A --> R1
  B --> R1
  C --> R1
  D --> R1
  E --> R1
  R4 --> P[128x32 LED panel]
  R1 -->|favourite goal| H[Goal horn]
  AD[Admin page :8080] -->|writes| D
```

## 5. Screens

| Screen | Default / opt-in | What it shows |
|--------|------------------|---------------|
| Game | default | Live score between logos; green status while playing; power play, empty net or shots on goal below |
| Goal | default | "GOAL", scoring team's city, score |
| Goal detail | default | Scorer and assists with season totals |
| Shootout | default | Grid of shots: green disc goal, red X miss, dim ring pending; MUST SCORE and SUDDEN DEATH labels |
| Three stars | default | The NHL's three stars, once, at the start of the held final |
| Final | default | Final score, held `final_hold_minutes` |
| Countdown | default | Time to puck drop, inside `countdown_hours` |
| Preview | default | Next game when further away |
| Standings | default | Favourite's conference, favourite plus up to two either side |
| Clock | opt-in | Rotation entry, or fallback with nothing to preview |
| Matchup | opt-in | Season series wins vs the next opponent, then each finished meeting |
| Team leaders | opt-in | Top scorer, top points, two goalies |
| Top West / Top East | opt-in | Top five teams of one conference |
| Scores grid | opt-in | Several of today's games on one frame |
| Holiday screen | opt-in | Christmas tree and countdown, Dec 1-25 |
| Setup QR | default | Join the board's Wi-Fi |
| Join result | default | Outcome of a Wi-Fi join attempt, 15 s |
``