# Starblast TUI Space Shooter Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a terminal-native Galaga/Asteroids hybrid TUI game in Go with local 2-player co-op, persistent leaderboards, ship customization, and a polished main menu.

**Architecture:** bubbletea drives a 60ms tick loop; all game state lives in a single `game.State` struct updated through bubbletea's single-threaded `Update`. A top-level `Screen` enum routes rendering and input to the correct subsystem. Entities are plain structs in slices with AABB collision at O(n²) — fine for <200 entities.

**Tech Stack:** Go 1.22+, `github.com/charmbracelet/bubbletea`, `github.com/charmbracelet/lipgloss`, `github.com/charmbracelet/bubbles/textinput`

---

## File Map

```
starblast/
├── main.go                          ← entry point, start bubbletea
├── go.mod
├── go.sum
├── internal/
│   ├── tui/
│   │   ├── model.go                 ← root bubbletea Model + Screen routing
│   │   ├── update.go                ← root Update dispatcher
│   │   └── view.go                  ← root View dispatcher
│   ├── menu/
│   │   ├── model.go                 ← menu state (cursor, items)
│   │   └── view.go                  ← menu render
│   ├── game/
│   │   ├── state.go                 ← game.State, Config, PlayerConfig
│   │   ├── entities.go              ← Vec2, Entity, EntityKind consts
│   │   ├── loop.go                  ← Tick(dt), physics, AI step
│   │   ├── collision.go             ← AABB, resolve functions
│   │   ├── wave.go                  ← WaveSpawner, enemy/asteroid spawning
│   │   └── powerup.go               ← power-up types, timers
│   ├── scores/
│   │   ├── store.go                 ← ScoreEntry, Load/Save
│   │   └── leaderboard.go           ← leaderboard bubbletea model + view
│   └── assets/
│       ├── ships.go                 ← 5 hull designs as [][]string
│       └── colors.go                ← named ANSI color palette
└── README.md
```

---

## Phase 1 — Walking Skeleton

### Task 1: Project scaffold

**Files:**
- Create: `starblast/main.go`
- Create: `starblast/go.mod`

- [ ] **Step 1: Create project directory and go.mod**

```bash
mkdir -p ~/dev/starblast
cd ~/dev/starblast
go mod init github.com/adwaiy/starblast
go get github.com/charmbracelet/bubbletea@latest
go get github.com/charmbracelet/lipgloss@latest
go get github.com/charmbracelet/bubbles@latest
```

Expected: `go.mod` and `go.sum` created.

- [ ] **Step 2: Write minimal main.go that starts bubbletea**

```go
package main

import (
	"fmt"
	"os"

	tea "github.com/charmbracelet/bubbletea"
	"github.com/adwaiy/starblast/internal/tui"
)

func main() {
	p := tea.NewProgram(tui.NewModel(), tea.WithAltScreen())
	if _, err := p.Run(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

- [ ] **Step 3: Create stub tui model so it compiles**

Create `internal/tui/model.go`:

```go
package tui

import tea "github.com/charmbracelet/bubbletea"

type Screen int

const (
	ScreenMenu Screen = iota
	ScreenShipSelect
	ScreenGame
	ScreenPause
	ScreenGameOver
	ScreenLeaderboard
)

type Model struct {
	screen Screen
	width  int
	height int
}

func NewModel() Model {
	return Model{screen: ScreenMenu}
}

func (m Model) Init() tea.Cmd { return nil }
```

Create `internal/tui/update.go`:

```go
package tui

import tea "github.com/charmbracelet/bubbletea"

func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tea.WindowSizeMsg:
		m.width, m.height = msg.Width, msg.Height
	case tea.KeyMsg:
		if msg.String() == "q" || msg.String() == "ctrl+c" {
			return m, tea.Quit
		}
	}
	return m, nil
}
```

Create `internal/tui/view.go`:

```go
package tui

func (m Model) View() string {
	return "STARBLAST — press q to quit\n"
}
```

- [ ] **Step 4: Build and run to verify it compiles and quits cleanly**

```bash
cd ~/dev/starblast
go build ./... && go run . 
```

Expected: terminal shows "STARBLAST — press q to quit", pressing q exits cleanly.

- [ ] **Step 5: Commit**

```bash
git init
git add .
git commit -m "feat: project scaffold, bubbletea stub"
```

---

### Task 2: Assets — ships and colors

**Files:**
- Create: `internal/assets/ships.go`
- Create: `internal/assets/colors.go`

- [ ] **Step 1: Write ships asset file**

Create `internal/assets/ships.go`:

```go
package assets

// Ships holds the 5 hull designs. Each design is a []string (rows, top to bottom).
// All designs are 3 rows tall, max 7 chars wide.
var Ships = [5][]string{
	{ // Design A
		"  |^|  ",
		" /| |\\ ",
		"/  |  \\",
	},
	{ // Design B
		"  /^\\  ",
		" / | \\ ",
		"/  |  \\",
	},
	{ // Design C
		"  (^)  ",
		" /| |\\ ",
		"/ | | \\",
	},
	{ // Design D
		"  ^^^  ",
		" /| |\\ ",
		"/ | | \\",
	},
	{ // Design E
		"  \\^/  ",
		"  |*|  ",
		" / | \\ ",
	},
}
```

- [ ] **Step 2: Write colors asset file**

Create `internal/assets/colors.go`:

```go
package assets

import "github.com/charmbracelet/lipgloss"

type NamedColor struct {
	Name  string
	Color lipgloss.Color
}

var ShipColors = []NamedColor{
	{"Red",     lipgloss.Color("9")},
	{"Green",   lipgloss.Color("10")},
	{"Cyan",    lipgloss.Color("14")},
	{"Yellow",  lipgloss.Color("11")},
	{"Magenta", lipgloss.Color("13")},
	{"White",   lipgloss.Color("15")},
}
```

- [ ] **Step 3: Write tests**

Create `internal/assets/ships_test.go`:

```go
package assets

import "testing"

func TestShipsCount(t *testing.T) {
	if len(Ships) != 5 {
		t.Fatalf("expected 5 ship designs, got %d", len(Ships))
	}
}

func TestShipsHaveThreeRows(t *testing.T) {
	for i, s := range Ships {
		if len(s) != 3 {
			t.Fatalf("ship %d: expected 3 rows, got %d", i, len(s))
		}
	}
}

func TestColorsCount(t *testing.T) {
	if len(ShipColors) != 6 {
		t.Fatalf("expected 6 colors, got %d", len(ShipColors))
	}
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./internal/assets/...
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add internal/assets/
git commit -m "feat: ship hull designs and color palette assets"
```

---

### Task 3: Core entity types

**Files:**
- Create: `internal/game/entities.go`
- Create: `internal/game/entities_test.go`

- [ ] **Step 1: Write failing tests**

Create `internal/game/entities_test.go`:

```go
package game

import "testing"

func TestVec2Add(t *testing.T) {
	a := Vec2{1, 2}
	b := Vec2{3, 4}
	got := a.Add(b)
	if got.X != 4 || got.Y != 6 {
		t.Fatalf("Add: want {4,6}, got {%v,%v}", got.X, got.Y)
	}
}

func TestVec2Scale(t *testing.T) {
	v := Vec2{2, 3}
	got := v.Scale(2)
	if got.X != 4 || got.Y != 6 {
		t.Fatalf("Scale: want {4,6}, got {%v,%v}", got.X, got.Y)
	}
}

func TestEntityBounds(t *testing.T) {
	e := Entity{
		Pos:   Vec2{10, 5},
		Glyph: []string{"abc", "def"},
	}
	minX, minY, maxX, maxY := e.Bounds()
	if minX != 10 || minY != 5 || maxX != 13 || maxY != 7 {
		t.Fatalf("Bounds: want 10,5,13,7 got %v,%v,%v,%v", minX, minY, maxX, maxY)
	}
}
```

- [ ] **Step 2: Run to verify failure**

```bash
go test ./internal/game/... 2>&1 | head -5
```

Expected: compile error (entities.go does not exist).

- [ ] **Step 3: Implement entities.go**

Create `internal/game/entities.go`:

```go
package game

import "github.com/charmbracelet/lipgloss"

type Vec2 struct{ X, Y float32 }

func (v Vec2) Add(o Vec2) Vec2  { return Vec2{v.X + o.X, v.Y + o.Y} }
func (v Vec2) Scale(f float32) Vec2 { return Vec2{v.X * f, v.Y * f} }

type EntityKind int

const (
	KindPlayer EntityKind = iota
	KindDrone
	KindCommander
	KindAsteroidSmall
	KindAsteroidLarge
	KindBoss
	KindBulletPlayer
	KindBulletEnemy
	KindParticle
	KindPowerup
)

type Entity struct {
	Pos        Vec2
	Vel        Vec2
	Glyph      []string
	Color      lipgloss.Color
	HP         int
	Kind       EntityKind
	Active     bool
	InvFrames  int   // invincibility frames remaining
	Timer      int   // generic countdown (particles, power-up duration)
	AnimFrame  int   // current animation frame
	ShipDesign int   // player only
	Points     int   // score value when killed
}

// Bounds returns the AABB as minCol, minRow, maxCol, maxRow (exclusive).
func (e Entity) Bounds() (int, int, int, int) {
	col := int(e.Pos.X + 0.5)
	row := int(e.Pos.Y + 0.5)
	w := 0
	for _, line := range e.Glyph {
		if len(line) > w {
			w = len(line)
		}
	}
	h := len(e.Glyph)
	return col, row, col + w, row + h
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./internal/game/...
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add internal/game/entities.go internal/game/entities_test.go
git commit -m "feat: Vec2, Entity, EntityKind core types"
```

---

### Task 4: Game state struct

**Files:**
- Create: `internal/game/state.go`
- Create: `internal/game/state_test.go`

- [ ] **Step 1: Write failing tests**

Create `internal/game/state_test.go`:

```go
package game

import "testing"

func TestNewSoloState(t *testing.T) {
	s := NewState(Config{Mode: ModeSolo, P1Design: 0, P1Color: 0})
	if len(s.Players) != 1 {
		t.Fatalf("solo: want 1 player, got %d", len(s.Players))
	}
	if s.Players[0].Kind != KindPlayer {
		t.Fatal("player entity has wrong kind")
	}
}

func TestNewCoopState(t *testing.T) {
	s := NewState(Config{Mode: ModeCoop, P1Design: 0, P1Color: 0, P2Design: 1, P2Color: 1})
	if len(s.Players) != 2 {
		t.Fatalf("coop: want 2 players, got %d", len(s.Players))
	}
}

func TestInitialLives(t *testing.T) {
	s := NewState(Config{Mode: ModeSolo})
	if s.Lives != 3 {
		t.Fatalf("want 3 lives, got %d", s.Lives)
	}
}
```

- [ ] **Step 2: Verify failure**

```bash
go test ./internal/game/... 2>&1 | head -5
```

Expected: compile error (state.go does not exist).

- [ ] **Step 3: Implement state.go**

Create `internal/game/state.go`:

```go
package game

import (
	"github.com/adwaiy/starblast/internal/assets"
	"github.com/charmbracelet/lipgloss"
)

type Mode int

const (
	ModeSolo Mode = iota
	ModeCoop
)

const (
	CanvasW = 80
	CanvasH = 24
	InitLives = 3
)

type Config struct {
	Mode     Mode
	P1Design int
	P1Color  int
	P2Design int
	P2Color  int
}

type PowerupStatus struct {
	DoubleShot  int // frames remaining
	SpeedBoost  int
	ShieldActive bool
}

type State struct {
	Config    Config
	Players   []Entity
	Enemies   []Entity
	Bullets   []Entity
	Particles []Entity
	Powerups  []Entity

	Score     int
	Wave      int
	Lives     int    // shared pool
	GameOver  bool
	Paused    bool
	TickCount int

	P1Powerup PowerupStatus
	P2Powerup PowerupStatus
}

func NewState(cfg Config) State {
	s := State{
		Config: cfg,
		Wave:   1,
		Lives:  InitLives,
	}

	p1 := makePlayer(cfg.P1Design, cfg.P1Color, CanvasW/4, CanvasH-4)
	s.Players = append(s.Players, p1)

	if cfg.Mode == ModeCoop {
		p2 := makePlayer(cfg.P2Design, cfg.P2Color, 3*CanvasW/4, CanvasH-4)
		s.Players = append(s.Players, p2)
	}

	return s
}

func makePlayer(design, colorIdx, col, row int) Entity {
	color := assets.ShipColors[colorIdx%len(assets.ShipColors)].Color
	if design < 0 || design >= len(assets.Ships) {
		design = 0
	}
	return Entity{
		Pos:        Vec2{float32(col), float32(row)},
		Glyph:      assets.Ships[design],
		Color:      lipgloss.Color(color),
		HP:         1,
		Kind:       KindPlayer,
		Active:     true,
		ShipDesign: design,
	}
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./internal/game/...
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add internal/game/state.go internal/game/state_test.go
git commit -m "feat: game.State struct with solo/coop initialisation"
```

---

### Task 5: Canvas renderer (80×24 buffer)

**Files:**
- Create: `internal/tui/canvas.go`
- Create: `internal/tui/canvas_test.go`

- [ ] **Step 1: Write failing tests**

Create `internal/tui/canvas_test.go`:

```go
package tui

import "testing"

func TestCanvasDimensions(t *testing.T) {
	c := newCanvas()
	if len(c.cells) != canvasH {
		t.Fatalf("rows: want %d, got %d", canvasH, len(c.cells))
	}
	if len(c.cells[0]) != canvasW {
		t.Fatalf("cols: want %d, got %d", canvasW, len(c.cells[0]))
	}
}

func TestCanvasSet(t *testing.T) {
	c := newCanvas()
	c.set(5, 3, '@', "9")
	if c.cells[3][5].ch != '@' {
		t.Fatalf("want '@', got '%c'", c.cells[3][5].ch)
	}
	if c.cells[3][5].color != "9" {
		t.Fatalf("want color '9', got '%s'", c.cells[3][5].color)
	}
}

func TestCanvasClear(t *testing.T) {
	c := newCanvas()
	c.set(0, 0, 'X', "9")
	c.clear()
	if c.cells[0][0].ch != ' ' {
		t.Fatalf("after clear, want ' ', got '%c'", c.cells[0][0].ch)
	}
}
```

- [ ] **Step 2: Verify failure**

```bash
go test ./internal/tui/... 2>&1 | head -5
```

Expected: compile error.

- [ ] **Step 3: Implement canvas**

Create `internal/tui/canvas.go`:

```go
package tui

import (
	"strings"

	"github.com/charmbracelet/lipgloss"
)

const (
	canvasW = 80
	canvasH = 24
)

type cell struct {
	ch    rune
	color string // lipgloss color string; "" = default
}

type canvas struct {
	cells [canvasH][canvasW]cell
}

func newCanvas() *canvas {
	c := &canvas{}
	c.clear()
	return c
}

func (c *canvas) clear() {
	for r := range c.cells {
		for col := range c.cells[r] {
			c.cells[r][col] = cell{ch: ' '}
		}
	}
}

// set writes a rune at (col, row) with the given lipgloss color string.
func (c *canvas) set(col, row int, ch rune, color string) {
	if row < 0 || row >= canvasH || col < 0 || col >= canvasW {
		return
	}
	c.cells[row][col] = cell{ch: ch, color: color}
}

// writeGlyph writes multi-row ASCII art at (col, row).
func (c *canvas) writeGlyph(col, row int, glyph []string, color string) {
	for dr, line := range glyph {
		for dc, ch := range line {
			c.set(col+dc, row+dr, ch, color)
		}
	}
}

// render builds the full terminal string for one frame.
func (c *canvas) render() string {
	var sb strings.Builder
	for r := 0; r < canvasH; r++ {
		for col := 0; col < canvasW; col++ {
			cel := c.cells[r][col]
			s := string(cel.ch)
			if cel.color != "" {
				s = lipgloss.NewStyle().Foreground(lipgloss.Color(cel.color)).Render(s)
			}
			sb.WriteString(s)
		}
		if r < canvasH-1 {
			sb.WriteByte('\n')
		}
	}
	return sb.String()
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./internal/tui/...
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add internal/tui/canvas.go internal/tui/canvas_test.go
git commit -m "feat: 80x24 cell canvas with color support"
```

---

### Task 6: Game field rendering (entities on canvas)

**Files:**
- Create: `internal/tui/render.go`
- Modify: `internal/tui/view.go`

- [ ] **Step 1: Write failing test for renderEntities**

Add to `internal/tui/canvas_test.go`:

```go
func TestWriteGlyph(t *testing.T) {
	c := newCanvas()
	c.writeGlyph(2, 1, []string{"AB", "CD"}, "9")
	if c.cells[1][2].ch != 'A' {
		t.Fatalf("want 'A' at (2,1), got '%c'", c.cells[1][2].ch)
	}
	if c.cells[2][3].ch != 'D' {
		t.Fatalf("want 'D' at (3,2), got '%c'", c.cells[2][3].ch)
	}
}
```

- [ ] **Step 2: Run test (should already pass from Task 5 canvas)**

```bash
go test ./internal/tui/... -run TestWriteGlyph
```

Expected: PASS (writeGlyph was implemented in Task 5).

- [ ] **Step 3: Create render.go — draws game state onto canvas**

Create `internal/tui/render.go`:

```go
package tui

import (
	"fmt"
	"strings"

	"github.com/adwaiy/starblast/internal/game"
	"github.com/charmbracelet/lipgloss"
)

var starPositions = generateStars(42)

func generateStars(seed int) [][2]int {
	stars := make([][2]int, 20)
	x := seed
	for i := range stars {
		x = (x*1664525 + 1013904223) & 0x7fffffff
		stars[i] = [2]int{x % canvasW, 2 + (x/canvasW)%(canvasH-4)}
	}
	return stars
}

func renderGame(s *game.State, tick int) string {
	c := newCanvas()

	// 1. Background stars (twinkle every 30 ticks)
	for _, pos := range starPositions {
		ch := '.'
		if (tick/30+pos[0])%3 == 0 {
			ch = '*'
		}
		c.set(pos[0], pos[1], ch, "")
	}

	// 2. Asteroids
	for _, e := range s.Enemies {
		if !e.Active {
			continue
		}
		if e.Kind == game.KindAsteroidSmall || e.Kind == game.KindAsteroidLarge {
			c.writeGlyph(int(e.Pos.X), int(e.Pos.Y), e.Glyph, string(e.Color))
		}
	}

	// 3. Enemies
	for _, e := range s.Enemies {
		if !e.Active {
			continue
		}
		if e.Kind == game.KindDrone || e.Kind == game.KindCommander || e.Kind == game.KindBoss {
			c.writeGlyph(int(e.Pos.X), int(e.Pos.Y), e.Glyph, string(e.Color))
		}
	}

	// 4. Power-ups
	for _, pu := range s.Powerups {
		if pu.Active {
			c.writeGlyph(int(pu.Pos.X), int(pu.Pos.Y), pu.Glyph, string(pu.Color))
		}
	}

	// 5. Players
	for i, p := range s.Players {
		if !p.Active {
			continue
		}
		color := string(p.Color)
		if p.InvFrames > 0 && (p.InvFrames/3)%2 == 0 {
			color = "9" // flash red
		}
		_ = i
		c.writeGlyph(int(p.Pos.X), int(p.Pos.Y), p.Glyph, color)
	}

	// 6. Bullets
	for _, b := range s.Bullets {
		if !b.Active {
			continue
		}
		color := "15"
		if b.Kind == game.KindBulletEnemy {
			color = "9"
		}
		c.set(int(b.Pos.X), int(b.Pos.Y), '|', color)
	}

	// 7. Particles
	frames := []rune{'.', '·', '*', '·'}
	for _, p := range s.Particles {
		if !p.Active {
			continue
		}
		f := p.AnimFrame % len(frames)
		c.set(int(p.Pos.X), int(p.Pos.Y), frames[f], "11")
	}

	field := c.render()
	return renderHUD(s) + field
}

func renderHUD(s *game.State) string {
	hi := s.Score
	mode := "SOLO"
	if s.Config.Mode == game.ModeCoop {
		mode = "CO-OP"
	}

	lives := strings.Repeat("❤", s.Lives) + strings.Repeat("○", max(0, 3-s.Lives))
	header := lipgloss.NewStyle().Bold(true).Render(
		fmt.Sprintf(" STARBLAST [%s]   SCORE: %6d   HI: %6d   WAVE: %02d   %s ",
			mode, s.Score, hi, s.Wave, lives),
	)
	sep := strings.Repeat("═", canvasW)
	return header + "\n" + sep + "\n"
}

func max(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

- [ ] **Step 4: Wire renderGame into view.go**

Edit `internal/tui/view.go`:

```go
package tui

func (m Model) View() string {
	if m.gameState != nil {
		return renderGame(m.gameState, m.gameState.TickCount)
	}
	return "STARBLAST — loading...\n"
}
```

- [ ] **Step 5: Add gameState field to tui.Model**

Edit `internal/tui/model.go`, add field to Model struct:

```go
import "github.com/adwaiy/starblast/internal/game"

type Model struct {
	screen    Screen
	width     int
	height    int
	gameState *game.State
}
```

- [ ] **Step 6: Build to verify no compile errors**

```bash
go build ./...
```

Expected: compiles cleanly.

- [ ] **Step 7: Commit**

```bash
git add internal/tui/render.go internal/tui/view.go internal/tui/model.go
git commit -m "feat: game field renderer with HUD, entities, particles"
```

---

### Task 7: Tick loop + player movement + bullets

**Files:**
- Create: `internal/game/loop.go`
- Create: `internal/game/loop_test.go`
- Modify: `internal/tui/update.go`
- Modify: `internal/tui/model.go`

- [ ] **Step 1: Write failing tests for tick loop**

Create `internal/game/loop_test.go`:

```go
package game

import "testing"

func TestPlayerMovesRight(t *testing.T) {
	s := NewState(Config{Mode: ModeSolo})
	startX := s.Players[0].Pos.X
	Tick(&s, map[Input]bool{P1Right: true}, 1.0)
	if s.Players[0].Pos.X <= startX {
		t.Fatal("player should have moved right")
	}
}

func TestPlayerMovesLeft(t *testing.T) {
	s := NewState(Config{Mode: ModeSolo})
	s.Players[0].Pos.X = 20
	startX := s.Players[0].Pos.X
	Tick(&s, map[Input]bool{P1Left: true}, 1.0)
	if s.Players[0].Pos.X >= startX {
		t.Fatal("player should have moved left")
	}
}

func TestPlayerBulletFired(t *testing.T) {
	s := NewState(Config{Mode: ModeSolo})
	Tick(&s, map[Input]bool{P1Fire: true}, 1.0)
	active := 0
	for _, b := range s.Bullets {
		if b.Active && b.Kind == KindBulletPlayer {
			active++
		}
	}
	if active == 0 {
		t.Fatal("expected at least one player bullet after firing")
	}
}

func TestTickCountIncreases(t *testing.T) {
	s := NewState(Config{Mode: ModeSolo})
	Tick(&s, nil, 1.0)
	if s.TickCount != 1 {
		t.Fatalf("tick count: want 1, got %d", s.TickCount)
	}
}
```

- [ ] **Step 2: Verify failure**

```bash
go test ./internal/game/... 2>&1 | head -5
```

Expected: compile error (loop.go does not exist).

- [ ] **Step 3: Implement loop.go**

Create `internal/game/loop.go`:

```go
package game

const (
	playerSpeed  float32 = 0.3  // cells per tick at 60ms = ~5 cells/s
	bulletSpeed  float32 = 0.6
	fireInterval         = 6    // minimum ticks between shots
)

type Input int

const (
	P1Left Input = iota
	P1Right
	P1Fire
	P2Left
	P2Right
	P2Fire
)

// Tick advances game state by one step. inputs is the set of currently held keys.
// dt is normalised (1.0 = normal 60ms tick).
func Tick(s *State, inputs map[Input]bool, dt float32) {
	if s.Paused || s.GameOver {
		return
	}
	s.TickCount++

	tickPlayers(s, inputs, dt)
	tickBullets(s, dt)
	tickEnemies(s, dt)
	tickParticles(s)
	tickPowerups(s, dt)
}

func tickPlayers(s *State, inputs map[Input]bool, dt float32) {
	leftInputs  := []Input{P1Left, P2Left}
	rightInputs := []Input{P1Right, P2Right}
	fireInputs  := []Input{P1Fire, P2Fire}

	for i := range s.Players {
		p := &s.Players[i]
		if !p.Active {
			continue
		}

		speed := playerSpeed
		if (i == 0 && s.P1Powerup.SpeedBoost > 0) ||
			(i == 1 && s.P2Powerup.SpeedBoost > 0) {
			speed *= 1.6
		}

		if inputs[leftInputs[i]] && p.Pos.X > 0 {
			p.Pos.X -= speed * dt * 60
		}
		if inputs[rightInputs[i]] {
			maxX := float32(CanvasW - glyphWidth(p.Glyph))
			if p.Pos.X < maxX {
				p.Pos.X += speed * dt * 60
			}
		}

		// Clamp to bottom band
		if p.Pos.Y < float32(CanvasH-4) {
			p.Pos.Y = float32(CanvasH - 4)
		}

		if p.InvFrames > 0 {
			p.InvFrames--
		}

		if inputs[fireInputs[i]] && s.TickCount%fireInterval == 0 {
			cx := int(p.Pos.X) + glyphWidth(p.Glyph)/2
			b := Entity{
				Pos:    Vec2{float32(cx), p.Pos.Y - 1},
				Vel:    Vec2{0, -bulletSpeed},
				Glyph:  []string{"|"},
				Kind:   KindBulletPlayer,
				Active: true,
				HP:     1,
			}
			s.Bullets = append(s.Bullets, b)

			double := (i == 0 && s.P1Powerup.DoubleShot > 0) ||
				(i == 1 && s.P2Powerup.DoubleShot > 0)
			if double {
				b2 := b
				b2.Pos.X += 2
				s.Bullets = append(s.Bullets, b2)
			}
		}
	}
}

func tickBullets(s *State, dt float32) {
	for i := range s.Bullets {
		b := &s.Bullets[i]
		if !b.Active {
			continue
		}
		b.Pos = b.Pos.Add(b.Vel.Scale(dt * 60))
		if b.Pos.Y < 2 || b.Pos.Y >= float32(CanvasH) {
			b.Active = false
		}
	}
}

func tickEnemies(s *State, dt float32) {
	for i := range s.Enemies {
		e := &s.Enemies[i]
		if !e.Active {
			continue
		}
		e.Pos = e.Pos.Add(e.Vel.Scale(dt * 60))

		// Asteroid wrap
		if e.Kind == KindAsteroidSmall || e.Kind == KindAsteroidLarge {
			w := float32(glyphWidth(e.Glyph))
			if e.Pos.X < -w {
				e.Pos.X = float32(CanvasW)
			}
			if e.Pos.X > float32(CanvasW) {
				e.Pos.X = -w
			}
			if e.Pos.Y < 2 {
				e.Pos.Y = float32(CanvasH - 2)
			}
			if e.Pos.Y > float32(CanvasH) {
				e.Pos.Y = 2
			}
		}
	}
}

func tickParticles(s *State) {
	for i := range s.Particles {
		p := &s.Particles[i]
		if !p.Active {
			continue
		}
		p.Timer--
		p.AnimFrame++
		if p.Timer <= 0 {
			p.Active = false
		}
	}
}

func tickPowerups(s *State, dt float32) {
	for i := range s.Powerups {
		pu := &s.Powerups[i]
		if !pu.Active {
			continue
		}
		pu.Pos = pu.Pos.Add(pu.Vel.Scale(dt * 60))
		if pu.Pos.Y > float32(CanvasH) {
			pu.Active = false
		}
	}

	if s.P1Powerup.DoubleShot > 0 {
		s.P1Powerup.DoubleShot--
	}
	if s.P1Powerup.SpeedBoost > 0 {
		s.P1Powerup.SpeedBoost--
	}
	if s.P2Powerup.DoubleShot > 0 {
		s.P2Powerup.DoubleShot--
	}
	if s.P2Powerup.SpeedBoost > 0 {
		s.P2Powerup.SpeedBoost--
	}
}

func glyphWidth(g []string) int {
	w := 0
	for _, line := range g {
		if len(line) > w {
			w = len(line)
		}
	}
	return w
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./internal/game/...
```

Expected: PASS

- [ ] **Step 5: Wire tick into tui/update.go with tea.Tick**

Edit `internal/tui/update.go`:

```go
package tui

import (
	"time"

	tea "github.com/charmbracelet/bubbletea"
	"github.com/adwaiy/starblast/internal/game"
)

type tickMsg struct{}

func tickCmd() tea.Cmd {
	return tea.Tick(60*time.Millisecond, func(time.Time) tea.Msg { return tickMsg{} })
}

func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tea.WindowSizeMsg:
		m.width, m.height = msg.Width, msg.Height

	case tea.KeyMsg:
		key := msg.String()
		if key == "ctrl+c" {
			return m, tea.Quit
		}
		if key == "q" && m.screen != ScreenGame {
			return m, tea.Quit
		}
		if m.screen == ScreenGame {
			m.handleGameKey(key)
		}

	case tickMsg:
		if m.screen == ScreenGame && m.gameState != nil {
			game.Tick(m.gameState, m.heldKeys, 1.0)
		}
		return m, tickCmd()
	}
	return m, nil
}

func (m *Model) handleGameKey(key string) {
	switch key {
	case "left":
		m.heldKeys[game.P1Left] = true
	case "right":
		m.heldKeys[game.P1Right] = true
	case " ":
		m.heldKeys[game.P1Fire] = true
	case "a":
		m.heldKeys[game.P2Left] = true
	case "d":
		m.heldKeys[game.P2Right] = true
	case "f":
		m.heldKeys[game.P2Fire] = true
	}
}
```

- [ ] **Step 6: Add heldKeys field and key-release handling to Model**

Edit `internal/tui/model.go`:

```go
package tui

import (
	tea "github.com/charmbracelet/bubbletea"
	"github.com/adwaiy/starblast/internal/game"
)

type Screen int

const (
	ScreenMenu Screen = iota
	ScreenShipSelect
	ScreenGame
	ScreenPause
	ScreenGameOver
	ScreenLeaderboard
)

type Model struct {
	screen    Screen
	width     int
	height    int
	gameState *game.State
	heldKeys  map[game.Input]bool
}

func NewModel() Model {
	cfg := game.Config{Mode: game.ModeSolo}
	gs := game.NewState(cfg)
	return Model{
		screen:    ScreenGame, // temporary: jump straight to game
		gameState: &gs,
		heldKeys:  make(map[game.Input]bool),
	}
}

func (m Model) Init() tea.Cmd { return tickCmd() }
```

**Note:** We hard-code `ScreenGame` for now. Menu is wired in Phase 3.

Also add key-release tracking in `update.go` — bubbletea sends separate `KeyMsg` for up/down in some versions, but the cleanest approach is to clear fire key every tick. Add this to the tickMsg case after calling Tick:

```go
case tickMsg:
	if m.screen == ScreenGame && m.gameState != nil {
		game.Tick(m.gameState, m.heldKeys, 1.0)
		// Fire is a pulse, not a hold
		m.heldKeys[game.P1Fire] = false
		m.heldKeys[game.P2Fire] = false
	}
	return m, tickCmd()
```

- [ ] **Step 7: Run and verify ship moves and fires**

```bash
go run ~/dev/starblast/.
```

Expected: terminal renders HUD + empty field with player ship. Arrow keys move ship. Space fires bullets that travel upward.

- [ ] **Step 8: Commit**

```bash
git add internal/game/loop.go internal/game/loop_test.go internal/tui/update.go internal/tui/model.go
git commit -m "feat: 60ms tick loop, player movement and firing"
```

---

### Task 8: Hardcoded enemy row + collision

**Files:**
- Create: `internal/game/collision.go`
- Create: `internal/game/collision_test.go`
- Modify: `internal/game/state.go` (add enemy init)
- Modify: `internal/game/loop.go` (enemy sinusoidal drift)

- [ ] **Step 1: Write failing collision tests**

Create `internal/game/collision_test.go`:

```go
package game

import "testing"

func TestAABBOverlap(t *testing.T) {
	a := Entity{Pos: Vec2{5, 5}, Glyph: []string{"AB"}}   // 5..7, 5..6
	b := Entity{Pos: Vec2{6, 5}, Glyph: []string{"X"}}    // 6..7, 5..6
	if !overlaps(a, b) {
		t.Fatal("expected overlap")
	}
}

func TestAABBNoOverlap(t *testing.T) {
	a := Entity{Pos: Vec2{5, 5}, Glyph: []string{"AB"}}
	b := Entity{Pos: Vec2{10, 5}, Glyph: []string{"X"}}
	if overlaps(a, b) {
		t.Fatal("expected no overlap")
	}
}
```

- [ ] **Step 2: Verify failure**

```bash
go test ./internal/game/... -run TestAABB 2>&1 | head -5
```

Expected: compile error.

- [ ] **Step 3: Implement collision.go**

Create `internal/game/collision.go`:

```go
package game

import "math/rand"

func overlaps(a, b Entity) bool {
	ax1, ay1, ax2, ay2 := a.Bounds()
	bx1, by1, bx2, by2 := b.Bounds()
	return ax1 < bx2 && ax2 > bx1 && ay1 < by2 && ay2 > by1
}

// ResolveCollisions checks bullet-enemy, bullet-player, and enemy-player hits.
func ResolveCollisions(s *State) {
	// Bullet vs enemy/asteroid
	for bi := range s.Bullets {
		b := &s.Bullets[bi]
		if !b.Active || b.Kind != KindBulletPlayer {
			continue
		}
		for ei := range s.Enemies {
			e := &s.Enemies[ei]
			if !e.Active {
				continue
			}
			if overlaps(*b, *e) {
				b.Active = false
				e.HP--
				if e.HP <= 0 {
					s.Score += e.Points
					spawnParticles(s, e.Pos)
					maybeSplitAsteroid(s, e)
					maybeDropPowerup(s, e.Pos)
					e.Active = false
				}
			}
		}
	}

	// Enemy/asteroid vs player
	for ei := range s.Enemies {
		e := &s.Enemies[ei]
		if !e.Active {
			continue
		}
		for pi := range s.Players {
			p := &s.Players[pi]
			if !p.Active || p.InvFrames > 0 {
				continue
			}
			shielded := (pi == 0 && s.P1Powerup.ShieldActive) ||
				(pi == 1 && s.P2Powerup.ShieldActive)
			if overlaps(*e, *p) {
				if shielded {
					if pi == 0 {
						s.P1Powerup.ShieldActive = false
					} else {
						s.P2Powerup.ShieldActive = false
					}
				} else {
					s.Lives--
					p.InvFrames = 90 // 1.5s grace
					if s.Lives <= 0 {
						s.GameOver = true
					}
				}
			}
		}
	}
}

func spawnParticles(s *State, pos Vec2) {
	for i := 0; i < 4; i++ {
		s.Particles = append(s.Particles, Entity{
			Pos:    Vec2{pos.X + float32(i-1), pos.Y},
			Kind:   KindParticle,
			Active: true,
			Timer:  8,
		})
	}
}

func maybeSplitAsteroid(s *State, e *Entity) {
	if e.Kind != KindAsteroidLarge {
		return
	}
	for i := 0; i < 2; i++ {
		small := Entity{
			Pos:    Vec2{e.Pos.X + float32(i*2), e.Pos.Y},
			Vel:    Vec2{(rand.Float32() - 0.5) * 0.05, rand.Float32() * 0.03},
			Glyph:  []string{"@@@", "@@@"},
			Color:  e.Color,
			HP:     1,
			Kind:   KindAsteroidSmall,
			Active: true,
			Points: 50,
		}
		s.Enemies = append(s.Enemies, small)
	}
}

func maybeDropPowerup(s *State, pos Vec2) {
	if rand.Intn(10) != 0 { // 10% chance
		return
	}
	kinds := []struct {
		glyph string
		color string
	}{
		{"★", "11"},
		{"⚡", "14"},
		{"🛡", "10"},
	}
	k := kinds[rand.Intn(len(kinds))]
	s.Powerups = append(s.Powerups, Entity{
		Pos:    pos,
		Vel:    Vec2{0, 0.02},
		Glyph:  []string{k.glyph},
		Color:  lipglossColor(k.color),
		Kind:   KindPowerup,
		Active: true,
		Timer:  rand.Intn(3), // encode type
	})
}
```

Add helper to `internal/game/state.go`:

```go
import "github.com/charmbracelet/lipgloss"

func lipglossColor(s string) lipgloss.Color { return lipgloss.Color(s) }
```

- [ ] **Step 4: Spawn hardcoded enemy row in NewState**

Add to the bottom of `NewState` in `internal/game/state.go`:

```go
s.Enemies = spawnEnemyRow(1)
return s
```

Add `spawnEnemyRow` function to `internal/game/state.go`:

```go
func spawnEnemyRow(wave int) []Entity {
	enemies := make([]Entity, 0, 10)
	for i := 0; i < 10; i++ {
		e := Entity{
			Pos:    Vec2{float32(4 + i*7), 3},
			Vel:    Vec2{0.02, 0},
			Glyph:  []string{"▽"},
			Color:  lipgloss.Color("13"),
			HP:     1,
			Kind:   KindDrone,
			Active: true,
			Points: 100,
		}
		enemies = append(enemies, e)
	}
	return enemies
}
```

- [ ] **Step 5: Add collision call to Tick in loop.go**

In `Tick` in `internal/game/loop.go`, add at the end:

```go
ResolveCollisions(s)
ResolvePlayerPowerups(s)
```

Add `ResolvePlayerPowerups` to `collision.go`:

```go
func ResolvePlayerPowerups(s *State) {
	for pui := range s.Powerups {
		pu := &s.Powerups[pui]
		if !pu.Active {
			continue
		}
		for pi := range s.Players {
			p := &s.Players[pi]
			if !p.Active {
				continue
			}
			if overlaps(*pu, *p) {
				pu.Active = false
				applyPowerup(s, pi, pu.Timer)
			}
		}
	}
}

func applyPowerup(s *State, playerIdx, kind int) {
	const (
		puDoubleShot = 0
		puSpeedBoost = 1
		puShield     = 2
	)
	target := &s.P1Powerup
	if playerIdx == 1 {
		target = &s.P2Powerup
	}
	switch kind % 3 {
	case puDoubleShot:
		target.DoubleShot = 10 * 16 // 10s at 60ms/tick ≈ 167 ticks; use 160
	case puSpeedBoost:
		target.SpeedBoost = 8 * 16
	case puShield:
		target.ShieldActive = true
	}
}
```

- [ ] **Step 6: Run all tests**

```bash
go test ./internal/game/...
```

Expected: PASS

- [ ] **Step 7: Run game and verify enemies can be shot**

```bash
go run ~/dev/starblast/.
```

Expected: row of `▽` enemies drift. Shooting one removes it and spawns particles.

- [ ] **Step 8: Commit**

```bash
git add internal/game/collision.go internal/game/collision_test.go internal/game/state.go internal/game/loop.go
git commit -m "feat: AABB collision, enemy shooting, power-up drops, particle bursts"
```

---

## Phase 2 — Full Single-Player Loop

### Task 9: Wave spawner with scaling enemies and drones

**Files:**
- Create: `internal/game/wave.go`
- Create: `internal/game/wave_test.go`
- Modify: `internal/game/loop.go` (trigger next wave when all enemies dead)

- [ ] **Step 1: Write failing tests**

Create `internal/game/wave_test.go`:

```go
package game

import "testing"

func TestWave1HasEnemies(t *testing.T) {
	enemies := SpawnWave(1)
	if len(enemies) == 0 {
		t.Fatal("wave 1 should spawn enemies")
	}
}

func TestWave3HasMoreEnemies(t *testing.T) {
	w1 := SpawnWave(1)
	w3 := SpawnWave(3)
	if len(w3) <= len(w1) {
		t.Fatalf("wave 3 (%d) should have more enemies than wave 1 (%d)", len(w3), len(w1))
	}
}

func TestWave2HasAsteroids(t *testing.T) {
	enemies := SpawnWave(2)
	hasAsteroid := false
	for _, e := range enemies {
		if e.Kind == KindAsteroidLarge || e.Kind == KindAsteroidSmall {
			hasAsteroid = true
			break
		}
	}
	if !hasAsteroid {
		t.Fatal("wave 2+ should include asteroids")
	}
}
```

- [ ] **Step 2: Verify failure**

```bash
go test ./internal/game/... -run TestWave 2>&1 | head -5
```

Expected: compile error.

- [ ] **Step 3: Implement wave.go**

Create `internal/game/wave.go`:

```go
package game

import (
	"math/rand"

	"github.com/charmbracelet/lipgloss"
)

// SpawnWave returns all enemies for the given wave number.
func SpawnWave(wave int) []Entity {
	enemies := make([]Entity, 0)
	enemies = append(enemies, spawnDroneFormation(wave)...)
	if wave >= 2 {
		enemies = append(enemies, spawnAsteroids(wave)...)
	}
	if wave%5 == 0 {
		enemies = append(enemies, spawnBoss(wave))
	}
	return enemies
}

func spawnDroneFormation(wave int) []Entity {
	cols := 8 + wave
	if cols > 14 {
		cols = 14
	}
	rows := 1 + wave/3
	if rows > 4 {
		rows = 4
	}
	speed := float32(0.02) + float32(wave)*0.005

	enemies := make([]Entity, 0, cols*rows)
	for r := 0; r < rows; r++ {
		for c := 0; c < cols; c++ {
			kind := KindDrone
			points := 100
			glyph := []string{"▽"}
			color := lipgloss.Color("13")
			if r == 0 && c == cols/2 {
				kind = KindCommander
				points = 300
				glyph = []string{"◈"}
				color = lipgloss.Color("11")
			}
			enemies = append(enemies, Entity{
				Pos:    Vec2{float32(3 + c*6), float32(3 + r*2)},
				Vel:    Vec2{speed, 0},
				Glyph:  glyph,
				Color:  color,
				HP:     1 + r,
				Kind:   kind,
				Active: true,
				Points: points,
			})
		}
	}
	return enemies
}

func spawnAsteroids(wave int) []Entity {
	count := 2 + wave/2
	if count > 8 {
		count = 8
	}
	asteroids := make([]Entity, 0, count)
	for i := 0; i < count; i++ {
		vx := (rand.Float32() - 0.5) * 0.04
		vy := rand.Float32() * 0.03
		asteroids = append(asteroids, Entity{
			Pos:    Vec2{rand.Float32() * float32(CanvasW), 2 + rand.Float32()*8},
			Vel:    Vec2{vx, vy},
			Glyph:  []string{"@@@@@", "@@@@@@@", "@@@@@"},
			Color:  lipgloss.Color("8"),
			HP:     1,
			Kind:   KindAsteroidLarge,
			Active: true,
			Points: 150,
		})
	}
	return asteroids
}

func spawnBoss(wave int) Entity {
	return Entity{
		Pos:    Vec2{float32(CanvasW/2 - 5), 2},
		Vel:    Vec2{0.05, 0},
		Glyph:  []string{"[==========]", "|  BOSS    |", "[==========]"},
		Color:  lipgloss.Color("9"),
		HP:     10 + wave,
		Kind:   KindBoss,
		Active: true,
		Points: 2000,
	}
}
```

- [ ] **Step 4: Add wave-clear detection to loop.go**

In `Tick` in `internal/game/loop.go`, add after `ResolveCollisions`:

```go
checkWaveClear(s)
```

Add `checkWaveClear` to `loop.go`:

```go
func checkWaveClear(s *State) {
	for _, e := range s.Enemies {
		if e.Active {
			return
		}
	}
	// All enemies dead — advance wave
	s.Wave++
	s.Enemies = SpawnWave(s.Wave)
}
```

- [ ] **Step 5: Remove hardcoded enemy row from NewState, use SpawnWave**

In `internal/game/state.go`, replace `s.Enemies = spawnEnemyRow(1)` with:

```go
s.Enemies = SpawnWave(1)
```

Delete the `spawnEnemyRow` function.

- [ ] **Step 6: Run all tests**

```bash
go test ./internal/game/...
```

Expected: PASS

- [ ] **Step 7: Commit**

```bash
git add internal/game/wave.go internal/game/wave_test.go internal/game/loop.go internal/game/state.go
git commit -m "feat: wave spawner with drones, commander, asteroids, boss every 5 waves"
```

---

### Task 10: Game over screen and name entry

**Files:**
- Create: `internal/tui/gameover.go`
- Modify: `internal/tui/model.go` (add textinput, gameover fields)
- Modify: `internal/tui/update.go` (handle gameover screen)
- Modify: `internal/tui/view.go` (render gameover)

- [ ] **Step 1: Add gameover state to tui.Model**

Edit `internal/tui/model.go`, add fields:

```go
import "github.com/charmbracelet/bubbles/textinput"

type Model struct {
	screen      Screen
	width       int
	height      int
	gameState   *game.State
	heldKeys    map[game.Input]bool
	nameInput   textinput.Model
	pendingScore int
}
```

In `NewModel`, initialise textinput:

```go
ti := textinput.New()
ti.Placeholder = "Enter name"
ti.CharLimit = 10
ti.Width = 12
```

And add `nameInput: ti` to the returned Model.

- [ ] **Step 2: Create gameover.go**

Create `internal/tui/gameover.go`:

```go
package tui

import (
	"fmt"
	"strings"

	"github.com/charmbracelet/lipgloss"
)

func viewGameOver(m Model) string {
	boxStyle := lipgloss.NewStyle().
		Border(lipgloss.DoubleBorder()).
		Padding(1, 4).
		BorderForeground(lipgloss.Color("9"))

	content := fmt.Sprintf(
		"GAME OVER\n\nScore: %d   Wave: %d\n\nEnter your name:\n%s\n\n[Enter] to save  [Q] to quit",
		m.pendingScore,
		m.gameState.Wave,
		m.nameInput.View(),
	)
	box := boxStyle.Render(content)

	// Center in 80x24
	lines := strings.Split(box, "\n")
	topPad := (24 - len(lines)) / 2
	var sb strings.Builder
	for i := 0; i < topPad; i++ {
		sb.WriteByte('\n')
	}
	for _, line := range lines {
		leftPad := (80 - len(line)) / 2
		if leftPad < 0 {
			leftPad = 0
		}
		sb.WriteString(strings.Repeat(" ", leftPad))
		sb.WriteString(line)
		sb.WriteByte('\n')
	}
	return sb.String()
}
```

- [ ] **Step 3: Handle gameover transition in update.go**

In the `tickMsg` case of `Update`, after calling `game.Tick`:

```go
case tickMsg:
	if m.screen == ScreenGame && m.gameState != nil {
		game.Tick(m.gameState, m.heldKeys, 1.0)
		m.heldKeys[game.P1Fire] = false
		m.heldKeys[game.P2Fire] = false

		if m.gameState.GameOver {
			m.screen = ScreenGameOver
			m.pendingScore = m.gameState.Score
			m.nameInput.Focus()
		}
	}
	return m, tickCmd()
```

Handle game-over key input — add a case in `Update` before the generic `KeyMsg` handler:

```go
case tea.KeyMsg:
	key := msg.String()
	if key == "ctrl+c" {
		return m, tea.Quit
	}
	if m.screen == ScreenGameOver {
		switch key {
		case "enter":
			m.saveScore()
			m.screen = ScreenLeaderboard
		case "q":
			return m, tea.Quit
		default:
			var cmd tea.Cmd
			m.nameInput, cmd = m.nameInput.Update(msg)
			return m, cmd
		}
		return m, nil
	}
	// ... rest of key handling
```

Add `saveScore` stub to `model.go` (scores.Store wired in Task 12):

```go
func (m *Model) saveScore() {
	// wired in Task 12
}
```

- [ ] **Step 4: Wire gameover view in view.go**

Edit `internal/tui/view.go`:

```go
func (m Model) View() string {
	switch m.screen {
	case ScreenGame:
		if m.gameState != nil {
			return renderGame(m.gameState, m.gameState.TickCount)
		}
	case ScreenGameOver:
		return viewGameOver(m)
	}
	return "STARBLAST — loading...\n"
}
```

- [ ] **Step 5: Build and verify**

```bash
go build ./... && go run ~/dev/starblast/.
```

Expected: die (lose all lives), screen transitions to game-over with score + name input.

- [ ] **Step 6: Commit**

```bash
git add internal/tui/gameover.go internal/tui/model.go internal/tui/update.go internal/tui/view.go
git commit -m "feat: game-over screen with name entry via textinput"
```

---

## Phase 3 — Menu, Ship Select, Leaderboard

### Task 11: Score persistence

**Files:**
- Create: `internal/scores/store.go`
- Create: `internal/scores/store_test.go`

- [ ] **Step 1: Write failing tests**

Create `internal/scores/store_test.go`:

```go
package scores

import (
	"os"
	"testing"
	"time"
)

func TestSaveAndLoad(t *testing.T) {
	f, err := os.CreateTemp("", "scores*.json")
	if err != nil {
		t.Fatal(err)
	}
	f.Close()
	path := f.Name()
	defer os.Remove(path)

	store := &Store{Path: path}
	entry := ScoreEntry{
		Name:      "ACE",
		Score:     1234,
		Wave:      3,
		Mode:      "solo",
		ShipDesign: 1,
		Timestamp: time.Now(),
	}
	if err := store.Save(entry); err != nil {
		t.Fatalf("save: %v", err)
	}

	entries, err := store.Load()
	if err != nil {
		t.Fatalf("load: %v", err)
	}
	if len(entries) != 1 {
		t.Fatalf("want 1 entry, got %d", len(entries))
	}
	if entries[0].Name != "ACE" || entries[0].Score != 1234 {
		t.Fatalf("entry mismatch: %+v", entries[0])
	}
}

func TestTopN(t *testing.T) {
	entries := []ScoreEntry{
		{Score: 100}, {Score: 500}, {Score: 200},
	}
	top := TopN(entries, 2)
	if len(top) != 2 {
		t.Fatalf("want 2, got %d", len(top))
	}
	if top[0].Score != 500 {
		t.Fatalf("want 500 first, got %d", top[0].Score)
	}
}
```

- [ ] **Step 2: Verify failure**

```bash
go test ./internal/scores/... 2>&1 | head -5
```

Expected: compile error.

- [ ] **Step 3: Implement store.go**

Create `internal/scores/store.go`:

```go
package scores

import (
	"encoding/json"
	"os"
	"path/filepath"
	"sort"
	"time"
)

type ScoreEntry struct {
	Name       string    `json:"name"`
	Score      int       `json:"score"`
	Wave       int       `json:"wave"`
	Mode       string    `json:"mode"`
	ShipDesign int       `json:"ship"`
	Timestamp  time.Time `json:"ts"`
}

type Store struct {
	Path string
}

func DefaultStore() *Store {
	dir, _ := os.UserHomeDir()
	path := filepath.Join(dir, ".local", "share", "starblast", "scores.json")
	_ = os.MkdirAll(filepath.Dir(path), 0755)
	return &Store{Path: path}
}

func (s *Store) Load() ([]ScoreEntry, error) {
	data, err := os.ReadFile(s.Path)
	if os.IsNotExist(err) {
		return nil, nil
	}
	if err != nil {
		return nil, err
	}
	var entries []ScoreEntry
	return entries, json.Unmarshal(data, &entries)
}

func (s *Store) Save(entry ScoreEntry) error {
	entries, err := s.Load()
	if err != nil {
		entries = nil
	}
	entries = append(entries, entry)
	if len(entries) > 100 {
		entries = TopN(entries, 100)
	}
	data, err := json.MarshalIndent(entries, "", "  ")
	if err != nil {
		return err
	}
	tmp := s.Path + ".tmp"
	if err := os.WriteFile(tmp, data, 0644); err != nil {
		return err
	}
	return os.Rename(tmp, s.Path)
}

func TopN(entries []ScoreEntry, n int) []ScoreEntry {
	sorted := make([]ScoreEntry, len(entries))
	copy(sorted, entries)
	sort.Slice(sorted, func(i, j int) bool {
		return sorted[i].Score > sorted[j].Score
	})
	if n > len(sorted) {
		n = len(sorted)
	}
	return sorted[:n]
}
```

- [ ] **Step 4: Run tests**

```bash
go test ./internal/scores/...
```

Expected: PASS

- [ ] **Step 5: Wire saveScore in tui/model.go**

Edit `internal/tui/model.go`, add import and field:

```go
import "github.com/adwaiy/starblast/internal/scores"

type Model struct {
	// ... existing fields
	scoreStore *scores.Store
}
```

In `NewModel`, add:

```go
scoreStore: scores.DefaultStore(),
```

Replace the `saveScore` stub:

```go
func (m *Model) saveScore() {
	if m.gameState == nil {
		return
	}
	mode := "solo"
	if m.gameState.Config.Mode == game.ModeCoop {
		mode = "coop"
	}
	entry := scores.ScoreEntry{
		Name:       m.nameInput.Value(),
		Score:      m.pendingScore,
		Wave:       m.gameState.Wave,
		Mode:       mode,
		ShipDesign: m.gameState.Config.P1Design,
		Timestamp:  time.Now(),
	}
	_ = m.scoreStore.Save(entry)
}
```

- [ ] **Step 6: Commit**

```bash
git add internal/scores/store.go internal/scores/store_test.go internal/tui/model.go
git commit -m "feat: score persistence with atomic JSON write and TopN leaderboard helper"
```

---

### Task 12: Leaderboard view

**Files:**
- Create: `internal/scores/leaderboard.go`
- Modify: `internal/tui/view.go`
- Modify: `internal/tui/update.go`

- [ ] **Step 1: Implement leaderboard.go**

Create `internal/scores/leaderboard.go`:

```go
package scores

import (
	"fmt"
	"strings"

	"github.com/charmbracelet/lipgloss"
)

func RenderLeaderboard(entries []ScoreEntry) string {
	titleStyle := lipgloss.NewStyle().Bold(true).Foreground(lipgloss.Color("11"))
	rowStyle   := lipgloss.NewStyle().Foreground(lipgloss.Color("15"))
	dimStyle   := lipgloss.NewStyle().Foreground(lipgloss.Color("8"))

	var sb strings.Builder
	sb.WriteString(titleStyle.Render("  # NAME        SCORE  WAVE  MODE"))
	sb.WriteByte('\n')
	sb.WriteString(strings.Repeat("─", 36))
	sb.WriteByte('\n')

	top := TopN(entries, 10)
	for i, e := range top {
		name := e.Name
		if len(name) > 10 {
			name = name[:10]
		}
		line := fmt.Sprintf("%3d %-10s %6d  %4d  %s",
			i+1, name, e.Score, e.Wave, e.Mode)
		if i < 3 {
			sb.WriteString(rowStyle.Render(line))
		} else {
			sb.WriteString(dimStyle.Render(line))
		}
		sb.WriteByte('\n')
	}

	if len(top) == 0 {
		sb.WriteString(dimStyle.Render("  No scores yet. Play a game!"))
		sb.WriteByte('\n')
	}
	return sb.String()
}
```

- [ ] **Step 2: Wire leaderboard into view.go**

Add to `internal/tui/view.go`:

```go
import (
	"strings"
	"github.com/adwaiy/starblast/internal/scores"
)

func (m Model) View() string {
	switch m.screen {
	case ScreenGame:
		if m.gameState != nil {
			return renderGame(m.gameState, m.gameState.TickCount)
		}
	case ScreenGameOver:
		return viewGameOver(m)
	case ScreenLeaderboard:
		return viewLeaderboard(m)
	}
	return "STARBLAST — loading...\n"
}

func viewLeaderboard(m Model) string {
	entries, _ := m.scoreStore.Load()
	board := scores.RenderLeaderboard(entries)
	var sb strings.Builder
	sb.WriteString("\n  LEADERBOARD\n\n")
	sb.WriteString(board)
	sb.WriteString("\n  [Q] Quit  [N] New Game\n")
	return sb.String()
}
```

- [ ] **Step 3: Handle leaderboard keys in update.go**

Add leaderboard case in the KeyMsg handler:

```go
if m.screen == ScreenLeaderboard {
	switch key {
	case "q":
		return m, tea.Quit
	case "n":
		gs := game.NewState(game.Config{Mode: game.ModeSolo})
		m.gameState = &gs
		m.screen = ScreenGame
	}
	return m, nil
}
```

- [ ] **Step 4: Build and run end-to-end**

```bash
go run ~/dev/starblast/.
```

Expected: game → game over → enter name → leaderboard shows entry → N starts new game.

- [ ] **Step 5: Commit**

```bash
git add internal/scores/leaderboard.go internal/tui/view.go internal/tui/update.go
git commit -m "feat: leaderboard view with top-10, game restart from leaderboard"
```

---

### Task 13: Main menu

**Files:**
- Create: `internal/menu/model.go`
- Create: `internal/menu/view.go`
- Modify: `internal/tui/model.go`
- Modify: `internal/tui/update.go`
- Modify: `internal/tui/view.go`

- [ ] **Step 1: Implement menu/model.go**

Create `internal/menu/model.go`:

```go
package menu

type Item int

const (
	ItemNewGame Item = iota
	ItemCoop
	ItemShipSelect
	ItemLeaderboard
	ItemQuit
	itemCount
)

var Labels = [itemCount]string{
	"New Game",
	"2-Player Co-op",
	"Ship Select",
	"Leaderboard",
	"Quit",
}

type Model struct {
	Cursor int
}

func (m *Model) Up() {
	if m.Cursor > 0 {
		m.Cursor--
	}
}

func (m *Model) Down() {
	if m.Cursor < int(itemCount)-1 {
		m.Cursor++
	}
}

func (m Model) Selected() Item { return Item(m.Cursor) }
```

- [ ] **Step 2: Implement menu/view.go**

Create `internal/menu/view.go`:

```go
package menu

import (
	"strings"

	"github.com/charmbracelet/lipgloss"
)

func Render(m Model) string {
	titleStyle := lipgloss.NewStyle().Bold(true).Foreground(lipgloss.Color("11"))
	selStyle   := lipgloss.NewStyle().Foreground(lipgloss.Color("14")).Bold(true)
	normStyle  := lipgloss.NewStyle().Foreground(lipgloss.Color("15"))

	var sb strings.Builder
	sb.WriteString("\n\n")
	sb.WriteString("       " + titleStyle.Render("S T A R B L A S T") + "\n\n")
	for i, label := range Labels {
		if i == m.Cursor {
			sb.WriteString("   ▶  " + selStyle.Render(label) + "\n")
		} else {
			sb.WriteString("      " + normStyle.Render(label) + "\n")
		}
	}
	sb.WriteString("\n  ↑↓ navigate  Enter select\n")
	return sb.String()
}
```

- [ ] **Step 3: Add menu to tui.Model**

In `internal/tui/model.go`:

```go
import "github.com/adwaiy/starblast/internal/menu"

type Model struct {
	screen     Screen
	width      int
	height     int
	gameState  *game.State
	heldKeys   map[game.Input]bool
	nameInput  textinput.Model
	pendingScore int
	scoreStore *scores.Store
	menu       menu.Model
}
```

In `NewModel`, change `screen` to `ScreenMenu` and remove the immediate game-state init:

```go
return Model{
	screen:     ScreenMenu,
	heldKeys:   make(map[game.Input]bool),
	nameInput:  ti,
	scoreStore: scores.DefaultStore(),
}
```

- [ ] **Step 4: Handle menu keys in update.go**

Add before game-key handling:

```go
if m.screen == ScreenMenu {
	switch key {
	case "up":
		m.menu.Up()
	case "down":
		m.menu.Down()
	case "enter":
		m.handleMenuSelect()
	case "q":
		return m, tea.Quit
	}
	return m, nil
}
```

Add `handleMenuSelect` to `model.go`:

```go
func (m *Model) handleMenuSelect() {
	switch m.menu.Selected() {
	case menu.ItemNewGame:
		gs := game.NewState(game.Config{Mode: game.ModeSolo})
		m.gameState = &gs
		m.screen = ScreenGame
	case menu.ItemCoop:
		gs := game.NewState(game.Config{Mode: game.ModeCoop, P2Design: 1, P2Color: 2})
		m.gameState = &gs
		m.screen = ScreenGame
	case menu.ItemLeaderboard:
		m.screen = ScreenLeaderboard
	case menu.ItemQuit:
		// handled by returning tea.Quit in caller — re-set to quit via flag
		m.screen = ScreenMenu // no-op; caller returns tea.Quit for ItemQuit
	}
}
```

For ItemQuit, adjust the `handleMenuSelect` in `update.go` to check:

```go
case "enter":
	if m.menu.Selected() == menu.ItemQuit {
		return m, tea.Quit
	}
	m.handleMenuSelect()
```

- [ ] **Step 5: Wire menu into view.go**

```go
case ScreenMenu:
	return menu.Render(m.menu)
```

- [ ] **Step 6: Build and run**

```bash
go run ~/dev/starblast/.
```

Expected: main menu renders. Arrow keys navigate. Enter on "New Game" starts game. Enter on "Quit" exits.

- [ ] **Step 7: Commit**

```bash
git add internal/menu/ internal/tui/
git commit -m "feat: main menu with navigation, new game and quit actions"
```

---

### Task 14: Ship select screen

**Files:**
- Create: `internal/tui/shipselect.go`
- Modify: `internal/tui/model.go`
- Modify: `internal/tui/update.go`
- Modify: `internal/tui/view.go`
- Modify: `internal/menu/model.go` (ItemShipSelect already exists)

- [ ] **Step 1: Add ship-select state to tui.Model**

In `internal/tui/model.go`, add fields:

```go
type ShipSelectState struct {
	Player    int // 0 or 1 (for co-op)
	DesignIdx [2]int
	ColorIdx  [2]int
	Done      [2]bool
}

// In Model struct:
shipSel ShipSelectState
```

- [ ] **Step 2: Implement shipselect.go**

Create `internal/tui/shipselect.go`:

```go
package tui

import (
	"fmt"
	"strings"

	"github.com/adwaiy/starblast/internal/assets"
	"github.com/charmbracelet/lipgloss"
)

func viewShipSelect(m Model) string {
	var sb strings.Builder
	sb.WriteString("\n  SHIP SELECT\n\n")

	for p := 0; p < 2; p++ {
		if p == 1 && m.gameState != nil && m.gameState.Config.Mode != 1 {
			break // solo: show only P1
		}
		label := fmt.Sprintf("  Player %d  ", p+1)
		designIdx := m.shipSel.DesignIdx[p]
		colorIdx  := m.shipSel.ColorIdx[p]
		hull  := assets.Ships[designIdx]
		color := assets.ShipColors[colorIdx]

		previewStyle := lipgloss.NewStyle().Foreground(color.Color)
		sb.WriteString(label + fmt.Sprintf("Hull: %d/5  Color: %s\n", designIdx+1, color.Name))
		for _, line := range hull {
			sb.WriteString("    " + previewStyle.Render(line) + "\n")
		}
		if m.shipSel.Done[p] {
			sb.WriteString("    ✓ Confirmed\n")
		} else if m.shipSel.Player == p {
			sb.WriteString("    [←→] hull  [↑↓] color  [Enter] confirm\n")
		}
		sb.WriteByte('\n')
	}
	return sb.String()
}
```

- [ ] **Step 3: Handle ship-select keys in update.go**

Add before game-key handling:

```go
if m.screen == ScreenShipSelect {
	p := m.shipSel.Player
	switch key {
	case "left":
		m.shipSel.DesignIdx[p] = (m.shipSel.DesignIdx[p] - 1 + 5) % 5
	case "right":
		m.shipSel.DesignIdx[p] = (m.shipSel.DesignIdx[p] + 1) % 5
	case "up":
		m.shipSel.ColorIdx[p] = (m.shipSel.ColorIdx[p] - 1 + 6) % 6
	case "down":
		m.shipSel.ColorIdx[p] = (m.shipSel.ColorIdx[p] + 1) % 6
	case "enter":
		m.shipSel.Done[p] = true
		if p == 0 && m.pendingCoop {
			m.shipSel.Player = 1
		} else {
			m.launchFromShipSelect()
		}
	case "q":
		m.screen = ScreenMenu
	}
	return m, nil
}
```

Add `pendingCoop bool` field to Model.

Add `launchFromShipSelect` to `model.go`:

```go
func (m *Model) launchFromShipSelect() {
	cfg := game.Config{
		Mode:     game.ModeSolo,
		P1Design: m.shipSel.DesignIdx[0],
		P1Color:  m.shipSel.ColorIdx[0],
	}
	if m.pendingCoop {
		cfg.Mode     = game.ModeCoop
		cfg.P2Design = m.shipSel.DesignIdx[1]
		cfg.P2Color  = m.shipSel.ColorIdx[1]
	}
	gs := game.NewState(cfg)
	m.gameState = &gs
	m.screen = ScreenGame
}
```

- [ ] **Step 4: Wire ship select from menu**

In `handleMenuSelect`, change `ItemNewGame` and `ItemCoop` to go through ship select:

```go
case menu.ItemNewGame:
	m.pendingCoop = false
	m.shipSel = ShipSelectState{}
	m.screen = ScreenShipSelect
case menu.ItemCoop:
	m.pendingCoop = true
	m.shipSel = ShipSelectState{}
	m.screen = ScreenShipSelect
```

- [ ] **Step 5: Wire ship select view in view.go**

```go
case ScreenShipSelect:
	return viewShipSelect(m)
```

- [ ] **Step 6: Build and run end-to-end**

```bash
go run ~/dev/starblast/.
```

Expected: New Game → ship select → choose hull/color with arrow keys → confirm → game starts with chosen ship.

- [ ] **Step 7: Commit**

```bash
git add internal/tui/shipselect.go internal/tui/model.go internal/tui/update.go internal/tui/view.go
git commit -m "feat: ship select screen with live preview, hull and color picker"
```

---

## Phase 4 — 2-Player Co-op

### Task 15: Second player controls

The second player's entities are already spawned by `NewState(Config{Mode: ModeCoop})`. What's missing is key handling for P2 inputs in the held-keys map.

**Files:**
- Modify: `internal/tui/update.go` (P2 keys)
- Modify: `internal/tui/render.go` (render P2 powerup HUD)

- [ ] **Step 1: Add P2 key handling in update.go**

In `handleGameKey`, the P2 keys `a`, `d`, `f` are already wired from Task 7. Verify they set `game.P2Left`, `game.P2Right`, `game.P2Fire` in the `heldKeys` map. If not, add:

```go
case "a":
	m.heldKeys[game.P2Left] = true
case "d":
	m.heldKeys[game.P2Right] = true
case "f":
	m.heldKeys[game.P2Fire] = true
```

Also release `P2Fire` in tickMsg just like P1Fire:

```go
m.heldKeys[game.P2Fire] = false
```

- [ ] **Step 2: Add P2 power-up timers to HUD**

In `internal/tui/render.go`, update `renderHUD` to show P2 status when co-op:

```go
func renderHUD(s *game.State) string {
	lives := strings.Repeat("❤", s.Lives) + strings.Repeat("○", max(0, 3-s.Lives))

	var pu1, pu2 string
	if s.P1Powerup.DoubleShot > 0 {
		pu1 += "★"
	}
	if s.P1Powerup.SpeedBoost > 0 {
		pu1 += "⚡"
	}
	if s.P1Powerup.ShieldActive {
		pu1 += "🛡"
	}
	if s.Config.Mode == game.ModeCoop {
		if s.P2Powerup.DoubleShot > 0 {
			pu2 += "★"
		}
		if s.P2Powerup.SpeedBoost > 0 {
			pu2 += "⚡"
		}
		if s.P2Powerup.ShieldActive {
			pu2 += "🛡"
		}
	}

	p1info := fmt.Sprintf("P1%s", pu1)
	p2info := ""
	if s.Config.Mode == game.ModeCoop {
		p2info = fmt.Sprintf("  P2%s", pu2)
	}

	header := lipgloss.NewStyle().Bold(true).Render(
		fmt.Sprintf(" STARBLAST  SCORE:%6d  WAVE:%02d  %s  %s%s ",
			s.Score, s.Wave, lives, p1info, p2info),
	)
	sep := strings.Repeat("═", canvasW)
	return header + "\n" + sep + "\n"
}
```

- [ ] **Step 3: Build and test 2-player manually**

```bash
go run ~/dev/starblast/.
```

Select "2-Player Co-op" from menu. Verify:
- P1 uses ←/→/Space
- P2 uses A/D/F
- Both ships render
- Shared lives counter decrements when either ship is hit

- [ ] **Step 4: Commit**

```bash
git add internal/tui/update.go internal/tui/render.go
git commit -m "feat: 2-player co-op with shared lives, P2 keyboard controls and HUD"
```

---

## Phase 5 — Polish

### Task 16: Pause screen

**Files:**
- Create: `internal/tui/pause.go`
- Modify: `internal/tui/update.go`
- Modify: `internal/tui/view.go`

- [ ] **Step 1: Implement pause.go**

Create `internal/tui/pause.go`:

```go
package tui

func viewPause(m Model) string {
	return "\n\n         PAUSED\n\n  [P] Resume  [Q] Quit to Menu\n"
}
```

- [ ] **Step 2: Handle P key in update.go**

In `handleGameKey`, add:

```go
case "p":
	if m.gameState != nil {
		m.gameState.Paused = !m.gameState.Paused
		if m.gameState.Paused {
			m.screen = ScreenPause
		} else {
			m.screen = ScreenGame
		}
	}
```

Add pause screen key handling in the KeyMsg block:

```go
if m.screen == ScreenPause {
	switch key {
	case "p":
		m.gameState.Paused = false
		m.screen = ScreenGame
	case "q":
		m.screen = ScreenMenu
		m.gameState = nil
	}
	return m, nil
}
```

- [ ] **Step 3: Wire pause view in view.go**

```go
case ScreenPause:
	return viewPause(m)
```

- [ ] **Step 4: Commit**

```bash
git add internal/tui/pause.go internal/tui/update.go internal/tui/view.go
git commit -m "feat: pause screen with resume and quit-to-menu"
```

---

### Task 17: Terminal size guard

**Files:**
- Modify: `internal/tui/view.go`
- Modify: `internal/tui/update.go`

- [ ] **Step 1: Add size guard in view.go**

At the top of `View`:

```go
func (m Model) View() string {
	if m.width > 0 && m.height > 0 && (m.width < canvasW || m.height < canvasH+2) {
		return fmt.Sprintf(
			"\n  Terminal too small: need %dx%d, have %dx%d\n  Please resize and try again.\n",
			canvasW, canvasH+2, m.width, m.height,
		)
	}
	// ... rest of switch
}
```

- [ ] **Step 2: Verify the guard triggers**

Resize your terminal to a small window, run the game. Expected: size-warning message instead of garbled output.

- [ ] **Step 3: Commit**

```bash
git add internal/tui/view.go
git commit -m "feat: terminal size guard — warn if smaller than 80x26"
```

---

### Task 18: README

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write README.md**

Create `~/dev/starblast/README.md`:

```markdown
# Starblast

Terminal space shooter — Galaga meets Asteroids, two players, one keyboard.

## Requirements

- Go 1.22+
- Terminal: 80×26 minimum, 256-color recommended

## Build & Run

```bash
go run .
```

Or install:

```bash
go install github.com/adwaiy/starblast@latest
```

## Controls

| Action | Player 1 | Player 2 |
|--------|----------|----------|
| Move left | ← | A |
| Move right | → | D |
| Fire | Space | F |
| Pause | P | P |
| Quit | Q | Q |

## Scores

Saved to `~/.local/share/starblast/scores.json`.
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add README with controls and install instructions"
```

---

## Self-Review Against Spec

### Spec coverage check

| Spec section | Task(s) |
|---|---|
| Main menu (2.1) | Task 13 |
| Ship select + live preview (2.2) | Task 14 |
| Single player mode (2.3) | Tasks 7–10 |
| 2-Player co-op + controls (2.3) | Task 15 |
| Enemy types: drone, commander, asteroid, boss (2.4) | Tasks 8–9 |
| Wave scaling (2.4) | Task 9 |
| Power-ups: double shot, speed, shield (2.4) | Tasks 8, 15 |
| Score + game over + name entry (2.5) | Tasks 10–11 |
| Score persistence to JSON (5) | Task 11 |
| Leaderboard top-10 (2.5) | Task 12 |
| bubbletea architecture (3.1–3.2) | Task 1 + all |
| Entity model (3.3) | Task 3 |
| Physics + wrapping (3.4) | Task 7, 9 |
| Collision AABB (3.5) | Task 8 |
| Screen router (3.6) | Task 6 |
| 80×24 canvas (4.1) | Task 5 |
| Z-order render pass (4.2) | Task 6 |
| Explosion particles (4.3) | Task 8 |
| Module structure matches spec (6) | All tasks |
| Terminal size guard (4.1 note) | Task 17 |
| Pause screen | Task 16 |
| README | Task 18 |

All spec requirements are covered.
