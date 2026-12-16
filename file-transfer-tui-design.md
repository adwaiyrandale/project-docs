# Design Doc: Interactive File Transfer over the Internet (TUI)

**Status:** Draft v0.1
**Author:** Adwaiy
**Working name:** `zipline` (placeholder — pick something better)
**Language:** Rust

---

## 1. Overview

A CLI/TUI tool that lets two users transfer files directly over the internet using a short, human-readable code. Sender runs one command, receiver runs another with the code, and bytes flow.

```
$ zipline send ./quarterly-report.pdf
Code: 7-mango-saturn
Waiting for receiver...
```

```
$ zipline recv 7-mango-saturn
Receiving quarterly-report.pdf (12.4 MB)
[████████████████░░░░░░] 67%   8.3 MB/s   ETA 0:02
```

This is a learning project, not a product. Goals are weighted toward depth of understanding over feature breadth.

### Goals

- Reliable file transfer between two arbitrary internet hosts (any NAT topology)
- Short, shareable codes that work over voice/chat (no IPs or keys to copy)
- End-to-end encryption — the relay sees only ciphertext
- Direct peer-to-peer connection where possible, relay fallback otherwise
- TUI on both sides showing progress, throughput, ETA
- Resume interrupted transfers
- Single static binary, cross-platform (Linux, macOS, Windows)

### Non-goals (v1)

- Multi-recipient or group transfers
- File browsing / shared folders
- Cloud storage integration
- Streaming media or live pipes (only finite files)
- Mobile clients

### Inspirations / prior art

- **magic-wormhole** (Python) — invented the short-code UX and PAKE handshake
- **croc** (Go, schollz/croc) — relay-first, simpler model
- **iroh / sendme** (Rust, n0-computer) — production-quality NAT traversal in Rust, worth reading

`zipline` is closest in spirit to magic-wormhole but written in Rust, with a custom reliable transport over UDP for the learning value.

---

## 2. High-Level Architecture

Three components:

1. **Sender CLI** — opens the file, generates a code, registers with relay, waits for peer
2. **Receiver CLI** — takes the code, contacts relay, completes handshake, pulls bytes
3. **Relay server** — coordinates discovery, helps with NAT traversal, forwards bytes if direct connection fails

```
┌──────────┐         ┌─────────────┐         ┌──────────┐
│  Sender  │◀───────▶│    Relay    │◀───────▶│ Receiver │
└────┬─────┘         └─────────────┘         └─────┬────┘
     │                                              │
     │             direct (P2P, if possible)        │
     └──────────────────────────────────────────────┘
```

The relay is always involved in the **rendezvous** phase (matching peers by code, exchanging connection candidates). It is only involved in the **data** phase as a fallback when direct connection fails.

### Why a relay at all?

Two consumer machines behind home routers cannot accept inbound connections by default. They sit behind NAT, often without UPnP, sometimes behind CGNAT. Some kind of mutually-reachable rendezvous point is unavoidable. The relay is the cheapest possible such point: a small VPS that both peers can dial out to.

---

## 3. Connection Establishment

This is the most interesting part of the project and the place to spend most of the implementation effort.

### 3.1 Phases

```
1. Rendezvous       — peers find each other via shared code
2. Key agreement    — peers derive a shared session key (PAKE)
3. Path discovery   — peers exchange candidate addresses
4. Hole punching    — peers attempt direct UDP connection
5. Fallback         — if direct fails, relay forwards encrypted bytes
6. Data transfer    — chunked, acked, encrypted file payload
```

### 3.2 Rendezvous

Sender connects to relay over TCP+TLS, sends `ALLOCATE`. Relay returns a short code:

```
<nameplate>-<word1>-<word2>
e.g. 7-mango-saturn
```

The `nameplate` (small int, ~1-3 digits) is server-allocated and indexes the in-memory rendezvous slot. The two words are randomly drawn from a curated wordlist (PGP wordlist or similar — phonetically distinct, easy to pronounce). The words are entropy for the PAKE; without them, the code is guessable.

Receiver connects to relay, sends `CLAIM 7-mango-saturn`. Relay matches the nameplate and joins the two connections into a logical channel.

Nameplates expire (e.g. 5 min unused), are released after successful handshake, and a single nameplate cannot be claimed twice.

### 3.3 Key agreement (PAKE)

The relay should not be trusted with file contents. We need an end-to-end key that the relay does not learn. Standard PAKE: both sides input the full code, run **SPAKE2** (or **CPace**) over the relay channel, and derive a shared 256-bit key.

Why PAKE and not just "send a key with the code": PAKE is *zero-knowledge* — an attacker who guesses wrong learns nothing about the code, gets one shot per attempt, and a brute-forcing relay cannot offline-attack the small code space. With ~7500 words in PGP wordlist and 2 words = ~56M combos, PAKE makes online guessing the only attack and rate-limiting on the relay handles the rest.

Crate: `spake2` (Rust port of magic-wormhole's PAKE) or build on `ring` / `RustCrypto` primitives.

After PAKE, both sides have a shared key `K`. All subsequent messages — over relay or direct — are encrypted with an AEAD (e.g. ChaCha20-Poly1305) using subkeys derived from `K` via HKDF, with separate nonces per direction.

### 3.4 Path discovery & hole punching

Once the encrypted channel exists (over relay), peers exchange **candidate addresses**:

- LAN address(es) (in case both peers are on the same network)
- Server-reflexive address (public IP + port as observed by a STUN-like service, possibly the relay itself)
- Relay address (always works, used as fallback)

Each peer attempts connection to each of the other peer's candidates, in priority order: LAN first, then WAN with hole punching, then relay.

**UDP hole punching** (the hard part):

1. Both peers signal readiness via the relay channel
2. Relay coordinates a synchronized start (`START_AT t=now+500ms`)
3. At time `t`, both peers send UDP packets to the other's reflexive address
4. The first outbound packet from peer A creates a NAT mapping `A_priv → A_pub`. The first inbound packet from B arrives at A's NAT — if the mapping was created in time, NAT forwards it. Same on B's side.
5. Once a packet round-trips successfully, the direct path is "punched."

This works for **full-cone, restricted-cone, and port-restricted NATs** (~80% of consumer setups). It fails for **symmetric NATs**, where the NAT assigns a different external port per destination — peer B cannot predict which port to send to. Symmetric-to-symmetric is the unsolvable case; symmetric-to-cone usually works with **port prediction** (try a small range).

If hole punching fails after ~3 seconds, give up and use the relay as a forwarding proxy. Don't over-optimize this — relays exist precisely because hole punching isn't universal.

### 3.5 Why UDP, not TCP?

- TCP hole punching exists but is finicky, requires SO_REUSEADDR, and works on fewer NAT combinations
- We want a custom reliability layer for the learning value anyway
- QUIC (which is UDP-based) is a strong alternative if you don't want to write reliability from scratch — `quinn` crate gives you reliable, multiplexed, encrypted streams over UDP. Switch to QUIC in v2+ if reinventing reliability gets old.

**Decision:** v1 uses TCP-over-relay only (simplest possible thing). v2 adds custom reliable UDP for direct paths. v3 may swap to QUIC if maintenance burden of the custom protocol isn't paying for itself.

---

## 4. Wire Protocol

### 4.1 Framing

All messages on all channels (control + data) are length-prefixed:

```
┌──────────┬─────────┬──────────────┐
│ length   │ type    │ payload      │
│ u32 BE   │ u8      │ length bytes │
└──────────┴─────────┴──────────────┘
```

After the encrypted channel is established, the entire frame (except length prefix) is wrapped in an AEAD envelope:

```
┌──────────┬───────────┬──────────────┬────────┐
│ length   │ nonce     │ ciphertext   │ tag    │
│ u32 BE   │ 12 bytes  │ N bytes      │ 16 B   │
└──────────┴───────────┴──────────────┴────────┘
```

Nonce = 64-bit counter (per direction) + 32-bit random salt fixed per session. Counter must never repeat under a given key.

### 4.2 Control messages (relay channel)

| Type | Direction | Purpose |
|------|-----------|---------|
| `ALLOCATE` | client → relay | Request new code |
| `ALLOCATED` | relay → client | Returns nameplate + assigned channel id |
| `CLAIM` | client → relay | Receiver claims a code |
| `PEER_READY` | relay → client | Other side has joined |
| `PAKE_MSG` | client ↔ client (via relay) | SPAKE2 protocol message |
| `CANDIDATES` | client ↔ client | Address candidates list |
| `PUNCH_START` | relay → both | Synchronized hole-punch start signal |
| `PROMOTE` | client → client | Switch data channel from relay to direct |
| `BYE` | any | Graceful shutdown |

### 4.3 Data messages

After handshake, the sender pushes file metadata, then chunks:

| Type | Fields | Purpose |
|------|--------|---------|
| `FILE_META` | name, size, mtime, sha256 | One per transfer |
| `CHUNK` | seq u64, offset u64, data[] | A chunk of file data |
| `ACK` | seq u64 | Cumulative ack up to this seq |
| `NACK` | seq u64 | Request retransmit (for UDP transport) |
| `RESUME` | offset u64 | Receiver tells sender to start from here |
| `DONE` | sha256 verify | Sender signals last chunk; receiver verifies and replies |

Chunk size: **64 KiB**. Tradeoff — larger chunks reduce per-chunk overhead but worsen retransmit cost over UDP. 64 KiB is a reasonable default; revisit after benchmarking.

### 4.4 Reliability (UDP path only — v2)

Sliding-window protocol, similar to TCP but simpler:

- Send window of N chunks (start with N=64, ~4 MiB in flight)
- Receiver sends cumulative ACK every K chunks or every T ms
- Sender retransmits unacked chunks after RTO (start with RTO=2*RTT, exponential backoff)
- Selective ACKs (SACK-like) to avoid retransmitting already-received chunks after a loss
- Congestion control: start with simple AIMD over chunk count. Don't try to reimplement BBR.

If this gets painful, fall back to QUIC. The protocol design doesn't change much — QUIC streams just replace your reliability layer.

### 4.5 TCP path (v1)

Skip all the above. TCP gives reliability and ordering for free. Just send framed messages in order. The encryption layer is identical.

---

## 5. Security Model

### Threats in scope

- **Passive eavesdropper on the relay** — must not learn file contents or filenames
- **Malicious relay operator** — same; must not be able to MITM
- **Code shoulder-surfer** — someone who sees the code briefly should not get more than one online guess
- **Network attacker between client and relay** — TLS to relay protects the rendezvous metadata

### Threats out of scope

- **Compromised endpoint** — if the receiver's machine is owned, we can't help
- **Traffic analysis** — sizes and timing leak via the relay
- **Quantum adversaries** — classical PAKE only; revisit when post-quantum PAKEs mature

### Properties

- **End-to-end confidentiality:** AEAD with key derived from PAKE. Relay never sees plaintext.
- **End-to-end integrity:** AEAD tag per frame; final SHA-256 verification of the full file.
- **Mutual authentication:** Both peers prove knowledge of the code via PAKE. There is no other identity — `zipline` is anonymous by design.
- **Forward secrecy:** Code is one-shot, derived key is per-session. Compromising a future code doesn't help decrypt past transfers.

### Code length policy

A 1-2 digit nameplate + 2 random words ≈ 56M combinations. Relay rate-limits to e.g. 5 attempts per nameplate before invalidating. So an online attacker gets at most 5 guesses out of 56M — negligible. Don't shorten further without reanalyzing.

---

## 6. TUI Design

`ratatui` + `crossterm`. Both sender and receiver have similar layouts:

```
┌─ zipline ───────────────────────────────────────────────┐
│ Sending: quarterly-report.pdf (12.4 MB)                 │
│ Code:    7-mango-saturn                                 │
│ Peer:    198.51.100.42  (direct, hole-punched)          │
│ Cipher:  ChaCha20-Poly1305  (E2E encrypted)             │
│                                                         │
│ [████████████████████░░░░░░░░░░] 67%                    │
│                                                         │
│ Sent:    8.3 MB / 12.4 MB                               │
│ Speed:   8.3 MB/s   (peak 11.2 MB/s)                    │
│ ETA:     0:02                                           │
│ Chunks:  133 / 198   (0 retransmits)                    │
│                                                         │
│ [q] Cancel  [p] Pause  [v] Verbose                      │
└─────────────────────────────────────────────────────────┘
```

Verbose mode (`v`) adds a scrolling event log:

```
12:01:03  registered with relay (us-east-1)
12:01:07  peer joined: 7-mango-saturn
12:01:07  PAKE complete, session key derived
12:01:08  candidates: [LAN 192.168.1.42:55123, WAN 198.51.100.42:55123, RELAY]
12:01:08  hole punch attempt → 198.51.100.42:55123
12:01:09  direct path established (RTT 38ms)
12:01:09  starting transfer
```

State is held in a single `AppState` struct, updated by an async task receiving events on a `tokio::mpsc` channel from network/IO tasks. UI redraws at 30 FPS regardless of event rate.

---

## 7. Module Structure

Single workspace, multiple crates:

```
zipline/
├── Cargo.toml                  # workspace
├── crates/
│   ├── zipline-cli/            # binary: argument parsing, top-level orchestration
│   ├── zipline-tui/            # ratatui rendering, event loop, key handling
│   ├── zipline-core/           # transfer state machine, file IO, chunking
│   ├── zipline-proto/          # wire format, framing, message types
│   ├── zipline-crypto/         # PAKE, AEAD, key schedule
│   ├── zipline-net/            # transport: TCP-relay (v1) + reliable UDP (v2)
│   └── zipline-relay/          # binary: the relay server
└── docs/
    └── design.md               # this doc
```

Hard rule: `zipline-proto` and `zipline-crypto` have no async dependencies. Pure logic. Easier to fuzz, test, and reason about. The async lives at the edges in `zipline-net` and `zipline-cli`.

Key external crates:

- `tokio` — async runtime
- `ratatui` + `crossterm` — TUI
- `clap` — argument parsing
- `serde` + `bincode` — message serialization
- `spake2` — PAKE
- `chacha20poly1305` — AEAD
- `blake3` or `sha2` — file hashing
- `tracing` + `tracing-subscriber` — structured logs
- `quinn` — only if/when switching to QUIC

---

## 8. Phased Roadmap

Each phase ends with a working, demoable binary.

### Phase 1 — Walking skeleton (1 weekend)

- TCP server + two TCP clients
- No encryption, no codes, no NAT traversal
- Sender and receiver connect to relay by hardcoded address
- Transfer a file end-to-end with progress bar

Goal: prove the wiring works. Throw most of this code away later.

### Phase 2 — Codes and crypto

- Add `ALLOCATE`/`CLAIM` with nameplate + wordlist codes
- Wire up SPAKE2 handshake
- Encrypt all post-handshake traffic with ChaCha20-Poly1305
- File integrity check at the end (SHA-256 or BLAKE3)

### Phase 3 — Real TUI

- Replace println-style progress with ratatui
- Throughput, ETA, peak speed, chunk counter
- Verbose mode with event log
- Pause/resume keystroke handling

### Phase 4 — Direct paths

- STUN-like reflexive address discovery (just have the relay tell each client its observed `peer_addr`)
- Exchange candidates over the relay channel
- Try LAN-direct TCP connection first
- Fall back to relay if direct fails

### Phase 5 — UDP hole punching

- Custom reliable transport over UDP
- Sliding window, ACKs, RTO
- Synchronized hole-punch via `PUNCH_START`
- Fall back to TCP-relay if punching fails

### Phase 6 — Polish

- Resume support: receiver sends `RESUME offset=N` if it has partial file from previous attempt
- Multi-file / directory support (tar-stream on the wire)
- Self-hosted relay binary, deployable as a single static binary on a $5 VPS

### Stretch

- Web client for receiver (WASM + WebTransport)
- iroh-style relay mesh so a single relay isn't a SPOF
- Bandwidth caps, fairness across concurrent transfers on the relay

---

## 9. Open Questions & Risks

**Q: Custom reliable UDP vs QUIC?**
Custom UDP has more learning value, QUIC has more shippable value. Plan: build custom UDP in v2, evaluate after a month of real use. If maintenance dominates, swap to `quinn` and keep the framing/key-schedule layer on top.

**Q: Wordlist choice?**
PGP wordlist (256 phonetically distinct words, paired alternating odd/even syllables). 2 words = 16 bits of entropy + nameplate. Good enough with relay rate-limiting. Don't invent a new wordlist.

**Q: Relay abuse / fair use?**
A public relay will get used as a free file-laundering pipe. Mitigations: per-IP rate limit, total-bytes-per-day cap, max concurrent channels. Keep it a hobby project; don't host it as a service.

**Q: Symmetric NAT failure rate?**
~10-20% of connections will fall back to relay. Acceptable. Document it, don't try to be cleverer than iroh.

**Q: Resume after relay disconnect?**
On disconnect, both sides cache `(code, session key, last_acked_offset)`. Reconnect with the same code re-establishes the channel and resumes from offset. Session key TTL = 1 hour.

**Risk: Crypto mistakes.**
Don't roll your own primitives. Use `RustCrypto` crates. Get the nonce schedule reviewed before merging — nonce reuse with ChaCha20-Poly1305 is catastrophic.

**Risk: Scope creep.**
The core protocol + relay + TUI is already a substantial project. Resist adding GUI clients, mobile apps, web frontends until v1 is rock-solid.

---

## 10. Out of Scope (revisit later)

- Authenticated identities (account, contact list)
- Persistent inbox / async delivery
- Encrypted-at-rest storage on relay for offline receivers
- Differential transfer (only send changed bytes — rsync-style)
- Compression on the wire
- IPv6-only paths and Happy Eyeballs

---

## 11. Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-05-03 | Rust as the implementation language | Personal goal; ecosystem (tokio, ratatui, RustCrypto, quinn) is mature |
| 2026-05-03 | TCP-relay only for v1 | De-risk; build the rest of the system before tackling NAT traversal |
| 2026-05-03 | Custom reliable UDP for v2, not QUIC | Learning value; revisit if it stops being fun |
| 2026-05-03 | SPAKE2 over the relay for key agreement | Matches magic-wormhole; well-understood, available in Rust |
| 2026-05-03 | ChaCha20-Poly1305 AEAD | Fast in software, no patent issues, widely audited |

---

## Appendix A — Example session walkthrough

```
SENDER                     RELAY                     RECEIVER
  │                          │                          │
  │── TLS connect ──────────▶│                          │
  │── ALLOCATE ─────────────▶│                          │
  │◀──── ALLOCATED(7) ───────│                          │
  │                          │                          │
  │  user shares "7-mango-saturn" out of band           │
  │                          │                          │
  │                          │◀──── TLS connect ────────│
  │                          │◀──── CLAIM(7) ───────────│
  │◀── PEER_READY ───────────│── PEER_READY ───────────▶│
  │                          │                          │
  │── PAKE_MSG_1 ───────────▶│── PAKE_MSG_1 ───────────▶│
  │◀── PAKE_MSG_2 ───────────│◀── PAKE_MSG_2 ───────────│
  │  [both derive key K]                                │
  │                          │                          │
  │── enc(CANDIDATES) ──────▶│── enc(CANDIDATES) ──────▶│
  │◀── enc(CANDIDATES) ──────│◀── enc(CANDIDATES) ──────│
  │                          │                          │
  │  attempt direct paths in parallel...                │
  │  [LAN fails — different networks]                   │
  │  [WAN hole-punch succeeds via 198.51.100.42:55123]  │
  │                          │                          │
  │═════════════ direct UDP path ═══════════════════════│
  │                                                     │
  │── enc(FILE_META) ──────────────────────────────────▶│
  │── enc(CHUNK seq=0) ────────────────────────────────▶│
  │── enc(CHUNK seq=1) ────────────────────────────────▶│
  │   ...                                               │
  │◀── enc(ACK seq=63) ─────────────────────────────────│
  │   ...                                               │
  │── enc(DONE sha256=...) ────────────────────────────▶│
  │◀── enc(VERIFIED) ───────────────────────────────────│
  │                                                     │
  │  TUI shows ✓, both processes exit                   │
```
