<h1 align="center">Lotfi Bougchiche</h1>

<p align="center">
  <b>Smart Contract Engineer</b> · Solidity · Foundry · DeFi
</p>

<p align="center">
  <a href="mailto:giguereem404@gmail.com">giguereem404@gmail.com</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Solodev19">github.com/Solodev19</a>
</p>

<p align="center">
  <b>Open to Web3 / DeFi smart-contract engineering roles and internships</b>
</p>

---

## Profile

Smart contract engineer focused on **secure DeFi infrastructure**, **Morpho / vault architecture**, **Uniswap v4 hooks**, and **tokenized vault standards** (ERC-4626 / ERC-7540 / ERC-7575). I build protocol integrations end-to-end: Solidity contracts, Foundry test suites, risk and allocation tooling, and clear technical documentation.

I care about correct accounting, adversarial testing, explicit trust assumptions, and shipping systems that are understandable and reviewable.

## Technical Skills

| Area | Experience |
|---|---|
| **Smart contracts** | Solidity 0.8.x, EVM, Foundry, forge-std, OpenZeppelin, custom protocol interfaces |
| **DeFi protocols** | Morpho Blue, Morpho Vault V2, MorphoMarketV1AdapterV2, Uniswap v4 hooks, ERC-4626 / ERC-7540 / ERC-7575 |
| **Testing & verification** | Unit tests, fuzzing, stateful invariant tests, fork integration tests, gas-aware tests, Slither workflow |
| **Backend / tooling** | TypeScript, Node.js, ethers v6, Express, Vitest, bigint accounting, REST APIs |
| **Security practices** | Role separation, two-step ownership, pause/emergency controls, allowlists, supply caps, reentrancy guards, zero-address checks, env validation |
| **Workflow** | Git, GitHub Actions CI, reproducible local demos, audit-style documentation |

## Selected Projects

### 🏦 Morpho Curator — Base USDC Vault V2

**Non-custodial curator for a USDC-denominated Morpho Vault V2 on Base (chain ID 8453).**

- **On-chain `AllocationPolicy`**: non-custodial allocator granted the vault allocator role; enforces adapter/market allowlists, per-market, per-collateral, per-adapter and global exposure caps, utilization and liquidity limits, minimum idle buffer, pause controls, and guardian emergency deallocation.
- **Native Morpho integration**: uses verified Base mainnet addresses for Morpho Blue, USDC, WETH, AdaptiveCurveIrm, VaultV2Factory, and MorphoMarketV1AdapterV2Factory; Vault V2 native caps and timelocked curator actions remain the final authority.
- **Off-chain risk engine**: TypeScript services for real Morpho Blue market discovery, 5-dimension risk scoring (collateral, oracle, liquidity, market, yield), deterministic bigint allocation proposals, monitoring, and a read-only Express API.
- **Verification**: **46 Foundry unit/fuzz/security tests** plus a stateful invariant suite (**6 invariants**, 256 runs × 64 depth), **3/3 Base-mainnet fork integration tests** against real Vault V2 / adapter / Morpho Blue / USDC contracts, **33 Vitest tests**, and **0 TypeScript errors**. Internal pre-deployment audit: Slither **0 high / 0 medium** findings, **95.5% line coverage**, documented in `AUDIT.md`.
- **One-command local demo**: `./script/demo.sh` forks Base locally, deploys a real Vault V2 + adapter + `AllocationPolicy`, seeds a market, allocates/deallocates USDC, and verifies cap enforcement and pause behavior. No mainnet transactions are broadcast.

→ **[Repository](https://github.com/Solodev19/morpho-curator)** ·
**[Architecture](https://github.com/Solodev19/morpho-curator/blob/main/docs/ARCHITECTURE.md)** ·
**[Security](https://github.com/Solodev19/morpho-curator/blob/main/docs/SECURITY.md)** ·
**[Audit](https://github.com/Solodev19/morpho-curator/blob/main/AUDIT.md)**

> Local fork demo verified. Internal audit completed; Base mainnet deployment is planned.

### 🦄 Uniswap v4 — Dynamic Volatility Fee Hook

[![tests](https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook/actions/workflows/test.yml/badge.svg)](https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook/actions/workflows/test.yml)

A Uniswap v4 hook that sets the LP fee from per-pool **realized volatility** (EWMA) with time decay and owner-set clamps.

- Overflow-safe, saturating fixed-point math — pathological prices cannot brick a pool
- CREATE2 address mined and constructor-enforced to match the hook flags (`0x10C0`)
- Rejects static-fee pools where the override would silently do nothing
- **29 Foundry tests** (96.4% line coverage, `forge lint` clean): fuzzed fee clamps, extreme-price cases, and real `PoolManager` swaps

→ **[Repository](https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook)** ·
**[Audit & hardening notes](https://github.com/Solodev19/uniswap-v4-dynamic-fee-hook/blob/main/AUDIT.md)**

### 🏦 Async ERC-7540 Vault

[![tests](https://github.com/Solodev19/erc7540-async-vault/actions/workflows/test.yml/badge.svg)](https://github.com/Solodev19/erc7540-async-vault/actions/workflows/test.yml)

A fully asynchronous tokenized vault implementing **ERC-7540** on top of **ERC-4626**, with **ERC-7575** share support and **ERC-165** detection.

- `request → manager fulfill → claim` lifecycle with operators and yield reporting
- Fee-on-transfer-safe accounting (credits only assets actually received)
- Request cancellation, dust-safe batch fulfillment, rounding that never strands a ledger
- **43 Foundry tests** (96.9% line coverage; 2 informational `forge lint` findings documented in the README): 256-run fuzzers and a stateful invariant suite (100 runs × 50 calls)

→ **[Repository](https://github.com/Solodev19/erc7540-async-vault)** ·
**[Audit & hardening notes](https://github.com/Solodev19/erc7540-async-vault/blob/main/AUDIT.md)**

All three projects ship a one-command local demo (`./script/demo.sh`) that runs a full lifecycle and re-queries chain state to verify results without touching mainnet.

## Engineering Approach

- **Correctness first.** Accounting invariants are tested, not assumed.
- **Assume adversarial input.** Fuzz and extreme-value tests for math and state transitions.
- **Separate off-chain intelligence from on-chain authority.** Proposals and risk scores are advisory; contracts enforce the final limits.
- **Document the edges.** Projects include architecture, risk/allocation methodology, security assumptions, and residual risks.
- **Small, reviewable commits** with clear messages and reproducible local verification.

## Toolbox

`Solidity` · `Foundry` · `forge-std` · `OpenZeppelin` · `Uniswap v4-core` · `Morpho Blue / Vault V2`
· `ERC-4626 / ERC-7540 / ERC-7575` · fuzzing · invariant testing · TypeScript · ethers v6 · Vitest · Git

## Currently

Building and hardening DeFi smart-contract systems, with a focus on Morpho vault infrastructure and Base deployments.

📫 **giguereem404@gmail.com**

---

> These repositories are portfolio and engineering projects and have **not** been professionally audited.
