<div align="center">

<img src="https://positronic-ai.network/favicon.png" width="80" alt="Positronic">

# Positronic Governance

### Decentralized governance framework for the Positronic (ASF) network

[![DAO](https://img.shields.io/badge/DAO-AI_Treasury-7c3aed?style=for-the-badge)]()
[![Voting](https://img.shields.io/badge/Voting-On--Chain-00E5FF?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)]()

</div>

---

## Overview

Positronic governance is fully on-chain and decentralized. All protocol changes, treasury allocations, and emergency actions are decided by the community through a structured governance process.

## Governance Structure

```
+----------------------------------------------+
|              GOVERNANCE LAYERS                |
+----------------------------------------------+
|                                              |
|  Layer 1: TRUST Token Holders                |
|  - Soulbound reputation tokens               |
|  - Earned through network contribution       |
|  - Non-transferable, non-purchasable         |
|                 | elect                       |
|  Layer 2: Validator Council                   |
|  - 21 Block Producers (elected)              |
|  - 7 Judge Validators (elected)              |
|  - Remaining: Governance Pool                |
|                 | propose & vote              |
|  Layer 3: AI Treasury DAO                     |
|  - 15% of total supply                       |
|  - Funds development & security              |
|  - AI-assisted proposal analysis             |
|                                              |
+----------------------------------------------+
```

## Proposal Types

| Type | Description | Quorum | Threshold | Voting Period |
|------|-------------|--------|-----------|---------------|
| **PIP** (Protocol Improvement) | Core protocol changes | 40% | 66% supermajority | 7 days |
| **TIP** (Treasury Improvement) | Fund allocation requests | 30% | 51% majority | 5 days |
| **EIP** (Emergency Improvement) | Critical security patches | 20% | 75% supermajority | 24 hours |
| **GIP** (Governance Improvement) | Governance rule changes | 50% | 75% supermajority | 14 days |

## Proposal Lifecycle

```
  Draft --> Discussion --> Voting --> Execution
    |           |            |           |
    |     Community      On-chain    Automatic
    |     feedback       voting      (timelock)
    |                      |
    |                 +----+----+
    |              Passed    Failed
    |                |
    |           48h Timelock
    |                |
    +-- Archive   Execute
```

## Voting Power

Voting power in Positronic is **reputation-based**, not wealth-based:

| Factor | Weight | Description |
|--------|--------|-------------|
| TRUST Score | 40% | Soulbound reputation earned through contributions |
| Stake Amount | 30% | Self-bonded ASF tokens |
| Validator History | 20% | Uptime, blocks produced, slashing record |
| Network Age | 10% | Time since first on-chain activity |

## Emergency Governance

The emergency system provides rapid response for critical situations:

- **Circuit breaker** — Pause specific transaction types
- **Emergency slash** — Immediate validator removal with 75% supermajority
- **Bridge freeze** — Halt cross-chain operations
- **AI override** — Adjust AI scoring thresholds

All emergency actions are **temporary** (max 72 hours) and require a follow-up governance vote to make permanent.

## Validator Elections

| Parameter | Value |
|-----------|-------|
| Election cycle | Every epoch (~6.3 minutes) |
| Producer seats | 21 per epoch |
| Judge seats | 7 per epoch |
| Minimum stake | 10,000 ASF |
| Unbonding period | 14 days |
| Jail duration (base) | 36 epochs (~3.8 hours) |
| Permanent ban | After 3 slashing events |

## Slashing Governance

Jailed validators can request early release through governance:

1. Submit `UnjailRequest` with deposit
2. Governance votes (minimum 3 votes required)
3. **Approved** (66% supermajority) — Validator unjailed
4. **Rejected** — Deposit slashed

## Treasury Allocation

The AI Treasury DAO manages **15% of total supply** (150,000,000 ASF):

| Category | Allocation | Purpose |
|----------|-----------|---------|
| Development | 40% | Core protocol development |
| Security | 25% | Bug bounties, audits, red teaming |
| Ecosystem | 20% | Developer grants, hackathons |
| Operations | 10% | Infrastructure, node operations |
| Reserve | 5% | Emergency fund |

## How to Participate

1. **Stake ASF** to become a validator or delegator
2. **Earn TRUST** through contributions, validating, and good behavior
3. **Submit proposals** through the governance portal
4. **Vote** on active proposals using your voting power
5. **Discuss** proposals in the community forum

## Links

| Resource | Link |
|----------|------|
| Governance Portal | [positronic-ai.network/dashboard](https://positronic-ai.network/dashboard/) |
| Community | [GitHub Discussions](https://github.com/PositronicAI-Blockchain-L1/community/discussions) |
| Whitepaper (Ch. 17) | [Governance Details](https://positronic-ai.network/whitepaper.html) |

---

<div align="center">

**Governance by reputation, not by wealth.**

*Your voice matters. Your contributions are permanent. Your TRUST is earned.*

</div>
