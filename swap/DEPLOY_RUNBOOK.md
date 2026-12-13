# AXTSWAP — build and test record

> Record of the July 2026 deployment.

**Program:** `AXTSWAPVuUPivum39Fh2N6AS6SsktpABDpBLePknyvUD` (Solana mainnet, BPF Upgradeable)
**Toolchain (must match the build):** Agave `solana-cli 4.0.0` · `cargo 1.96.0` · `platform-tools v1.53`

This file is the public build-and-test record. Deployment procedure, key handling and operational
runbooks are maintained privately and are deliberately not published here.

## Test evidence

Full 41-tag regression, each suite run against a fresh local validator:

| Suite | Tags | Result |
|---|---|---|
| Core swap / offer | 0–11 | fee_edge 12/12 · shard 30/30 · concurrency 10/10 · alias 20/20 |
| Baskets | 12–17 | 23/23 |
| pNFT | 18–21 | 13/13 |
| Metaplex Core | 22–25 | 11/11 |
| Escrowless SPL / T22 / pNFT / Core | 26–37 | 18 · 9 · 8 · 8 |
| Sealed orders | 38–40 | 6 · 7 · 6 |

Host-level fuzzing: ed25519 instruction-layout parser (75M+ execs) and the Token-Metadata
royalty parser (38M+ execs), plus a stateful sequence fuzzer asserting a value-conservation
invariant. Zero compiler warnings on a clean `cargo build-sbf`.

Row-by-row threat-matrix mapping is in [`TEST_COVERAGE.md`](TEST_COVERAGE.md); the attack
model is in [`THREAT_MODEL.md`](THREAT_MODEL.md).

## Client note — address lookup tables

pNFT and Metaplex Core **sealed orders** need a **per-order v0 ALT**: 24 accounts overflow a
legacy transaction, and a shared static ALT saves too little to fit. The taker creates a
per-order ALT (~20 accounts) at settle time and pays a small refundable rent. This is a
client-flow concern only. SPL / Token-2022 sealed orders and every escrowed and escrowless
path need no ALT.
