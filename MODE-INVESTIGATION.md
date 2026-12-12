# Mode investigation — starting map

Fork notes for inspecting the input-mode design. Line numbers are from
`13d020e75` (upstream `main`, 2026-12-12) and will drift; the symbol names are
the stable part.

## The identity of a mode

| Location | What it is |
| -------- | ---------- |
| `zellij-utils/src/data.rs:1996` | `pub enum InputMode` — 15 variants, derives `Copy, Hash, Ord, EnumIter, ValueEnum, Serialize/Deserialize` |
| `zellij-utils/src/input/keybinds.rs:11` | `pub struct Keybinds(pub HashMap<InputMode, HashMap<KeyWithModifier, Vec<Action>>>)` — the key table keyed by the enum |
| `zellij-utils/src/data.rs:2846` | `pub struct ModeInfo { mode, base_mode, keybinds, style, … }` — what plugins receive |
| `zellij-utils/src/plugin_api/input_mode.proto:9` | the same enum across the WASM boundary, fixed numbers 0–14 |

## Routing: what a mode does to a key

| Location | What it does |
| -------- | ------------ |
| `zellij-utils/src/input/keybinds.rs:70` | `default_action_for_mode()` — `Locked`/`Normal` → `Action::Write` (bytes to terminal); `RenameTab`/`RenamePane`/`RenameSession` → name-input actions; `EnterSearch` → `SearchInput`; everything else → `Action::NoOp` |
| `zellij-server/src/route/popup_keys.rs:147` | `actions_for_key()` — called for every key event; looks up `Keybinds` for the current mode, falls back to `default_action_for_mode()` |
| `zellij-server/src/route.rs:562` | `Action::SwitchToMode { input_mode }` handling |

## Where a mode is parsed, and why config alone cannot add one

| Location | What it does |
| -------- | ------------ |
| `zellij-utils/src/kdl/mod.rs:6179` | `parse_bind_blocks()` — each keybind child block name is parsed with `InputMode::from_str`; unknown names produce `Invalid mode: '<name>'` (lines 6197, 6234) |
| `zellij-utils/src/kdl/mod.rs:537` | `SwitchToMode` action parsing — also `InputMode::from_str` |
| `zellij-utils/src/input/config_blocks.rs:65` | `SHARED_BLOCKS`; `shared_block_modes()` at ~887 expands `shared_except`/`shared_among` using `InputMode::iter()` |
| `zellij-utils/src/input/config_blocks.rs:963`, `:1105` | further `InputMode::iter()` loops (validation / config-editor helpers) |

`InputMode::iter()` is the “all modes” enumerator; a runtime registry would have
to replace it at every call site (`grep -rn 'InputMode::iter()' --include='*.rs' .`).

## The bar groups

| Location | What it does |
| -------- | ------------ |
| `default-plugins/bars/src/mode_hints.rs:14` | `mode_label(mode)` → `format!("{:?}", mode).to_uppercase()` — the group label |
| `default-plugins/bars/src/compact_bar/keybind_utils.rs:74` | `find_predetermined_actions()` — hardcoded predicate list per mode |
| `default-plugins/bars/src/compact_bar/keybind_utils.rs:279` | `get_tooltip_entries()` — tooltips use the same predicates |
| `default-plugins/bars/src/main.rs:46` | `"mode-hints"` → `Role::ModeHints` (the 0.46 floating-hints bar) |
| `default-plugins/configuration/src/page.rs:247` | `mode_label(&str) -> Option<&'static str>` — a second hardcoded mode-name table in the config editor |

## Reading order

1. `InputMode` enum and its derives.
2. `Keybinds` map and `default_action_for_mode()` — the behavior split.
3. `parse_bind_blocks()` and `SwitchToMode` — the config boundary.
4. `actions_for_key()` — the per-keystroke hot path.
5. `find_predetermined_actions()` — why `Run` bindings never show in the bar.
6. `input_mode.proto` — the plugin contract.

## Experiments that make the coupling visible

- Add a variant to `InputMode` and run `cargo check --workspace`: the compiler
  lists every exhaustive `match` and every construction site.
- Put `keybinds { tools { bind "x" { NewTab; } } }` in a config and run
  `zellij -c <file> setup --check`: `Invalid mode: 'tools'`.
- Add a `bind "m" { Run … }` to `tab { }` and look at the bar: the key works, the
  hint does not appear, because `find_predetermined_actions()` does not know it.

## Build and run notes

- Toolchain is pinned by `rust-toolchain.toml` (1.95.0 at this commit). On this
  machine `cargo` and `rustc` from `PATH` are Homebrew 1.99.0 (via the `mbx`
  shim) and the environment sets `RUSTUP_TOOLCHAIN=1.96.0`, which overrides the
  file pin. The workspace requires `rust-version = "1.95"`, so 1.99.0 compiles
  it; the pin matters for CI reproducibility, not for inspection.
- Build needs `protoc` (installed: `/opt/homebrew/bin/protoc`).
- VS Code: recommended extensions are rust-analyzer, CodeLLDB, Even Better TOML.
  Tasks include workspace check, utils check, tests, clippy, fmt.
- Dependencies are prefetched; `CARGO_NET_OFFLINE=true cargo check -p zellij-utils`
  succeeds, so rust-analyzer works without network.
- Direct cargo network access works when someone is at the desk. The first
  prefetch attempt stalled with `transferred 0 bytes` / `SSL connection timeout`
  while the machine was unattended; Little Snitch is running and asks for new
  processes. After approval, `cargo search serde` and `cargo update --dry-run`
  complete in ~6 s. If a fetch stalls again while unattended, approve the Little
  Snitch prompt (or allow `cargo` / `rustc` / `rust-analyzer` once) and retry.
- The `zellij (debug, isolated socket dir)` launch config sets
  `ZELLIJ_SOCKET_DIR=/tmp/zellij-inspect`, so a debug session does not collide
  with running sessions.
- Zellij is client + server; the server is the same binary started with
  `--server`. Use the attach configuration or `pgrep -fl 'zellij.*--server'`
  (task “zellij: running server processes”) to find it.
