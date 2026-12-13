<h1 align="center">Lotfi Bougchiche</h1>

<p align="center">
  <b>Smart Contract Engineer</b> · Solidity · Foundry · DeFi
</p>

<p align="center">
  <a href="mailto:giguereem404@gmail.com">giguereem404@gmail.com</a>
</p>

<p align="center">
  <b>Start here — audit reports:</b><br>
  <a href="https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook/blob/main/AUDIT.md"><b>📄 Uniswap v4 hook</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Solodev19/erc7540-async-vault/blob/main/AUDIT.md"><b>📄 ERC-7540 vault</b></a>
</p>

---

I build and test EVM smart contracts with a focus on **Uniswap v4 hooks** and **tokenized
vault standards** (ERC-4626 / ERC-7540 / ERC-7575). I care about correct accounting,
adversarial testing, and documenting trust assumptions instead of hiding them.

The two projects below are pinned on this profile; the first click above opens either
audit report directly. Each repo's README also carries a **tool-verified results** section
— `forge test` / `forge coverage` / `forge lint` numbers, coverage-gap inventory, and (for
the vault) an EIP-7540/7575 interface-ID cross-verification against the Final spec text.

## Featured work

### 🦄 Uniswap v4 — Dynamic Volatility Fee Hook

[![tests](https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook/actions/workflows/test.yml/badge.svg)](https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook/actions/workflows/test.yml)

A Uniswap v4 hook that sets the LP fee from per-pool **realized volatility** (EWMA) with time
decay and owner-set clamps.

- Overflow-safe, saturating fixed-point math — pathological prices cannot brick a pool
- CREATE2 address mined and constructor-enforced to match the hook flags (`0x10C0`)
- Rejects static-fee pools where the override would silently do nothing
- **29 Foundry tests** (96.4% line coverage, `forge lint` clean): fuzzed fee clamps,
  extreme-price cases, and real `PoolManager` swaps

→ **[Repository](https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook)** ·
**[Audit & hardening notes](https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook/blob/main/AUDIT.md)**

### 🏦 Async ERC-7540 Vault

[![tests](https://github.com/Solodev19/erc7540-async-vault/actions/workflows/test.yml/badge.svg)](https://github.com/Solodev19/erc7540-async-vault/actions/workflows/test.yml)

A fully asynchronous tokenized vault implementing **ERC-7540** on top of **ERC-4626**, with
**ERC-7575** share support and **ERC-165** detection.

- `request → manager fulfill → claim` lifecycle with operators and yield reporting
- Fee-on-transfer-safe accounting (credits only assets actually received)
- Request cancellation, dust-safe batch fulfillment, rounding that never strands a ledger
- **43 Foundry tests** (96.9% line coverage; 2 informational `forge lint` findings
  documented in the README): 256-run fuzzers and a stateful invariant suite
  (100 runs × 50 calls)

→ **[Repository](https://github.com/Solodev19/erc7540-async-vault)** ·
**[Audit & hardening notes](https://github.com/Solodev19/erc7540-async-vault/blob/main/AUDIT.md)**

Both repos ship a one-command local demo (`./script/demo.sh`) that deploys to a throwaway Anvil
chain, executes the full lifecycle, and re-queries the chain to verify the result.

## Toolbox

`Solidity` · `Foundry` · `forge-std` · `Uniswap v4-core` · `OpenZeppelin` · `ERC-4626/7540/7575`
· fuzzing · invariant testing · Git

## How I work

- **Correctness first.** Accounting invariants are tested, not assumed.
- **Assume adversarial input.** Fuzz and extreme-value tests for math and state transitions.
- **Document the edges.** Every project ships an audit-style report with residual risks.
- **Small, reviewable commits** with clear messages.

## Currently

Open to Web3 / DeFi smart-contract engineering roles and internships.
📫 **giguereem404@gmail.com**

---

> These repositories are portfolio projects and have **not** been professionally audited.
