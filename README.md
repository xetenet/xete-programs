# xete-programs

Two Solana programs behind xete: an immutable, non-custodial settlement program and an upgradeable OTC / sealed-order swap program whose upgrade authority is one key. Both are deployed on mainnet. The settlement program has no upgrade authority and holds funds in program-derived accounts that only the depositor's and beneficiary's keys can move. The swap program also holds escrow in program-derived accounts, but one key can upgrade it, so its logic can be changed by that key's holder (see [Mainnet status](#mainnet-status)). Website: [xete.net](https://xete.net).

## Update: the deployed swap program changed

The swap program was upgraded on 2026-12-13 UTC. On the deployed program:

- **Token-2022 is switched off.** No new swap, offer, listing, order or fee vault can use a
  Token-2022 mint, and none can be filled.
- **Basket opens and fills are switched off** (tags 12 and 13), including bearer baskets.
- **Metaplex Core opens, listings, fills and signed orders are switched off** (tags 22, 23, 34,
  35, 40 and 43).
- Cancel, expire, withdraw and claim still work for positions that are already open.

Deployed executable: SHA-256 `88cef216998d58b4391eb9708a2d966e853f17170ac6bc7987e87a275baad12d`, 274872 bytes, SBPFv3, slot 480908725.
**The source in `swap/` is not the source of the deployed program** and does not reproduce it.
The documents under `swap/` describe the published source, not the deployed program.

## Programs

| Program | Mainnet program ID | Source | Crate |
|---|---|---|---|
| **Swap / OTC** | `AXTSWAPVuUPivum39Fh2N6AS6SsktpABDpBLePknyvUD` | [`swap/`](swap/) (older than the deployed program) | `xete-swap` |
| **Settlement** | `GPCsJ6kvrQ61wDG8bpP8315ge7AHfmsUHdxTD7LQ6CoJ` | [`program/lean/`](program/lean/) | `xete-tab` |

## Verify the mainnet bytecode (one command per program)

Needs [`solana-verify`](https://github.com/Ellipsis-Labs/solana-verifiable-build) and Docker.

```sh
solana-verify verify-from-repo -um \
  --program-id AXTSWAPVuUPivum39Fh2N6AS6SsktpABDpBLePknyvUD \
  --mount-path swap --library-name xete_swap \
  --base-image solanafoundation/solana-verifiable-build:4.0.0 \
  --commit-hash eb18520c1077b4885ad6102f3b7809c0fa6c2132 \
  https://github.com/xetenet/xete-programs

solana-verify verify-from-repo -um \
  --program-id GPCsJ6kvrQ61wDG8bpP8315ge7AHfmsUHdxTD7LQ6CoJ \
  --mount-path program/lean --library-name xete_tab \
  --base-image solanafoundation/solana-verifiable-build:4.0.0 \
  --commit-hash 2fcccd33ddf0b311465f73c47ff6c26f995cc410 \
  https://github.com/xetenet/xete-programs
```

The command clones the repository at the commit given by `--commit-hash`, builds the source in
Docker, and compares the SHA-256 of the build with the SHA-256 of the program's on-chain
executable. A match means the deployed bytes come from this source at that commit. Nothing is
taken from a local checkout.

The two commits above come from `git log` and the deploy dates in
[Mainnet status](#mainnet-status). `2fcccd3` added `program/lean/`, which has not changed
since; the settlement program was last deployed on 2026-06-02, the day before that commit.
`eb18520` is the last commit before the swap program's 2026-07-31 deployment. The program has
since been redeployed from source that is not in this repository, so the swap command is
expected to report a mismatch. Both commands were run on 2026-11-29; the results are in
[Mainnet status](#mainnet-status).

To record a match in the OtterSec registry, accept the PDA upload that `verify-from-repo`
offers, then run `solana-verify remote submit-job --program-id <id> --uploader <address>`.

## Mainnet status

Read on 2026-11-28 from public sources only (OtterSec registry and the public mainnet RPC,
`https://api.mainnet-beta.solana.com`). The `verify-from-repo` row is from running the two
commands above on 2026-11-29.

| | Swap / OTC | Settlement |
|---|---|---|
| Loader | BPF Loader Upgradeable | BPF Loader Upgradeable |
| Program-data account | `GN1EsH4KSUcm1B1LuFwB6wVkJQLGJkVh9Mfo6pzUDfYu` | `2wtDtvnCyLSu7v9LA2eHxx9h97feoJyH9UbA4bM15hNJ` |
| Upgrade authority | `9zHPVcHhBeZBCLcw8NMWvAQqLWmMNBrcuiYVwyUcwFds` (upgradeable) | none (immutable) |
| Last deployed, slot | 480908725 (2026-12-13 UTC) | 423886002 (2026-06-02 20:55 UTC) |
| Program-data account size | 274917 bytes | 17149 bytes |
| `verify-from-repo`, 2026-11-29 (before the upgrade) | mismatch: build `aa3a6f9b0f1b8c1116945921afcda107f45fdbe5e34dcea3ae2d4dff1b334f3c`, on-chain `6cea8290f8d364ae650910ae36e49ffe421c9a6ed295de8101037952d8c0a4fc` | stops before building: `program/lean/` has no `Cargo.lock` |
| OtterSec registry, `GET /status/<id>` | `is_verified: false`, `message: "On chain program not verified"`, `on_chain_hash: ""` | `is_verified: false`, `message: "On chain program not verified"`, `on_chain_hash: ""` |

What is confirmed: the settlement program has no upgrade authority; the swap program has
one. What is not confirmed: that either program's on-chain bytes match this source. On
2026-11-29 the swap command built a program whose hash differs from the on-chain hash, so
this source at that commit does not reproduce the deployed swap program. The settlement
command stops before building because `program/lean/` has no `Cargo.lock`. Neither program
has an entry in the OtterSec registry.

Known gaps behind those results:

- The deployed swap program is built from later source that is not published here.
- `swap/Cargo.lock` is committed. `program/lean/` has no `Cargo.lock` in this repository, so
  the settlement dependency versions are not pinned here.

**Toolchain.** The deployed swap program was built with `cargo-build-sbf` 4.6.0, platform-tools
v1.58, `--arch v3`. The older swap build record names Agave `solana-cli 4.0.0`, `cargo 1.96` and
`platform-tools v1.53` ([`swap/DEPLOY_RUNBOOK.md`](swap/DEPLOY_RUNBOOK.md)). The
`solana-verify` default image uses Cargo 1.84 and cannot parse the `edition2024`
dependencies, so pass `--base-image` as shown. The toolchain for the settlement build is
not recorded in this repository.

## Layout

- **`swap/`** — the OTC / sealed-order program (upgradeable).
  Specs: [`swap/THREAT_MODEL.md`](swap/THREAT_MODEL.md), [`swap/EVENTS.md`](swap/EVENTS.md).
- **`program/`** — the settlement program: `lean/` is the deployed build, `readable/` an
  annotated reference. See [`SPEC.md`](SPEC.md) and [`SETTLEMENT.md`](SETTLEMENT.md).

## Scope

This repository holds program source. The `swap/` source is older than the deployed swap program;
see Mainnet status. The relay / message server and the client apps are separate systems and are
not required to verify these programs.

## License

See [LICENSE](LICENSE).
