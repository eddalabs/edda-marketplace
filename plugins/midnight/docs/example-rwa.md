# Midnight RWA (Real World Assets) — Example Reference

> Privacy-preserving real-world asset tokenization with compliance gating on Midnight Network.
> Repository: https://github.com/bricktowers/midnight-rwa
> License: Apache 2.0

---

## 1. What This Example Demonstrates

The Midnight RWA project showcases how regulated real-world assets can be tokenized and traded on-chain without revealing holder information. It tokenizes hedge fund shares (tHF) exchangeable against Bitcoin (tBTC) at a 1:1 rate, restricted to accredited investors who pass identity verification and knowledge assessments — all enforced via zero-knowledge proofs.

**Key patterns to learn from this example:**
- Multi-layer compliance gating (KYC, geography, knowledge quiz, minimum collateral) enforced in ZK circuits
- Identity credential verification using passport data (MRZ format) with Schnorr signatures
- Dual Merkle tree authorization (separate trees for issuers and investors)
- Two-token system with exchange mechanics (tBTC liquidity token + tHF asset token)
- Off-chain identity provider service for credential signing
- Role-based access control (issuers vs investors)
- RxJS observable state streams for reactive UI
- Modular cryptography in Compact (generic signing separated from domain-specific identity)

---

## 2. Architecture Overview

```
User (Browser with Lace Wallet)
      │
      ├──► Identity API ──► Signs passport credentials with Schnorr (off-chain)
      │
      ├──► RWA API (SDK layer)
      │         │
      │         ├──► RWA Contract ──► Compliance gates + token exchange in ZK
      │         ├──► tBTC Contract ──► Demo faucet for test liquidity tokens
      │         └──► Indexer ──► On-chain state queries
      │
      └──► Midnight SDK ──► Transaction construction, proving, submission
```

**Five workspaces in a Turbo monorepo:**

| Workspace | What it does |
|-----------|-------------|
| `rwa-contract/` | Compact smart contract — compliance gating, token exchange, Merkle tree authorization |
| `tbtc-contract/` | Compact contract — test token faucet for demo liquidity |
| `identity-api/` | Off-chain credential signing service — issues signed passport credentials |
| `rwa-api/` | TypeScript SDK — contract interaction, RxJS state streams, provider configuration |
| `rwa-ui/` | React frontend — onboarding flow, token exchange (DEX), wallet integration |

See the repo README for current setup instructions and dependency versions.

---

## 3. Patterns: Smart Contract (Compact)

### Multi-Layer Compliance Gating

The `onboard()` circuit enforces four gates simultaneously in a single ZK proof:

| Gate | What it checks | How |
|------|---------------|-----|
| Knowledge | User answered quiz correctly | Verifies quiz commitment against stored hash |
| Identity | User has valid government credential | Validates Schnorr signature from registered identity provider |
| Geography | User's nationality is allowed | Checks country code in credential against allowed list |
| Wealth | User meets minimum collateral | Confirms at least 100 tBTC balance |

**Why this matters:** All four checks happen inside the circuit — the verifier (chain) only learns pass/fail, never the actual passport data, quiz answers, or balance details.

See: `rwa-contract/src/midnight-rwa.compact` — look for `onboard` circuit

### Dual Merkle Tree Authorization

The contract maintains two separate Merkle trees:
- **Issuer tree** — Authorized issuers who can add liquidity and mint tokens
- **Investor tree** — Onboarded investors who can trade

**Pattern:** When your DApp has distinct roles with different permissions, use separate Merkle trees rather than a single authorization structure. Witness functions locate the user's path in the relevant tree for proof generation.

See: `rwa-contract/src/midnight-rwa.compact` — `issuerAuthorizations` and `authorizations` ledger entries

### Modular Cryptography

The contract separates cryptographic concerns into distinct Compact files:

| File | Responsibility |
|------|---------------|
| `crypto.compact` | Generic Schnorr signing/verification on JubJub curve |
| `passportidentity.compact` | Domain-specific passport (MRZ format) credential handling |
| `midnight-rwa.compact` | Business logic that uses both |

**Pattern:** Keep generic cryptographic primitives separate from domain-specific logic. This enables reuse — the same signing module could verify credentials from different issuers or credential types.

### Two-Token Exchange System

- **tBTC** — Liquidity token (faucet-issued for demo)
- **tHF** — RWA token (only mintable by authorized issuers, only tradeable by onboarded investors)
- Exchange via `buyTHF()` / `sellTHF()` circuits at 1:1 rate

**Key circuits:**

| Circuit | Role | Who can call |
|---------|------|-------------|
| `mintTHF` | Create new tHF tokens | Authorized issuers |
| `provideTBTC` | Deposit tBTC liquidity | Authorized issuers |
| `buyTHF` | Exchange tBTC → tHF | Onboarded investors |
| `sellTHF` | Exchange tHF → tBTC | Onboarded investors |
| `onboard` | Complete compliance gating | Any user |
| `add` | Register new issuers | Existing issuers |

### Deterministic Signatures

Uses `generateDeterministicK()` to ensure the same credential always produces the same signature (RFC 6979-like pattern). This makes credentials cacheable and reproducible — important for repeated proof generation.

See: `rwa-contract/src/crypto.compact`

### Witness Layer

Witness functions provide private data to circuits:
- `findIssuerPath()` — Locate issuer in Merkle tree
- `findAuthorizationPath()` — Locate investor in authorization tree
- `localSecretKey()` — Access user's private key
- `reduceChallenge()` — Modular arithmetic for field operations

See: `rwa-contract/src/witnesses.ts`

---

## 4. Patterns: Identity API

### Credential-as-a-Service

The identity API is a standalone microservice that signs passport data using Schnorr signatures on the JubJub curve. It's designed to be pluggable — in production, this would connect to real government credential infrastructure.

**Signing flow:**
1. Receive passport data (MRZ fields encoded as BigInt)
2. Generate deterministic k from secret key + credential
3. Compute challenge from curve point, public key, and credential
4. Return signed credential: `{ credential, signature: {r, s}, pk }`

**Pattern:** Separate credential issuance from on-chain verification. The identity provider signs data off-chain; the contract verifies the signature in a ZK circuit without seeing the raw data.

See: `identity-api/src/credential-service.ts`

### Government Signature Verification

The API also includes an EC P256 signature verifier for validating credentials against government public keys (SPKI DER format). This bridges the traditional PKI world with Midnight's ZK proofs.

See: `identity-api/src/government-signature-verifier.ts`

---

## 5. Patterns: RWA API (SDK Layer)

### Observable State Streams

The API exposes contract state as an RxJS observable:

```
state$ → { secretKey, publicKey, thfBalance, tbtcBalance }
```

Components subscribe to state changes and update reactively — no polling. This pattern combines public ledger state with private key material into a single stream.

See: `rwa-api/src/index.ts`

### Clean SDK Interface

The `RwaAPI` class provides a consistent interface:
- `deploy()` / `subscribe()` / `contractExists()` — Lifecycle
- `mint()` / `provideTBTC()` — Issuer operations
- `buyTHF()` / `sellTHF()` — Exchange operations
- `onboard()` — Compliance gating

See: `rwa-api/src/`

---

## 6. Patterns: UI (React)

### Provider Composition Stack

The UI nests providers for clean dependency injection:

```
RuntimeConfigurationProvider (loads /config.json)
  → ThemeProvider (Material-UI)
    → LocalStateProvider (browser localStorage)
      → MidnightWalletProvider (Lace wallet + all SDK providers)
```

See: `rwa-ui/src/App.tsx`

### Onboarding Flow

The onboarding component demonstrates a multi-step compliance flow:
1. Check wallet connection (shake animation if not connected)
2. Collect quiz answers (multiple-choice, encoded as BigInt)
3. Fetch signed passport from identity API
4. Submit to contract's `onboard()` circuit
5. Show success/failure with user feedback

See: `rwa-ui/src/Onboarding.tsx`

### DEX Component

Token exchange interface demonstrating buy/sell flows with progress spinners, snackbar notifications, and error handling. Includes a hidden deployment button (via localStorage flag) for contract initialization.

See: `rwa-ui/src/components/DexComponent.tsx`

### Wallet Connection

Demonstrates the Lace wallet connector pattern:
- Extension detection via polling (`window.midnight?.mnLace`)
- Version validation
- Authorization flow
- Provider initialization (private state, public data, ZK config, proof client)

See: `rwa-ui/src/components/connectToWallet.ts` and `MidnightWallet.tsx`

### Runtime Configuration

Frontend loads configuration from `/config.json` at startup — contract addresses, network ID, indexer URIs, logging level. This enables environment switching without rebuilds.

See: `rwa-ui/src/config/RuntimeConfiguration.tsx`

---

## 7. How This Differs From Other Examples

| Aspect | RWA | Kitties / ZKLoan |
|--------|-----|-----------------|
| Domain | Regulated asset tokenization | NFT collectibles / lending |
| Compliance | Multi-layer KYC enforced in ZK | None / single-tier evaluation |
| Identity | Passport MRZ verification | PIN-based pseudonymous ID |
| Authorization | Dual Merkle trees (issuers + investors) | Single admin or provider registry |
| Token model | Two-token exchange (tBTC ↔ tHF) | Single token or offer-based |
| Crypto modules | Modular (generic + domain-specific) | Inline or single module |
| Regulatory | Geography restrictions, knowledge quiz | None |

---

## 8. When to Reference This Example

Use this example as a starting point when:
- Building a compliance-gated DApp (KYC, accreditation, geography restrictions)
- Implementing identity verification with real-world credentials (passport, government ID)
- Tokenizing regulated assets that require investor qualification
- Designing multi-role access control with separate authorization structures
- Building a token exchange or DEX on Midnight
- Implementing off-chain credential signing that's verified on-chain in ZK
- Needing modular cryptographic patterns in Compact (reusable across credential types)
- Setting up an onboarding flow with multi-step compliance gates

For current setup instructions, dependency versions, and the latest implementation details, always refer to the repository: https://github.com/bricktowers/midnight-rwa
