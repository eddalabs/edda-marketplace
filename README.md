# Edda Labs Marketplace

Claude Code plugin marketplace by Edda Labs. Install the plugins you need — each one provides specialized skills and documentation.

## Available Plugins

### `midnight` — Midnight Blockchain Development

Knowledge base skills for building on the Midnight blockchain. Each skill carries its own documentation under `skills/<skill-name>/docs/`.

**Skill: `/midnight-docs`**
- Official Midnight documentation navigator
- Finds and fetches docs from docs.midnight.network for any Midnight topic
- Covers Compact language, SDK, transactions, ZK proofs, nodes, DApp development, and more
- Uses the complete documentation index (100+ pages) to find the most relevant source
- No local docs — fetches live from the web

**Skill: `/midnight-docs-repos`**
- Deep repository knowledge base for Midnight internals
- Covers all four repositories: midnight-ledger (Rust), midnight-js (TypeScript SDK), midnight-wallet, midnight-zk
- Transaction architecture across all abstraction layers: Rust ledger, WASM bindings, JS SDK, wallet facade
- Includes glossary, transaction lifecycle, contract interactions, ZK proof system, and cross-layer mapping

| Doc | Covers |
|-----|--------|
| `midnight-overview.md` | Architecture, repositories, navigation guide |
| `midnight-transactions-deep-dive.md` | Full transaction lifecycle across all layers |
| `midnight-transaction-cheat-sheet.md` | Quick reference for transaction anatomy and gotchas |
| `midnightjs-REPOSITORY_REPORT.md` | midnight-js SDK monorepo structure |

**Skill: `/midnight-examples`**
- Reference patterns from official Midnight example DApps
- Use as a guide when building smart contracts, CLIs, and UIs
- Covers project structure, Compact patterns, SDK integration, React/Vite setup, and architecture patterns

| Doc | Covers |
|-----|--------|
| `example-zkloan.md` | ZKLoan Credit Scorer — privacy-preserving loan evaluation with Schnorr attestation, Kachina dual-state, React UI + CLI + attestation API |
| `example-kitties.md` | Midnight Kitties — NFT with breeding, offer-based marketplace, dual-environment API, multi-ledger state, witness-based randomness |
| `example-rwa.md` | Midnight RWA — compliance-gated asset tokenization with passport KYC, dual Merkle tree auth, two-token exchange, identity provider |

**Skill: `/midnight-contracts`**
- Annotated Compact contract reference
- Each contract ships as a pair: the raw `.compact` source plus a `.md` walkthrough explaining intent, ledger state, circuits, witnesses, and privacy boundaries
- Use as a starting point when designing your own Compact contracts or studying how a specific pattern is implemented

| Doc | Covers |
|-----|--------|
| `contract-bulletin.compact` | Compact source for the bulletin board contract |
| `contract-bulletin.md` | Walkthrough of the bulletin board contract — ledger state, circuits, witnesses, privacy model |

**Skill: `/midnight-starter`**
- Standard project structure and scaffolding reference
- Defines the canonical monorepo layout for new Midnight DApps (contract, CLI, frontend)
- Covers file placement, module boundaries, build pipeline (pnpm + Turbo), testing conventions, and deployment
- Based on: https://github.com/eddalabs/midnight-starter-template

| Doc | Covers |
|-----|--------|
| `starter-template.md` | Standard project structure, monorepo layout, module conventions |
| `integration-gotchas.md` | DApp integration pitfalls — Vite/Buffer polyfill, DApp Connector API, provider interfaces, proof server CORS, common runtime failures |

Targets: ledger v8.0.3 (main; v8.1.0 released; v9.0.1.0-alpha.1 on `ledger-9` branch), midnight-js v4.1.0, midnight-wallet facade v4.0.0 / wallet-sdk barrel v1.0.0, midnight-zk (proofs 0.8.0, circuits 7.0.0, curves 0.3.0, zk_stdlib 2.1.0)

---

## Installation

```bash
# Add the marketplace (one-time)
/plugin marketplace add eddalabs/edda-marketplace

# Install the plugin
/plugin install midnight
```

## Usage

```
# Ask about official docs
/midnight-docs How do I set up a local Midnight network?

# Ask about repository internals
/midnight-docs-repos How does transaction balancing work in midnight-js?

# Use example patterns as reference
/midnight-examples How do I set up a React UI with wallet connection for my Midnight DApp?

# Study annotated Compact contracts
/midnight-contracts Walk me through the bulletin board contract's ledger state and privacy model.

# Scaffold a new project or add features
/midnight-starter Where should I put my new contract's witness file?
```

## Recommended Plugins from Other Marketplaces

These plugins complement the Edda Labs ecosystem and are worth installing alongside ours:

| Plugin | Marketplace | Description |
|--------|-------------|-------------|
| `frontend-design` | `claude-plugins-official` | Create distinctive, production-grade frontend interfaces with high design quality. Generates creative, polished code that avoids generic AI aesthetics. |

```bash
# Install from the official marketplace
/plugin marketplace add claude-plugins-official
/plugin install frontend-design
```

---

## For maintainers

### Repository layout

```
plugins/midnight/
├── .claude-plugin/plugin.json
└── skills/
    ├── midnight-docs/SKILL.md              # web-fetch, no local docs
    ├── midnight-docs-repos/
    │   ├── SKILL.md
    │   └── docs/                           # repo deep-dive docs
    ├── midnight-examples/
    │   ├── SKILL.md
    │   └── docs/                           # example-* docs
    ├── midnight-contracts/
    │   ├── SKILL.md
    │   └── docs/                           # .compact sources + .md walkthroughs
    └── midnight-starter/
        ├── SKILL.md
        └── docs/                           # starter-template + integration-gotchas
```

Each skill owns the docs it references. There is no plugin-level `docs/` directory.

### Adding docs to an existing skill

Drop markdown files in `plugins/midnight/skills/<skill-name>/docs/` and reference them from that skill's `SKILL.md` using the relative path `docs/<file>.md`.

### Adding a new plugin

1. Create `plugins/<name>/` with `.claude-plugin/plugin.json` and a `skills/` directory.
2. For each skill, add `skills/<skill-name>/SKILL.md` and (if needed) `skills/<skill-name>/docs/`.
3. Add the plugin entry to `.claude-plugin/marketplace.json`.
4. Update this README.
