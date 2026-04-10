# Midnight Kitties DApp — Example Reference

> Full-stack NFT collectible DApp with breeding mechanics and marketplace on Midnight Network.
> Repository: https://github.com/midnightntwrk/example-kitties
> License: Apache 2.0

---

## 1. What This Example Demonstrates

Midnight Kitties is a CryptoKitties-inspired DApp implementing a complete NFT ecosystem: digital collectible ownership, genetic breeding mechanics, and an offer-based marketplace. It's significantly more complex than basic examples (counter, hello-world) and demonstrates advanced patterns for building real-world DApps.

**Key patterns to learn from this example:**
- Multi-entity state management in Compact (kitties, offers, breeding genetics)
- NFT standard compliance with custom extensions
- Offer-based marketplace pattern (two-step buy flow)
- Witness-based randomness for DNA generation and breeding
- Dual-environment API (single codebase for browser + Node.js)
- Full monorepo structure with shared packages (contract, API, CLI, UI)
- Observable state streams with RxJS for reactive UI
- Provider-based dependency injection

---

## 2. Architecture Overview

```
User (Browser with Lace Wallet / CLI)
      │
      ├──► KittiesAPI (shared abstraction layer)
      │         │
      │         ├──► Compact Contract (kitty state, offers, breeding, NFT ops)
      │         ├──► Indexer (on-chain data queries)
      │         └──► Proof Server (ZK proof generation)
      │
      └──► Midnight SDK ──► Transaction construction, proving, submission
```

**Monorepo structure:**

| Directory | What it does |
|-----------|-------------|
| `packages/contracts/kitties/` | Compact smart contract — kitty state, breeding, marketplace, NFT standard |
| `packages/api/kitties/` | Shared API layer — single codebase for browser and Node.js |
| `packages/cli/kitties/` | Interactive CLI — wallet management, all contract operations |
| `packages/ui/` | Shared React component library |
| `apps/web/` | Vite-based React web application |
| `packages/compact/` | Contract compilation tools |
| `packages/eslint-config/`, `packages/typescript-config/` | Shared dev configuration |

Uses Yarn workspaces + Turbo for build orchestration.

See the repo README for current setup instructions and dependency versions.

---

## 3. Patterns: Smart Contract (Compact)

### Multi-Ledger State Design

The contract uses separate ledgers for different concerns:

| Ledger | Purpose |
|--------|---------|
| Kitties map | Maps kitty IDs to their data (DNA, gender, owner, price, sale status, generation) |
| Kitty counter | Tracks total minted kitties |
| Gender toggle | Deterministic gender assignment (alternates) |
| Offers map | Nested structure: kittyId → buyer → offer details |

**Why separate ledgers:** Enables targeted updates without full state rewrite. The nested offers map allows multiple buyers to bid on the same kitty independently.

See: `packages/contracts/kitties/src/kitties.compact`

### NFT Standard Compliance

The contract imports standard NFT operations from the Midnight contracts library: `balanceOf()`, `ownerOf()`, `approve()`, `setApprovalForAll()`. This enables interoperability with ecosystem tools while adding custom functionality on top.

**Pattern:** When building token-based DApps, start from the standard operations and extend rather than reimplementing from scratch.

### Witness-Based Randomness

DNA generation and breeding use a `createRandomNumber` witness to inject randomness from outside the circuit. Breeding combines parent DNA with a random seed to produce offspring.

**Important limitation:** Witness randomness is not cryptographically verifiable on-chain — the prover controls the random value. For production use cases requiring trustworthy randomness, additional validation mechanisms would be needed.

See: `packages/contracts/kitties/src/kitties.compact` — look for breeding circuits and witness definitions

### Offer-Based Marketplace

Instead of direct purchase, the marketplace uses a two-step flow:

1. Owner sets a price and marks kitty for sale
2. Buyer submits an offer (`createBuyOffer`) with bid amount
3. Owner reviews and approves/rejects offer (`approveOffer`)

**Why this pattern:** Decouples price setting from purchase execution. Enables counter-offers and negotiation. Prevents accidental purchases. The offer data lives in a separate nested ledger.

### Generation Inheritance

Breeding produces offspring with `generation = max(parent1.generation, parent2.generation) + 1`. Simple arithmetic that tracks breeding lineage depth — useful for any game mechanic or provenance tracking.

### Ownership and Approval Model

Multiple transfer mechanisms:
- `transferKitty()` — Owner-initiated direct transfer
- `transferKittyFrom()` — Transfer by approved address
- Breeding restriction: at least one parent must be owned by the caller

---

## 4. Patterns: Dual-Environment API

### Single Codebase, Two Runtimes

The API layer is the standout architectural pattern in this example. A single TypeScript codebase serves both browser and Node.js:

```
packages/api/kitties/src/
├── index.ts          # Node.js entry point
├── browser-index.ts  # Browser entry point
├── common/           # Shared logic (api.ts, types.ts, config.ts, utils.ts)
├── node/             # Node-specific implementations
└── browser/          # Browser-specific implementations
```

**How it works:** Package.json conditional exports point to different entry files. Shared business logic lives in `common/`, and platform-specific code (file I/O, storage, etc.) is isolated.

**When to use this pattern:** Any time your DApp needs both a CLI and a web UI consuming the same contract.

See: `packages/api/kitties/src/`

### Observable State Streams

The API exposes a `state$` RxJS observable that emits on contract state changes. This enables reactive UI updates without polling — components subscribe to state changes and re-render automatically.

See: `packages/api/kitties/src/common/api.ts`

### Provider Configuration

All providers (private state, public data, ZK config, proof server) are injected as a configuration object. This makes it trivial to switch between environments (local, testnet, preprod) or swap implementations for testing.

---

## 5. Patterns: CLI

### Menu-Driven Interactive Interface

The CLI uses a multi-level menu system:

**Level 1:** Deploy or join an existing contract
**Level 2:** Main operations — create kitty, view kitties, transfer, set price, make offer, breed, NFT operations, marketplace queries
**Level 3:** NFT submenu — balance queries, owner lookup, approval management

**Key patterns:**
- State machine flow with menu-driven prompts
- Wallet creation/restoration (fresh, from seed, from environment variable)
- Same `KittiesAPI` as the web UI — no duplicated contract interaction logic
- Multi-environment support (testnet-local, testnet-remote, standalone)

See: `packages/cli/kitties/src/cli.ts`

---

## 6. Patterns: UI (React)

### Component Architecture

```
App (Theme + Config + Providers)
  └── MidnightWalletProvider (Lace connector, provider setup)
      └── KittiesAppContent
          ├── WalletWidget (connection status)
          └── KittiesReader (contract connection)
              └── MyKittiesGallery
                  └── KittyCard[] (interactive cards with manage dialog)
```

### Wallet Integration

The UI demonstrates the Lace wallet connector pattern:
- Browser extension detection and connection
- Lazy provider creation on wallet connect (avoids initialization cost)
- Error handling for wallet not found, version incompatible, timeout
- Transaction balancing and proof generation via wallet

See: `apps/web/src/` and `packages/ui/`

### Kitty Visualization

Each kitty card renders an SVG based on the kitty's DNA. The card includes a management dialog with tabs for: transfer, selling (set price), offers (view/approve), and breeding (select partner).

### State Management

Uses React Context + custom hooks (no Redux/Zustand). Lightweight approach with:
- `LocalStateProviderContext` — Browser-level persistent state via localStorage
- `useLocalState()` hook with safety checks
- Provider nesting: Config → LocalState → Wallet → Content

### Browser Setup for Midnight SDK

Same patterns as other Midnight UI examples but in a monorepo context:
- Vite with WASM support
- Node polyfills (Buffer, process)
- Dynamic import of KittiesAPI to avoid compilation issues

See: `apps/web/vite.config.ts`

---

## 7. How This Differs From Other Examples

| Aspect | Kitties | Counter / Hello-World |
|--------|---------|----------------------|
| Complexity | Multi-entity state, marketplace, breeding | Single-value state |
| Operations | 20+ endpoints | 1-2 endpoints |
| UI | Full React web app + component library | CLI only |
| API | Dual-environment (browser + Node.js) | Node.js only |
| State | Multiple ledgers, nested structures | Single ledger |
| Randomness | Witness-based DNA generation | None |
| Packages | 7+ interdependent | 1-2 |
| Marketplace | Offer-based negotiation | None |

---

## 8. When to Reference This Example

Use this example as a starting point when:
- Building an NFT or collectible DApp on Midnight
- Implementing a marketplace with offer/negotiation mechanics
- Needing a shared API layer for both CLI and web UI (dual-environment pattern)
- Managing complex multi-entity state in Compact (multiple ledgers, nested maps)
- Setting up a monorepo with shared packages for a Midnight DApp
- Implementing reactive UI with RxJS observable state streams
- Adding wallet integration (Lace connector) to a React app
- Implementing game mechanics (breeding, genetics, generation tracking)

For current setup instructions, dependency versions, and the latest implementation details, always refer to the repository: https://github.com/midnightntwrk/example-kitties
