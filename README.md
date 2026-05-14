# HIT Tracker

A lightweight CLI and future PWA for tracking High Intensity Training (HIT) workouts. Built on SQLite (via `sql.js`) so it runs anywhere Node.js does — including Android/Termux — with zero native compilation.

## Why this exists

HIT training logs are simple in structure but dense in meaning. A spreadsheet or PDF quickly becomes unwieldy. This tool treats your workout history as a real database: queryable, exportable, and ready for analytics.

## Current Features

- **Import from PDF** — Parse `pdftotext -layout` dumps in `{load}/{reps}` format
- **Log workouts** — Add or update any exercise across any cycle
- **Progression tracking** — View per-exercise history with volume calculations and trend arrows (↑ ↓ →)
- **Cycle overviews** — See all workouts in a cycle, grouped by category
- **Notes** — Attach context to cycles (pain, sleep, diet, etc.)
- **Aggregate stats** — Max load, max volume, and top single set across all history
- **Export** — JSON or CSV for spreadsheets and backup

## Roadmap

| Priority | Feature |
|----------|---------|
| High | Web interface / PWA with analytics views (volume charts, load curves) |
| High | Progression alerts ("Squats volume dropped 3 cycles in a row") |
| Medium | Exercise templates and workout planning |
| Low | Server sync for multi-device access |

## Quick Start

```bash
git clone <repo>
cd hit-tracker
npm install

# Initialize the database
node cli.js init

# Import your existing data
node cli.js import /path/to/HIT-layout.txt

# Start logging
node cli.js log "Squats" 11 115/10
node cli.js note 11 "Felt strong, good depth"
```

## CLI Reference

```
init                          Initialize the database
import [file]                 Import workouts from a PDF text dump
add-exercise <name> [cat]     Add a new exercise (category: Upper | Lower)
log <exercise> <cycle> <l/r> [note]   Log or update a workout
show exercise <name>          Show progression for an exercise
show cycle <n>                Show all workouts in a cycle
list exercises [category]     List exercises
list cycles                   List cycles with notes
note <cycle> <text>           Add/update a note on a cycle
delete <exercise> <cycle>     Delete a workout entry
stats                         Show aggregate statistics
export [json|csv]             Export all data
```

## Examples

```bash
# View squats progression with volume trends
node cli.js show exercise squats

# Full cycle overview
node cli.js show cycle 6

# Add a new exercise mid-program
node cli.js add-exercise "Hack Squat" Lower

# Export to CSV for spreadsheet analysis
node cli.js export csv
```

## Data Model

| Table | Purpose |
|-------|---------|
| `exercises` | Name & category (Upper / Lower / Uncategorized) |
| `cycles` | Cycle number & free-form notes |
| `workouts` | Exercise × Cycle junction with load (kg), reps, and optional note |

## Architecture

- **Pure JavaScript** — Uses `sql.js` (SQLite compiled to WASM). No native binaries, no `node-gyp`, no platform headaches.
- **Portable database** — `hit.db` is a standard SQLite file. Open it in any SQLite viewer.
- **Parser included** — `parser.js` handles layout-preserved PDF text dumps and extracts `{load}/{reps}` pairs automatically.

## Installation

### Local (recommended)

```bash
npm install
node cli.js <command>
```

### Global (optional)

```bash
npm link
hit <command>
```

## Development

This is the source of truth. The original PDF has been retired; all future data lives in `hit.db` and is managed through the CLI (and eventually the PWA).

## License

MIT
