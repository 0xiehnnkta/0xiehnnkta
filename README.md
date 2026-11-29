# Hi, I'm Nikethan

Independent Security Researcher, previously worked at [TECHFUND Inc](https://techfund.jp/en) — A Japanese StartUp Accelerator & Auditing Platform for Web2 & Web3 companies. **Completed 10+ client audits since joining**. Reached **1st place** in a Sherlock audit competition.

## Strong Areas

```
  Liquidity Managers & AMMs (DLMM / CLMM)   6 engagements   VF.AT ×2, Umbrea ×2, Arrakis, VII Finance
  Staking                                   5 engagements   Tensora ×2, RAAC, staking vaults ×2
  Cross-Chain Intents                       3 engagements   LI.FI ×3
  Solana (Rust)                             4 engagements   VF.AT ×2, LI.FI-2, LI.FI-3
```

## Audits

```
  30+ Criticals & Highs  ·  Tons of Mediums & Lows  ·  25+ Total Engagements
```

| № | Date | Provider | Project | Category | Language |
|---|------|----------|---------|----------|----------|
| 1 | 11.2026 | Pashov | VF.AT-2 | Solana DLMM Liquidity Manager | Rust |
| 2 | 10.2026 | Pashov | VF.AT-1 | Solana CLMM Liquidity Manager | Rust |
| 3 | 09.2026 | Pashov | Gage.cash | Intent-Based Lending | Solidity |
| 4 | 09.2026 | Pashov | Tensora-2 | Wrapped TAO / Staking (Bittensor) | Rust, Solidity |
| 5 | 09.2026 | Hashlock | Undisclosed | Stablecoin / Staking Vault | Solidity |
| 6 | 09.2026 | Pashov | LI.FI-3 | Cross-Chain Intents (Solana) | Rust |
| 7 | 09.2026 | Pashov | Tensora-1 | Wrapped TAO / Staking (Bittensor) | Rust, Solidity |
| 8 | 08.2026 | Hashlock | Undisclosed | Perpetual DEX | Solidity |
| 9 | 07.2026 | Pashov | LI.FI-2 | Cross-Chain Intents (Solana) | Rust |
| 10 | 07.2026 | Pashov | LI.FI-1 | Cross-Chain Intents | Solidity |
| 11 | 06.2026 | Hashlock | Undisclosed | Stablecoin / Staking Vault | Solidity |
| 12 | 05.2026 | Private | Umbrea | DLMM | Solidity |
| 13 | 04.2026 | Pashov | RAAC | Staking | Solidity |
| 14 | 03.2026 | Pashov | Gemint | NFT Gacha Card Game | Solidity |
| 15 | 03.2026 | Pashov | Arrakis | Liquidity Management | Solidity |
| 16 | 12.2025 | Private | Umbrea | DLMM | Solidity |
| 17 | 11.2025 | Hashlock | Tenex Subnet | Blockchain | Solidity |
| 18 | 09.2025 | Hashlock | Lockon | Token Vesting | Solidity |
| 19 | 09.2025 | Hashlock | Spiral Stake | Leverage Farming | Solidity |

*+ additional engagements under NDA.*

## Renowned Contest Results

**Solo**

| № | Date | Project | Category | Vulnerabilities | Rank |
|---|------|---------|----------|-----------------|------|
| 1 | 01.2025 | [Butter](https://immunefi.com/audit-competition/audit-comp-butter) | Prediction Market | 1 Insight | Top 5 |
| 2 | 02.2025 | [Rova](https://audits.sherlock.xyz/contests/498) | Token Launchpad | 1M | Top 3 |
| 3 | 10.2025 | [Belong](https://immunefi.com/audit-competition/audit-comp-belong/) | GameFi | 2C, 3M, 2 Insights | Top 10 |
| 4 | 01.2026 | [VII Finance](https://cantina.xyz/competitions/eb93d215-e328-4d19-99ab-6c510acbb5aa) | Liquidity Manager | 1H | Top 20 |

**Team**

| № | Date | Project | Category | Vulnerabilities | Rank |
|---|------|---------|----------|-----------------|------|
| 1 | 08.2025 | [Neutrl](https://audits.sherlock.xyz/contests/1065) | Yield Farming | 1M | 1st |

## Open-Source Tools

### [Nemesis Auditor](https://github.com/0xiehnnkta/nemesis-auditor)
[![Stars](https://img.shields.io/github/stars/0xiehnnkta/nemesis-auditor?style=flat-square)](https://github.com/0xiehnnkta/nemesis-auditor/stargazers) [![Forks](https://img.shields.io/github/forks/0xiehnnkta/nemesis-auditor?style=flat-square)](https://github.com/0xiehnnkta/nemesis-auditor/forks)
 
> *The Inescapable Auditor — iterative deep-logic security audit agent for [Claude Code](https://docs.anthropic.com/en/docs/claude-code)*
 
An agentic auditor that runs two complementary sub-agents in an alternating feedback loop — a **Feynman logic interrogator** and a **state inconsistency mapper** — until neither surfaces anything new. No pattern matching. Pure reasoning from first principles.
 
Most AI audit tools run a single pass. Nemesis converges: each pass feeds findings into the next, compounding coverage across up to 6 iterations until the loop goes silent.
 
```
Feynman Auditor          →   questions every assumption, every ordering choice,
                              every guard presence and absence across all functions
 
State Inconsistency      →   maps every coupled state pair (balance ↔ checkpoint,
Auditor                       stake ↔ rewardDebt), traces every mutation path,
                              finds every gap where one side updates without the other
 
Alternating loop         →   Feynman suspects become state targets.
                              State gaps become Feynman interrogation points.
                              Runs until convergence. Nothing survives both passes.
```
 
**Language-agnostic** — works on Solidity, Move, Rust, Go, C++, Python, TypeScript, or any codebase.

## Writings

1. [How I Solved the Hacken's 7th Anniversary CTF Challenge](https://paragraph.com/@than-71/how-i-solved-the-hacken-s-7th-anniversary-ctf-challenge)
2. [Comprehensive Guide to COSMOS SDK Architecture](https://techfund.jp/en/media/cosmos_sdk_part1)
3. [Minimum Bytecode, Maximum Meaning](https://techfund.jp/en/media/ethernaut_magic_number)
4. [The Role of EIP-4844 and Blobs in Scaling Ethereum](https://techfund.jp/en/media/eip-4844)

## Connect

[![X](https://img.shields.io/badge/X-@0xiehnnkta-EA4335?style=flat&logo=x)](https://x.com/0xiehnnkta) [![Email](https://img.shields.io/badge/Email-0xiehnnkta@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:0xiehnnkta@gmail.com)
