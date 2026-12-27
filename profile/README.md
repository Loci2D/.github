# Loci2D

> **An authoritative, deterministic 2D multiplayer game server written in Rust — write your game rules in Lua and bring your own client engine.**
>
> *Read this in [Português (Brasil)](https://github.com/Loci2D/.github/blob/main/profile/README.pt-BR.md)*

<p>
  <a href="https://github.com/Loci2D/loci2d/blob/main/docs/guides/quickstart.md"><strong>Quickstart (15 min)</strong></a> ·
  <a href="https://github.com/Loci2D/loci2d/blob/main/docs/README.md">Docs</a> ·
  <a href="https://github.com/Loci2D/loci2d/blob/main/docs/guides/lua-scripting-api.md">Lua API</a> ·
  <a href="https://github.com/Loci2D/sdk-love2d">Love2D SDK</a> ·
  <a href="https://github.com/Loci2D/loci-arena">Loci Arena</a>
</p>

---

**Loci2D** makes building 2D multiplayer games approachable without sacrificing authority or determinism. Clients send *intentions* over UDP/Protobuf (e.g., move, cast an ability), while the Rust server owns the simulation, physics, and world state — with your game rules living in sandboxed Lua scripts.

### Why Loci2D?

- **Bring your own engine** — Open Protobuf-over-UDP protocol (`game_packets.proto`). Use an official SDK to skip writing netcode, or connect Godot, Love2D, Python, or your own custom client.
- **Game rules in Lua, not Rust** — Define health, teams, abilities, and win conditions in Lua scripts without touching or recompiling the server core.
- **Deterministic by design** — Fixed-point simulation enables bit-for-bit replays and fair, authoritative matches.
- **Multi-room ready** — Host a single room by default or multiple isolated rooms on a single UDP port (`--multi-room`).

---

## Ecosystem

| Repository | Role | Stack | Description |
| --- | --- | --- | --- |
| **[loci2d](https://github.com/Loci2D/loci2d)** | Core Engine | Rust · Lua | Authoritative, deterministic 2D multiplayer server and open Protobuf protocol. |
| **[sdk-love2d](https://github.com/Loci2D/sdk-love2d)** | Client SDK | Lua · LÖVE | Official Love2D SDK handling UDP transport, Protobuf, prediction, and snapshot interpolation. |
| **[loci-arena](https://github.com/Loci2D/loci-arena)** | First Game | Lua · LÖVE | First real multiplayer arena implementation built on `loci2d` and `sdk-love2d` *(early playtest prototype)*. |

---

## Get Started

1. **Run the server** — Follow the [15-Minute Quickstart](https://github.com/Loci2D/loci2d/blob/main/docs/guides/quickstart.md) using Docker or Cargo.
2. **Connect a client** — Drop in [`sdk-love2d`](https://github.com/Loci2D/sdk-love2d) for zero-netcode Love2D integration, or implement your own client against [`proto/game_packets.proto`](https://github.com/Loci2D/loci2d/blob/main/proto/game_packets.proto).
3. **See a real game** — Explore [`loci-arena`](https://github.com/Loci2D/loci-arena) to see server Lua scripts, character systems, and a live client working together.

---

### Who is this for?

Students building their first multiplayer game, game jam teams where each developer wants to use their preferred engine, and indie devs prototyping session-based 2D games (arenas, brawlers, co-op, party games) without months of networking infrastructure.
