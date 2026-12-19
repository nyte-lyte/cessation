# Cessation — To Do

**Open items only.** When something is done, delete it — git history is the record of
what was done. No "done this session" sections, no checkmarks, no history. Re-verified
against chain and code 2026-11-04.

## Next piece — 32

Due with the next reading, ~mid-March 2027 (piece 31 was 2026-12-17). Loop in
[MEMORY.md](MEMORY.md) "The next piece". Piece 32's sat is 12425429610042.

1. Add the reading; run the tests. 2. Rehearse on regtest; restore
   `inscribed_blocks.json` (`git checkout`) and purge `dist/` afterwards.
3. Mainnet handoff → inscribe → verify → `run_log.jsonl` → `sync-tracker --write`.

## Hardening found on piece 31

- `peel.js` can pick an inscribed output as the handoff's fee input (Core cannot see
  inscriptions). Make `handoff-piece.sh` refuse a funding input that ord reports
  as inscribed or runic. Detail: [inscribe.md](inscribe.md) §8e.

## Deferred by decision

- **Back up the ord index.** `/Volumes/Bitcoin/Ord/index.redb`, **228.5 GiB** (2026-11-26,
  up from 173 GiB on 09-20 — ~55 GiB for a 9,800-block catch-up; redb never shrinks),
  a month to rebuild, only copies from 2024. Needs an external drive that is not
  `/Volumes/Bitcoin`, with ~250 GiB free.
- **Watch space on `/Volumes/Bitcoin`.** 400 GiB free on 2026-11-26. Running ord + Core
  continuously uses ~30 GiB/month (index + blocks), so roughly a year of headroom.
  Deleting the three 2024 `index.redb.*.old` copies frees 242 GB — only once a
  current backup exists.
  Stop ord with `kill -INT` first. Detail: [inscribe.md](inscribe.md) §9.
- **Security pass.** Detail: [wallets.md](wallets.md).
  - `ord-v3` encryption passphrase is a placeholder exposed in transcripts —
    `walletpassphrasechange` (does not touch seed, descriptors or addresses).
  - `ord` and `ord-cold` (128 carriers) are unencrypted.
  - RPC login is `bitcoin`/`bitcoin`, in `ord2.sh` and `bitcoin.conf`, in a public repo.
    Move to cookie auth when the node is next stopped: delete `rpcuser=`/`rpcpassword=`
    from `bitcoin.conf`, drop the two `--bitcoin-rpc-*` flags from `ord2.sh`. Do not
    rewrite git history — changing the credential is the fix.
  - `ord2.sh` serves on `*:80`, all interfaces.

## Housekeeping

- Remove stale pre-v3 claims from `testing.md`, `inscription_architecture.md`,
  `inscribe.md`, `tracker.md`, `wallets.md`, `dataless_engine_plan.md`.
- Remove the 11 empty word-named folders in the repo root (`a`, `and`, `look`, …).
- Optional: confirm in a browser that the nytelyte.xyz embed renders.
