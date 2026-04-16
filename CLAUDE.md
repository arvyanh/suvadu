# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Suvadu is a SQLite-backed shell history replacement written in Rust. It records every command with metadata (session, cwd, exit code, duration, executor type), provides TUI search/stats dashboards, and exposes a Model Context Protocol (MCP) server so AI agents (Claude, Cursor, etc.) can query shell history.

## Commands

```bash
make dev              # cargo run (development)
make test             # cargo test
make lint             # cargo fmt --check + cargo clippy
make install          # build release + install to /usr/local/bin
make release-patch    # bump patch version, push, publish to crates.io
```

Single test: `cargo test <test_name>` or `cargo test -p suvadu <test_name>`

## Architecture

### Data Flow

```
Shell Hook (zsh/bash) → executor detection → suv add → Repository → SQLite (~/.local/share/suvadu/history.db)
CLI/MCP request       → Command Handler  → Repository → TUI/JSON output
```

### Key Layers

**`cli.rs`** — clap-based CLI parsing, dispatches to all subcommands.

**`commands/`** — One file per feature (`search.rs`, `stats.rs`, `history.rs`, `tag.rs`, `alias.rs`, `session.rs`, `replay.rs`, `doctor.rs`, `settings.rs`). Each handler calls into the repository.

**`repository/`** — All SQLite access. Uses a `QueryFilter` struct for composable filtering (date range, exit code, executor, tag, text query). Sub-modules: `entries.rs`, `tags.rs`, `bookmarks.rs`, `notes.rs`, `aliases.rs`, `stats.rs`. `api.rs` defines the trait boundary used in tests.

**`db.rs`** — Schema management with versioning (`SCHEMA_VERSION = 5`), automatic migrations on startup, XDG-compliant path (`~/.local/share/suvadu/history.db`).

**`models.rs`** — Domain types: `Entry`, `Session`, `Tag`, `Bookmark`, `Note`, `ExecutorKind` (Human/Agent/Bot/IDE/CI/Programmatic/Unknown), `Stats`, `AliasSuggestion`.

**`config.rs`** — TOML config at `~/.config/suvadu/config.toml`, mtime-cached. Sections: search, shell, agent, redaction, exclusions, auto_tags, MCP.

**`hooks.rs`** — Generates zsh/bash shell hooks. Contains executor detection logic that classifies commands as human, agent (Claude Code, Cursor, Aider, etc.), IDE, or CI.

**`integrations.rs`** — Claude Code hook handlers (PostToolUse, UserPromptSubmit), Cursor, OpenCode, pi.dev integrations.

**`risk.rs`** — Regex-based command risk classification: None/Low/Medium/High/Critical.

**`redact.rs`** — Secret detection and redaction before storage.

### TUI Modules

- **`search/`** — Interactive fuzzy search (ratatui + crossterm). Sub-modules: `data.rs` (state), `input.rs` (keybindings), `render.rs`, `format.rs`.
- **`stats_ui.rs`** — Dashboard with heatmap, hourly distribution, executor breakdown.
- **`agent_ui/`** — AI agent dashboard: `dashboard.rs`, `stats.rs`, `prompts.rs`.
- **`settings_ui.rs`** — Interactive config editor.
- **`session_ui/`** — Session picker and timeline view.

### MCP Server (`mcp/`)

Implements the Model Context Protocol for AI agent access. `tools.rs` (15 tools) and `resources.rs` (7 resources) let Claude/Cursor query history, assess risk, browse prompts, and get session summaries. `server.rs` handles the stdio transport; `protocol.rs` defines JSON-RPC types.

## Conventions

- `QueryFilter` is the standard way to pass search parameters through the repository layer — extend it rather than adding new function signatures.
- Schema migrations go in `db.rs`; bump `SCHEMA_VERSION` and add a migration arm.
- New CLI subcommands: add variant to `cli.rs`, handler in `commands/`, wire up in `main.rs`.
- New MCP tools: add to `mcp/tools.rs` `handle_tool_call` match and register in the tools list.
