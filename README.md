# Guidance Capture System (GCS)

A lightweight system for automatically detecting and persisting user preferences, corrections, and behavioral directives across AI-assisted coding sessions.

## What It Does

GCS silently analyzes each user prompt to determine if it contains reusable guidance — things like coding style preferences, tooling choices, communication style, or workflow conventions. When guidance is detected, it's captured in `GUIDANCE.md` so it carries forward into future interactions.

## How It Works

1. **Detection** — Each prompt is analyzed for generalizable preferences, corrections, or directives.
2. **Deduplication** — New guidance is checked against existing entries to avoid redundancy.
3. **Conflict Resolution** — If new guidance conflicts with an existing entry, the latest guidance wins.
4. **Persistence** — Guidance is saved as concise, categorized entries in `GUIDANCE.md`.

## Files

- `CLAUDE.md` — System instructions that define the guidance capture behavior.
- `GUIDANCE.md` — The living document where captured guidance is stored.

## Usage

Drop `CLAUDE.md` into any project root where you use Claude Code. Guidance will be captured automatically as you work.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
