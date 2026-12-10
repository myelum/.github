<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-light.svg">
    <img alt="myelum" src="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg" width="84" height="84">
  </picture>

  <h1>myelum</h1>
  <p><strong>Local-first Rust tools for AI coding agents and native desktop workflows.</strong></p>
  <p>
    <a href="https://github.com/myelum/myelum"><strong>Start here: myelum/myelum</strong></a> ·
    <a href="https://github.com/myelum/myelum/blob/main/docs/BENCHMARKS.md">Benchmarks</a> ·
    <a href="https://github.com/myelum/myelum/blob/main/docs/USER-GUIDE.md">User Guide</a> ·
    <a href="https://github.com/myelum/navo/releases">Navo Releases</a>
  </p>
</div>

---

## Start here: [myelum/myelum](https://github.com/myelum/myelum)

Local memory and token-budgeted code context for AI coding agents, shipped as one Rust binary with no cloud required. It combines a per-repo SQLite invariant ledger (`memory`), deterministic `tree-sitter` AST context packing and CI log slicing (`lens`), and optional System-1 routing/reranking (`reflex`).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/myelum/main/docs/assets/myelum-overview-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/myelum/main/docs/assets/myelum-overview-light.svg">
    <img alt="Without myelum vs With myelum overview" src="https://raw.githubusercontent.com/myelum/myelum/main/docs/assets/myelum-overview-dark.svg" width="100%">
  </picture>
</p>

- **Measured context lift**: `36%` to `46%` fewer prompt tokens across 8 tested models in isolated A/B coding tasks (`29%` to `40%` lower Claude API cost, equal quality on Sonnet and Opus; full results and wall-time trade-offs in [`docs/BENCHMARKS.md`](https://github.com/myelum/myelum/blob/main/docs/BENCHMARKS.md)).
- **Sub-10 ms offline core**: `0.78 ms` native `hook match`, `2.8-3.7 ms` read-only SQLite boot, `8.4 ms` AST context packing, and `< 2 ms` Stage-0 CI log slicing with zero ML and zero network.
- **Zero-egress and air-gapped builds**: `.engram/no-egress`, `MYELUM_OFFLINE=1`, `DECIDE_OFFLINE=1`, and `--offline` fail closed before any socket dial; `--no-default-features` strips `myelum-reflex` and all HTTP/TLS crates at compile time (`0` in `cargo tree`).
- **Verified**: `1,391` Rust tests + `26` Python adapter tests, `#![forbid(unsafe_code)]` across `core`/`lens`/`reflex`/`cli`, dual-licensed `MIT OR Apache-2.0`.

---

## Repositories

### Coding Agent Infrastructure

| | Repository | Purpose | Stack |
| :-: | :--- | :--- | :--- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-light.svg"><img alt="myelum" src="https://raw.githubusercontent.com/myelum/.github/main/assets/myelum-dark.svg" width="24" height="24"></picture> | **[myelum](https://github.com/myelum/myelum)** *(Recommended entry point)* | Single multi-call Rust binary unifying memory, AST packing, CI slicing, hooks, MCP, and optional routing | Rust · SQLite · Tree-sitter · MCP |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/valence-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/myelum/.github/main/assets/valence-light.svg"><img alt="valence" src="https://raw.githubusercontent.com/myelum/.github/main/assets/valence-dark.svg" width="24" height="24"></picture> | **[valence](https://github.com/myelum/valence)** | Pure-integer, zero-dependency, sub-millisecond Rust code defect risk engine (`51.6 KiB` / `7.6 KiB` frozen models + bit-exact CUDA `sm_89`) | Rust · Zero-Dep · CUDA |
| · | **[agents-rules](https://github.com/myelum/agents-rules)** | Reusable engineering rules, playbooks, skills, and lint/sync tooling for multi-harness coding agents | Markdown · Python |
| · | **[ci](https://github.com/myelum/ci)** | SHA-pinned reusable GitHub Actions workflows for Rust Linux/Windows gates, hygiene, and SLSA releases | GitHub Actions · Python |

*Standalone component repositories already unified inside `myelum`: [engram](https://github.com/myelum/engram) (SQLite ledger + MCP), [engram-lens](https://github.com/myelum/engram-lens) (AST packer + CI slicer), and [engram-reflex](https://github.com/myelum/engram-reflex) (System-1 decision gate). New users only need [myelum/myelum](https://github.com/myelum/myelum).*

### Native Desktop Instruments

| | Instrument | Purpose | Stack |
| :-: | :--- | :--- | :--- |
| <img alt="navo" src="https://raw.githubusercontent.com/myelum/.github/main/assets/navo.svg" width="24" height="24"> | **[navo](https://github.com/myelum/navo)** | Keyboard-first native Windows file manager built on a real-time index (`v1.0.2` pre-release) | Rust · GPUI |
| <img alt="vane" src="https://raw.githubusercontent.com/myelum/.github/main/assets/vane.png" width="24" height="24"> | **[vane](https://github.com/myelum/vane)** | Sub-10 ms global desktop launcher and instant search companion over `navo-index` | Rust · GPUI |
| <img alt="sidewise" src="https://raw.githubusercontent.com/myelum/.github/main/assets/sidewise.svg" width="24" height="24"> | **[sidewise](https://github.com/myelum/sidewise)** *(archived)* | Native folder, file, and Git diff/merge viewer (now embedded in `navo`) | Rust · GPUI |

---

## Principles

- **Local-first, no cloud lock-in**: Single binaries, auditable on-disk SQLite state, no mandatory daemons, telemetry, or vendor accounts.
- **Deterministic and bounded**: Explicit token/byte budgets, duplicate-key-rejecting schemas, and verified AST/file evidence instead of heuristic guessing.
- **Air-gapped and fail-closed**: Compile-time HTTP isolation (`--no-default-features`) and `.engram/no-egress` sentinels enforced before key reads or network dials.
- **Transparent**: Built and steered by the author using AI coding harnesses (primarily Antigravity, alongside Codex and Claude) with adversarial cross-model reviews and automated test gates.
