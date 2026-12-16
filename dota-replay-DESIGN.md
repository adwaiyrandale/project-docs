# Dota 2 Replay Parser & Event Pipeline — Design Document

**Status:** Planning
**Stack:** Go, Valve Protobufs, DMQ, ClickHouse
**Entry point:** CLI — `dota-parse replay.dem`

---

## 1. Overview

Parse Dota 2 `.dem` replay files into structured game events, stream them through DMQ, store in ClickHouse, and expose a query API. No third-party data sources — everything comes from the raw replay binary.

```
replay.dem
    │
    ▼
┌─────────────┐
│   Parser    │  reads binary frames, decodes Protobuf
│   (Go)      │  resolves entity handles → names
└──────┬──────┘
       │  3 event streams
       ▼
┌─────────────┐
│     DMQ     │  topics: dota.combat / dota.economy / dota.map
│  (existing) │
└──────┬──────┘
       │
  ┌────┴─────┐
  ▼          ▼
[consumers]  [consumers]
  │
  ▼
┌─────────────┐
│  ClickHouse │  columnar event storage
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Query API  │  Go HTTP server
│  (Go)       │
└─────────────┘
```

---

## 2. The `.dem` File Format

Dota 2 replays use Valve's **Source 2 Demo format (PBDEMS2)**.

### File Layout

```
[8 bytes]  Magic: "PBDEMS2\0"
[4 bytes]  Offset to spawngroups (unused for our purposes)
[4 bytes]  Game event list count

[frame]...
[frame]...
```

### Frame Structure

Each frame is:
```
cmd    varint   — EDemoCommands enum value (high bit = snappy compressed)
tick   varint   — game tick (30 ticks/second)
size   varint   — byte length of payload
data   []byte   — Protobuf-encoded message (optionally snappy compressed)
```

If the high bit of `cmd` is set, strip it and decompress `data` with Snappy before decoding.

### Key EDemoCommands

| Command | Value | Description |
|---|---|---|
| `DEM_FileHeader` | 1 | Match metadata (game version, etc.) |
| `DEM_SendTables` | 4 | Network class serializer definitions |
| `DEM_ClassInfo` | 5 | Maps server class IDs → class names |
| `DEM_StringTables` | 6 | String lookup tables (hero/item names) |
| `DEM_Packet` | 7 | Container for NET/SVC/game messages |
| `DEM_FullPacket` | 13 | Full entity state snapshot |
| `DEM_EOF` | 17 | End of file |

### Embedded Messages inside DEM_Packet

`CDemoPacket` contains a stream of embedded messages, each with:
```
msg_type  varint
size      varint
data      []byte  — Protobuf-encoded
```

The ones we care about:

| Message | Description |
|---|---|
| `CSVCMsg_GameEventList` | Sent once — defines all event schemas by ID |
| `CSVCMsg_GameEvent` | Individual in-game events (kills, purchases, etc.) |
| `CDOTAUserMsg_CombatLogData` | Detailed combat log entries |
| `CSVCMsg_PacketEntities` | Entity state delta updates (hero positions, gold) |
| `CSVCMsg_UpdateStringTable` | String table updates mid-game |

---

## 3. Protobuf Definitions

We use **Valve's official proto files** from:
`https://github.com/SteamDatabase/GameTracking-Dota2`

Key files:
- `demo.proto` — CDemoCommands, CDemoPacket, CDemoFileHeader, etc.
- `netmessages.proto` — CSVCMsg_GameEvent, CSVCMsg_GameEventList, CSVCMsg_PacketEntities
- `dota_usermessages.proto` — CDOTAUserMsg_CombatLogData
- `dota_gcmessages_common.proto` — DOTA_COMBATLOG_TYPES enum

Generate Go bindings with `protoc --go_out=.`.

---

## 4. Event Extraction

### 4.1 Combat Events

Source: `CDOTAUserMsg_CombatLogData` (most detailed) + `CSVCMsg_GameEvent`

| COMBATLOG_TYPE | What we extract |
|---|---|
| `COMBATLOG_DAMAGE` | attacker, target, damage value, ability/item name |
| `COMBATLOG_DEATH` | victim, killer, assist list, gold bounty |
| `COMBATLOG_ABILITY` | caster, ability name, level, target |
| `COMBATLOG_MODIFIER_ADD/REMOVE` | buff/debuff tracking |

### 4.2 Economy Events

Source: `CDOTAUserMsg_CombatLogData` + `CSVCMsg_GameEvent`

| Event | What we extract |
|---|---|
| `COMBATLOG_PURCHASE` | hero, item name, cost, tick |
| `COMBATLOG_GOLD` | hero, gold delta, reason (kill/creep/passive) |
| `net_worth` via entity state | hero net worth per tick (sampled every 30 ticks = 1s) |

### 4.3 Map Control Events

Source: `CSVCMsg_GameEvent` game event names

| Game Event Name | What we extract |
|---|---|
| `dota_roshan_kill` | team, tick, aegis holder |
| `entity_killed` | building type (tower/barracks/ancient), team |
| `COMBATLOG_WARD_PLACED` | hero, ward type (obs/sentry), x/y position |
| `courier_killed` | team, killer |

---

## 5. Entity System (Name Resolution)

Hero and item names in events are stored as **entity handles** or **string table indices** — not human-readable strings. Resolution requires:

1. **Parse `DEM_SendTables`** → build serializer map (class → field definitions)
2. **Parse `DEM_ClassInfo`** → build class ID → class name map
3. **Parse `DEM_StringTables`** → extract `ActiveModifiers`, `EntityNames`, `CombatLogNames` tables
4. **On each event** → resolve handle via string table lookup → human name

This is the hardest part. We do a **two-pass parse**:
- Pass 1: collect SendTables, ClassInfo, StringTables (bootstrap phase)
- Pass 2: process events with name resolution context

---

## 6. DMQ Integration

We produce to the **existing DMQ** (from `~/dev/mq/`).

### Topics

| Topic | Content | Partitioning |
|---|---|---|
| `dota.combat` | kills, damage, spells | by match_id |
| `dota.economy` | gold events, purchases, net worth | by match_id |
| `dota.map` | wards, objectives, buildings | by match_id |

### Producer

The parser creates a DMQ producer after bootstrap phase and streams events as it decodes frames. Serialization: Protobuf (we define our own `ReplayEvent` proto for the wire format).

### Consumers

Three consumer workers, one per topic. Each:
- Reads from DMQ
- Batch collects events (configurable batch size, e.g. 1000)
- Bulk inserts to ClickHouse
- Commits offset after successful insert

---

## 7. ClickHouse Schema

### combat_events

```sql
CREATE TABLE combat_events (
    match_id     UInt64,
    tick         UInt32,
    game_time    Float32,          -- seconds since horn
    event_type   LowCardinality(String),  -- 'damage','death','ability'
    attacker     LowCardinality(String),
    target       LowCardinality(String),
    ability      LowCardinality(String),
    value        Int32,            -- damage amount or 0
    gold_bounty  UInt32,
    is_hero_kill UInt8
) ENGINE = MergeTree()
ORDER BY (match_id, tick);
```

### economy_events

```sql
CREATE TABLE economy_events (
    match_id    UInt64,
    tick        UInt32,
    game_time   Float32,
    event_type  LowCardinality(String),  -- 'purchase','gold','net_worth'
    hero        LowCardinality(String),
    item        LowCardinality(String),
    gold_delta  Int32,
    net_worth   UInt32,
    gold_reason LowCardinality(String)   -- 'kill','creep','passive','roshan'
) ENGINE = MergeTree()
ORDER BY (match_id, tick);
```

### map_events

```sql
CREATE TABLE map_events (
    match_id    UInt64,
    tick        UInt32,
    game_time   Float32,
    event_type  LowCardinality(String),  -- 'ward','roshan','tower','barracks','courier'
    team        UInt8,                   -- 2=radiant, 3=dire
    hero        LowCardinality(String),
    ward_type   LowCardinality(String),  -- 'obs','sentry',''
    pos_x       Float32,
    pos_y       Float32,
    building    LowCardinality(String)
) ENGINE = MergeTree()
ORDER BY (match_id, tick);
```

---

## 8. Query API

Simple Go HTTP server (`chi` router) sitting on ClickHouse.

| Endpoint | Description |
|---|---|
| `GET /matches/:id/summary` | kill score, gold lead, objectives timeline |
| `GET /matches/:id/combat` | full combat event log, filterable by hero |
| `GET /matches/:id/economy` | gold graph per hero over time |
| `GET /matches/:id/map` | ward placements, objective events |
| `GET /heroes/:name/stats` | aggregate across all parsed matches |

---

## 9. Project Structure

```
dota-replay/
├── cmd/
│   └── dota-parse/
│       └── main.go          -- CLI entry point
├── internal/
│   ├── dem/
│   │   ├── reader.go        -- binary frame decoder
│   │   └── decompressor.go  -- snappy handling
│   ├── parser/
│   │   ├── bootstrap.go     -- pass 1: send tables, class info, string tables
│   │   ├── events.go        -- pass 2: game event + combat log extraction
│   │   └── entities.go      -- entity state tracking (net worth, positions)
│   ├── resolver/
│   │   └── names.go         -- handle → human name resolution
│   ├── model/
│   │   └── events.go        -- CombatEvent, EconomyEvent, MapEvent structs
│   ├── producer/
│   │   └── dmq.go           -- DMQ producer (wraps ~/dev/mq client)
│   └── consumer/
│       ├── combat.go
│       ├── economy.go
│       └── map.go
├── api/
│   └── server.go            -- query HTTP server
├── proto/
│   └── replay_event.proto   -- wire format for DMQ messages
├── clickhouse/
│   └── migrations/          -- .sql schema files
├── valve-protos/            -- git submodule or vendored copy of Valve protos
│   ├── demo.proto
│   ├── netmessages.proto
│   └── dota_usermessages.proto
└── go.mod
```

---

## 10. CLI Usage

```bash
# Parse and stream to DMQ
dota-parse replay.dem

# Parse and print NDJSON to stdout (no DMQ, good for debugging)
dota-parse replay.dem --dry-run

# Parse specific event types only
dota-parse replay.dem --events combat,economy

# Start query API (assumes ClickHouse is populated)
dota-parse --serve --port 8080
```

---

## 11. Build Phases

### Phase 1 — Core Parser (standalone, no infra)
- Binary `.dem` frame reader
- Snappy decompression
- Valve proto decoding
- Two-pass parse: bootstrap → events
- Name resolution from string tables
- CLI `--dry-run` mode: NDJSON to stdout
- **Milestone:** `dota-parse replay.dem --dry-run` prints readable kill feed

### Phase 2 — DMQ Integration
- Define `replay_event.proto` wire format
- DMQ producer in parser
- Three topics: combat / economy / map
- **Milestone:** events visible in DMQ via `mq-cli consume dota.combat`

### Phase 3 — ClickHouse Consumers
- ClickHouse running locally (Docker)
- Schema migrations
- Three consumer workers with batch insert
- **Milestone:** replay parsed, all events queryable in ClickHouse

### Phase 4 — Query API
- Go HTTP server with chi router
- All endpoints implemented
- **Milestone:** `curl /matches/:id/summary` returns meaningful stats

---

## 12. Known Hard Parts

| Problem | Why it's tricky | Approach |
|---|---|---|
| Entity handle resolution | Hero names are indices into string tables that update mid-game | Maintain live string table state during parse |
| Two-pass requirement | SendTables must be fully parsed before any entity events make sense | Bootstrap pass first, then event pass |
| Snappy decompression | High bit on cmd means payload is snappy-compressed | Strip bit, decompress before proto decode |
| Varint encoding | Source 2 uses zigzag varints in some places | Use proto library's built-in varint handling |
| Game time vs tick | Tick 0 is loading screen; horn is at a specific tick | Record horn tick from `dota_game_state` event, offset all times |
| Net worth via entities | Gold isn't in events — it's in entity state deltas | Sample entity state every N ticks |

---

## 13. Dependencies

```
google.golang.org/protobuf       -- Protobuf runtime
github.com/golang/snappy         -- Snappy decompression
github.com/go-chi/chi            -- HTTP router (query API)
github.com/ClickHouse/clickhouse-go/v2  -- ClickHouse driver
~/dev/mq/client                  -- DMQ producer (local)
```

---

*Created: 2026-03-28*
