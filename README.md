# xete-programs

Two Solana programs behind xete: an immutable, non-custodial settlement program and an upgradeable OTC / sealed-order swap program. Both are deployed on mainnet. The settlement program has no upgrade authority and holds funds in program-derived accounts that only the depositor's and beneficiary's keys can move. The swap program also holds escrow in program-derived accounts. Website: [xete.net](https://xete.net).

## Programs

| Program | Mainnet program ID | Source | Crate |
|---|---|---|---|
| **Swap / OTC** | `AXTSWAPVuUPivum39Fh2N6AS6SsktpABDpBLePknyvUD` | [`swap/`](swap/) (July 2026 snapshot) | `xete-swap` |
| **Settlement** | `GPCsJ6kvrQ61wDG8bpP8315ge7AHfmsUHdxTD7LQ6CoJ` | [`program/lean/`](program/lean/) | `xete-tab` |

## Mainnet status

Read from the public mainnet RPC (`https://api.mainnet-beta.solana.com`).

| | Swap / OTC | Settlement |
|---|---|---|
| Loader | BPF Loader Upgradeable | BPF Loader Upgradeable |
| Program-data account | `GN1EsH4KSUcm1B1LuFwB6wVkJQLGJkVh9Mfo6pzUDfYu` | `2wtDtvnCyLSu7v9LA2eHxx9h97feoJyH9UbA4bM15hNJ` |
| Upgrade authority | `9zHPVcHhBeZBCLcw8NMWvAQqLWmMNBrcuiYVwyUcwFds` (upgradeable) | none (immutable) |
| Last deployed, slot | 480908725 (2026-12-13 UTC) | 423886002 (2026-06-02 20:55 UTC) |
| Program-data account size | 274917 bytes | 17149 bytes |

Deployed swap executable: SHA-256 `88cef216998d58b4391eb9708a2d966e853f17170ac6bc7987e87a275baad12d`, 274872 bytes, SBPFv3.

**Toolchain.** The deployed swap program was built with `cargo-build-sbf` 4.6.0, platform-tools
v1.58, `--arch v3`.

## Layout

- **`swap/`** — the OTC / sealed-order program (upgradeable).
  Specs: [`swap/THREAT_MODEL.md`](swap/THREAT_MODEL.md), [`swap/EVENTS.md`](swap/EVENTS.md).
- **`program/`** — the settlement program: `lean/` is the deployed build, `readable/` an
  annotated reference. See [`SPEC.md`](SPEC.md) and [`SETTLEMENT.md`](SETTLEMENT.md).

## Scope

This repository holds program source. The relay / message server and the client apps are
separate systems.

## License

See [LICENSE](LICENSE).
