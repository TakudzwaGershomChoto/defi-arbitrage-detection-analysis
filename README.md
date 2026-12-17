# Arbitrage Opportunity Detection and Analysis on Decentralized Finance Markets

![DeFi](https://img.shields.io/badge/DeFi-Arbitrage-6B46C1?logo=ethereum&logoColor=fff)
![Research](https://img.shields.io/badge/Research-2026-0F766E?logo=readthedocs&logoColor=fff)
![DEX](https://img.shields.io/badge/DEX-AMM-1D4ED8?logo=uniswap&logoColor=fff)
![Graph](https://img.shields.io/badge/Graph-Negative%20Cycles-B91C1C?logo=graphql&logoColor=fff)

**From DEX mechanics to negative-cycle detection and open problems**  
December 2026 · Research presentation

---

## Overview

A research presentation on detecting and analyzing arbitrage opportunities in decentralized finance (DeFi) markets — covering the mechanics of DEXs, how arbitrage works on AMMs, a graph-based detection framework, existing research approaches, and open problems.

---

## Contents

1. **Financial markets** — CEXs vs. DEXs, order-book DEXs, AMMs, and why DEXs create arbitrage
2. **Arbitrage in DeFi** — three patterns (cross-exchange, triangular, multi-hop) and a worked Uniswap example
3. **Detection framework** — pool identification, data acquisition, token graph construction, negative-cycle detection, profitability evaluation
4. **Existing research** — classical graph search, improved cycle finding, real-time/hop-bounded, dynamic graphs
5. **Open problems** — scale, dynamics, and profitability

---

## Key Concepts

- ⚙️ **AMMs** — constant-product pools ($x \cdot y = k$), spot price $y/x$, price impact, fees
- 🌐 **Why DEXs create arbitrage** — public deterministic state, fragmented liquidity, no global price discovery, atomic composability
- 🔀 **Arbitrage patterns** — cross-exchange, triangular, multi-hop cycles
- 🕸️ **Graph model** — tokens as nodes, pools as directed edges with weight $w(u \to v) = -\ln r(u,v)$
- 🔁 **Negative-cycle detection** — product of rates > 1 ⇔ negative-weight cycle (Bellman–Ford–Moore)
- 💰 **Profitability** — negative cycle ≠ profit; simulate trades, subtract fees and gas

---

## Worked Example (Uniswap V2)

| Pool | Reserves | Price | Fee |
|------|----------|-------|-----|
| Pool A | 100 ETH / 200,000 USDC | 2,000 USDC | 0.3% |
| Pool B | 50 ETH / 106,000 USDC | 2,120 USDC | 0.3% |

- Optimal input: **1,770 USDC**
- Output: **1,816.96 USDC**
- **Profit: 46.96 USDC** (before gas)

---

## Tech & Tools

![Ethereum](https://img.shields.io/badge/-Ethereum-3C3C3D?logo=ethereum&logoColor=fff)
![Uniswap](https://img.shields.io/badge/-Uniswap-FF007A?logo=uniswap&logoColor=fff)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=fff)
![Graph Theory](https://img.shields.io/badge/-Graph%20Theory-4B8BBE?logo=graphql&logoColor=fff)

---

## Status

Research presentation — **December 2026**. Shared for learning and discussion.

---

## Author

**Takudzwa Choto** — Blockchain & AI Security R&D  
[![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github&logoColor=fff)](https://github.com/TakudzwaChoto)
