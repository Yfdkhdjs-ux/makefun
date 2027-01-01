# Build log — Curling game (redacted)

Built with an AI coding agent for the make.fun "Make the best curling game" free bounty.
This log is a redacted summary of the build session: personal details, credentials,
private conversations and system instructions are omitted.

## Request
- Pick a free make.fun bounty and build the entry; no entry fees.
- Selected: "Make the best curling game" — a complete, original, offline
  desktop-browser curling game in HTML5/JavaScript.

## Design decisions
- Single self-contained `index.html`, no external dependencies, playable offline.
- 4 ends, 4 stones per side per end, real curling-style scoring.
- Drag-to-aim slingshot throwing with predicted trajectory and power bar.
- Curl slider; sweeping reduces friction and curl.
- Elastic stone-stone collisions; AI opponent or two-player mode.
- Touch, mouse and keyboard support; synthesized collision sounds; restart and
  in-game instructions.

## Verification
- Embedded JavaScript passed `node --check`.
- No external references in the file.
- Physics simulation checks matched the intended stopping point and curl drift.
- Human playtest recommended before final submission.

## Repository
- Game, README and MIT LICENSE published in the owner's public GitHub repository.
