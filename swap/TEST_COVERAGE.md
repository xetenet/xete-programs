# xete-swap — test coverage

Two suites run against a local `solana-test-validator` (deploy + mint + fund + run both).
The harness itself is part of the private development repo and is not published here;
this file is the public record of what it asserts.

- **happy-path suite — 41/41** — happy paths + the terms-pinning regression + slippage + guards.
- **adversarial suite — 42/42** — every client-triggerable threat-matrix row, asserted
  to **reject**.

## Happy path

| Flow | What it proves |
|------|----------------|
| `open → fill` | atomic two-leg settle; maker gets want, taker gets give; swap+vault closed |
| `open → cancel` | maker reclaims the give-leg; accounts closed; rent returned |
| `open → expire` | permissionless refund after the deadline; fill-after-expiry rejected |
| `open → make_offer → accept` | bid escrowed; maker takes the bid, offerer gets the goods; all 4 accounts closed |
| `open → make_offer → withdraw` | bidder reclaims the escrowed bid |
| **terms-pinning regression** | close + reopen-same-slot with worse goods, then `accept` → **rejected** |
| **slippage** | `fill` with `max_want` too low, or wrong `expect_give` → **rejected** |
| **guards** | zero-give open, already-expired open → **rejected** |

## Adversarial must-reject

| # | Attack | Asserted |
|---|--------|----------|
| A1 | swap account not program-owned | reject |
| A2 | wrong vault account | reject |
| A3 | wrong give-mint | reject |
| A4 | bogus token program | reject |
| B1 | `fill` pays a non-maker account | reject |
| B2 | `accept` routes goods to non-offerer | reject |
| B2 | `accept` pays a non-maker account | reject |
| B3 | `expire` refund to non-maker | reject |
| B4 | `withdraw` refund to non-offerer | reject |
| C1 | cancel by non-maker | reject |
| C2 | accept by non-maker | reject |
| C3 | withdraw by non-offerer | reject |
| D1 | accept an offer against the wrong swap | reject |
| E1 | fill after cancel | reject |
| E1 | double-withdraw | reject |
| E2 | re-init same nonce while open | reject |
| E4 | accept after the swap expired | reject |
| — | zero-give / zero-want / already-expired open | reject |
