# Midnight: Overview & Navigation Guide

> Start here. This document explains what Midnight is, how the tooling is structured, and where to find detailed information in the companion notes.
> Updated for: ledger v8.0.3, midnight-js v4.0.4, midnight-wallet v3.0.0, midnight-zk (latest)

---

## 1. What is Midnight

Midnight is a **privacy-focused blockchain** that uses zero-knowledge proofs to enable confidential smart contracts. Unlike fully transparent chains (Ethereum) or fully private ones (Zcash), Midnight provides a **hybrid model** where developers choose what's public and what's private per-contract.

**Core design choices:**
- **Hybrid UTXO model**: Three token types coexist — shielded (private via ZK proofs), unshielded (transparent like Bitcoin UTXOs), and dust (non-transferable fee tokens)
- **Smart contracts via Compact**: A purpose-built DSL that compiles to ZK circuits. Developers write high-level logic; the compiler handles the cryptography
- **ZSwap protocol**: Manages shielded tokens using a Zerocash-style commitment/nullifier paradigm with a Merkle tree of height 32 (~4 billion coins)
- **PLONK proof system**: Zero-knowledge proofs over BLS12-381 with KZG polynomial commitments
- **Native token**: Night (1 Night = 10^6 Stars). Exists in both shielded and unshielded forms. Max supply: 24 billion Night
- **Dust**: Non-transferable shielded token generated passively from held Night UTXOs. Used exclusively for transaction fees (1 Dust = 10^15 Specks)
- **Two-phase transactions**: Every transaction has a guaranteed phase (atomic — fails entirely) and optional fallible phases (fail independently without affecting the rest)

---

## 2. The Four Repositories

All source code lives in `/home/erick/midnight/` as four independent git repositories:

```
DApp Developer
  |
  v
midnight-js (TypeScript SDK, v4.0.4)
  |                          |
  | depends on               | delegates proving/balancing to
  v                          v
@midnight-ntwrk/ledger-v8   midnight-wallet (TypeScript, v3.0.0)
(WASM compiled from Rust)      |
  |                            | uses
  | built from                 v
  v                          @midnight-ntwrk/ledger-v8
midnight-ledger (Rust, v8.0.3)
  |
  | proof system from
  v
midnight-zk (Rust, proofs v0.7.0, circuits v6.0.0)
```

### midnight-ledger (Rust, v8.0.3)
The core blockchain logic. 24 crates covering transaction types, validation, state management, and ZK verification.

| Key Crate | Purpose |
|-----------|---------|
| `ledger` | Transaction assembly, semantics (seal/bind/merge/prove/verify), validation |
| `zswap` | Shielded coin protocol — commitments, nullifiers, Merkle tree, spend/output/sign proofs |
| `coin-structure` | Token types, coin data, user/contract addresses |
| `storage-core` / `storage` | Merkle-ized state storage with arena allocator and smart pointers |
| `onchain-vm` / `onchain-runtime` | Contract execution VM with cost model, BlockContext, transcripts |
| `base-crypto` / `transient-crypto` | SHA-256, Poseidon, Pedersen commitments, Schnorr signatures, encryption |
| `zkir` / `zkir-v3` | Zero-Knowledge Intermediate Representation (v3 adds typed inputs) |
| `ledger-wasm` | WebAssembly bindings exposing the Rust types to TypeScript |

### midnight-js (TypeScript, v4.0.4)
The official SDK for building dApps. 13 packages in a Yarn/Turbo monorepo.

| Key Package | Purpose |
|-------------|---------|
| `midnight-js` | Barrel package re-exporting contracts, types, utils, networkId |
| `contracts` | `deployContract()`, `submitCallTx()`, `findDeployedContract()`, scoped transactions |
| `types` | Provider interfaces (`MidnightProviders`), error types, transaction types |
| `indexer-public-data-provider` | GraphQL + WebSocket client for querying/streaming chain state |
| `http-client-proof-provider` | HTTP client for external proof server |
| `dapp-connector-proof-provider` | Wallet-delegated proving via DApp Connector API |
| `level-private-state-provider` | Encrypted local state storage (LevelDB + AES-256-GCM) |
| `compact` | Compact compiler fetch/run CLI tools |

### midnight-wallet (TypeScript, v3.0.0)
The wallet SDK implementing key management, coin selection, balancing, signing, and proving.

| Key Package | Purpose |
|-------------|---------|
| `facade` | Unified API combining all three wallet types |
| `shielded-wallet` | ZK-based private token management |
| `unshielded-wallet` | Transparent UTXO management |
| `dust-wallet` | Fee token management and fee calculation |
| `capabilities` | Coin selection, transaction balancing, proving, submission |
| `hd` | HD key derivation (`m/44'/2400'/{account}'/{role}/{index}`) |
| `address-format` | Bech32m address encoding/decoding |
| `indexer-client` | GraphQL client for chain state sync |

### midnight-zk (Rust, proofs v0.7.0 / circuits v6.0.0)
The zero-knowledge proof system underlying all privacy features.

| Crate | Purpose |
|-------|---------|
| `proofs` | PLONK prover/verifier with KZG commitments, LogUp lookups, linearization |
| `circuits` | Halo2-based gadgets: Poseidon, SHA-256/512, RIPEMD-160, ECC, field ops, in-circuit verifier |
| `curves` | BLS12-381, Jubjub (embedded), K256 (secp256k1), Curve25519 |
| `aggregation` | IVC framework for incremental proof chains |
| `zkir` | Instruction-based circuit IR |
| `zk_stdlib` | Fixed chip architecture and standard library for circuit developers |

---

## 3. How a dApp Works End-to-End

### Step 1: Write a Compact Contract
Compact is Midnight's DSL for privacy-preserving smart contracts. It compiles to:
- JavaScript runtime (circuit execution logic, constructor, state conversion)
- TypeScript declarations (`Contract`, `Witnesses`, `Ledger` types)
- ZK artifacts: prover keys (`.prover`), verifier keys (`.verifier`), ZKIR (`.bzkir`)

### Step 2: Set Up Providers
The SDK uses a provider pattern — 7 pluggable interfaces:
```
MidnightProviders = {
  privateStateProvider   // Local encrypted state (LevelDB + AES-256-GCM)
  publicDataProvider     // GraphQL indexer for chain state queries
  zkConfigProvider       // ZK artifact loading (HTTP or filesystem)
  proofProvider          // Proof generation (HTTP server, DApp Connector, or WASM)
  walletProvider         // Balance + sign transactions
  midnightProvider       // Submit transactions to node
  loggerProvider?        // Optional structured logging
}
```

### Step 3: Deploy
```typescript
const deployed = await deployContract(providers, { compiledContract, privateState });
```
Under the hood: construct tx -> prove (ZK) -> balance (wallet adds fee payment) -> submit -> wait for finality

### Step 4: Call Contract Circuits
```typescript
const result = await deployed.callTx.transfer(receiverPk, amount);
```
Under the hood: execute circuit locally -> produce ZK proof -> balance fees with Dust -> submit

### Step 5: Query & Subscribe
- **Immediate queries**: `queryContractState()`, `queryUnshieldedBalances()`
- **Watch**: `watchForContractState()`, `watchForTxData()`
- **Streams**: `contractStateObservable()`, `unshieldedBalancesObservable()`
- **WebSocket subscriptions**: blocks, contract actions, shielded transactions, dust events

### Step 6: Maintain
- Insert/remove verifier keys for circuit upgrades
- Replace maintenance authority for governance transfers
- Batch multiple operations in scoped transactions

---

## 4. Key Concepts Quick Reference

| Concept | One-Liner | Deep Dive Section |
|---------|-----------|-------------------|
| **Night** | Native token, 1 Night = 10^6 Stars, max 24B supply | Deep Dive 3.2 |
| **Dust** | Non-transferable fee token, generated from held Night over ~1 week | Deep Dive 3.5, Cheat Sheet 11 |
| **Shielded Coin** | Private coin: on-chain = commitment in Merkle tree, value/owner hidden by ZK proof | Deep Dive 3.3 |
| **Commitment** | `SHA-256(CoinInfo + Recipient)` — hides coin contents, stored in Merkle tree | Deep Dive 3.3 |
| **Nullifier** | `SHA-256(CoinInfo + SenderEvidence)` — revealed when spending, prevents double-spend | Deep Dive 3.3 |
| **Intent** | Logical unit in a tx: offers + contract actions + dust + TTL + binding | Deep Dive 4.3, Cheat Sheet 1 |
| **Segment** | Numbered tx section. Segment 0 = guaranteed (atomic). 1+ = fallible (independent failure) | Cheat Sheet 4 |
| **ZSwap** | Shielded token protocol: commitments + nullifiers + Merkle tree + Pedersen balance | Deep Dive 3.3, 4.4 |
| **Pedersen Commitment** | Homomorphic: `h^v * g^r`. Enables balance verification without revealing values | Cheat Sheet 5 |
| **Binding** | Fiat-Shamir proof that tx is balanced (sum of all value commitments = 0) | Cheat Sheet 6 |
| **Compact** | Privacy-preserving smart contract DSL, compiles to JS + ZK artifacts | Deep Dive 10.3 |
| **Circuit** | A provable computation in a contract. Each circuit has a prover key + verifier key | Deep Dive 10 |
| **Transcript** | Serialized contract ops (reads/writes). Split into guaranteed + fallible | Deep Dive 7.5 |
| **Effects** | What a contract declares it did (nullifiers, mints, UTXO changes). Verified against actual tx | Cheat Sheet 10 |
| **ProofPreimage -> Proof** | Pre-proof placeholder replaced with real ZK proof during proving step | Deep Dive 5.1 |
| **EncryptionPublicKeyResolver** | v4.0.4: Per-recipient encryption key resolution for shielded outputs | JS Report 16 |

---

## 5. Abstraction Layers

```
+------------------------------------------------------------------+
|  WALLET LAYER (midnight-wallet v3.0.0)                           |
|  Three-wallet facade: Shielded + Unshielded + Dust               |
|  Key mgmt, coin selection, balancing, signing, proving, submit   |
+------------------------------------------------------------------+
|  SDK LAYER (midnight-js v4.0.4)                                  |
|  Provider pattern, contract deploy/call, proof orchestration,    |
|  state queries, per-recipient encryption                         |
+------------------------------------------------------------------+
|  LEDGER LAYER (midnight-ledger v8.0.3, compiled to WASM)         |
|  Transaction types, validation, ZK verification, Merkle tree,    |
|  UTXO set, cost model, BlockContext                              |
+------------------------------------------------------------------+
|  ZK LAYER (midnight-zk)                                          |
|  PLONK proofs, circuit gadgets, BLS12-381 curves, IVC, ZKIR     |
+------------------------------------------------------------------+
```

**Which layer answers which question:**

| Question | Layer | Where to Look |
|----------|-------|---------------|
| "How do I build a dApp?" | SDK | JS Report, this file section 3 |
| "How do I deploy/call a contract?" | SDK | JS Report 4, Deep Dive 7 |
| "How do transactions work internally?" | Ledger | Deep Dive 4-6, Cheat Sheet 1-6 |
| "How does the wallet balance a transaction?" | Wallet | Deep Dive 8-9 |
| "How do ZK proofs work?" | ZK | Deep Dive 12, Cheat Sheet 15 |
| "How do shielded coins work?" | Ledger + ZK | Deep Dive 3.3, 4.4, Cheat Sheet 5 |
| "How do fees work?" | Wallet + Ledger | Deep Dive 11.2, Cheat Sheet 11 |
| "What types exist at each level?" | Cross-layer | Deep Dive 13 (type mapping table) |

---

## 6. How to Navigate These Notes

| File | Purpose | When to Read |
|------|---------|-------------|
| **`midnight-overview.md`** (this file) | What Midnight is, holistic architecture, navigation | Start here. Read first for orientation |
| **`midnight-transactions-deep-dive.md`** | Complete transaction anatomy across all 4 layers, 1200+ lines | When you need to understand how things work at every level |
| **`midnight-transaction-cheat-sheet.md`** | Quick-reference companion to the deep dive | While coding — lookup transaction structure, API, gotchas |
| **`midnightjs-REPOSITORY_REPORT.md`** | JS SDK package inventory, all APIs, provider pattern, file locations | When building a dApp or understanding the SDK architecture |

**Reading strategy:**
1. Start with this overview for the big picture
2. Read the deep dive sections relevant to your task (use the table of contents)
3. Keep the cheat sheet open as a companion while working
4. Reference the JS report for SDK-specific package details and file locations

---

## 7. The Wallet Architecture

The wallet uses a **three-wallet facade** pattern, each handling a different token type:

| Wallet | Token Type | Privacy | Key Type | HD Role |
|--------|-----------|---------|----------|---------|
| **Shielded** | Any shielded token | Full (ZK proofs) | ZswapCoinSecretKey `[u8;32]` | Role 3 |
| **Unshielded** | Night + custom public tokens | None (transparent) | Schnorr SigningKey (Secp256k1) | Role 0/1 |
| **Dust** | Dust (fees only) | Partial (ZK for spends) | DustSecretKey (Fr field element) | Role 2 |

**HD Key Derivation:** `m/44'/2400'/{account}'/{role}/{index}`
- Role 0: NightExternal (receiving), Role 1: NightInternal (change), Role 2: Dust, Role 3: Zswap, Role 4: Metadata

**Architecture patterns:**
- Functional core / imperative shell (Effect library for async + error handling)
- Branded types prevent invalid state: `ShieldedAddress`, `UnshieldedAddress`, `DustAddress`
- Unshielded wallet initialized with **public key only** — signing is external (hardware wallet support)
- Secret keys cleared from memory after use (v3.0.0)

**Proving modes** (via `ProvingService`):
| Mode | Where | Use Case |
|------|-------|----------|
| HTTP Server | External proof server | Production |
| WASM | In-browser Web Worker (10min timeout) | Browser dApps |
| Simulator | Mock proofs | Testing |

**Fee calculation** (v3.0.0 split):
- `calculateFee(transactions)` — context-free, transaction data only
- `estimateFee(secretKey, transactions, ttl?)` — wallet-aware, includes balancing overhead, may throw `InsufficientFundsError`

**State sync:** Wallet syncs with the indexer via GraphQL + WebSocket. Shielded wallet decrypts incoming `CoinCiphertext` with its secret key to discover received coins.

---

## 8. The ZK Proof System

### Proof Stack
```
zk_stdlib (standard library, fixed chip architecture)
  -> circuits (Halo2 gadgets: hash, ECC, field ops, parsing, verifier)
    -> proofs (PLONK prover/verifier, KZG commitments)
      -> curves (BLS12-381, Jubjub, K256, Curve25519)

aggregation (IVC framework) -> circuits + proofs
```

### What Needs Proofs

| Proof | Proves | Size |
|-------|--------|------|
| Spend proof | "I know a coin in the Merkle tree and I'm authorized to spend it" | 4,832 bytes |
| Output proof | "This commitment encodes a valid coin with consistent value commitment" | 4,832 bytes |
| Contract call proof | "I correctly executed the circuit and Effects match my declared operations" | Varies |
| Dust spend proof | "I own this dust token with the claimed generated value" | Varies |
| Binding proof | "The sum of all value commitments is zero (tx is balanced)" | Fiat-Shamir |

### Supported Curves

| Curve | Role |
|-------|------|
| BLS12-381 | Main proof curve, KZG commitments |
| Jubjub | Embedded curve for Pedersen commitments in-circuit |
| K256 (secp256k1) | Bitcoin/Ethereum signature verification in circuits |
| Curve25519 | Edwards curve for additional signature schemes |

### Circuit Cost Reference

| Circuit | Rows | Purpose |
|---------|------|---------|
| Poseidon | 702 | ZK-friendly hashing (Dust, Merkle trees) |
| Map Get | 2,580 | State lookups |
| Map Insert | 5,160 | State writes |
| SHA-256 | 9,314 | Persistent data hashing (commitments, nullifiers) |
| RIPEMD-160 | 13,715 | Bitcoin address compatibility |
| SHA-512 | 22,686 | Extended hashing |

### Recent Optimizations
- **Prover/verifier linearization**: Reduced proof size, subsumes vanishing argument
- **LogUp with selectors**: Efficient table membership proofs, restricts participating rows
- **Configurable arithmetic columns**: Flexible performance/space trade-offs
- **`fewer-point-sets` feature**: Reduced verifier MSM (Multi-Scalar Multiplication) length
- **IVC framework**: Constant-size proofs for chains of computations, step count hidden
- **zkir-v3 typed inputs**: Native scalar and JubjubPoint types in intermediate representation

---

## 9. Version Matrix

| Component | Version | Notes |
|-----------|---------|-------|
| midnight-ledger | 8.0.3 | Rust core, 24 crates |
| ledger-v8 (WASM) | 8.0.3 | JS-accessible ledger types |
| onchain-runtime-v3 (WASM) | 3.0.0 | Contract execution runtime |
| midnight-js | 4.0.4 | TypeScript SDK (v4.0.3 unpublished, succeeds v4.0.2) |
| midnight-wallet facade | 3.0.0 | Wallet SDK |
| midnight-zk proofs | 0.7.0 | PLONK prover/verifier |
| midnight-zk circuits | 6.0.0 | Halo2 circuit gadgets |
| midnight-zk curves | 0.2.0 | BLS12-381, Jubjub, K256, Curve25519 |
| midnight-zk aggregation | 0.1.2 | IVC framework |
| midnight-zk stdlib | 1.0.0 | Standard library |
| storage-core | 1.1.0 | Low-level Merkle storage |
| storage | 2.0.1 | High-level storage structures |
| compact-runtime | 0.15.0 | Compact language runtime |
| compact-js | 2.5.0 | Compact compiler integration |

---

*This overview was generated from cross-repo research across midnight-ledger (Rust), midnight-js (TypeScript), midnight-wallet (TypeScript), and midnight-zk (Rust). For deep dives, see the companion files listed in section 6.*
