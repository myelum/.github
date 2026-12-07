<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-light.svg">
    <img alt="Myelum" src="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg" width="88" height="88">
  </picture>

  <h1>myelum</h1>
  <p><strong>Fast-conduction, local-first Rust infrastructure for coding agents and native developer instruments.</strong></p>
  <p>
    <a href="https://github.com/myelum/myelum"><strong>Flagship: myelum/myelum</strong></a> ·
    <a href="https://github.com/myelum/myelum/blob/main/docs/ARCHITECTURE.md">Architecture</a> ·
    <a href="https://github.com/myelum/myelum/blob/main/docs/USER-GUIDE.md">User Guide</a> ·
    <a href="https://github.com/myelum/navo/releases">Navo Releases</a>
  </p>
</div>

---

## Flagship: [myelum/myelum](https://github.com/myelum/myelum)

One unified Cargo workspace and multi-call Rust binary for coding-agent context engineering. Combines persistent SQLite project memory, deterministic tree-sitter AST context packaging, and optional System-1 pre-flight routing behind a strict compilation firewall.

```mermaid
flowchart LR
  CLI["myelum multi-call CLI (argv[0]: myelum / engram / engram-lens / decide)"]
  MEM["myelum-memory (SQLite ledger + impact --blast + MCP, 0 HTTP)"]
  LENS["myelum-lens (AST pack + ci-slice + bounded reads, 0 HTTP / 0 ML)"]
  REF["myelum-reflex (Optional System-1 route / rerank / extract, sole ureq crate)"]
  CORE["myelum-core (myelum.toml + .engram/no-egress + path redaction)"]

  CLI --> MEM
  CLI --> LENS
  CLI -. "default feature: reflex" .-> REF
  CLI --> CORE
  MEM --> CORE
  LENS --> CORE
  REF --> CORE
```

- **Measured context lift**: `-32.9%` to `-72.3%` prompt tokens and `1.01x` to `2.30x` end-to-end wall speedup across 8 verified coding A/B suites (including full preprocessing time).
- **Deterministic Rust core**: `4.1 ms` blast-radius graph on 48K-LOC CLI (`28.5 ms` on 851K-LOC monorepo), `-97.78%` CI log compression (`< 2 ms`), and `5-16 ms` AST skeleton packing (`-63.5%` to `-76.7%` tokens) with zero ML and zero network.
- **Provider-agnostic & BYOK**: Works out of the box with OpenRouter ZDR, Gemini Decisions, any `openai-compatible` `/v1/chat/completions` API (OpenAI, corporate/Copilot gateways, OpenRouter Chat), and keyless local servers (Ollama, `llama-server`, vLLM on `127.0.0.1`), all configured in one `myelum.toml` `[reflex]` section.
- **Air-gapped by construction**: `cargo install --path crates/myelum-cli --locked --no-default-features` strips `myelum-reflex` and all HTTP/TLS crates completely (`0` `ureq`/`rustls`/`webpki`/`reqwest`/`hyper` in `cargo tree`).
- **Fail-closed zero-egress**: `.engram/no-egress`, `MYELUM_OFFLINE=1`, `DECIDE_OFFLINE=1`, and `--offline` block outbound network calls before any key read or socket dial.
- **Verified quality**: `1,183` Rust tests + `26` Python adapter tests, `#![forbid(unsafe_code)]` across `core`/`lens`/`reflex`/`cli`, dual-licensed `MIT OR Apache-2.0`.

---

## Agent Infrastructure

| | Instrument | Role | Stack |
| :-: | :--- | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-light.svg"><img alt="myelum" src="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg" width="24" height="24"></picture> | **[myelum](https://github.com/myelum/myelum)** *(Flagship)* | Unified Rust workspace & multi-call binary (`preflight`, `pack`, `config`, `doctor` + `engram`/`engram-lens`/`decide` symlinks) | Rust · SQLite · Tree-sitter · MCP |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-light.svg"><img alt="engram" src="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-dark.svg" width="24" height="24"></picture> | **[engram](https://github.com/myelum/engram)** | Standalone auditable SQLite Merkle memory, tickets, fenced leases, `impact --blast`, `preflight-diff` & stdio MCP | Rust · SQLite · MCP |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-lens-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-lens-light.svg"><img alt="engram-lens" src="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-lens-dark.svg" width="24" height="24"></picture> | **[engram-lens](https://github.com/myelum/engram-lens)** | Standalone deterministic AST context packer (`pack`), Stage-0 CI log slicer (`ci-slice`), and bounded read/check CLI | Rust · `#![forbid(unsafe_code)]` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-reflex-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-reflex-light.svg"><img alt="engram-reflex" src="https://raw.githubusercontent.com/myelum/.github/main/assets/engram-reflex-dark.svg" width="24" height="24"></picture> | **[engram-reflex](https://github.com/myelum/engram-reflex)** | Standalone System-1 decision gate (`decide`) for fast routing, reranking, ZDR extraction & single-call `batch-preflight` | Rust · `#![forbid(unsafe_code)]` |

## Native Developer Instruments

Live suite roadmap: [roadmaps.erzago.duckdns.org](https://roadmaps.erzago.duckdns.org/)

| | Instrument | Role | Stack |
| :-: | :--- | :--- | :--- |
| <img alt="navo" src="https://raw.githubusercontent.com/myelum/.github/main/assets/navo.svg" width="24" height="24"> | **[navo](https://github.com/myelum/navo)** | Keyboard-first native file manager built on a shared real-time index (`navo-index`, `v1.0.1` pre-release) | Rust · GPUI |
| <img alt="vane" src="https://raw.githubusercontent.com/myelum/.github/main/assets/vane.png" width="24" height="24"> | **[vane](https://github.com/myelum/vane)** | Sub-10 ms global desktop launcher and instant search companion over `navo-index` | Rust · GPUI |
| <img alt="sidewise" src="https://raw.githubusercontent.com/myelum/.github/main/assets/sidewise.svg" width="24" height="24"> | **[sidewise](https://github.com/myelum/sidewise)** | Native folder, file, and Git ref comparison and merge tool (standalone & embedded) | Rust · GPUI |
| <img alt="braid" src="https://raw.githubusercontent.com/myelum/.github/main/assets/braid.svg" width="24" height="24"> | **braid** | Multi-repo Git fleet, GPU commit graph, worktrees & forge manager *(Wave 5)* | Rust · GPUI |

---

## Principles

- **Local-first, zero cloud lock-in**: Single binaries, auditable on-disk SQLite state, no mandatory daemons, telemetry, or vendor accounts.
- **Deterministic & bounded**: Explicit token/byte budgets, strict duplicate-key-rejecting schemas, and verifiable AST/file evidence over heuristic guessing.
- **Air-gapped & fail-closed**: Strict crate-level HTTP isolation (`--no-default-features`) and `.engram/no-egress` sentinels enforced before any key read or socket dial.
- **Native speed**: Compiled Rust, zero runtime bloat, measured end-to-end latencies.
