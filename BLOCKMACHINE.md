# BlockMachine — context handoff for the firedancer fork

> **What this file is.** This is a context-transfer document for a *fresh* agent (or human)
> picking up the BlockMachine effort on this fork of firedancer. It is **not** a work order
> and it does **not** authorize cutting code, building, or running anything. It exists so the
> next session can start operating on the aim with full context instead of re-deriving it.
>
> Read this top-to-bottom once. Then form a plan with the user before changing the tree.

Fork: <https://github.com/aniketfuryrocks/firedancer> (upstream `origin` =
`github.com/firedancer-io/firedancer`). Created 2026-06-20.

---

## 1. The aim

Produce **1:1 (bit-faithful) Solana account state** by replaying the chain through a real
validator runtime, and make that account state **streamable over a network** to downstream
consumers. Streaming is a **later phase** — the first milestone is *correct, verifiable account
state on this host*.

"1:1" has a concrete, checkable meaning here: firedancer's offline replay computes a **bank
hash per slot and compares it against the cluster's** (it aborts on `Bank hash mismatch!`). If
a ledger replays to completion with no mismatch, the resulting account state is provably
identical to what mainnet/testnet validators produced. That bank-hash check **is** our
definition of done for fidelity.

### Why firedancer instead of the `bm` prototype

This effort previously ran on a hand-rolled Rust substrate (`bm`, repo
`github.com/BlockMachineHQ/prototype`, also on this host). `bm` reached working snapshot
ingest + shred/FEC/repair + an SVM replay, but it is **not bank-hash-verified** — it has no
bank-hash computation, so "1:1" was never provable, only "runs without error." Firedancer's
runtime *does* compute and verify bank hashes, which is exactly the gap that motivated moving
here. The `bm` prototype's operational docs and agave pipeline maps remain a useful reference
(see §8).

---

## 2. Constraints & the central tension (read this before sizing anything)

**The target host has ~31 GiB RAM and no GPU.** The user's phrase "32gb vram" refers to this
**system RAM**, not video memory — confirmed: the only display device is a QEMU virtual VGA
(`1234:1111`), there is no CUDA/`nvidia-smi`, and firedancer has no GPU sigverify path anyway
(`wiredancer/` is an FPGA experiment we are not using). Treat the budget as **31 GiB of system
RAM, no swap.**

**This is in direct tension with mainnet-scale replay, and it's code-verified — not just a
config comment.** Firedancer's accounts db (`fd_accdb`) splits cold account **data** onto NVMe
but keeps the **index fully in pinned RAM, allocated up front**:

- The per-account index entry is `fd_accdb_accmeta_t` = **64 bytes** (deliberately one cache
  line — `src/flamenco/accdb/fd_accdb_private.h:189`). `accmeta.offset_fork` is a 48-bit file
  offset: the index *is* the RAM map of pubkey → on-disk location.
- The accdb workspace footprint allocates `max_accounts * sizeof(fd_accdb_accmeta_t)` up front
  plus a `~max_accounts/2` hash chain of `uint`s (`fd_accdb_shmem.c:104,106`). It is a
  firedancer **workspace** (`topology.c:183`, hugetlbfs/pinned RAM), not a file mmap.
- Cold account **data** is `pwrite`-streamed to the `accounts.db` file on NVMe in partitions
  (`fd_snapwr_tile.c:119`, fd `FD_ACCDB_FD_RW`). Only the data spills to disk; **the index does
  not.** There is no "spill the index to disk" knob — it is RAM-resident by design.

Default `max_accounts = 1_300_000_000` (`default.toml:571`). The index RAM cost is therefore
~64 B/account:

| accounts | index RAM (accmeta + ~½ chain) |
|---|---|
| ~480 M | ~31 GiB ← the *whole host*, index only |
| 1.0 B | ~64–66 GiB |
| 1.3 B (default) | ~83–87 GiB |

Mainnet (~1 B+ accounts) needs **~64–87 GiB of pinned RAM for the index alone**, before the
~11 GiB hot cache (`cache_size_gib`), cold-data buffers, or any tile. **It does not fit in
31 GiB**, and you cannot set `max_accounts` below the chain's real account count (the validator
crashes).

So the honest framing the next session must start from:

- Cutting **tiles** (CPU/coordination structures) saves modest memory and is straightforward,
  but does **not** touch the index — the index is the wall.
- The only lever that moves the wall on this host is **shrinking the account set**:
  1. **Replay a minimized ledger / minimized snapshot** — a small slot window over a small
     account subset, so `max_accounts` (and thus index RAM) is small. The offline-replay
     tooling already produces minimized snapshots for a slot window (see §5). This is the most
     promising path to *anything* running on 31 GiB.
  2. **Replay a smaller-state cluster** (testnet/devnet have far fewer accounts) to prove the
     path end-to-end before fighting mainnet's size.
  3. Accept this host is build/dev-only and real mainnet full-state replay needs a bigger box
     (≥~128 GiB RAM).

  **Do NOT assume mainnet full-state replay fits here, and do NOT expect to spill the index to
  disk — verified, it can't. Size `max_accounts` to the actual account set and prove it on a
  small one first.**

`make`/build itself is light (a few GB); the constraint is purely the *runtime* footprint.

---

## 3. The remote host — `snapshot`

The machine "we use here." All run/monitor/benchmark work happens on it; your laptop is not
the target. (Distilled from the `bm` prototype's `docs/operations/{environment,runbook}.md`.)

**Access**
- SSH alias: **`snapshot`** — user `sol`, IPv4 **`152.53.86.48`**.
- The SSH config sets a local forward on `127.0.0.1:12345`; if that port is busy locally,
  **always pass `-o ClearAllForwardings=yes`** on non-interactive commands.
- Login shell is **fish**. Wrap anything with POSIX syntax (`&&`, `2>&1`, `VAR=val cmd`,
  `$(...)`) in **`bash -lc "..."`**.
- Long idle SSH sessions get reset by a middlebox after ~15-30 s of silence. Add
  `-o ServerAliveInterval=15 -o ServerAliveCountMax=4` and make remote wait-loops emit a
  heartbeat each iteration. A reset kills only your SSH; a `tmux` job keeps running.
- `sudo` **prompts for a password** (no passwordless sudo) — anything needing root (e.g.
  reserving huge pages, `ufw`) must be run interactively with `ssh -t`.

**Hardware / OS** (verified 2026-06-20)
- Debian, kernel 6.12, **12 vCPU AMD EPYC 9645, AVX512** present. It is a **VM** (virtio
  `vda`, QEMU VGA). x86-64 Linux — firedancer's only supported target.
- **31 GiB RAM, no swap.** At inspection: ~21 GiB available, ~21 GiB in buff/cache.
- **No huge pages reserved** (`HugePages_Total: 0`). Firedancer wants 2 MiB + 1 GiB pages
  reserved up front via hugetlbfs — setting that up needs `sudo` (interactive) and is itself
  a thing the next session must plan around the 31 GiB budget.
- Disk: root `/dev/vda4` ~1 TB, **~520 GB free** (443 GB already used — see data below).
- Toolchain present: `gcc`, `clang`, `make`, `rustc` (`~/.cargo/bin`). `go` 1.24 also present.

**What's already on the host — do not disturb without asking**
- **`bm` is currently running** (PID 98388 at handoff, `~3 GB` RSS, pinned to a core for
  sigverify/replay). It is the old prototype mid-run. A heavy build or run will contend with
  it for CPU/RAM. **Coordinate with the user before stopping it or starting anything that
  competes.**
- `~/.blockmachine/` holds the `bm` prototype's data:
  - `~/.blockmachine/ledger/extracted/db/` (~156 GB) — this is **`bm`'s own rocksdb accounts
    store**, NOT a Solana block ledger. Firedancer cannot use it.
  - `~/.blockmachine/snapshots/` (~112 GB) — **Solana snapshot archives** (`snapshot-*.tar.zst`,
    full + incremental). These *may* be reusable as firedancer's snapshot input (verify the
    format/slot first).
- `~/.config/solana/id.json` — a validator identity keypair.
- **firedancer is not yet cloned on the host** (`~/firedancer` does not exist).

**Firewall (relevant only once we go live/networked, not for offline replay)**
- Host runs `ufw` (iptables-nft) with INPUT policy **drop**; only `established,related` + SSH
  pass. Unsolicited inbound UDP (turbine, repair listens) is dropped until a range is opened
  (`sudo ufw allow <range>/udp`, interactive). Offline replay needs no inbound, so this only
  matters for a future live-ingest or streaming-egress phase.

---

## 4. Firedancer's offline-replay path — the spine of the aim

Firedancer already ships exactly the capability we want: **replay a ledger offline through the
real runtime, with mocked consensus, computing & verifying bank hashes.** The next session
should build *on* this, not reinvent it. Everything below is cited so it can be verified.

**Entry points**
- `src/app/firedancer-dev/commands/backtest.c` — `firedancer-dev backtest`: *"Replay a ledger
  offline through the replay tile with mocked consensus."* This is the primary tool for the
  aim. Spins up a reduced topology: a `backtest` tile mocks repair + tower outputs and feeds
  entry batches to the `replay` tile; no network/consensus/block-production tiles.
- `src/app/firedancer-dev/commands/snapshot_load.c` — `firedancer-dev snapshot-load`: loads a
  snapshot into the accounts db and optionally inspects it (no replay). Useful for isolating
  the snapshot-load step and for measuring its memory footprint independently.

**Data flow** (snapshot → accounts, then ledger → replay → verified state)

```
snapshot .tar.zst ─▶ snapct ─▶ snapld ─▶ snapdc(zstd) ─▶ snapin(parse) ─▶ accdb (accounts db)
   (restore tiles in src/discof/restore/: fd_snap{ct,ld,dc,in,wr}_tile.c)        │ manifest
                                                                                 ▼
rocksdb ledger (blocks) ─▶ backtest tile ─▶ replay tile ─▶ execrp tiles (execute txns)
   (src/discof/replay/fd_replay_tile.c)            │ read/write accounts via fd_accdb
                                                   ▼
                              per-slot bank hash  ──  compared to cluster (abort on mismatch)
```

- Accounts live in **`fd_accdb`** (`src/flamenco/accdb/fd_accdb.h`) — a fork-aware, hybrid
  in-memory/on-disk account database (firedancer's "funk" successor). Hot accounts in a RAM
  cache, cold on NVMe, **index fully in RAM** (this is the §2 wall).
- The replay tile (`src/discof/replay/fd_replay_tile.{c,h}`) emits per-slot completion records
  including `bank_hash`, `block_hash`, `transaction_count` (`fd_replay_tile.h`). Bank-hash
  verification is what makes the output 1:1.

**The canonical recipe** (from `contrib/offline-replay/run_offline_replay_backtest.sh` +
`offline_replay.toml`) — this is the real, maintained procedure; do not invent your own:

1. Build (note: `EXTRAS=offline-replay`, default `OBJDIR=build/native/gcc`):
   ```
   make distclean && make clean
   ./deps.sh nuke
   git submodule update --init --recursive --force
   echo "y" | FD_AUTO_INSTALL_PACKAGES=1 ./deps.sh +dev
   EXTRAS=offline-replay make -j
   ```
2. Acquire inputs into a ledger dir: a **rooted snapshot** (`snapshot-<slot>-*.tar.zst`) and
   the **rocksdb ledger of blocks** covering slots after that snapshot. The upstream script
   pulls these from `gs://` testnet/mainnet ledger buckets (needs `gcloud` + a billing
   project). It uses **`agave-ledger-tool`** (built from the `agave` submodule/repo) only for
   ledger *prep* — `bounds`, `slot`, `create-snapshot`, `minify` — **not** for the replay
   itself.
3. Fill `offline_replay.toml` template vars (`{ledger}`, `{end_slot}`, `{index_max}`,
   `{heap_size}`, `{log}`) and run:
   ```
   build/native/gcc/bin/firedancer-dev configure init all --config <ledger>/offline_replay.toml
   build/native/gcc/bin/firedancer-dev backtest          --config <ledger>/offline_replay.toml
   ```
4. Success = log contains `Backtest playback done.` **and not** `Bank hash mismatch!`.

`offline_replay.toml` is already a stripped config (gui/rpc disabled, `max_live_slots = 128`,
`max_fork_width = 4`, `no_agave`, `no_clone`, `sandbox = false`, ledger format `rocksdb`).
`{index_max}` is the per-ledger account count — **this is the §2 memory lever**, and the
template assumes a machine sized for it.

---

## 5. Minimal vs cuttable tiles (hypothesis to verify — do NOT cut yet)

"Cut what's not required" is a *goal*, executed later and only after the path runs. From the
backtest topology (`src/app/firedancer-dev/commands/backtest.c`) and a first exploration pass,
the rough split is below. **Treat this as a hypothesis to confirm against the live topology,
not a checklist to start deleting.**

- **Needed for snapshot-load + replay + verified state:** the restore pipeline
  (`snapct/snapld/snapdc/snapin/snapwr`), `replay`, the `execrp` execution tiles, the `accdb`
  accounts db, plus minimal coordination/metrics. `backtest` mocks the consensus inputs
  (`tower`) and the block source (`repair`).
- **Live-validator tiles not needed for offline replay:** `net/sock/netlnk/quic`, `pack`,
  `poh`, `shred`, `verify/dedup/resolv`, `gossip/gossvf/repair/rserve`, `txsend`, real `tower`,
  `rpc/gui/event`, `bundle`. (Backtest already omits/mocks most of these — confirm which by
  reading the topology rather than assuming.)
- **Relevant to the *streaming* phase (§6):** `solcap` (capture) and/or `plugin`.

Topology source of truth: `src/app/firedancer/topology.c` (full) and the backtest topology in
`backtest.c`. Cutting work means producing a *minimal topology variant*, not editing the
production one in place.

---

## 6. Account-state egress — for the "stream over a network later" phase

This is **phase 2**, recorded now so the path isn't lost. Candidate mechanisms (verify before
committing):

- **`solcap`** (Solana capture, `src/flamenco/capture/`): the replay/execrp tiles can emit
  account updates + bank preimages to a capture sink (buffer→tile→file). This is the
  most-aligned existing egress for per-account-update data and is already wired in the backtest
  topology behind capture links. Likely the seed for a network streamer.
- **RPC** (`tiles.rpc`, disabled by default in offline replay) — query-style access, not a push
  stream.
- **`plugin` tile** (`src/discoh/plugin/`) — note it routes slot/vote/leader events, **not**
  account updates, per the exploration pass; not a geyser-style account stream out of the box.
- There is **no built-in geyser/gRPC account stream**; building the network egress is net-new
  work (this is where the `bm` effort was also headed). The `lib/wire` Yellowstone proto types
  in the `bm` repo may inform the wire format.

---

## 7. Methodology — iterate: run, remove, monitor, see

The user's intent: **iteratively run → observe → remove what isn't required → run again.** Not
a big-bang refactor. Concretely, the expected loop once a plan is agreed:

1. Get the **unmodified** offline-replay path running on a small/feasible input first (prove
   correctness + measure the real memory footprint vs the 31 GiB budget — §2 is the gate).
2. **Monitor** memory/CPU/disk and the bank-hash check (success = `Backtest playback done.`
   with no `Bank hash mismatch!`).
3. **Remove/shrink** one thing at a time (a tile, a config limit), re-run, confirm it still
   verifies. Keep changes isolated (firedancer convention: separate `BUILDDIR` per build-param
   change; build a *minimal topology variant* rather than mutating the production topology).
4. Repeat toward "minimal set that still produces 1:1 state on this host."

Reuse the `bm` prototype's operational muscle: run under `tmux`, `tee` to a fresh per-run log,
poll-with-heartbeat over SSH, and a `/proc` sampler for resource curves (see §8 for where those
scripts live).

---

## 8. Cross-references (don't re-derive these)

- **`bm` prototype repo** (`/Users/aniket/Projects/BlockMachine/prototype`, GitHub
  `BlockMachineHQ/prototype`): operational docs in `docs/operations/` —
  `environment.md` (the host), `runbook.md` (run/monitor/firewall/tmux quirks),
  `scripts/` (sampler, watchdog, sync-check, status helpers). The host facts in §3 are
  distilled from there.
- **User's agave pipeline maps** (outside both repos, exhaustive with file:line citations):
  - `/Users/aniket/Projects/Solana/agave/gossip_to_accounts_pipeline.md` — control plane.
  - `/Users/aniket/Projects/Solana/agave/shred_ingestion_pipeline.md` — data plane.
  Read these before re-implementing any pipeline stage.
- **Firedancer's own `CLAUDE.md`** (this repo): build conventions, focus on Firedancer (not
  Frankendancer/fdctl/fddev/discoh), `EXTRAS`/`BUILDDIR` isolation rules.

---

## 9. Open questions for the next session (resolve with the user before building)

1. **Memory wall (§2):** does full-mainnet account state fit in 31 GiB at all, or do we start
   on testnet/devnet/minimized ledgers? This gates everything.
2. **Host sharing:** stop the running `bm` first, or co-tenant? Building is fine alongside it;
   running firedancer (huge pages reserved up front) likely is not.
3. **Input data:** where do the rocksdb ledger + rooted snapshot come from for this host? The
   upstream recipe assumes `gcloud` access to Solana ledger buckets; do we have that, or do we
   adapt the `~/.blockmachine/snapshots` archives already present?
4. **Build from the fork:** the host should build from `aniketfuryrocks/firedancer`; set up
   that remote/branch on the host when the time comes (mirror the `bm` sync-check discipline:
   local ↔ origin ↔ host in sync before any run).
