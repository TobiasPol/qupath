# qupath-rs

Lives in `qupath-rs/` of a personal fork of qupath/qupath; run all commands from this directory. Never open pull requests against qupath/qupath: its AI_POLICY.md does not accept AI-generated code. In a fork, `gh pr create` can pick the parent as its base, so always pass `--repo TobiasPol/qupath`.

A Rust/egui reimplementation of QuPath's core: a whole-slide image viewer with
annotation tools, object hierarchy, cell detection, measurements and QuPath
project/GeoJSON compatibility. fastframe supplies fonts, text rendering, icons,
palettes, logging and atomic saves.

## Commands
- `cargo run --release -- [image|project.qpproj|objects.geojson]`: start the app
- `cargo run --release -- mcp`: MCP server on stdio for AI agents (no window)
- `cargo test --release`: run the tests
- `cargo clippy --all-targets -- -D warnings`: lint
- `cargo fmt`: format (`rustfmt.toml`: max width 140)
- `scripts/check-sizes.sh`: no file over 300 lines, no function over 50 lines
- `cargo run --release --bin make-test-slide -- out.ome.tif`: synthetic H-DAB slide
- `scripts/bundle-macos.sh`: `dist/QuPath-rs.app`

## Architecture
`docs/ARCHITECTURE.md` has the details and the QuPath parity table. egui/eframe is patched to crmne's egui/winit
forks, as fastframe requires (`Cargo.toml`, `[patch.crates-io]`), so update them together. Menus, shortcuts and the
command list all derive from one command table in `src/app/`.

Conventions:
- Long work runs in `Tasks` (background threads with progress); the UI thread never blocks on disk. Use `AppState::writer` (fastframe `Writer`) for saves from the UI thread; `fastframe_file::write` panics there in debug builds.
- Every hierarchy change takes an undo checkpoint and records a workflow step with the equivalent QuPath script line.
- Keep measurement names identical to QuPath's (`Nucleus: Area µm^2`, `Num Positive`, …).
- Verify UI changes with `QUPATH_RS_AUTOMATION` screenshots (see `src/app/automation.rs`).
- Agent tools: add a `const` `Tool` in `src/agent/tools/<area>.rs` and list it in that file's `tools()`. Edit/Delete tools are saved to the project automatically. Errors should say what to call next. Keep plugin docs (`plugin/README.md`, the skill) in step. In MCP mode stdout is the protocol channel, so never print to stdout.
