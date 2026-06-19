# Firedancer

This repo contains two validator clients:

- **Firedancer** — A fully C-based Solana validator client.
- **Frankendancer** — Legacy Rust/C hybrid validator.

Unless prompted, only focus on Firedancer and avoid Frankendancer
specific parts (fdctl, fddev, discoh).  Focus on Firedancer equivalents
(firedancer-dev, discof).

Firedancer only supports x86-64 on Linux, other targets are not correct
for example ARM due to TSO assumptions.

Topology: `src/app/firedancer/topology.c`.
Tiles: `src/disco`, `src/discof`.

## BlockMachine fork

This is the BlockMachine fork (`github.com/aniketfuryrocks/firedancer`). The aim, the target
host, the memory constraints, and the offline-replay path we build on are documented in
**`BLOCKMACHINE.md`** at the repo root — read it before operating on the BlockMachine effort.
Short version: replay the chain to produce **bank-hash-verified (1:1) account state**, on a
**31 GiB / no-GPU** host, then stream that state over a network later. Build on
`firedancer-dev backtest` (`contrib/offline-replay/`), don't reinvent it.

## Building

`make -j` - builds everything
`make -j firedancer-dev` - builds dev validator
`make -j test_blake3` - builds a test

The default make parameters are:
- CC=gcc
- MACHINE=native
- EXTRAS=''

Always isolate build dirs when changing Make params, e.g.:
- `make -j BUILDDIR=clang-fuzz-asan CC=clang EXTRAS="fuzz asan"`
- `make -j BUILDDIR=clang-cov CC=clang EXTRAS=cov`

For Firedancer builds:
- keep a single flat name for BUILDDIR
- never pass arbitrary other make variables
- never invoke raw gcc

## Auto-generated Code

- **Metrics:** After changing `metrics.xml`, run:
  ```bash
  make -C src/disco/metrics metrics
  ```
  Regenerates all files in `src/disco/metrics/generated/` and `book/api/metrics-generated.md`.

- **Features:** After changing `feature_map.json`, run:
  ```bash
  cd src/flamenco/features && make generate
  ```
  Regenerates `fd_features_generated.h` and `fd_features_generated.c`.

- **Protobufs:** After protosol proto definitions change, run:
  ```bash
  make -C src/flamenco/runtime/tests protobufs
  ```
  Regenerates all files in `src/flamenco/runtime/tests/generated/`.

## Code Style

Follow the coding conventions in `CONTRIBUTING.md` when making code changes.
