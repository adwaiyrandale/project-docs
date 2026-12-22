# Project Design Docs

An index of software designs, plans, and specifications. There is no application to run in this repository. Linked implementations live elsewhere and may differ from the original design.

| Document | Scope | Implementation |
| --- | --- | --- |
| [Audio fingerprinting](audio-fingerprinting-DESIGN.md) | Identify audio by matching spectral fingerprints | [audio-fingerprinting](https://github.com/adwaiyrandale/audio-fingerprinting) (C++); [sonic](https://github.com/adwaiyrandale/sonic) is a later Go implementation |
| [Dota 2 replay pipeline](dota-replay-DESIGN.md) | Parse replay events and feed them into a query pipeline | Design only; no implementation identified |
| [Internet file-transfer TUI](file-transfer-tui-design.md) | Interactive peer-to-peer file transfer from a terminal | Design only; no implementation identified |
| [Galaga-style TUI shooter](galaga-tui-DESIGN.md) | Terminal shooter with local co-op and a leaderboard | [starblast](https://github.com/adwaiyrandale/starblast) |
| [Starblast implementation plan](2026-05-06-starblast-plan.md) | Build phases from a minimal game loop through co-op and polish | [starblast](https://github.com/adwaiyrandale/starblast), the same project as the shooter design |
| [SIMD path tracer](go-simd-raytracer-DESIGN.md) | Go path tracer with SIMD-accelerated geometry traversal | [simd-raytracer](https://github.com/adwaiyrandale/simd-raytracer) |
| [Distributed message queue](mq-DESIGN.md) | A partitioned log, replication, and consumer groups | [mq](https://github.com/adwaiyrandale/mq) |
| [Payment gateway](payment-gateway-DESIGN.md) | Payment orchestration, reconciliation, and ledger design | [zapp](https://github.com/adwaiyrandale/zapp) is a later implementation of the same project idea |
| [Poker cash-game tracker](PLAN.md) | Shared game rooms, chip tracking, and settlement | [gamba](https://github.com/adwaiyrandale/gamba) |
| [Ton workout tracker](workout-app-spec.md) | Local exercise library, templates, and workout logging | [TonWorkout](https://github.com/adwaiyrandale/TonWorkout) (native iOS); [ton-workout-app](https://github.com/adwaiyrandale/ton-workout-app) (Expo prototype) |
