# Edda Labs Marketplace

Private Claude Code plugin marketplace by Edda Labs. Install the plugins you need — each one provides specialized skills and documentation.

## Available Plugins

### `midnight` — Midnight Blockchain Development

Knowledge base skills for building on the Midnight blockchain.

**Skill: `/midnight-docs`**
- Official Midnight documentation navigator
- Finds and fetches docs from docs.midnight.network for any Midnight topic
- Covers Compact language, SDK, transactions, ZK proofs, nodes, DApp development, and more
- Uses the complete documentation index (100+ pages) to find the most relevant source

**Skill: `/midnight-docs-repos`**
- Deep repository knowledge base for Midnight internals
- Covers all four repositories: midnight-ledger (Rust), midnight-js (TypeScript SDK), midnight-wallet, midnight-zk
- Transaction architecture across all abstraction layers: Rust ledger, WASM bindings, JS SDK, wallet facade
- Includes glossary, transaction lifecycle, contract interactions, ZK proof system, and cross-layer mapping

**Skill: `/midnight-examples`**
- Reference patterns from official Midnight example DApps
- Use as a guide when building smart contracts, CLIs, and UIs
- Covers project structure, Compact patterns, SDK integration, React/Vite setup, and architecture patterns
- Examples included:
  - **ZKLoan Credit Scorer** — Privacy-preserving loan evaluation with Schnorr attestation, three-tier credit scoring, Kachina dual-state, batched migration, React UI + CLI + attestation API
  - **Midnight Kitties** — NFT collectible with breeding, offer-based marketplace, dual-environment API, multi-ledger state, witness-based randomness, full monorepo
  - **Midnight RWA** — Compliance-gated asset tokenization with passport KYC, dual Merkle tree auth, two-token exchange, modular cryptography, identity provider service

**Skill: `/midnight-starter`**
- Standard project structure and scaffolding reference
- Defines the canonical monorepo layout for new Midnight DApps (contract, CLI, frontend)
- Covers file placement, module boundaries, build pipeline (pnpm + Turbo), testing conventions, and deployment
- Based on: https://github.com/eddalabs/midnight-starter-template

**Documentation included:**

| Document | Covers |
|----------|--------|
| `midnight-overview.md` | Architecture, repositories, navigation guide |
| `midnight-transactions-deep-dive.md` | Full transaction lifecycle across all layers |
| `midnight-transaction-cheat-sheet.md` | Quick reference for transaction anatomy and gotchas |
| `midnightjs-REPOSITORY_REPORT.md` | midnight-js SDK monorepo structure |
| `integration-gotchas.md` | DApp integration pitfalls — Vite/Buffer polyfill, DApp Connector API, provider interfaces, proof server CORS, common runtime failures |
| `example-zkloan.md` | ZKLoan DApp — contract, CLI, UI, attestation API reference |
| `example-kitties.md` | Kitties DApp — NFT, breeding, marketplace, dual-env API, monorepo |
| `example-rwa.md` | RWA DApp — compliance gating, KYC, token exchange, identity verification |
| `starter-template.md` | Standard project structure, monorepo layout, module conventions |

Targets: ledger v8.0.3 (main; v8.1.0 released; v9.0.1.0-alpha.1 on `ledger-9` branch), midnight-js v4.1.0, midnight-wallet facade v4.0.0 / wallet-sdk barrel v1.0.0, midnight-zk (proofs 0.8.0, circuits 7.0.0, curves 0.3.0, zk_stdlib 2.1.0)

---

### `web2` — Full-Stack Web2+Web3 Development

Knowledge base skills and MCP servers for building full-stack Midnight DApps with Web2 infrastructure.

**Skill: `/web2-starter`**
- Full-stack project structure and architecture reference
- Covers the three-service split: React frontend (Vite + Clerk), Convex backend (real-time DB), Fastify bot server (Inngest worker)
- Architecture patterns: intent tracking, durable workflows, HD wallet derivation, dust management
- Environment setup, deployment (Vercel + Docker + Convex), and extension guides
- Based on: https://github.com/eddalabs/midnight-starter-template-full-stack

**Skill: `/web2-docs`**
- Web2 technology documentation navigator
- Fetches official docs from Convex, Inngest, Clerk, and Fastify
- Bridges generic Web2 docs to the Midnight DApp context

**Documentation included:**

| Document | Covers |
|----------|--------|
| `full-stack-starter-template.md` | Complete monorepo structure, architecture, all three services |
| `convex-patterns.md` | Schema design, intent tracking, reactive queries, Clerk auth |
| `inngest-bot-patterns.md` | Durable workflows, bot pool, task execution, dust management |

---

## Installation

### CLI (Claude Code)

```bash
# Add the marketplace (one-time)
/plugin marketplace add eddalabs/edda-marketplace

# Install plugins
/plugin install midnight
/plugin install web2
```

Requires read access to this repository.

### Cowork (upload)

Download or build the `midnight-plugin.zip` and upload it via the Cowork plugin upload interface.

## Usage

### Midnight plugin

```
# Ask about official docs
/midnight-docs How do I set up a local Midnight network?

# Ask about repository internals
/midnight-docs-repos How does transaction balancing work in midnight-js?

# Use example patterns as reference
/midnight-examples How do I set up a React UI with wallet connection for my Midnight DApp?

# Scaffold a new project or add features
/midnight-starter Where should I put my new contract's witness file?
```

### Web2 plugin

```
# Full-stack project structure and architecture
/web2-starter How do I add a new Inngest workflow for my contract?

# Web2 technology docs
/web2-docs How do I set up Convex HTTP actions with authentication?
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

### Adding docs to an existing plugin

Drop markdown files in `plugins/<plugin-name>/docs/` and reference them in the plugin's SKILL.md files.

### Adding a new plugin

1. Create `plugins/<name>/` with `.claude-plugin/plugin.json`, `skills/`, and `docs/`
2. Add the plugin entry to `.claude-plugin/marketplace.json`
3. Update this README.
