# ZKLoan Credit Scorer DApp — Example Reference

> Full-stack privacy-preserving loan evaluation DApp on Midnight Network.
> Repository: https://github.com/midnightntwrk/example-zkloan
> License: Apache 2.0

---

## 1. What This Example Demonstrates

The ZKLoan Credit Scorer shows how to build a DApp where sensitive financial data (credit scores, income, employment duration) is evaluated confidentially using zero-knowledge proofs. Only loan approval decisions are disclosed on-chain — the underlying financial data never leaves the user's local environment.

**Key patterns to learn from this example:**
- Kachina dual-state architecture (private off-chain + public on-chain)
- Compact smart contract with multiple circuits and admin roles
- Off-chain attestation service with Schnorr signatures for data verification
- Batched migration pattern to work within ZK circuit constraints
- Full-stack structure: contract + CLI + React UI + attestation API

---

## 2. Architecture Overview

```
User (Browser/CLI)
      │
      ├──► Attestation API ──► Signs credit data with Schnorr (off-chain)
      │
      ├──► Compact Contract ──► Evaluates credit tier in ZK circuit
      │         │                  (private data never goes on-chain)
      │         └──► On-chain: only approval decision + authorized amount
      │
      └──► Midnight SDK ──► Transaction construction, proving, submission
```

**Four components, each in its own directory:**

| Component | What it does |
|-----------|-------------|
| `contract/` | Compact smart contract — circuit logic, witnesses, Schnorr verification |
| `zkloan-credit-scorer-cli/` | CLI — SDK integration, wallet setup, interactive commands |
| `zkloan-credit-scorer-ui/` | React frontend — wallet connection, loan forms, state display |
| `zkloan-credit-scorer-attestation-api/` | REST service — signs credit data with Schnorr for on-chain verification |

See the repo README for current setup instructions and dependency versions.

---

## 3. Patterns: Smart Contract (Compact)

### Dual-State Design (Kachina)

The contract splits data between private and public state:

**Private state (off-chain, local to user):**
- Sensitive data: credit score, income, tenure
- Cryptographic material: attestation signatures, PIN-derived keys

**Public ledger (on-chain):**
- Loan decisions (approved/rejected/proposed) and authorized amounts
- User blacklist status
- Registered attestation providers

**Why this matters:** This is the core Midnight privacy pattern. When building your own contract, decide what belongs in private state vs the ledger. The ZKLoan example is a good reference for how to split these concerns.

### Explicit Disclosure

Compact enforces "privacy by default" — witness-derived data must be explicitly wrapped with `disclose()` before it can appear on-chain. The contract demonstrates this by computing credit tiers entirely in the circuit and only disclosing the final approval decision.

See: `contract/src/zkloan-credit-scorer.compact`

### Circuit Design

The contract has multiple circuits serving different roles:

**User circuits:** `requestLoan`, `respondToLoan`, `changePin`
**Admin circuits:** `blacklistUser`, `removeBlacklistUser`, `transferAdmin`, `registerProvider`, `removeProvider`
**Internal:** `evaluateApplicant` — verifies Schnorr signature and assigns credit tier

This pattern of separating user vs admin circuits with role-based access control is reusable across DApps.

### Tiered Evaluation Logic

The `evaluateApplicant` circuit demonstrates how to implement business logic inside a ZK circuit — it evaluates credit data against multiple threshold tiers and returns the matching result. The thresholds are hardcoded in the circuit (they become part of the ZK proof).

### Batched Migration Pattern

**Problem:** ZK circuits have fixed computation costs — you cannot iterate over variable-size collections.

**Solution:** The `changePin` circuit processes loans in fixed-size batches (e.g., 5 per transaction). An on-chain ledger entry (`onGoingPinMigration`) tracks progress across multiple transactions until migration completes.

**When to use this pattern:** Any time your circuit needs to process a user's collection of items and you can't guarantee an upper bound that fits in one circuit execution.

See: `contract/src/zkloan-credit-scorer.compact` — look for `changePin` and `onGoingPinMigration`

### Schnorr Signature Verification

The contract includes a Schnorr signature verifier on the JubJub curve, used to verify that credit data was signed by a registered attestation provider. This prevents users from fabricating witness data.

**Pattern:** When your DApp needs to verify that off-chain data is authentic, use cryptographic attestation. The provider signs data off-chain, and the circuit verifies the signature without exposing the signed data.

See: `contract/src/schnorr.compact` and `contract/src/witnesses.ts`

### Witness Implementation

Witnesses provide private data to the circuit. The TypeScript witness file demonstrates:
- Extracting data from private state for the circuit
- Helper functions for modular arithmetic (needed for cryptographic operations in circuits)

See: `contract/src/witnesses.ts`

---

## 4. Patterns: CLI

### SDK Integration

The CLI demonstrates the standard pattern for integrating with the Midnight SDK:

- **Deploy** a new contract instance with provider configuration
- **Join** an existing contract by address
- **Call circuits** with proper transaction construction, balancing, and finalization
- **Manage wallets** — BIP39 mnemonic import, seed loading, fresh generation

See: `zkloan-credit-scorer-cli/src/api.ts`

### Wallet Initialization

Three wallet setup strategies demonstrated:
1. **BIP39 Mnemonic** — Import from seed phrase (production)
2. **Environment variable seed** — Load from config (development)
3. **Fresh generation** — Auto-create (testing)

Each derives the full set of keys needed: shielded, unshielded, and dust.

See: `zkloan-credit-scorer-cli/src/api.ts` — wallet setup section

### Environment Configuration

The CLI shows how to configure for multiple environments (local, testnet, preprod, preview) with separate entry points and config objects specifying indexer, node, and proof server endpoints.

See: `zkloan-credit-scorer-cli/src/config.ts` and the various `*-remote.ts` / `*-local.ts` entry files

### Attestation Integration

The CLI demonstrates the flow of fetching an attestation signature from an external service, storing it in private state, then invoking the contract circuit that verifies it.

See: `zkloan-credit-scorer-cli/src/cli.ts` — loan request flow

---

## 5. Patterns: UI (React)

### Browser Setup for Midnight SDK

The UI shows how to configure a browser environment for the Midnight SDK:
- **WASM support** in Vite config
- **Node polyfills** (Buffer, process) required by SDK dependencies
- **CommonJS compatibility** for mixed module formats
- **Excluding specific packages** from Vite pre-bundling

See: `zkloan-credit-scorer-ui/vite.config.ts` and `src/globals.ts`

### State Management

The UI uses a React context with RxJS observables for tracking deployment state and contract interactions. Key patterns:
- Observable-based deployment tracking
- In-memory private state provider
- Attestation signature flow integrated into the UI

See: `zkloan-credit-scorer-ui/src/contexts/ZKLoanContext.tsx`

### Component Structure

The UI separates concerns into focused components:
- **Contract connection** — Address input, connection status
- **Private state management** — Profile selection, PIN input (local only)
- **Loan request form** — User input with validation
- **Loan portfolio** — Display results, accept/decline actions

See: `zkloan-credit-scorer-ui/src/components/`

---

## 6. Patterns: Attestation API

### Off-Chain Data Verification

The attestation API demonstrates a pattern for verifying off-chain data on-chain without exposing it:

1. External service holds private data (credit scores)
2. Service signs data using Schnorr on JubJub curve
3. Client receives signature and stores in private state
4. ZK circuit verifies the signature — if valid, the data is trusted without being revealed

**Endpoints:**
- Attestation signing endpoint (POST)
- Provider info endpoint (GET) — returns public key for on-chain registration
- Health check

See: `zkloan-credit-scorer-attestation-api/src/`

### Provider Registration

The attestation service logs the exact `registerProvider()` call needed to register it on-chain at startup. This bridges the off-chain service to the on-chain contract.

---

## 7. When to Reference This Example

Use this example as a starting point when:
- Building a DApp that evaluates private data and only discloses decisions
- Implementing off-chain attestation for data your contract needs to trust
- Setting up a full-stack Midnight project (contract + CLI + UI)
- Handling variable-size data in circuits (batched migration pattern)
- Configuring a React app to work with the Midnight SDK and WASM

For current setup instructions, dependency versions, and the latest implementation details, always refer to the repository: https://github.com/midnightntwrk/example-zkloan
