<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-light.svg">
    <img alt="Myelum" src="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg" width="84" height="84">
  </picture>

  <h1>myelum</h1>
  <p><strong>Fast-conduction, local-first Rust infrastructure for coding agents and native developer instruments.</strong></p>
</div>

---

## Agent Infrastructure

| | Instrument | Role | Stack |
| :-: | :--- | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-light.svg"><img alt="engram" src="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-dark.svg" width="24" height="24"></picture> | **[engram](https://github.com/trykA123/engram)** | Auditable local SQLite Merkle memory, tickets, fenced leases & tree-sitter L2 recall for AI coding harnesses | Rust · SQLite · MCP |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-reflex-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-reflex-light.svg"><img alt="engram-reflex" src="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-reflex-dark.svg" width="24" height="24"></picture> | **engram-reflex** | Sub-millisecond System-1 decision gate (`decide`) for fast tool & context routing *(staging)* | Rust · CLI + lib |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-lens-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-lens-light.svg"><img alt="engram-lens" src="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-lens-dark.svg" width="24" height="24"></picture> | **[engram-lens](https://github.com/trykA123/finrod)** | Bounded, read-oriented CLI lens for coding agents: search, ranged reads, Git state, PDF, HTTP probe & Cargo checks *(formerly `finrod`)* | Rust · `#![forbid(unsafe_code)]` |

## Native Developer Instruments

Live suite roadmap: [roadmaps.erzago.duckdns.org](https://roadmaps.erzago.duckdns.org/)

| | Instrument | Role | Stack |
| :-: | :--- | :--- | :--- |
| <img alt="navo" src="https://raw.githubusercontent.com/myelum/.github/main/assets/navo.svg" width="24" height="24"> | **[navo](https://github.com/trykA123/navo)** | Keyboard-first native file manager built on a shared real-time index (`navo-index`) | Rust · GPUI |
| <img alt="vane" src="https://raw.githubusercontent.com/myelum/.github/main/assets/vane.png" width="24" height="24"> | **[vane](https://github.com/trykA123/vane)** | Sub-10 ms global desktop launcher and instant search companion over `navo-index` | Rust · GPUI |
| <img alt="sidewise" src="https://raw.githubusercontent.com/myelum/.github/main/assets/sidewise.svg" width="24" height="24"> | **[sidewise](https://github.com/trykA123/sidewise)** | Native folder, file, and Git ref comparison and merge tool (standalone & embedded) | Rust · GPUI |
| <img alt="braid" src="https://raw.githubusercontent.com/myelum/.github/main/assets/braid.svg" width="24" height="24"> | **braid** | Multi-repo Git fleet, GPU commit graph, worktrees & forge manager *(Wave 5)* | Rust · GPUI |

---

## Principles

- **Local-first, zero cloud lock-in** — single binaries, auditable on-disk state, no mandatory daemons or accounts.
- **Deterministic & bounded** — explicit token/byte budgets, strict schemas, and verifiable evidence pointers over heuristic guessing.
- **Native speed** — compiled Rust, zero runtime bloat, measured end-to-end latencies.
