# Poker cash game tracker — project plan

## What we're building

A real-time, mobile-first web app for tracking a live cash game poker session among friends and family. No auth, no accounts, no card dealing — purely chip tracking, live leaderboards, and clean settlement at the end. Host logs everything, players watch live.

---

## Product decisions (locked)

| Decision | Choice | Reason |
|---|---|---|
| Auth | None — name + room code | Friends/fam only, no friction |
| Who logs pots | Host only | Single source of truth, no conflicts |
| Money | Real ₹, exact integer math (paise internally) | No floating point errors on real money |
| Chips | ₹1, ₹5, ₹10, ₹25, ₹50, ₹100 | Standard set, matches physical chips |
| Chip colors | Gray, Green, Blue, Yellow, Orange, Pink | Standard casino mapping |
| Pot input | Chip-tap UX (tap denominations, running total) | Fastest at a real table with chips in hand |
| Split pots | Supported — toggle on log-pot screen, manual split or even divide | Common in real games |
| Re-buys | Request/approve flow — player requests, host approves | Host controls the money |
| Session persistence | Server-side (Redis) — survives browser refresh | Real money, can't lose state |
| Host identity | `host_token` in localStorage — cookie-style claim, no login | Simple, recoverable |
| Settlement | Minimum transactions algorithm, mark-as-paid tracking | Clean, fewest transfers |
| QR join | Yes — on host screen, players scan to join | Zero friction entry |
| Dark mode | Yes — default dark, toggle available | Night game in a dim room |
| Target browsers | Safari mobile, Chrome mobile, Firefox mobile | No install, pure web |
| Realtime | WebSocket per room | True push, no polling |

---

## Tech stack

```
Frontend   React 18 + Vite        Mobile-first PWA, no install
Styling    Plain CSS + CSS vars   No Tailwind, matches design system
State      Zustand                Lightweight, works great with WS
Backend    Go (net/http + gorilla/websocket)
Room state Redis                  Fast, ephemeral, perfect for live game state
History    SQLite (mattn/go-sqlite3)  Zero infra, single file, past sessions
Deploy     Single Go binary + static files — runs on any VPS or fly.io
```

### Why Go for this
- WebSocket hub pattern is clean in Go
- Redis client is excellent
- Single binary deploy is unbeatable for a side project
- Fits your existing stack (you know it)

### Why SQLite not Postgres
- Friends/fam scale — maybe 5 concurrent rooms ever
- Zero setup, zero ops
- One file backup
- More than enough

---

## Data models

### Room
```
id            string     nanoid, internal
code          string     6 uppercase chars, public join code
name          string     "Friday night", "Diwali game"
host_token    string     uuid stored in host's localStorage
small_blind   int        paise
big_blind     int        paise
buy_in_min    int        paise
buy_in_max    int        paise  (0 = no max)
buy_in_std    int        paise  standard starting stack suggestion
status        enum       waiting | active | ended
created_at    time
ended_at      time?
chips         []int      [1,5,10,25,50,100] * 100 (paise)
```

### Player
```
id            string     nanoid
room_id       string
name          string     display name, chosen on join
total_bought  int        paise — sum of all buy-ins including rebuys
current_stack int        paise — live value, updated on every pot log
cash_out_val  int        paise — set when player cashes out (0 if still in)
net           int        cash_out_val - total_bought (negative = loser)
rebuy_count   int
status        enum       active | cashed_out | busted
joined_at     time
cashed_at     time?
```

### Transaction
```
id            string
room_id       string
type          enum       buy_in | rebuy | pot_win | split_pot | transfer | correction | cash_out
from_player   string?    nullable (buy_in has no from)
to_player     string     or [] for split
amount        int        paise total
chip_breakdown json      {"100":1,"50":1,"25":2} — optional, for pot log display
note          string?    optional host note
approved_by   string     host_token
timestamp     time
```

### Settlement (computed at session end, stored)
```
room_id       string
transfers     []{ from, to, amount_paise }   minimum transaction set
generated_at  time
```

---

## Architecture

```
┌─────────────────────────────────────────────┐
│              Mobile Browser                  │
│         (Safari / Chrome / Firefox)          │
│                                              │
│   React SPA — Vite build, served as static  │
│   Zustand store — mirrors server state      │
│   WebSocket client — receives all updates   │
└──────────────┬──────────────────────────────┘
               │  WS + REST
               ▼
┌─────────────────────────────────────────────┐
│              Go HTTP Server                  │
│                                             │
│   REST API   /api/rooms   /api/players      │
│   WS Hub     /ws/{room_code}               │
│   Room Hub   fan-out broadcasts to room     │
└──────────┬──────────────────────────────────┘
           │                    │
    ┌──────▼──────┐    ┌───────▼──────┐
    │    Redis     │    │   SQLite     │
    │  live state  │    │  history     │
    │  room data   │    │  sessions    │
    │  player WS   │    │  settlements │
    └─────────────┘    └─────────────┘
```

### WebSocket message types

Every WS message is JSON with a `type` field:

```
server → clients:
  room_state_full      full room dump on connect/reconnect
  player_joined        new player, their initial data
  player_left          player disconnected
  stack_updated        one player's stack changed (pot log, rebuy, cashout)
  leaderboard          sorted player list with nets
  pot_logged           transaction record for the feed
  rebuy_requested      alert to host
  rebuy_approved       player's stack updated
  rebuy_denied         player notified
  session_ended        trigger settlement screen

client → server:
  ping                 keepalive
  rebuy_request        player → host
  cashout_request      player requests final stack entry
```

All game-mutating actions go through REST POST endpoints (not WS), then the server broadcasts the result over WS. WS is receive-only from the client's perspective (except ping + request events).

---

## API endpoints

```
POST   /api/rooms                    create room → { room_code, host_token }
GET    /api/rooms/:code              get room state (for reconnect)
POST   /api/rooms/:code/join         join room → { player_id }
POST   /api/rooms/:code/start        host starts session (status: waiting → active)
POST   /api/rooms/:code/end          host ends session → triggers settlement

POST   /api/rooms/:code/pots         host logs a pot
POST   /api/rooms/:code/rebuys       player requests rebuy
PATCH  /api/rooms/:code/rebuys/:id   host approves/denies
POST   /api/rooms/:code/cashout      player submits final stack

GET    /api/rooms/:code/settlement   get settlement transfers
PATCH  /api/rooms/:code/settlement/transfers/:id/paid   mark transfer paid

GET    /api/rooms/:code/history      transaction feed for the session

WS     /ws/:code                     realtime room stream
```

---

## Frontend screens

### 1. Home (`/`)
- Create room (room name, SB, BB, min/max buy-in, std starting stack)
- Join room (enter 6-char code)

### 2. Lobby (`/room/:code/lobby`)
- Waiting for host to start
- Player list as people join
- QR code displayed (host screen) for others to scan
- Share link button
- Host sees "Start session" CTA

### 3. Player — live table (`/room/:code`)
- Your stack — big hero number
- Net from buy-in (green/red)
- Live leaderboard (rank, name, stack, net)
- Request re-buy button
- Cash out button
- Stats bar: chips in play, session time, blind levels

### 4. Host — live table (`/room/:code?host=true`)
- Same leaderboard as player
- Pending re-buy alerts (approval card, surfaces inline)
- FAB button: "Log pot" → opens pot sheet
- Player list with quick-action overflow: correct stack, force cashout, remove player

### 5. Host — log pot sheet (bottom sheet overlay)
- Chip tap grid (6 chips, color-coded, tap adds one, long-press removes)
- Running pot total
- Split toggle — single winner or multi-select for split pot
- Winner picker (player list dropdown or chips with names)
- "Log pot" — sends, broadcasts, closes sheet

### 6. Settlement (`/room/:code/settle`)
- Session summary stats
- "Who pays whom" list (minimum transactions)
- Mark as paid per transfer
- Final standings table with net P&L, re-buy count
- Share button (generates a snapshot link or screenshot-optimized view)

### 7. History (`/room/:code/history`)
- Scrollable transaction feed
- Filter by player
- Each entry: timestamp, type, amount, players involved

---

## Key algorithms

### Minimum transactions settlement

```
1. Compute net for each player: net = cash_out - total_bought
2. Verify sum(nets) == 0 (sanity check — if not, host made entry error)
3. Sort winners (net > 0) descending, losers (net < 0) descending by abs value
4. Greedy two-pointer:
   - w = biggest winner, l = biggest loser
   - transfer = min(w.owes, l.owed)
   - emit Transfer{ from: l, to: w, amount: transfer }
   - w.owes -= transfer, l.owed -= transfer
   - advance pointer that hit zero
5. Result: at most n-1 transfers for n players
```

### Chip breakdown → pot total

```
pot_total = sum(denom * count for each chip in breakdown)
```

Stored as `{ "100": 2, "50": 1, "25": 0, "10": 3, "5": 0, "1": 2 }` = ₹282

### All money in paise (integer)

```
₹1   = 100 paise
₹5   = 500 paise
₹10  = 1000 paise
₹25  = 2500 paise
₹50  = 5000 paise
₹100 = 10000 paise

Display: amount_paise / 100 → always integer for these denoms, no decimal needed
```

Zero floating point anywhere in the system. Every operation is integer addition/subtraction.

---

## File structure

```
poker/
├── backend/
│   ├── main.go
│   ├── config/
│   │   └── config.go
│   ├── api/
│   │   ├── rooms.go        create, join, start, end
│   │   ├── pots.go         log pot, split pot
│   │   ├── rebuys.go       request, approve, deny
│   │   ├── cashout.go      submit final stack
│   │   └── settlement.go   compute + fetch settlement
│   ├── ws/
│   │   ├── hub.go          room hub, fan-out broadcast
│   │   ├── client.go       per-connection client
│   │   └── messages.go     WS message type defs
│   ├── store/
│   │   ├── redis.go        room + player state
│   │   └── sqlite.go       session history, settlements
│   ├── game/
│   │   ├── settlement.go   minimum transactions algo
│   │   └── chips.go        denomination helpers
│   └── middleware/
│       └── cors.go
│
├── frontend/
│   ├── index.html
│   ├── vite.config.ts
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── store/
│       │   └── game.ts       Zustand store
│       ├── ws/
│       │   └── socket.ts     WS client, reconnect logic
│       ├── screens/
│       │   ├── Home.tsx
│       │   ├── Lobby.tsx
│       │   ├── PlayerTable.tsx
│       │   ├── HostTable.tsx
│       │   ├── LogPotSheet.tsx
│       │   ├── Settlement.tsx
│       │   └── History.tsx
│       ├── components/
│       │   ├── Leaderboard.tsx
│       │   ├── ChipTapper.tsx     chip-tap grid
│       │   ├── StackHero.tsx      big stack number
│       │   ├── RebuyCard.tsx      alert card for host
│       │   ├── PlayerRow.tsx
│       │   ├── SettleRow.tsx
│       │   └── QRCode.tsx
│       └── styles/
│           ├── global.css
│           ├── tokens.css         CSS var tokens
│           └── components.css
│
├── docker-compose.yml       Redis + app for local dev
├── Makefile
└── README.md
```

---

## Build phases

### Phase 1 — backend core (start here)
- [ ] Go project setup, config, CORS middleware
- [ ] Redis store: room CRUD, player CRUD, stack ops
- [ ] Room create, join, start, end endpoints
- [ ] WebSocket hub — room-scoped fan-out
- [ ] Pot logging endpoint + WS broadcast
- [ ] Re-buy request/approve/deny flow
- [ ] Cash-out endpoint
- [ ] Settlement algorithm + endpoint

### Phase 2 — frontend skeleton
- [ ] Vite + React setup, routing (react-router)
- [ ] Zustand store schema
- [ ] WebSocket client with reconnect
- [ ] Home screen — create room + join form
- [ ] Lobby screen — player list, QR code, start button

### Phase 3 — live table
- [ ] Player table screen — stack hero, leaderboard
- [ ] Host table screen — leaderboard + FAB
- [ ] Chip tapper component — tap to add, long-press to remove
- [ ] Log pot sheet — chip input, winner picker, split toggle
- [ ] Re-buy alert card on host view
- [ ] Real-time leaderboard updates via WS

### Phase 4 — end game
- [ ] Cash-out flow (player submits stack, host confirms)
- [ ] Settlement screen — transfers list, mark paid
- [ ] Final standings
- [ ] Share / screenshot view

### Phase 5 — polish
- [ ] History feed
- [ ] Dark mode default, toggle
- [ ] Safari safe-area-inset-bottom padding
- [ ] Reconnect handling (WS drop + rejoin)
- [ ] Stack correction for host (edit any player's stack)
- [ ] Session persistence test (refresh, close, reopen)
- [ ] QR code on lobby
- [ ] Error states + toasts

---

## Edge cases to handle

| Scenario | Handling |
|---|---|
| Host refreshes mid-game | host_token in localStorage reclaims host on reconnect |
| Player disconnects | mark offline in leaderboard, state preserved in Redis |
| Host accidentally logs wrong pot | stack correction endpoint — host can adjust any player's stack with a note |
| Split pot odd amount | floor divide, remainder goes to first winner (or host decides) |
| Sum of nets ≠ 0 at settlement | show error to host, highlight the discrepancy — someone's cash-out was wrong |
| Two re-buy requests simultaneously | queue them, host approves one at a time |
| Player busts and leaves room | status = busted, stack = 0, still shows in leaderboard with net |
| Safari iOS kills WS after screen lock | reconnect on visibility change event |
| Room code collision | retry nanoid generation until unique (Redis SETNX) |

---

## Local dev setup

```bash
# Start Redis
docker-compose up -d redis

# Backend
cd backend
go run main.go

# Frontend
cd frontend
npm install
npm run dev
```

`.env`:
```
REDIS_URL=redis://localhost:6379
SQLITE_PATH=./poker.db
PORT=8080
FRONTEND_URL=http://localhost:5173
```

---

## Deploy (fly.io)

```
fly launch
fly redis create
fly deploy
```

Single region, ~$5-7/mo. One Go binary, Redis via Fly's managed Redis, SQLite on a persistent volume.

---

## What we're NOT building

- Card dealing / hand history
- Authentication or accounts
- Multiple table support per room
- Tournament mode (eliminations, blind levels timer — could add later)
- Real money transfer integration (just tells you who owes whom)
- Chat
- Waiting list / observer cap

---

## Open questions (decide before Phase 3)

1. **Split pot rounding** — odd amount, who gets the extra paise? First player alphabetically, or host decides manually?
2. **Max players per room** — suggest 10 as a hard limit (poker table max). Configurable?
3. **Room expiry** — how long does Redis keep a room alive? Suggest 24h after last activity.
4. **History persistence** — keep SQLite session data forever, or prune after 90 days?
5. **Stack correction audit** — should corrections be visible to all players or host-only in the feed?
