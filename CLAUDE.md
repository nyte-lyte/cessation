# Cessation — Claude Context

Full project memory is in the `memory/` directory. Read `memory/MEMORY.md` first — it is the index. Follow links to topic files as needed.

Key files for quick orientation:
- `memory/MEMORY.md` — master index of all context
- `memory/nirvana.md` — lifecycle engine, karma, reanimation, void
- `memory/inscribe.md` — **how to inscribe; the rules that protect the rare sats**
- `memory/todo.md` — pre-inscription checklist
- `memory/inscription_architecture.md` — on-chain structure
- `memory/testing.md` — what regtest does and does not verify; pre-inscription checklist
- `memory/tracker.md` — cessation-tracker site details
- `memory/data_mappings.md` — full uniform/data wiring reference

## Where notes go — when asked to "log" or "note" something

One home per kind of note. Put it there, edit the existing entry instead of appending a
new dated one, and tell the user which file it went in.

| what it is | where |
|---|---|
| current state of the collection (what is on chain, wallets, counts) | `memory/MEMORY.md` READ FIRST section |
| something still to do | `memory/todo.md` — and delete it there when done |
| a rule or procedure for inscribing, or a new piece's record | `memory/inscribe.md` |
| a test or regtest finding | `memory/testing.md` |
| a wallet fact | `memory/wallets.md` |
| lifecycle / karma / void design | `memory/nirvana.md` |
| a data → uniform mapping | `memory/data_mappings.md` |
| tracker site | `memory/tracker.md` |

If it fits none of these, ask rather than picking one. Never add "Done this session"
sections — git history records what was done. When a note stops being true, fix it in
place; do not leave it beside the correction.
