# Security

## Contact

Report security issues privately to **security@xete.net**. Please do not open a
public issue for a suspected vulnerability.

## Scope and current state

Facts below were read from the public mainnet RPC on 2026-11-28.

- **Settlement program:** `GPCsJ6kvrQ61wDG8bpP8315ge7AHfmsUHdxTD7LQ6CoJ`. Immutable: its
  program-data account has no upgrade authority, so no one, including the authors, can
  change or upgrade it. A fix ships as a new program at a new address.
- **Swap / OTC program:** `AXTSWAPVuUPivum39Fh2N6AS6SsktpABDpBLePknyvUD`. Upgradeable: its
  upgrade authority is `9zHPVcHhBeZBCLcw8NMWvAQqLWmMNBrcuiYVwyUcwFds`.
- **Non-custodial (settlement).** Per [SETTLEMENT.md](SETTLEMENT.md), only the depositor's and the
  beneficiary's own keys move funds, and with the upgrade authority relinquished no operator can intervene.

## Testing

`tests/test_settlement.py` is an adversarial suite of 18 checks for the settlement program
(every must-reject path plus the positive controls). It needs a local Solana validator with
the program deployed and the `solders` and `solana` Python packages.

## What this contract is not

It is a neutral, non-custodial settlement primitive — not a custodial service,
not an escrow service, and not a mixer. It holds no one's funds on anyone's
behalf and exercises no discretion over release. See [SPEC.md](SPEC.md), [SETTLEMENT.md](SETTLEMENT.md) and the
[README](README.md).
