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
- **Modules:** domains, payments, launch tools, deploy, channels, communications and infrastructure, installed without editing core code

## What we're building towards: the Day Test

Arrive with an idea at 08:00 and leave with a full, operational platform by evening:

```
08:00 Idea → 08:15 silokit create → 09:00 AI builds on the skeleton → 11:00 install modules
→ 12:00 Live Agent check → 13:00 buy a domain → 14:00 one-click deploy → 15:00 test live
→ 16:00 go live → 17:00 first order → evening: full platform
```

**The rule:** if any step needs manual SSH, DNS, Cloudflare, Nginx, SSL, JWT or `X-Silo-Id` work, SiloKit
failed that step. The Live Agent, the modules and Deploy must handle it.

The step-by-step flow, with who does what at each hour and the CI gate that enforces it, is in
**[Day Test flow](https://github.com/Silokit/docs/blob/main/day-test-flow.md)**. It's a target, not
today's capability: a **Simulated Day Test** (test providers only) runs in CI first, and the
**Live Day Test**, with real money, comes only after the real-money gate.

## Status

We're building the foundation first, in a locked order, and proving each stage before the next.

| | |
| --- | --- |
| Architecture | Ratified (spec v12.1.1, 1 Dec 2026). The 19 platform modules from SK-ARCH-13 were approved on 3 Dec 2026 ([D37](https://github.com/Silokit/docs/blob/main/decisions.md#d37)) |
| Contracts | **0.2.0 draft**: OpenAPI, JSON Schemas, state machines, conformance tests |
| PHP SDK | **In progress**: `module-core-contracts` conforms to contracts 0.2.0. `module-core` has Silo isolation, Policy, audit (hash-chained, signed checkpoints), idempotency, the outbox and event delivery, the Silo lifecycle and restore. All of it passes against PostgreSQL 16. **Gates 1 and 2 pass**: a complete simulated sale, partial settlement and recovery, fees and chargebacks, with all 14 Gate 2 proof tests met |
| Now building | **`module-domain`** (Gate 3): domains, DNS changes under approval, domain connections, readiness checks |
| Scaffolded | 19 module skeletons (channels, communications, gateway, observability, storage, cache, content delivery, infrastructure, database, networking, backup, disaster recovery, conversation, memory, context, agent, workflow, evidence, configuration). Each has a README with its purpose, boundaries and where to start; none is built yet |
| Marketplace example | A **thin app** is built ([D36](https://github.com/Silokit/docs/blob/main/decisions.md#d36)): it installs SiloKit with Composer, boots from `silokit.yaml` and runs a complete simulated sale through the facade, tested on PostgreSQL in CI. `module-gigs` is deferred, so Gate 3 stays open |
| Real money | **Not supported.** Live payments stay technically blocked until independent reviews, legal review and recovery testing are complete |

Nothing here is production software yet.

## Repositories

| Repository | What it is |
| --- | --- |
| [contracts](https://github.com/Silokit/contracts) | The source of truth: API, schemas, events and lifecycles every SDK must follow |
| [docs](https://github.com/Silokit/docs) | Vision, architecture, decisions and governance |
| [examples](https://github.com/Silokit/examples) | The thin marketplace example: a simulated sale on SiloKit, end to end |
| [module-core-contracts](https://github.com/Silokit/module-core-contracts) | PHP contracts: value objects, lifecycles, error codes, interfaces |
| [module-core](https://github.com/Silokit/module-core) | PHP Core: the facade apps import, Module Registry, Policy |
| [module-security](https://github.com/Silokit/module-security) | Sniffer Dog: freezes, emergency controls, runtime detection, install and supply-chain scanning (Gate 2, passed) |
| [module-ecommerce](https://github.com/Silokit/module-ecommerce) | Financial engine and commerce: Ledger, wallets, escrow with evidence and disputes, orders, test-mode payments, withdrawals, reconciliation, fees, chargebacks (Gate 2, passed; no real money) |
| [module-domain](https://github.com/Silokit/module-domain) | Domains: bring-your-own domain verification, DNS changes under approval, TLS, connecting domains to deployments (Gate 3, in development) |

**Module skeletons** (scaffolded, not built; each README says where to start):

| Group | Repositories |
| --- | --- |
| Gate 4 | [channels](https://github.com/Silokit/module-channels) · [communications](https://github.com/Silokit/module-communications) · [gateway](https://github.com/Silokit/module-gateway) · [observability](https://github.com/Silokit/module-observability) · [storage](https://github.com/Silokit/module-storage) · [cache](https://github.com/Silokit/module-cache) · [content-delivery](https://github.com/Silokit/module-content-delivery) |
| Gate 5 | [infrastructure](https://github.com/Silokit/module-infrastructure) · [database](https://github.com/Silokit/module-database) · [networking](https://github.com/Silokit/module-networking) · [backup](https://github.com/Silokit/module-backup) · [disaster-recovery](https://github.com/Silokit/module-disaster-recovery) |
| Application Platform | [conversation](https://github.com/Silokit/module-conversation) · [memory](https://github.com/Silokit/module-memory) · [context](https://github.com/Silokit/module-context) · [agent](https://github.com/Silokit/module-agent) · [workflow](https://github.com/Silokit/module-workflow) · [evidence](https://github.com/Silokit/module-evidence) · [configuration](https://github.com/Silokit/module-configuration) |

Every module, with its status and boundaries, is in the
[module catalogue](https://github.com/Silokit/docs/blob/main/architecture/module-catalogue.md). Still to
come: `module-launch`, `module-platform`, `module-frontend` and `module-deploy`, then the MCP server,
SiloKit Cloud, and the Flutter, React and other language SDKs.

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
