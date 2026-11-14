# Constant-Product AMM (Solana / Anchor)

A constant-product automated market maker (`x * y = k`) written from scratch in Rust with the Anchor framework. Built during the Turbin3 Builders Cohort (Q2 2026).

- **Program ID (devnet):** [`HJCgZr5DHaaiWRcS6vybYZdoQS7B7Vs9ZW7Qa4vdAzfp`](https://explorer.solana.com/address/HJCgZr5DHaaiWRcS6vybYZdoQS7B7Vs9ZW7Qa4vdAzfp?cluster=devnet)
- **Stack:** Rust, Anchor, TypeScript (tests)
- **Status:** Educational project, not audited. Do not use with real funds.

## Features

- Pool creation for any pair of SPL token mints with a configurable swap fee in basis points
- Liquidity provision with LP tokens minted on deposit and burned on withdrawal
- Swaps priced by the constant-product invariant
- Slippage protection on swaps via a user-supplied minimum output amount
- Proportional-deposit checks so liquidity is added at the pool's current ratio
- Checked arithmetic with `u128` widening for intermediate products

## Instructions

| Instruction | What it does |
|-------------|--------------|
| `initialize` | Creates a pool for two mints with a fee (bps), plus the LP mint and both token vaults |
| `deposit` | Adds liquidity at the current ratio and mints LP tokens to the depositor |
| `swap` | Exchanges one token for the other along the `x * y = k` curve, reverting if output is below the caller's minimum |
| `withdraw` | Burns LP tokens and returns the proportional share of both vaults |

## Architecture

All state lives in program-derived accounts:

- **Pool**: stores the pool configuration (mints, fee, vault and LP mint references)
- **LP mint**: PDA-controlled mint for liquidity-provider shares
- **Token vaults**: one PDA-owned token account per mint, holding the pool's reserves

**Deterministic pool addresses.** The two mint addresses are sorted before being used as PDA seeds, so a pair always maps to exactly one pool regardless of the order the caller passes the mints in. This prevents duplicate pools for the same pair.

## Swap math

The pool maintains the invariant `reserve_x * reserve_y = k`. For an input amount `dx` with fee `f` (in bps, out of 10,000):

```
dx_after_fee = dx * (10_000 - f) / 10_000
dy = reserve_y * dx_after_fee / (reserve_x + dx_after_fee)
```

Intermediate products are computed in `u128` using checked operations so large reserves cannot silently overflow, and results are converted back to `u64` with an explicit check.

## Safety properties

- **Slippage guard:** `swap` takes a minimum output and fails if the computed output is lower.
- **Ratio check on deposit:** liquidity must be supplied proportionally to current reserves, so a depositor cannot donate value to the pool through a skewed deposit.
- **Overflow safety:** checked arithmetic throughout, with `u128` widening for products.
- **Unique pool per pair:** enforced by the sorted-mint PDA seeds.

## Getting started

### Prerequisites

- Rust and the Solana CLI
- Anchor CLI
- Node.js and Yarn or npm

### Install

```bash
git clone https://github.com/Armaansaxena/Constant-Product-AMM
cd Constant-Product-AMM
npm install   
```

### Run the tests

```bash
# Terminal 1: start a local validator
solana-test-validator --reset

# Terminal 2: run the suite against it
anchor test --skip-local-validator
```

The test suite is in `tests/amm_tests.ts` and covers all four instructions: `initialize`, `deposit`, `swap` and `withdraw`.

### Test output
![Tests Passing](./test-passing.png)



## Known limitations

- Not audited. This is a learning project and should not hold real funds.
- No oracle, no concentrated liquidity and no multi-hop routing.
- Prices follow the pool's own reserves only, so large trades move the price significantly (as in any constant-product pool).

## Possible next steps

- Property-based tests asserting that `k` never decreases across random sequences of swaps
- A written self-audit covering first-depositor behavior, rounding direction and account validation
- Fee-collection accounting for the protocol

## Author

Armaan Saxena. [GitHub](https://github.com/Armaansaxena)
