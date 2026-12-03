# SiloKit

**Vibe it. Silo keeps it safe.**

SiloKit is an open engineering foundation for building real business applications with AI, including
applications that handle money.

AI has made creating software easy. Running a business on that software is still hard: customers,
payments, refunds, wallets, escrow, security, deployment and growth. SiloKit provides those
foundations so creators can focus on their idea.

## How it works

```
Idea  →  new project  →  include the SiloKit SDK  →  the SDK is the skeleton  →  AI builds on it  →  scale
```

The AI builds your features, UI and logic. The SDK provides what the AI must never improvise:

- **PERSON, PERSONA and SILO:** identity, roles, and isolated business environments
- **Policy and Audit:** deny-by-default authorisation and a tamper-evident record of every sensitive action
- **Ledger, Wallet and Escrow:** double-entry financial integrity, not balances in a table
- **Sniffer Dog:** security that is always on in production
- **Modules:** domains, payments, launch tools, community gigs, deploy, installed without editing core code

The long-term goal is the **Day Test**: arrive with an idea in the morning and leave with an
operational platform by evening.

## Status

We're building the foundation first, in a locked order, and proving each stage before the next.

| | |
| --- | --- |
| Architecture | Ratified (spec v12.1.1, 1 Dec 2026) |
| Contracts | **0.2.0 draft**: OpenAPI, JSON Schemas, state machines, conformance tests |
| PHP SDK | **In progress**: `module-core-contracts` conforms to contracts 0.2.0. `module-core` has Silo isolation, Policy, audit (hash-chained, signed checkpoints), idempotency, the outbox and event delivery, the Silo lifecycle and restore. All of it passes against PostgreSQL 16. **Gate 2 passes**: a complete simulated sale, partial settlement and recovery, fees and chargebacks, with all 14 Gate 2 proof tests met. Next: the marketplace example (Developer Foundation v1) and Gates 3 and 4 |
| Next milestone | **Developer Foundation v1**: contracts, PHP Core, security, financial engine, a working marketplace example |
| Real money | **Not supported.** Live payments stay technically blocked until independent reviews, legal review and recovery testing are complete |

Nothing here is production software yet.

## Repositories

| Repository | What it is |
| --- | --- |
| [contracts](https://github.com/Silokit/contracts) | The source of truth: API, schemas, events and lifecycles every SDK must follow |
| [docs](https://github.com/Silokit/docs) | Vision, architecture, decisions and governance |
| [module-core-contracts](https://github.com/Silokit/module-core-contracts) | PHP contracts: value objects, lifecycles, error codes, interfaces |
| [module-core](https://github.com/Silokit/module-core) | PHP Core: the facade apps import, Module Registry, Policy |
| [module-security](https://github.com/Silokit/module-security) | Sniffer Dog: freezes, emergency controls, runtime detection, install and supply-chain scanning (Gate 2, passed) |
| [module-ecommerce](https://github.com/Silokit/module-ecommerce) | Financial engine and commerce: Ledger, wallets, escrow with evidence and disputes, orders, test-mode payments, withdrawals, reconciliation, fees, chargebacks (Gate 2, passed; no real money) |

More repositories will follow the build order: one repository per PHP package (`module-core-contracts`, `module-core`, `module-security` …), then Flutter and React SDKs,
the MCP server, modules, other language SDKs and SiloKit Cloud.

## Who it's for

- **Creators:** vibe coders, entrepreneurs, small businesses and non-technical founders who know the
  problem they want to solve.
- **Developers:** PHP, Symfony, Flutter, React, infrastructure, security and financial-systems
  engineers who want to build the core, SDKs, modules and integrations.

## Get involved

SiloKit is **not yet open to external contributions**. The contributor licence agreement and licences
are under legal review. Until then:

- ⭐ Star and watch [contracts](https://github.com/Silokit/contracts) and [docs](https://github.com/Silokit/docs).
- Read the [architecture](https://github.com/Silokit/docs#reading-order) and the
  [decisions register](https://github.com/Silokit/docs/blob/main/decisions.md).
- Report security issues privately, as described in [SECURITY.md](https://github.com/Silokit/contracts/blob/main/SECURITY.md).

**Licence model (intended):** AGPLv3 + Commercial Licence + App Exception, so the app you build on
SiloKit stays yours. Until the final texts are published after legal review, no licence is granted.

---

*Build your idea. Keep control. Grow with confidence.*
