# Design Doc: TUI Space Shooter (Galaga/Asteroids Hybrid)

**Status:** Draft v0.1  
**Author:** Adwaiy  
**Working name:** `starblast` (placeholder)  
**Language:** Go  
**Date:** 2026-05-03

---

## 1. Overview

A terminal-native space shooter combining Galaga-style enemy formations with Asteroids-style drifting rocks. Two players can share a keyboard in local co-op mode. Each player picks a ship design and color before the game starts. Scores persist to disk and are displayed on an interactive leaderboard.

```
╔══════════════════════════════════════════════════════════╗
║  STARBLAST                                    HI: 48200  ║
║  P1: 12400  ❤❤❤     WAVE 04     P2: 9800  ❤❤○          ║
╠══════════════════════════════════════════════════════════╣
║                                                          ║
║         ▽ ▽ ▽ ▽ ▽ ▽ ▽ ▽ ▽ ▽ ▽ ▽                        ║
║           ◈ ◈ ◈ ◈ ◈ ◈ ◈ ◈ ◈ ◈                          ║
║                                                          ║
║    ✦                    *  .        ✦                    ║
║          @@@                  .                          ║
║        @@@@@@@        @@@            ✦                   ║
║          @@@             @@@@@                           ║
║                                                          ║
║          |^|                        /^\                  ║
║         /| |\                      / | \                 ║
║                                                          ║
╚══════════════════════════════════════════════════════════╝
```

This is a learning + fun project. Goals: clean game loop, responsive TUI input, smooth ASCII animation.

---

## 2. Features

### 2.1 Interactive Main Menu

Navigation via arrow keys + enter.

```
╔═══════════════════════════╗
║       S T A R B L A S T  ║
║                           ║
║   ▶  New Game             ║
║      2-Player Co-op       ║
║      Ship Select          ║
║      Leaderboard          ║
║      Quit                 ║
╚═══════════════════════════╝
```

### 2.2 Ship Select Screen

Players pick a hull design (1–5) and a color (6 options). The preview updates live in the terminal.

**Hull designs (5 options):**

```
Design A       Design B       Design C       Design D       Design E
  |^|           /^\           (^)            ^^^            \^/
 /| |\         / | \         /| |\          /| |\           |*|
/  |  \       /  |  \       / | | \        / | | \         / | \
```

**Colors:** Red, Green, Cyan, Yellow, Magenta, White  
Implemented via ANSI 256-color or truecolor escape codes via `lipgloss`.

### 2.3 Game Modes

| Mode | Description |
|------|-------------|
| Single Player | One ship, solo score |
| 2-Player Co-op | Two ships, shared lives pool, single combined score |

No network multiplayer in v1. Both players share one keyboard.

**Controls:**

| Action | Player 1 | Player 2 |
|--------|----------|----------|
| Move left | `←` | `A` |
| Move right | `→` | `D` |
| Fire | `Space` | `F` |
| Pause | `P` | `P` |
| Quit | `Q` | `Q` |

### 2.4 Gameplay

**Enemy types:**

| Type | Behavior | Points |
|------|----------|--------|
| Drone | Holds formation, occasional dive | 100 |
| Commander | Leads a formation group, dive-bombs in arcs | 300 |
| Asteroid (small) | Drifts, wraps around screen edges | 50 |
| Asteroid (large) | Splits into 2 smalls on hit | 150 |
| Boss (every 5 waves) | Full-width sweep + mini-drones | 2000 |

**Waves:** Enemy count and speed scale with wave number. Asteroids appear in parallel starting wave 2.

**Power-ups** (drop on kill, 10% chance):
- `★` Double shot (10s)
- `⚡` Speed boost (8s)
- `🛡` Shield (one hit block)

### 2.5 Score Tracking

- Per-wave score accumulated live in HUD
- On game over: prompt for name (up to 10 chars), save entry
- Scores persisted to `~/.local/share/starblast/scores.json`
- Leaderboard shows top 10, sorted by score descending
- Co-op saves a single combined score entry with `mode=coop`

---

## 3. Architecture

### 3.1 High-Level

```
┌─────────────────────────────────────────────┐
│                  main.go                    │
│          bubbletea Program loop             │
└───────────────┬─────────────────────────────┘
                │
     ┌──────────▼──────────┐
     │      tui/            │   ← screen routing, render dispatch
     │  model.go            │
     │  update.go           │
     │  view.go             │
     └──────────┬──────────┘
                │
    ┌───────────┼───────────┐
    ▼           ▼           ▼
┌────────┐ ┌────────┐ ┌──────────┐
│ menu/  │ │ game/  │ │ scores/  │
│        │ │        │ │          │
│ Model  │ │ State  │ │ Store    │
│ View   │ │ Loop   │ │ Leaderbd │
└────────┘ │ Entities│ └──────────┘
           │ Physics │
           └────────┘
                │
           ┌────▼────┐
           │ assets/ │
           │ ships   │
           │ colors  │
           └─────────┘
```

### 3.2 Game Loop

bubbletea drives the loop via `tea.Tick` messages at 60ms intervals (~16 FPS — enough for smooth TUI animation without flicker).

```
Tick → Update(dt) → advance physics, AI, collisions, animations
Input → Update(key) → move ships, fire bullets
```

All game state lives in a single `game.State` struct. No shared mutable state between the tick and input paths — both funnel through bubbletea's `Update` function, which is single-threaded by design.

### 3.3 Entity Model

Simple struct-based entities — no ECS framework needed at this scale.

```go
type Entity struct {
    Pos      Vec2      // column, row (float32 for sub-cell physics)
    Vel      Vec2
    Glyph    []string  // multi-row ASCII art
    Color    lipgloss.Color
    HP       int
    Kind     EntityKind
}

type Vec2 struct{ X, Y float32 }
```

Entities held in slices: `Players []Entity`, `Enemies []Entity`, `Bullets []Entity`, `Particles []Entity`.

Collision detection: axis-aligned bounding box (AABB) computed from glyph dimensions. At TUI scale (~80×24 cells), brute-force O(n²) over all pairs is fine.

### 3.4 Physics

Positions are float32. Each tick: `pos += vel * dt`. Positions are rounded to nearest integer cell for rendering.

- Player ships: bounded to bottom 3 rows, left/right only
- Enemies: sinusoidal drift in formation, break into dive arc on trigger
- Asteroids: constant velocity, wrap around screen edges
- Bullets: straight vertical travel, removed on boundary exit or hit

### 3.5 Collision

```
for each bullet:
    for each enemy/asteroid:
        if AABB(bullet) overlaps AABB(entity):
            resolve hit (HP--, score+, particle burst)

for each enemy/asteroid:
    for each player:
        if overlap:
            player.HP--
            short invincibility window (flash animation)
```

### 3.6 Screen Router

A top-level `Screen` enum routes to the right render/update path:

```go
type Screen int
const (
    ScreenMenu Screen = iota
    ScreenShipSelect
    ScreenGame
    ScreenPause
    ScreenGameOver
    ScreenLeaderboard
)
```

Transitions: `ScreenMenu → ScreenShipSelect → ScreenGame → ScreenGameOver → ScreenLeaderboard`

---

## 4. Rendering

### 4.1 Layout

Fixed 80×24 terminal cell canvas (standard terminal size). Game warns and exits if terminal is smaller.

```
Row 0:     Header bar (title, scores, wave, lives)
Row 1:     Separator
Rows 2–20: Game field
Row 21:    Separator
Row 22:    Status bar (power-up timers, controls hint)
Row 23:    (reserved)
```

### 4.2 Rendering Pass

Each frame, a 2D string buffer (`[24][80]rune` + color map) is built by writing entities in z-order:

1. Background stars (static seed, twinkle via frame counter mod)
2. Asteroids
3. Enemy formation
4. Player ships
5. Bullets
6. Particles/explosions
7. HUD overlay

Rendered to terminal in a single `strings.Builder` write via `lipgloss` for color, avoiding per-cell writes.

### 4.3 Animations

Explosions: 4-frame ASCII sequence, 60ms per frame:

```
Frame 0:  .
Frame 1: \·/
Frame 2: -*-
Frame 3:  ·
```

Ship damage: 3-frame color flash (normal → bright red → normal).

---

## 5. Score Persistence

```go
type ScoreEntry struct {
    Name      string    `json:"name"`
    Score     int       `json:"score"`
    Wave      int       `json:"wave"`
    Mode      string    `json:"mode"`   // "solo" | "coop"
    ShipDesign int      `json:"ship"`
    Timestamp time.Time `json:"ts"`
}
```

Stored at `~/.local/share/starblast/scores.json` as a JSON array, max 100 entries (oldest trimmed). Write is atomic: write to `.tmp`, then `os.Rename`.

---

## 6. Module Structure

```
starblast/
├── main.go
├── go.mod
├── internal/
│   ├── tui/
│   │   ├── model.go        ← bubbletea Model, screen routing
│   │   ├── update.go       ← bubbletea Update
│   │   └── view.go         ← bubbletea View, render dispatch
│   ├── menu/
│   │   ├── model.go
│   │   └── view.go
│   ├── game/
│   │   ├── state.go        ← game.State struct
│   │   ├── loop.go         ← Tick(), physics, AI
│   │   ├── entities.go     ← Entity, Vec2, EntityKind
│   │   ├── collision.go
│   │   ├── wave.go         ← wave spawner, scaling
│   │   └── powerup.go
│   ├── scores/
│   │   ├── store.go        ← load/save scores.json
│   │   └── leaderboard.go  ← leaderboard model + view
│   └── assets/
│       ├── ships.go        ← 5 hull designs as []string
│       └── colors.go       ← named color palette
└── README.md
```

---

## 7. Key Dependencies

| Package | Purpose |
|---------|---------|
| `github.com/charmbracelet/bubbletea` | TUI event loop + rendering framework |
| `github.com/charmbracelet/lipgloss` | ANSI color, border, layout styling |
| `github.com/charmbracelet/bubbles/textinput` | Name entry on game over |

No other external dependencies. Physics, collision, and AI are all trivial enough to implement directly.

---

## 8. Phased Roadmap

### Phase 1 — Walking skeleton
- Fixed-size canvas renders, 60ms tick loop
- Single player ship moves left/right, fires bullets
- Hardcoded enemy row drifts and gets shot
- No score, no menu

### Phase 2 — Full single-player loop
- Wave system with scaling
- Asteroid spawning + splitting
- Particle explosions
- Lives system
- Score + game over screen

### Phase 3 — Menu + ship select
- Main menu navigation
- Ship design + color picker with live preview
- Leaderboard display

### Phase 4 — 2-player co-op
- Second ship on screen
- Shared lives pool
- Split keyboard controls
- Both player scores tracked

### Phase 5 — Polish
- Power-ups (double shot, speed boost, shield)
- Boss waves every 5 levels
- Animated title screen
- Sound (terminal bell on hit — optional, off by default)

---

## 9. Open Questions

**Q: 60ms tick vs faster?**  
16 FPS is fine for TUI; faster ticks waste CPU and can cause flicker. 60ms is the right call.

**Q: Fixed 80×24 or dynamic terminal size?**  
Fixed for v1. Dynamic sizing complicates the game field layout significantly — add in Phase 5 if desired.

**Q: Co-op shared lives vs independent lives?**  
Shared pool is more interesting — losing a ship hurts both players. Independent lives reduces tension. Go shared.

**Q: Asteroids wrap or bounce?**  
Wrap (Asteroids-style). Bounce makes them pile in corners.

---

## 10. Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-05-03 | Go + bubbletea | Go is primary language; bubbletea is mature and idiomatic |
| 2026-05-03 | Local co-op only (v1) | Network multiplayer is a separate project's scope |
| 2026-05-03 | Struct-based entities, no ECS | ECS is overkill at <200 entities; adds indirection without benefit |
| 2026-05-03 | Fixed 80×24 canvas | Simplifies layout math; dynamic sizing deferred |
| 2026-05-03 | Shared lives in co-op | More interesting co-op dynamic than independent pools |
