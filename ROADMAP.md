# TokenScope roadmap

TokenScope is a local-first analytics tool for AI coding usage.

## Phase 1: Web MVP
- Local Python service bound to loopback.
- Read-only Claude Code and Codex JSONL adapters.
- Normalize input, output, cached and reasoning token counts without double counting.
- Aggregate by day, model and session.
- Responsive browser dashboard and JSON export.
- Synthetic fixtures and parser tests.
- Never persist prompts, responses or source code.

## Phase 2: Desktop
- Package the shared web interface and local service for Windows, macOS and Linux.
- Background refresh, system tray and configurable log directories.
- SQLite persistence and incremental ingestion.

## Phase 3: Extensions
- Optional CLI, additional providers, opt-in synchronization and cost estimates.
- Clearly distinguish measured usage from estimated API-equivalent costs and provider-reported limits.

Provider log schemas may change. Unsupported fields must be reported as unavailable rather than inferred.
