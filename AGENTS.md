# AGENTS.md

Guidance for coding agents working in `lume` (Rust pixel/ANSI terminal Markdown viewer and two-pane live editor).

## Commands

| Purpose | Command |
| --- | --- |
| Format check | `cargo fmt --check` |
| Lint | `cargo clippy --locked --all-targets -- -D warnings` |
| Tests | `cargo test --locked` |
| Static musl build | `./build.sh` |

## Repository layout

- `crates/lume-core/` — Markdown parsing, layout, and rendering core.
- `crates/lume-cli/` — Terminal UI / CLI binary crate.
- `scripts/`, `integrations/`, `docs/` — SSM packaging, integrations, and docs.

## Non-negotiable invariants

1. **Static musl binary**: keep builds self-contained with zero runtime Python/Mojo dependencies.
2. **Zero warnings & formatted**: every push must pass `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`, and `cargo test --locked`.
3. **No `ssm publish` in CI**: follow CMDS install-only SSM policy.
4. **License**: keep `Cargo.toml` and `LICENSE`/`COPYING` aligned on `LGPL-3.0-or-later`.
5. **Push target**: push to **`github main` only** (do not force-push or overwrite diverged GitLab dev history).
