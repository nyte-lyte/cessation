# Cessation — Project Memory

## READ FIRST — v3 is the collection (rewritten 2026-10-31)

**v3 was inscribed 2026-09-20 (pieces 0–30). Piece 31 followed on 2026-12-19. 32 pieces are live on Bitcoin.**
Anything describing an earlier state — v1, v2, "not inscribed yet", pieces on Omega
sats, the hot `ord` wallet as the inscribing wallet — is **wrong for the collection**.
Older topic files still carry some of it; where a file disagrees with this section, this
section wins. Re-checked on chain 2026-12-19: 32 children under the engine; the
engine sits at output 0 of piece 31's reveal (`131c926b…5a48:0`), in `ord-v3`.

```
engine  936f1fbe6eb8f3a88ca6b6efde96722124182518b2a713210dfcfdec06410f67i0
        Omega sat 1459982499999999 · 32 children · MUST stay in ord-v3
pieces  0-31 on consecutive Nakamoto sats 12425429610010 .. 12425429610041
        anchor blocks 967877 .. 967949 (0-30), 980846 (31)
cost    ~47,282 sat for the v3 run + 830 for piece 31 · 127 carriers locked in ord-cold
```

Full record in [inscribe.md](inscribe.md) §8c–§8e; per-piece log in `run_log.jsonl`;
engine id also in `ENGINE_ID.txt`.

**Open, both deferred by decision, not oversight:** the ord index backup
(inscribe.md §9) and the security pass (wallets.md) — `ord-v3`'s passphrase is a
placeholder string, and `ord-cold` and `ord` are unencrypted.

### State

- **Branch: `main`.** Other branches (`canvas-scaling-fix`, `zero-baked-engine`,
  `engine-v2-growable`) are history — do not work from them.
- **Engine: 83,444 bytes, md5 `b1ef3a96…8628`, carries no data at all**
  (0 `healthDataSets` references; `build.js` strips the DEV block that imports them).
  Each piece reads its own dataset from `/r/metadata/self` and discovers siblings via
  `/r/children`. **It cannot render anywhere without an ord server** — a copy on a
  normal website holds black. Proven, not theorised.
- **The engine is a root inscription** — no parent. v1/v2 are not its ancestors and
  are not in its sibling set.
- **There will not be a new engine** (creator, 2026-11-25). This one is final. Never
  propose a new engine as the fix for anything; work within what is inscribed.
- **Explorers without ord's `/r/` endpoints show the pieces black** — by design, the
  engine needs `/r/metadata` for its data. Verified 2026-11-25: ordiscan serves
  `/content/` but answers every `/r/` path 403, so pieces hold black there. ordinals.com
  renders them. Fixing ordiscan is up to ordiscan, not the engine.
- **Collection: 32 pieces**, 0–31, readings 2018-07-16 → 2026-12-17 (piece 31).
- **Seven test suites**, all green at inscription: engine_purity, scale,
  refresh_integrity, reanimation, newcomer, any_reading, boot.

### Wallets — full detail in [wallets.md](wallets.md)

| wallet | role | encrypted | balance after piece 31 |
|---|---|---|---|
| `ord-v3` | **inscribes v3; holds the engine permanently** | **yes** | 71,074 sat |
| `ord-cold` | storage: 127 locked Nakamoto carriers | no | 93,166 sat |
| `ord` | archive of the abandoned v1/v2 layers — never inscribe from it | no | 35,922 sat |

All three backed up to `~/wallet-backups/`; `ord-v3`'s is restore-verified. `ord` and
`ord-cold` have **no mnemonic recorded** — their `.dat` files are the only way back in.

### The next piece (32)

New reading every ~3 months; piece 31 was 2026-12-17, so piece 32 is due ~mid-March
2027. Same loop as piece 31, one piece at a time:

1. Add the reading to `data/health_data_sets.js`; run the test suites.
2. Rehearse on regtest first (`ord-env`) — a genuinely new reading is the one thing
   that can reach across and re-rank pieces already on chain. Regtest holds a
   mainnet-identical engine with pieces 0–31 (testing.md).
3. Mainnet: `handoff-piece.sh 32` (read the dry run's funding input; see
   inscribe.md §8e on spam) → confirm → `node inscribe.js 32 …` →
   `inscribe-piece.sh 32` → `verify-piece.sh` → append to `run_log.jsonl`.
4. `node sync-tracker.mjs --write` to regenerate the tracker's chain data.

ord must be level with bitcoind first (it drifts whenever the laptop sleeps). Rules
that protect the sats are in [inscribe.md](inscribe.md) §3 — 330 postage, never
`--no-backup`, one carrier in `ord-v3` at a time.

### Bugs found and fixed before v3 (audit 2026-09-12 → 09-19)

Canvas rendered at 300×200 (it shipped that way in v2); ECG rankings frozen to a baked
snapshot; reanimated pieces rendered flat colour; window resizes forked extra render
loops (60 → 497 draws/sec); a failed own-metadata fetch left a piece permanently black;
a flaky gateway could silently re-rank the whole collection; one malformed future
reading could corrupt every piece already on chain; and boot stopped drawing frame one
synchronously, so a hidden tab would render nothing.

**Every one of those passed the test suites at the time.** Two needed a browser, three
needed injected failures, one needed a test that boots the shipped bundle.


## What It Is
Generative art project inscribed on the Bitcoin blockchain. Each piece is derived from a specific health data snapshot (one ECG/lab reading, 2018 onward). The subject has a rare cardiomyopathy. The art visualizes the lifecycle and disease progression of a human life.

## Key Files
- `src/main.js` — Core JS: WebGL2 setup, health data processing, beam animation, uniform computation, lifecycle engine
- `src/shaders/fragment.glsl` — Fragment shader: background fields, electrolyte forms, lava lamp orbits, decay, hue drift
- `src/shaders/vertex.glsl` — Trivial fullscreen quad pass-through
- `data/health_data_sets.js` — the ECG+lab snapshots, one per piece, oldest first (31 as of 2026-09-18). **Source for `inscribe.js` metadata and dev mode only — not in the engine.**
- `data/decay_logic.js` — Blend, karma, drift, and collection influence functions (pure)
- `build.js` → `index_bundle.js` (the engine)
- `inscribe.js` — builds each piece's HTML + CBOR into `dist/`; `PIECE_CARRIERS` maps piece → Nakamoto sat (150 filled, consecutive)
- `inscribed_blocks.json` — which block each piece claimed. Guards against two pieces sharing a block.
- `test/` — the seven suites, plus `harness.mjs` and `liberation_model.mjs` (design instrument, not a test)

## Architecture
- Pure ES6 module + WebGL2. No dependencies. Dev runs from `index.html` over a local HTTP server using the baked data; the shipped bundle runs only under ord.
- Data flow: health snapshot → JS normalization → 40+ uniforms → fragment shader → rendered frame
- Deterministic: same Bitcoin hash tail + health dataset = same visual output (blockchain-verifiable)

## Six Beams (Electrolytes)
1. Nitrogen (BUN) — always present, breathing-modulated
2. Creatinine — always present, two-form
3. Sodium — arrival gate at ~20% lifespan
4. Chloride — arrival gate at ~60% lifespan
5. CO2 — halo/atmosphere, data-driven baseline (0.26–0.44)
6. Calcium — dual-lobe, data-driven baseline (0.06–0.30)

## Color System
- Glucose → hue, Potassium → saturation, eGFR → brightness (base palette)
- Layered background fields (identity, acid-base, electrolyte, inherited ancestor)
- Slow hue drift: 2–3°/year per field, imperceptible daily but meaningful over decades
- Ancestor field fades over piece lifespan (inheritance fades as individual emerges)

## Health Data
- Personal ECG + metabolic/kidney labs, one snapshot per piece, 2018 onward. The set grows with each new reading. Any fixed count in notes is the size on the day it was written, not a cap.
- Two disease processes: LVNC (cardiomyopathy) + Crohn's — but the metabolic panel is a cardiac med safety panel (kidney monitoring for heart meds), not a Crohn's panel. Everything is cardiac-context.
- ECG metrics drive: form angles, field drift tempos
- Lab percentiles drive: form radii, color vibrancy
- BUN/Creatinine ratio couples kidney forms spatially (disease = forms pull together)
- pAxis/rAxis/tAxis: min-max normalized. The 2025-03-26 outlier (148/143/142) compresses other datasets to lower range — percentile ranking was tried and reverted.

## Health Index
- Higher = healthier/calmer. Lower = more disease burden = more intense visually (sodium/chloride beams more pronounced).
- Weights: QTc inverted (0.30), eGFR (0.25), creatinine inverted (0.15), ventRate inverted (0.10), potassium (0.07), CO2 (0.07), QRS inverted (0.06)
- Excluded: glucose (drives hue already, noisy), qtInterval, nitrogen, calcium, pAxis/rAxis/tAxis, prInterval, sodium, chloride
- 2025-03-26 axis outliers — reason unknown, excluded from health index

## Bitcoin Blocktime — Foundation of the System
The Bitcoin block clock (~10 min average) is the heartbeat of the entire project. Every lifecycle event is block-native:
- **Lifespan** — derived from blockhash at inscription
- **Cessation** — occurs at a specific block height
- **Reanimation** — triggered by block detection; transition interpolates over one block window
- **Nirvana / void** — triggered when both partners' final cessation blocks are detected; same one-block transition window
- **Liberation threshold** — recomputed fresh from all sibling datasets at each block read
Nothing is wall-clock timed. No human triggers. The chain breathes and the pieces respond.

## Decay Model
- **No artificial brightness decay** — the data itself evolves over the lifetime (chronological drift, collection influence). That IS the decay.
- **Lifespan distribution**: triangular inverse CDF, min=3, max=100, mode=28. Skews young — median ~42 years, long tail to 100. Most pieces die before they "should." Same function in cessation main.js and tracker pieceUtils.ts.
- `driftMul` grows 0.5→1.3 with lifeFraction — movement amplitude increases with age
- Final cycle (liberated): late phase dissolves toward radial light instead of darkening

## Chronological Drift & Systemic Influence
- `activeDataSet` drives all rendering — computed per-frame, not the static snapshot
- **Chronological drift** (`getAgedDataset`): piece drifts forward through the real health timeline proportionally to collection size. Drift span = 20% of collection length.
- **Systemic collection influence** (`applyCollectionInfluence`): 5% pull toward collection average. New healthy pieces lift the collection; sick data pulls it down.
- `currentDataSetIndex` is the raw anchor; `activeDataSet` is what renders each frame.

## Composition
- **17-field data-driven anchor positions.** Each field's home position derived from two related physiological metrics.
- ECG fields: anchor x = own ECG metric, anchor y = related lab metric (e.g. fVR = ventRateNorm × glucose, fQTc = qtcPercentile × eGFR)
- Lab fields: anchor x = own lab percentile, anchor y = related metric (e.g. fGlu = glucose × eGFR, fBUN = nitrogenRadius × (1-eGFR))
- g^4, /wSum, sigma 0.12+0.07×ab, os=0.10, wobble=0.03, circular mean hue blend
- Beam arrival gates: Na/Cl present from birth at data-driven floor, grow at arrival gate
- Beam tempos: N by BUN (7-10s), Cr by PR (9-15s), CO2 by eGFR (12-20s), Ca by tAxis (18-30s)
- **Saturation `0.92+0.08*ab`**, **brightness `0.25+0.65*value`** (floor lowered from 0.35 to fix the "washed" look — a weighted blend can never go darker than its floor)
- **Design intent:** Disease progression = beauty. Healthy pieces = calm/restrained. Sick data = vivid/dramatic. The collection becomes more beautiful as the creator's health deteriorates.
- ECG fields still cluster warmer/darker than lab fields — accepted.

## Form Movement
- Lava lamp orbits: two superimposed sine frequencies. ECG values seed phases. driftMul grows 0.5→1.3 with age.
- BUN/Creatinine pull coupling (pull=0.12): disease pulls kidney forms together spatially.
- **`u_time` = seconds since inscription** (`Date.now()/1000 - inscriptionUnix`). Pieces are born at inscription and count forward — each load finds the piece mid-motion.
- All 6 beam phases pre-advanced from birth before the first draw; all six hash-seeded independently (none breathe in unison).
- `setHSBUniforms` ranks against the live sibling collection, not a baked array.

## Canvas Format & Display
- Aspect ratio: 3:2 (landscape, like 35mm film negative)
- UV correction: `uv = vec2((v_uv.x - 0.5) * aspect + 0.5, v_uv.y)` using u_resolution
- Frame: `clamp(8px, 8vmin, 80px)` solid black border, square container `min(100vw, 100vh)`
- `#canvas` needs explicit `width:100%;height:auto` — without it the element keeps a canvas's intrinsic 300×150 (the v2 bug)

## Collector Key Bindings (in the shipped engine)
- **F** — toggle fullscreen (canvas-container)
- **R** — toggle video recording (start/stop, saves .webm)
- **S** — save high-res PNG snapshot of current frame
- `recordCanvas(seconds)` console API preserved for timed recordings

## Console Debug API (dev only — stripped from the engine by build.js)
changeDataset(idx), nextDataset(), prevDataset()
setLifeFraction(0..1), clearLifeFraction(), timeWarp(f)
playPreview(speedYPS), stopPreview()
setInheritedHue(deg), resetInheritedHue()
setReanimation(0..1), setLiberated(bool), setVoidProgress(0..1)
getKarma(idxA, idxB), getBlend(idxA, idxB)

## Data Mappings
Full details in `memory/data_mappings.md`.
- QTc: most wired (Field 3 hue, form aspects, health index 0.30)
- ventRate: heartPace scales all field + form speeds; health index (0.10)
- eGFR: brightness, field sigmas, form radii; health index (0.25)
- glucose → hue, potassium → sat, eGFR → brightness (base palette)

## Ancestor Hue
- Fixed at inscription as the `hue` script attribute. Piece N uses piece N-1's glucose hue (`allInheritedHues[N]`); piece 0 uses its own.
- Two-field and blended approaches were tried and reverted — competed with the piece's own color identity.

## Collection Structure & Lifecycle
- Collection grows indefinitely — new piece every ~3 months as new ECG/lab data is taken, as long as the creator is alive. The collection is literally tied to continued survival.
- Lineage sequential: piece N inherits hue from piece N-1; piece 0 is genesis.
- Each piece claims its own Bitcoin block → distinct blockhash → distinct lifespan. Repeated hashTails are expected and accepted (inscribe.md §3.5b).
- **Piece 0 influences everything permanently** — always in the sibling list, always in percentile calculations.
- New inscriptions shift percentiles for all existing pieces automatically via `lcRefreshSiblings`. Early pieces drift the most by the time the collection matures.
- A partial collection is incomplete, not broken — it renders and the lifecycle runs.

## Nirvana / Karma / Lifecycle
Full details in `memory/nirvana.md`.
- Nirvana, reanimation, liberation visual states in fragment.glsl
- Karma drives the liberation threshold (25th percentile of collection) — **dynamic**, shifts as new pieces are inscribed.
- Pairing: (0,1), (2,3)... — piece 0 (genesis) liberates directly, no karma check; its void partner is piece 1
- **Lifecycle engine**: `lc` state object, `initLifecycle()`, `lcPoll()`, `lcResolve()`, `lcTick()`, `lcStartPoller()`. Polls every 60s.
- Transition: reanimationProgress interpolates 0→1 over LC_BLOCK_WIN_MS (600s) via lcTick()
- **Void detection**: `lcIsPartnerLiberated()` replays the partner's full cycle history; `lcCheckVoid()` fires at own liberation and every subsequent poll while liberated. Both partners must liberate independently.
- **Karma clearance**: karma clears across rebirths at the piece's own eGFR. `lc.uncleared` starts at 1, multiplied by `(1 - karmaClearanceRate)` each cessation; liberation when remaining karma < threshold. Never stored, always replayed from birth.
- **Boot (shipped engine)**: there is no baked data, so a piece renders from its own CBOR metadata (`lc.ownDataReady`) and the on-chain collection (`lc.collectionResolved`). Sibling metadata is fetched in batches of 8. Piece 0 alone is a collection of one. The baked array exists only in dev mode.
- **`document.currentScript` bootstrap**: engine reads `t/ht/unix/hue/block` attributes from the `<script>` tag synchronously.
- **New-inscription propagation**: `lcRefreshSiblings()` runs from `lcPoll()` every 10th poll (~10 min) once the collection has resolved — a full refetch of every child's CBOR metadata, rebuilding `lc.collectionDatasets`, `minMaxValues`, and the partner inherited hue. New pieces propagate without a reload.

## Inscription Architecture
Full details in `memory/inscription_architecture.md`.
- **Engine**: `index_bundle.js` as `text/javascript` — root inscription, no parent, no metadata.
- **Every piece, piece 0 included**: a thin HTML file (~300 bytes) loading the engine via `<script t=N ht=H unix=U hue=D block=B src="/content/{engineId}">`, inscribed with `--parent engineId`. Piece 0 is the genesis art piece, not the inscription parent.
- **Sibling discovery**: the engine resolves its own id from `window.location.pathname`, walks `/r/parents` to the topmost ancestor, then pages `/r/children/<ancestor>` for each, deduped by pieceIndex. For v3 that is just the engine's children.
- CBOR metadata per piece: exactly `pieceIndex`, `hashTail`, `inscriptionUnix`, `dataset`. Any fifth key is a stop (the metadata gate, inscribe.md §7).
- Min/max computed dynamically from all known siblings — intentional, new pieces shift existing ones

## Rare Sats
- **Pieces**: consecutive **Nakamoto** sats from block 2485 (2009-01-31, when Satoshi was mining alone), oldest reading on the oldest sat. 153 single-sat carriers were peeled from a 907-sat range; 150 are assigned in `PIECE_CARRIERS` (~37 years at four a year), 3 spares in `SPARE_CARRIERS`.
- **Engine**: Omega black uncommon 1459982499999999 (25 BTC epoch, 2015).
- 6 spare Omegas are held back in `ord-cold` and carry nothing.

## Before v3 — superseded, do not use
v1 (broken engine) and v2 (worked, but its metadata put the creator's real name on chain
permanently) were inscribed on Omega sats under a different engine. They sit in the
`ord` archive wallet and are not part of the collection. The only lessons that carry
forward are already encoded as rules: the metadata gate (inscribe.md §7), and inscribing
from a wallet that holds nothing else (§7c). Anything else in older notes about those
layers — IDs, sat layout, wallet roles, sizes, sequences — does not describe the
collection.

## Visual Problems — Resolved / Pending
Full diagnosis in `memory/visual_diagnosis.md`. Images saved in `memory/` — see `visual_reference.md`.
1. **Dark left side** — partially mitigated by lowering bri floor to 0.25. Accepted.
2. **Form blur** — smoothstep transition zone still wide. Accepted.

## Tracker Site
Full details in `memory/tracker.md`.
- Live: https://cessation-tracker.vercel.app — homepage redirects to /piece/0
- Stack: Next.js 16 + TypeScript + Tailwind v4 + Vercel, deployed from ~/cessation-tracker
- Synced to v3. After any new piece: `node sync-tracker.mjs --write` (needs local ord on :80)

## nytelyte.xyz
- Artist portfolio at https://nytelyte.xyz (github: nyte-lyte/nytelyte). The repo is not on this machine; check the live site instead.
- **Homepage embed is v3** (verified from the deployed JS 2026-10-31): an iframe of
  `https://ordinals.com/content/<id>`, picked at random from 9 v3 pieces —
  0, 6, 10, 17, 18, 22, 24, 27, 30. No engine copy; it renders on ordinals.com, where
  the engine's `/content` and `/r/` paths resolve.

## User Preferences
- Communication: concise, direct, no emojis
- Project is deeply personal — the health data is the creator's own cardiomyopathy records
- Visual changes: max 25% increments — no dramatic jumps when dialing things up

## Key Insights (architecture)
- **Blur = field-density problem.** 17 dense fields means every pixel has a natural dominant neighbor — g⁴ works. 4-field blur can't be fixed parametrically.
- **Composition sameness = fixed-anchor problem.** Solved with data-driven anchors.
- **"Washed" look = brightness floor averaging.** A weighted blend compresses all brightness to floor–1.0.

## Feedback
- Always read files and discuss plan before making code changes.
- [Light system history](feedback_light_system.md) — all approaches tried (A/B/C), all reverted
- [Color variety root cause](feedback_color_variety.md) — full history of failed approaches
- [4-field g⁴ attempt](feedback_4field_g4_attempt.md) — reverted
- [Visual reference](visual_reference.md) — 7 saved images with analysis
- [ECG hue inconsistency](feedback_ecg_percentile.md) — brown left side, min-max on ECG hues
- [Engine version artifacts](feedback_engine_version_artifacts.md) — u_time float32 bug, why regtest missed it
- [Testing](testing.md) — what regtest does and does not verify
