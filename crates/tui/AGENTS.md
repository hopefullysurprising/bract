# tui

## TUI architecture

- View-stack navigation: `App` manages a `Vec<Box<dyn View>>`, pushing/popping views like a mobile navigation controller
- Each view owns its state, rendering, and key handling — the app only handles app-level actions (Quit) and delegates the rest
- Tree navigation is Miller columns (`ui/miller.rs`), built on Ratatui's `List` — the selected item reveals its children in the column to its right, unlimited depth
- Data model (`data/`) must stay free of Ratatui types — UI conversion happens in the view layer
- `crossterm` is re-exported by Ratatui — no direct dependency needed
- `View::handle_key()` returns `Option<ViewAction>` — `Some(Consumed)` prevents app-level key handling (critical for text inputs where `q` types a character, not quits), `None` falls through to app
- Form views receive an ancestor `Vec<Command>` (leaf → root) and render flag/arg sections per hierarchy level — this is framework-agnostic, not tied to Cobra's global flags concept
- In-app types (`Flag`, `Arg`, `FlagKind`) live in the data layer; conversion from parser types (`SpecFlag`, `SpecArg`) happens at the source boundary — never leak parser types into the UI

## Tool discovery

- Mise tools are discovered via `mise ls --json`, filtered to `active: true`
- Binary paths are resolved via `mise bin-paths TOOL@VERSION` — never derive binary names from tool keys (e.g. `aqua:smallstep/cli` → binary is `step`, not `cli`)
- Framework detection uses Go buildinfo introspection (`go_buildinfo.rs`): parse the `__go_buildinfo` / `.go.buildinfo` section from the binary, extract module dependencies, match against known frameworks (e.g. `github.com/spf13/cobra` → `CobraHelptext`)
- Classification pipeline: `mise ls` → `mise bin-paths` → scan dir for executables → `classify_binary()` per executable → create `Source` per match
- Each recognised tool becomes a separate `Source` instance — Mise is only the discovery mechanism
- Help invocation is wrapped via `mise exec -- <tool> --help` to ensure correct tool version
- Subcommand trees are built eagerly via recursive `--help` parsing during discovery (not lazy-loaded)
- `usage-lib` builder pattern (`SpecFlagBuilder`, `SpecCommandBuilder`, `SpecArgBuilder`) is used for programmatic `Spec` construction in parsers

## Known gotchas

- Styled text on highlighted rows: ensure foreground colors contrast with `highlight_style` background, or text becomes invisible.
- Go buildinfo: the mod_info blob contains 16-byte binary sentinels (start/end) that are NOT valid UTF-8 — strip them before converting to `str`
- Go buildinfo: only supports the inline format (`flagsVersionInl`, Go ≥1.18) — pre-1.18 binaries use pointer-based format which requires virtual address resolution
- Go buildinfo lists modules a binary links, not the framework it runs: packer lists Cobra but dispatches with mitchellh/cli. Confirm the dispatcher survived linking with `go_buildinfo::links_function`
- `goblin` Mach-O: `segment.sections()` returns `Result<Vec<(Section, SectionData)>>` — use `.ok()?` not `?` inside `Option`-returning functions
