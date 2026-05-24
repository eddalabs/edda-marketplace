# Midnight Transactions: Complete Deep Dive

> Consolidated research across `midnight-ledger` (Rust core), `midnight-js` (TypeScript SDK), `midnight-wallet` (Wallet SDK), and `midnight-zk` (ZK proof system).
> Updated for: ledger v8.0.3 (main; v8.1.0 released; v9.0.1.0-alpha.1 on ledger-9 branch), midnight-js v4.1.0, midnight-wallet facade v4.0.0 / wallet-sdk barrel v1.0.0, midnight-zk (proofs 0.8.0 / circuits 7.0.0 / curves 0.3.0 / zk_stdlib 2.1.0 / aggregation 0.1.2).

---

## Table of Contents

1. [Glossary](#1-glossary)
2. [Architecture Overview](#2-architecture-overview)
3. [Asset Representation On-Chain](#3-asset-representation-on-chain)
4. [Transaction Primitives (Lowest Level)](#4-transaction-primitives-lowest-level)
5. [Transaction Lifecycle: Intent to Finality](#5-transaction-lifecycle-intent-to-finality)
6. [Transaction Creation — Low Level (Rust/Ledger)](#6-transaction-creation--low-level-rustledger)
7. [Transaction Creation — Mid Level (JS SDK)](#7-transaction-creation--mid-level-js-sdk)
8. [Transaction Creation — High Level (Wallet Facade)](#8-transaction-creation--high-level-wallet-facade)
9. [Wallet Types: Shielded, Unshielded, Dust](#9-wallet-types-shielded-unshielded-dust)
10. [Contract Interactions](#10-contract-interactions)
11. [Cross-Cutting Concerns: Proofs, Fees, Balancing, Privacy](#11-cross-cutting-concerns-proofs-fees-balancing-privacy)
12. [ZK Proof System (midnight-zk)](#12-zk-proof-system-midnight-zk)
13. [Cross-Layer Concept Mapping](#13-cross-layer-concept-mapping)
14. [Transaction Variants and Combinations](#14-transaction-variants-and-combinations)

---

## 1. Glossary

| Term | Definition |
|------|-----------|
| **Night** | The native token of Midnight. Exists in both shielded and unshielded forms. Unshielded token type = `[0u8; 32]` (all zeros). Max supply: 24 billion Night. |
| **Star** | Atomic unit of Night. 1 Night = 10^6 Stars. |
| **Dust** | Non-transferable shielded token used exclusively for transaction fees. Generated passively from held Night UTXOs. |
| **Speck** | Atomic unit of Dust. 1 Dust = 10^15 Specks. |
| **Shielded Coin** | A privacy-preserving coin using the Zerocash-style commitment/nullifier paradigm. Value and ownership hidden on-chain. |
| **Unshielded Coin (UTXO)** | A transparent coin in the UTXO model. Value and owner are publicly visible on-chain. |
| **Commitment** | `SHA-256("midnight:zswap-cc[v1]" \|\| CoinInfo \|\| Recipient)` — cryptographic hash that hides the coin's contents while binding to them. Stored on-chain in a Merkle tree. |
| **Nullifier** | `SHA-256("midnight:zswap-cn[v1]" \|\| CoinInfo \|\| SenderEvidence)` — unique identifier revealed when spending a shielded coin. Prevents double-spending without revealing which commitment is being spent. |
| **CoinInfo** | `{ nonce: [u8;32], type: ShieldedTokenType, value: u128 }` — the core data of a shielded coin. |
| **QualifiedCoinInfo** | CoinInfo + `mt_index: u64` (Merkle tree index) — needed to construct a spend proof. |
| **Pedersen Commitment** | Additively homomorphic cryptographic commitment on the embedded curve (JubjubSubgroup). Used for value commitments: `h^v * g^r` where `h = hash_to_curve(token_type, segment)`. |
| **Binding Commitment** | A Fiat-Shamir Pedersen proof (`PureGeneratorPedersen`) that seals the transaction's total value balance. Proves the sum of all value commitments is zero (balanced). |
| **ZSwap** | The shielded UTXO token protocol. Manages commitments, nullifiers, Merkle tree, inputs, outputs, and transients. |
| **Transient** | A coin created and spent within the same transaction. Has both a commitment (output) and nullifier (input). Used for intermediate values in contract interactions. |
| **Intent** | A logical unit within a transaction containing: unshielded offers, contract actions, dust actions, a TTL, and a binding commitment. Multiple intents form segments. |
| **Segment** | A numbered section of a transaction. Segment 0 is guaranteed (atomic with the ZSwap offer). Segments 1+ are fallible (can fail independently). |
| **Balancing** | The process of adding coin inputs (to cover deficits) and change outputs (to handle surpluses) so that a transaction's token inflows equal outflows per segment. |
| **Offer (ZSwap)** | `{ inputs: [Input], outputs: [Output], transient: [Transient], deltas: Map<TokenType, i128> }` — the shielded coin movements in a transaction. |
| **UnshieldedOffer** | `{ inputs: [UtxoSpend], outputs: [UtxoOutput], signatures: [Signature] }` — the transparent UTXO movements in an intent. |
| **Delta** | `Map<ShieldedTokenType, i128>` — declared net token flow in a ZSwap offer, used for cross-referencing with contract effects. |
| **Effects** | What a contract call declares it will do: claimed nullifiers, shielded receives/spends, mints, UTXO inputs/outputs. Verified against actual transaction data. |
| **Transcript** | Serialized sequence of contract operations (reads/writes to state). Split into guaranteed and fallible parts. |
| **NetworkId** | String identifier for the target network (e.g., `"mainnet"`, `"testnet"`). Included in every transaction. |
| **TTL (Time-To-Live)** | Timestamp deadline for an intent. Default: 1 hour from creation. Transaction is invalid after TTL expires. |
| **Persistent Hash** | SHA-256 — used for all long-lived data: commitments, nullifiers, addresses, contract addresses. |
| **Transient Hash** | Poseidon — ZK-friendly hash used for in-circuit operations, Dust, Merkle trees. |
| **Embedded Curve** | JubjubSubgroup — elliptic curve embedded in the ZK proof field, used for Pedersen commitments in-circuit. |
| **Outer Curve** | `midnight_curves::G1Affine` — the main curve for ZK proofs, with scalar field `Fq` = circuit field `Fr`. |
| **CoinCiphertext** | `{ c: EmbeddedGroupAffine, ciph: [Fr; 6] }` — encrypted CoinInfo sent to the receiver using non-interactive DH + Poseidon CTR cipher. |
| **ProofPreimage** | Pre-proof data used during transaction construction. Replaced with actual ZK `Proof` during the proving step. |
| **UnprovenTransaction** | A transaction with `ProofPreimage` markers instead of real proofs. First stage of the pipeline. |
| **UnboundTransaction** | A proven transaction (real ZK proofs) but with `PreBinding` — not yet balanced/bound. |
| **FinalizedTransaction** | A fully proven, balanced, and bound transaction ready for submission. |
| **WalletProvider** | The JS SDK interface the wallet implements: `balanceTx()`, `getCoinPublicKey()`, `getEncryptionPublicKey()`. |
| **Recipe** | A wallet facade concept: a bundle of the original transaction + balancing transaction(s) that together form a complete operation. |
| **LogUp** | Logarithmic Derivative lookup argument — replaced the older lookup mechanism in the proof system. Uses `Σ 1/(f + β) = Σ m/(t + β)` for efficient table membership proofs. |
| **IVC** | Incrementally Verifiable Computation — enables proving chains of computations where proof size is constant regardless of chain length. |
| **CircuitField** | Trait extending `PrimeField` with integer conversion for limb decomposition and foreign field arithmetic across different curves. |

---

## 2. Architecture Overview

Midnight's transaction system spans four layers:

```
┌─────────────────────────────────────────────────────────────────┐
│           WALLET LAYER (midnight-wallet facade v4.0.0,           │
│                        wallet-sdk barrel v1.0.0)                 │
│  WalletFacade orchestrates:                                     │
│    ShieldedWallet ─── UnshieldedWallet ─── DustWallet           │
│  Handles: key management, coin selection, balancing,            │
│           signing, proving (HTTP or WASM), submission           │
│  New: ProvingService (server/WASM/simulator), estimateFee(),    │
│       builder API (Transaction.addIntent / addZswapOffer),      │
│       TransactionHistoryStorage moved to `abstractions`         │
├─────────────────────────────────────────────────────────────────┤
│                    SDK LAYER (midnight-js v4.1.0)                │
│  Provider pattern:                                              │
│    ProofProvider ─ WalletProvider ─ MidnightProvider            │
│    PublicDataProvider ─ PrivateStateProvider ─ ZKConfigProvider  │
│  New: DAppConnectorProofProvider, createProofProvider() factory, │
│       Protocol ACL package, PBKDF2 password verifier,           │
│       segment-aware ZSwap helpers (PR #876)                      │
│  Handles: contract deployment/calling, proof orchestration,     │
│           transaction pipeline, state queries                   │
├─────────────────────────────────────────────────────────────────┤
│           LEDGER LAYER (midnight-ledger v8.0.3 main /            │
│                         v8.1.0 in wallet)                        │
│  Rust crates:                                                   │
│    ledger ─ zswap ─ coin-structure ─ transient-crypto           │
│    onchain-runtime ─ onchain-vm ─ storage ─ storage-core        │
│    base-crypto ─ zkir ─ zkir-v3                                 │
│  Handles: validation, state transitions, ZK verification,       │
│           Merkle tree, nullifier set, UTXO set                  │
│  Note: v9.0.1.0-alpha.1 exists on ledger-9 branch (not stable)  │
├─────────────────────────────────────────────────────────────────┤
│           ZK LAYER (midnight-zk: proofs 0.8.0 / circuits 7.0.0)  │
│  Rust crates:                                                   │
│    proofs ─ circuits ─ curves ─ zk_stdlib ─ aggregation         │
│    (zkir crate REMOVED from this workspace; lives in ledger)    │
│  Handles: proof generation/verification, circuit compilation,   │
│           IVC + multi-circuit aggregation, LogUp lookups,       │
│           BLS12-381/Jubjub/K256/Ed25519/P-256 curve operations  │
└─────────────────────────────────────────────────────────────────┘
```

**Dependency flow (ledger crates):**
```
ledger → zswap → onchain-runtime → onchain-vm → onchain-state → coin-structure → transient-crypto → storage-core → base-crypto → serialize
                                                                                                   ↑
                                                                                              storage (high-level)
```

**ZK dependency flow:**
```
zk_stdlib → circuits → proofs → curves
             ↑
         aggregation (IVC + multi-circuit aggregator)
```
> The `zkir` crate is no longer a midnight-zk workspace member. ZKIR still ships from the ledger repo (`zkir` 2.1.0 / `zkir-v3` 3.0.0-rc.1).

**The WASM bridge:** The Rust ledger is compiled to WASM as `@midnight-ntwrk/ledger-v8` (upgraded from v7) and used directly by both the JS SDK and wallet. The onchain runtime is now `@midnight-ntwrk/onchain-runtime-v3` (upgraded from v2). Types like `Transaction`, `ZswapLocalState`, `ContractDeploy`, `Intent`, `ZswapOffer`, etc. are the **same Rust structs** accessed from TypeScript via WASM bindings. **Version skew note:** `midnight-js` v4.1.0 still depends on `ledger-v8 8.0.3`, while `midnight-wallet` facade 4.0.0 now requires `ledger-v8 ^8.1.0`. Mixed workspaces resolve to 8.1.0 via the wallet's range; pin globally to avoid surprises.

---

## 3. Asset Representation On-Chain

### 3.1 The Hybrid UTXO Model

Midnight uses a **hybrid UTXO model** with three distinct token categories. This is NOT account-based. Every token exists as a discrete, spendable unit.

### 3.2 Token Types

```rust
// coin-structure/src/coin.rs:286-290
pub enum TokenType {
    Unshielded(UnshieldedTokenType),  // tag=0, 32-byte hash
    Shielded(ShieldedTokenType),      // tag=1, 32-byte hash
    Dust,                             // tag=2, no data
}
```

- `NIGHT` = `UnshieldedTokenType([0u8; 32])` — the all-zeros hash
- Custom tokens: `SHA-256("midnight:derive_token" || domain_sep || ContractAddress)`
- **Shielded and unshielded tokens of the same raw type are NOT fungible** — they exist in different domains

### 3.3 Shielded Coins (ZSwap)

The privacy layer. On-chain, a shielded coin is only a **commitment** in a Merkle tree — the value, type, and owner are hidden.

**Data held by the owner (off-chain):**
```rust
// coin-structure/src/coin.rs:581-586
pub struct CoinInfo {
    pub nonce: Nonce,              // Random [u8; 32] for uniqueness
    pub type_: ShieldedTokenType,  // 32-byte token type hash
    pub value: u128,               // Amount in atomic units
}
```

**What's on-chain:** Only the commitment `SHA-256("midnight:zswap-cc[v1]" || CoinInfo || Recipient)` stored in a Merkle tree of height 32 (supports ~4 billion coins).

**To spend:** Reveal a nullifier `SHA-256("midnight:zswap-cn[v1]" || CoinInfo || SenderEvidence)` + ZK proof that you know the preimage.

**Key types:**
- `ZswapCoinSecretKey` = random `[u8; 32]`, zeroized on drop
- `ZswapCoinPublicKey` = `SHA-256("midnight:zswap-pk[v1]" || SecretKey)`
- `Recipient` = `User(PublicKey)` or `Contract(ContractAddress)`
- `SenderEvidence` = `User(SecretKey)` or `Contract(ContractAddress)`

**Encryption:** When creating a shielded output for someone else, the CoinInfo is encrypted using non-interactive Diffie-Hellman over the embedded curve (JubjubSubgroup) + Poseidon CTR cipher → `CoinCiphertext { c: EmbeddedGroupAffine, ciph: [Fr; 6] }`.

### 3.4 Unshielded Coins (Night UTXOs)

Standard transparent UTXOs. Everything is public.

```
UtxoOutput { value: u128, owner: UserAddress, type_: UnshieldedTokenType }
UtxoSpend  { value: u128, owner: VerifyingKey, type_: UnshieldedTokenType, intent_hash: IntentHash, output_no: u32 }
```

- `UserAddress` = `SHA-256(VerifyingKey.binary_vec())` — hash of the Schnorr verifying key (Secp256k1/BIP-340)
- Authorized by Schnorr signatures over the intent hash
- The `intent_hash` binds the spend to a specific intent, preventing replay

### 3.5 Dust

A special non-transferable shielded token used exclusively for fees.

- Generated passively from held Night UTXOs over time
- Parameters: 5 Dust per Night, ~1 week to reach cap, 3-hour grace period after Night is spent
- Uses Poseidon hash (not SHA-256) since Dust is transient/ZK-friendly
- `DustSecretKey` = `Fr` (field element), `DustPublicKey` = `Poseidon(DustSecretKey)`
- `DustOutput { initial_value: u128, owner: DustPublicKey, nonce: field::Hash, seq: u32, ctime: Timestamp }`

### 3.6 Ledger State

```rust
// ledger/src/structure.rs
pub struct LedgerState<D: DB> {
    pub network_id: String,
    pub parameters: LedgerParameters,
    pub locked_pool: u128,
    pub reserve_pool: u128,             // starts at MAX_SUPPLY (24B Night)
    pub block_reward_pool: u128,
    pub treasury: Map<TokenType, u128>,
    pub zswap: zswap::ledger::State,    // Shielded: Merkle tree + nullifier set
    pub contract: Map<ContractAddress, ContractState>,
    pub utxo: UtxoState,               // Unshielded UTXO set
    pub dust: DustState,
    // ...
}
```

**ZSwap state:**
```rust
// zswap/src/ledger.rs
pub struct State<D: DB> {
    pub coin_coms: MerkleTree<...>,           // Height 32, stores commitments
    pub coin_coms_set: HashMap<Commitment>,   // For duplicate detection
    pub first_free: u64,                       // Next free Merkle tree index
    pub nullifiers: HashMap<Nullifier>,        // Spent coins
    pub past_roots: TimeFilterMap<MerkleTreeDigest>,  // Valid roots (1hr TTL)
}
```

---

## 4. Transaction Primitives (Lowest Level)

### 4.1 The Transaction Struct

At the Rust level, `Transaction` is highly parameterized:

```rust
// ledger/src/structure.rs:1284-1287
pub enum Transaction<S: SignatureKind<D>, P: ProofKind<D>, B: Storable<D>, D: DB> {
    Standard(StandardTransaction<S, P, B, D>),
    ClaimRewards(ClaimRewardsTransaction<S, D>),
}
```

**Type parameters encode the transaction's lifecycle stage:**
- `S` (Signatures): `()` (erased) or `Signature` (real Schnorr)
- `P` (Proofs): `()` (erased), `ProofPreimageMarker` (pre-proof), `ProofMarker` (real proof)
- `B` (Binding): `PedersenRandomness` (construction), `PureGeneratorPedersen` (bound), `Pedersen` (erased)
- `D` (Database): storage backend

### 4.2 StandardTransaction

```rust
// structure.rs:1559-1565
pub struct StandardTransaction<S: SignatureKind<D>, P: ProofKind<D>, B: Storable<D>, D: DB> {
    pub network_id: String,
    pub intents: HashMap<u16, Intent<S, P, B, D>, D>,
    pub guaranteed_coins: Option<Sp<ZswapOffer<P::LatestProof, D>, D>>,
    pub fallible_coins: HashMap<u16, ZswapOffer<P::LatestProof, D>, D>,
    pub binding_randomness: PedersenRandomness,
}
```

**Key insight:** The transaction has ONE guaranteed ZSwap offer (shared across all segments) and multiple fallible ZSwap offers (one per fallible segment).

### 4.3 Intent

```rust
// structure.rs:844-851
pub struct Intent<S: SignatureKind<D>, P: ProofKind<D>, B: Storable<D>, D: DB> {
    pub guaranteed_unshielded_offer: Option<Sp<UnshieldedOffer<S, D>, D>>,
    pub fallible_unshielded_offer: Option<Sp<UnshieldedOffer<S, D>, D>>,
    pub actions: storage::storage::Array<ContractAction<P, D>, D>,
    pub dust_actions: Option<Sp<DustActions<S, P, D>, D>>,
    pub ttl: Timestamp,
    pub binding_commitment: B,
}
```

Each intent represents a logical operation. A transaction can have multiple intents (segments), enabling **partial failure**: if a fallible segment fails, its effects roll back but the guaranteed part persists.

### 4.4 ZSwap Offer Primitives

**Input** (spending a shielded coin):
```rust
// zswap/src/structure.rs:214-220
pub struct Input<P: Storable<D>, D: DB> {
    pub nullifier: Nullifier,
    pub value_commitment: Pedersen,
    pub contract_address: Option<Sp<ContractAddress, D>>,
    pub merkle_tree_root: MerkleTreeDigest,
    pub proof: Arc<P>,
}
```

**Output** (creating a shielded coin):
```rust
// zswap/src/structure.rs:303-309
pub struct Output<P: Storable<D>, D: DB> {
    pub coin_com: Commitment,
    pub value_commitment: Pedersen,
    pub contract_address: Option<Sp<ContractAddress, D>>,
    pub ciphertext: Option<Sp<CoinCiphertext, D>>,
    pub proof: Arc<P>,
}
```

**Transient** (create + spend in same tx):
```rust
// zswap/src/structure.rs:381-390
pub struct Transient<P: Storable<D>, D: DB> {
    pub nullifier: Nullifier,
    pub coin_com: Commitment,
    pub value_commitment_input: Pedersen,
    pub value_commitment_output: Pedersen,
    pub contract_address: Option<Sp<ContractAddress, D>>,
    pub ciphertext: Option<Sp<CoinCiphertext, D>>,
    pub proof_input: Arc<P>,
    pub proof_output: Arc<P>,
}
```

**Offer** (aggregates all shielded movements):
```rust
// zswap/src/structure.rs:481-493
pub struct Offer<P: Storable<D>, D: DB> {
    pub inputs: Array<Input<P, D>, D>,
    pub outputs: Array<Output<P, D>, D>,
    pub transient: Array<Transient<P, D>, D>,
    pub deltas: Array<Delta, D>,
}
```

### 4.5 Cryptographic Primitives

| Primitive | Implementation | Used For |
|-----------|---------------|----------|
| SHA-256 | `base-crypto/src/hash.rs` | Commitments, nullifiers, addresses, all persistent data |
| Poseidon | `transient-crypto/src/hash.rs` | ZK circuits, Dust, Merkle trees |
| Schnorr/BIP-340 | `base-crypto` (Secp256k1) | UTXO spend authorization, Dust registration |
| Pedersen | `transient-crypto/src/commitment.rs` (JubjubSubgroup) | Value commitments (homomorphic) |
| Fiat-Shamir Pedersen | `PureGeneratorPedersen` | Binding proof (seals transaction balance) |
| DH + Poseidon CTR | `transient-crypto` (JubjubSubgroup) | Encrypting CoinInfo to receivers |
| RIPEMD-160 | `circuits/src/hash/ripemd160/` (midnight-zk) | In-circuit hash for Bitcoin compatibility |

### 4.6 Key Material Summary

| Key | Type | Derivation | Used For |
|-----|------|-----------|----------|
| ZswapCoinSecretKey | `[u8; 32]` | Random / HD path `m/44'/2400'/{acct}'/3/{idx}` | Spending shielded coins |
| ZswapCoinPublicKey | `[u8; 32]` | `SHA-256("midnight:zswap-pk[v1]" \|\| sk)` | Receiving shielded coins |
| EncryptionPublicKey | JubjubSubgroup point | From secret key over embedded curve | Encrypting CoinInfo to receiver |
| Schnorr SigningKey | Secp256k1 scalar | HD path `m/44'/2400'/{acct}'/0/{idx}` | Signing UTXO spends |
| Schnorr VerifyingKey | Secp256k1 point | From signing key | UTXO ownership |
| UserAddress | `[u8; 32]` | `SHA-256(VerifyingKey)` | UTXO owner identifier |
| DustSecretKey | `Fr` (field element) | HD path `m/44'/2400'/{acct}'/2/{idx}` | Spending dust |
| DustPublicKey | `Fr` | `Poseidon(DustSecretKey)` | Dust ownership |
| ContractAddress | `[u8; 32]` | `SHA-256(tagged_serialize(ContractDeploy))` | Contract identity |

---

## 5. Transaction Lifecycle: Intent to Finality

### 5.1 The Four Stages

A transaction progresses through four type-level stages (encoded in Rust's type system):

```
Stage 1: CONSTRUCTION
  Transaction<Signature, PreProof, PedersenRandomness>
  → Gathering content, no privacy guarantees yet
  → ProofPreimage placeholders instead of real proofs

Stage 2: PROVING
  Transaction<Signature, Proof, PedersenRandomness>
  → ZK proofs generated by proof server (HTTP or WASM)
  → Privacy guarantees now hold
  → Wallet can still add inputs/outputs (balancing)

Stage 3: BINDING
  Transaction<Signature, Proof, PureGeneratorPedersen>
  → Pedersen binding sealed via Fiat-Shamir
  → Signatures applied
  → No more structural changes possible

Stage 4: SUBMISSION
  → Fully valid, sent to network
  → Ledger validates and applies
```

**Erasure:** At any stage, `Transaction<(), (), Pedersen>` provides a consistent hash view by erasing signatures, proofs, and binding details. This is how `IntentHash` is computed.

### 5.2 How It Maps Across Layers

| Stage | Rust (Ledger) | TypeScript (JS SDK) | Wallet |
|-------|--------------|-------------------|--------|
| Construction | `Tx<Sig, PreProof, PedersenRand>` | `UnprovenTransaction` | Created by wallet balancing |
| Proving | `Tx<Sig, Proof, PedersenRand>` | `UnboundTransaction` | `shielded.finalizeTransaction()` |
| Binding | `Tx<Sig, Proof, PureGenPedersen>` | `FinalizedTransaction` | After `.bind()` |
| Submission | Same as binding | `midnightProvider.submitTx()` | `facade.submitTransaction()` |

### 5.3 The JS SDK Pipeline

```typescript
// packages/contracts/src/submit-tx.ts
UnprovenTransaction  →  proofProvider.proveTx()  →  UnboundTransaction
                                                          ↓
                                                  walletProvider.balanceTx()
                                                          ↓
                                                  FinalizedTransaction
                                                          ↓
                                                  midnightProvider.submitTx()
```

The SDK now also supports `submitTxAsync()` which returns the txId immediately without waiting for finalization.

### 5.4 The Wallet Pipeline (More Detailed)

```
User Intent (e.g., "transfer 100 Night shielded to Alice")
    ↓
[Shielded Wallet] Select coins, create ZswapOffer, balance
    ↓
[Unshielded Wallet] If needed, select UTXOs, create UnshieldedOffer, balance
    ↓
[Merge] Combine shielded + unshielded into single UnprovenTransaction
    ↓
[Dust Wallet] Calculate fee (calculateFee or estimateFee), select dust tokens, create DustActions
    ↓
[Merge] Add fee payment to transaction
    ↓
[Sign] Unshielded wallet signs UTXO spends + dust registrations
    ↓
[Prove] Send to proof server (HTTP) or WASM prover → ZK proofs generated → UnboundTransaction
    ↓
[Bind] .bind() → FinalizedTransaction (Pedersen binding sealed)
    ↓
[Submit] Send to node via WebSocket → wait for finalization
```

---

## 6. Transaction Creation — Low Level (Rust/Ledger)

### 6.1 Building from Scratch

At the lowest level, a transaction is assembled by directly constructing the Rust structs:

**Step 1: Create an Intent**
```rust
let intent = Intent {
    guaranteed_unshielded_offer: Some(UnshieldedOffer {
        inputs: vec![UtxoSpend { value, owner: verifying_key, type_: NIGHT, intent_hash, output_no }],
        outputs: vec![UtxoOutput { value, owner: receiver_address, type_: NIGHT }],
        signatures: vec![],  // Added later
    }),
    fallible_unshielded_offer: None,
    actions: vec![],       // No contract calls
    dust_actions: None,    // Fees added later
    ttl: current_time + Duration::from_secs(3600),
    binding_commitment: PedersenRandomness::random(),
};
```

**Step 2: Create ZSwap Offer (for shielded parts)**
```rust
let offer = Offer {
    inputs: vec![Input {
        nullifier: coin_nullifier(coin_info, sender_evidence),
        value_commitment: pedersen_commit(value, randomness),
        contract_address: None,
        merkle_tree_root: current_merkle_root,
        proof: ProofPreimage::new(...),  // Pre-proof
    }],
    outputs: vec![Output {
        coin_com: coin_commitment(new_coin_info, recipient),
        value_commitment: pedersen_commit(value, randomness),
        contract_address: None,
        ciphertext: Some(encrypt_coin_info(new_coin_info, recipient_enc_key)),
        proof: ProofPreimage::new(...),
    }],
    transient: vec![],
    deltas: vec![],
};
```

**Step 3: Assemble Transaction**
```rust
let tx = StandardTransaction {
    network_id: "testnet".to_string(),
    intents: hashmap! { 0u16 => intent },
    guaranteed_coins: Some(offer),
    fallible_coins: HashMap::new(),
    binding_randomness: PedersenRandomness::sum_of_all_randomness(),
};
```

**Step 4: Prove** — Replace all `ProofPreimage` with real `Proof` via the proof server.

**Step 5: Bind** — Compute `PureGeneratorPedersen` (Fiat-Shamir proof) that the sum of all value commitments is zero.

**Step 6: Sign** — Schnorr-sign each unshielded input over the `IntentHash`.

### 6.2 Ledger Validation (`Transaction::well_formed()`)

The ledger validates a submitted transaction through these checks:

1. **Structure**: Each intent's offers are well-formed
2. **ZK Proofs**: All spend/output proofs verify against their public inputs
3. **Dust proofs**: Dust spend proofs verify (with parameters and tree roots)
4. **Binding**: Fiat-Shamir Pedersen proof verifies (homomorphic sum = 0)
5. **Disjoint**: No overlapping inputs/outputs across segments
6. **Sequencing**: Contract calls respect causal ordering
7. **Balancing**: Per-segment, per-token-type: inflows >= outflows (surplus = fees)
8. **Effects match**: Contract-declared Effects match actual ZSwap/UTXO changes
9. **TTL**: All intents within valid time window
10. **Replay protection**: No nullifier/UTXO reuse
11. **Network check**: Network ID matches

### 6.3 State Application (`LedgerState::apply()`)

1. **Segment 0 (guaranteed)**: Replay protection → guaranteed ZSwap offer → guaranteed unshielded offers → contract calls (guaranteed transcripts) → dust spends → dust registrations → fee verification
2. **Segments 1..n (fallible)**: Each applied independently. Failure rolls back only that segment.
3. **Result**: `Success`, `FailEntirely`, or `PartialSuccess` (with per-segment results)

### 6.4 Storage Architecture (storage-core split)

The ledger storage was recently refactored into two crates:

| Crate | Version | Purpose |
|-------|---------|---------|
| `storage-core` | 1.1.0 | Low-level primitives: Arena, Sp pointers, DB operations, Storable trait |
| `storage` | 2.0.1 | High-level structures: HashMap, HashSet, TimeFilterMap, MerklePatriciaTree |

`storage` re-exports `storage_core::*` for backward compatibility. Layout versions (`layout-v1`, `layout-v2`) are feature-gated, with v2 removing reference counting for efficiency.

---

## 7. Transaction Creation — Mid Level (JS SDK)

The JS SDK (`midnight-js` v4.1.0) provides a **provider-based** abstraction over the ledger primitives.

### 7.1 The Provider Pattern

```typescript
// packages/types/src/providers.ts
interface MidnightProviders<ICK, PSI, PS> {
    privateStateProvider: PrivateStateProvider<PSI, PS>;  // Local encrypted state (LevelDB + AES-256-GCM)
    publicDataProvider: PublicDataProvider;                 // GraphQL indexer
    zkConfigProvider: ZKConfigProvider<ICK>;               // ZK artifacts (ZKIR, prover/verifier keys)
    proofProvider: ProofProvider;                          // HTTP proof server or DApp Connector
    walletProvider: WalletProvider;                        // Balance + sign
    midnightProvider: MidnightProvider;                    // Submit to network
}
```

### 7.2 Deploy a Contract

```typescript
// packages/contracts/src/deploy-contract.ts
const deployed = await deployContract(providers, {
    compiledContract,    // From Compact compiler
    privateState,        // Initial private state
    initialContractState // Public contract state (optional)
});
// deployed.callTx.someCircuit(arg1, arg2)  // Call circuits on deployed contract
```

Under the hood:
1. `ContractDeploy` wraps the initial state
2. `Transaction.fromParts(networkId, zswapOffer, undefined, Intent.new(ttl).addDeploy(contractDeploy))`
3. Pipeline: prove → balance → submit

### 7.3 Call a Contract Circuit

```typescript
// Direct call (single circuit)
const result = await deployed.callTx.transfer(receiverPk, amount);

// Batched call (multiple circuits in one tx)
const result = await withContractScopedTransaction(providers, async (txCtx) => {
    await contractA.callTx.approve(txCtx, spender);
    await contractB.callTx.transferFrom(txCtx, from, to, amount);
});
```

Under the hood for a single call:
1. Fetch public contract state + ZSwap chain state from indexer
2. Create `ContractExecutable` from compiled contract
3. Execute circuit locally (produces public/private outputs, ZswapLocalState)
4. `zswapStateToOffer()` converts local state to `UnprovenOffer`:
   - Now accepts `EncPublicKey | EncryptionPublicKeyResolver` (v4.0.4 security fix)
   - Uses per-recipient encryption: wallet key for self, `BURN_ENCRYPTION_PUBLIC_KEY` for burn address, custom mappings for third parties
   - Outputs → `ZswapOutput.new()` (encrypted with recipient-specific key)
   - Inputs matching local outputs → `ZswapTransient` (created + spent same tx)
   - Inputs consuming on-chain coins → `ZswapInput` (requires Merkle proof)
5. `ContractCallPrototype` wraps: address, entry point, transcripts, communication commitment, circuit I/O
6. `Transaction.fromPartsRandomized(networkId, offer, undefined, Intent.new(ttl).addCall(callPrototype))`
7. Pipeline: prove → balance → submit

### 7.4 Transaction Scoping (Batching) with Identity Validation

`TransactionContext` enables merging multiple circuit calls. Includes **identity validation** and **per-recipient encryption support**:

```typescript
// packages/contracts/src/internal/transaction.ts
// CachedStateIdentity tracks contract state identity across calls
// GetCurrentStatesForIdentity validates identity before each call
// ScopedTransactionIdentityMismatchError thrown on mismatch

// v4.0.4: ScopedTransactionOptions accepts additionalCoinEncPublicKeyMappings
// TransactionContext.getAdditionalMappings() retrieves them for circuit calls
// This enables per-recipient encryption in batched multi-contract transactions
```

### 7.5 Two-Phase Execution

Every transaction has guaranteed and fallible phases:
- **Guaranteed fails** → transaction NOT included on-chain at all
- **Fallible fails** → guaranteed effects ARE kept, fallible effects rolled back
- Compact transcripts are split: `partitionedTranscript[0]` = guaranteed, `[1]` = fallible

---

## 8. Transaction Creation — High Level (Wallet Facade)

The wallet facade (`midnight-wallet/packages/facade/`) v4.0.0 is the highest abstraction. (As of v4.0.0 the facade requires `@midnight-ntwrk/ledger-v8 ^8.1.0`; internal balancing now uses `Transaction.addIntent` / `Transaction.addZswapOffer` instead of post-construction mutation.)

### 8.1 Simple Transfer

```typescript
const recipe = await facade.transferTransaction(
    [
        { amount: 100n, tokenType: NIGHT_TOKEN, receiverAddress: aliceShieldedAddr },
        { amount: 50n, tokenType: NIGHT_TOKEN, receiverAddress: bobUnshieldedAddr }
    ],
    secretKeys,
    { ttl: oneHourFromNow }
);

// Sign, finalize, submit
const signed = await facade.signRecipe(recipe, signSegmentCallback);
const finalized = await facade.finalizeRecipe(signed);
const txId = await facade.submitTransaction(finalized);
```

Under the hood, `transferTransaction`:
1. **Separates outputs** by address type (shielded vs unshielded) using strongly-typed `ShieldedAddress` / `UnshieldedAddress`
2. **Shielded wallet** creates ZswapOffer for shielded outputs + balances (adds inputs + change)
3. **Unshielded wallet** creates UnshieldedOffer for transparent outputs + balances
4. **Merges** both into single `UnprovenTransaction`
5. **Dust wallet** calculates fee (`estimateFee` for wallet-aware or `calculateFee` for context-free), selects dust tokens, creates `DustActions`
6. **Final merge** with fee payment transaction

### 8.2 The Recipe System

The facade returns "recipes" that bundle related transactions:

| Recipe Type | Contents | When Used |
|------------|----------|-----------|
| `UnprovenTransactionRecipe` | Single merged `UnprovenTransaction` | Before proving |
| `UnboundTransactionRecipe` | `baseTransaction` + optional `balancingTransaction` | After proving, before wallet binding |
| `FinalizedTransactionRecipe` | `originalTransaction` + `balancingTransaction` | After complete wallet balancing of external tx |

### 8.3 Balancing a Contract Transaction

When a dApp creates a transaction via the JS SDK, the wallet facade balances it:

```typescript
// The JS SDK calls walletProvider.balanceTx(unboundTx)
// This reaches the facade which:

// 1. Unshielded balancing (in-place modification of intent offers)
await this.unshielded.balanceUnboundTransaction(tx);

// 2. Shielded balancing (separate transaction)
const shieldedBalance = await this.shielded.balanceTransaction(secretKeys, tx);

// 3. Dust/fee balancing (separate transaction)
const feeBalance = await this.dust.balanceTransactions(dustKey, [tx, shieldedBalance], ttl);

// 4. Merge shielded + fee into balancing transaction
const balancingTx = merge(shieldedBalance, feeBalance);

// Return recipe: { baseTransaction: tx, balancingTransaction: balancingTx }
```

### 8.4 Fee Calculation (v3.0.0 change)

The wallet now has **two distinct fee operations**:

| Method | Scope | Can Throw? | Purpose |
|--------|-------|-----------|---------|
| `calculateFee(transactions)` | Transaction-only, context-free | No | Raw fee computation from transaction data |
| `estimateFee(secretKey, transactions, ttl?)` | Wallet-aware, includes balancing cost | Yes (`InsufficientFundsError`) | Estimates total fee including wallet's own balancing overhead |

### 8.5 Dust Registration

To pay fees, a user must first register Night UTXOs for dust generation:

```typescript
const recipe = await facade.registerNightUtxosForDustGeneration(
    nightUtxos,       // Night UTXOs to register
    nightSigningKey,  // Owner's signing key
    { ttl, dustReceiverAddress }
);
```

### 8.6 Terms and Conditions (v3.0.0)

```typescript
// Static method - can be called before wallet initialization
const tac = await WalletFacade.fetchTermsAndConditions(configuration);
// Returns: { hash: string, url: string }
```

---

## 9. Wallet Types: Shielded, Unshielded, Dust

### 9.1 Comparison Table

| Aspect | Shielded Wallet | Unshielded Wallet | Dust Wallet |
|--------|----------------|-------------------|-------------|
| **Token type** | Any shielded token | Any unshielded token (Night, custom) | Dust only |
| **Privacy** | Full (ZK proofs) | None (transparent) | Partial (ZK for spends) |
| **Coin model** | Commitments + nullifiers | Standard UTXOs | Time-generated tokens |
| **Key type** | ZswapCoinSecretKey `[u8;32]` | Schnorr SigningKey (Secp256k1) | DustSecretKey (Fr) |
| **HD derivation role** | Role 3 (Zswap) | Role 0/1 (Night External/Internal) | Role 2 (Dust) |
| **Authorization** | ZK proof of knowledge | Schnorr signature | ZK proof |
| **Coin selection** | Smallest-first from `state.coins` | Smallest-first from UTXO set | Returns single smallest coin or undefined |
| **Change handling** | New shielded output to self | New UTXO output to self | Reduce largest token value |
| **Balancing mode** | Creates separate balancing tx | Modifies intents in-place (unproven/unbound) or separate tx (finalized) | Creates separate fee tx |
| **Initialized with** | Secret keys (zswap + encryption) | Public key only (signing external) | Secret key |
| **State type** | `ZswapLocalState` (WASM) | UTXO set from indexer | `DustLocalState` (WASM) |
| **Transferable?** | Yes | Yes | No (fees only) |
| **Purpose** | Privacy-preserving value transfer | Transparent value transfer | Fee payment |
| **Key clearing** | Secure clear after use (v3.0.0) | N/A (public key only) | Secure clear after use |

### 9.2 Shielded Wallet Deep Dive

**State:** `CoreWallet { state: ZswapLocalState, publicKeys, protocolVersion, progress, networkId, coinHashes }`

The `ZswapLocalState` (from WASM ledger-v8) tracks:
- `coins`: Map of owned coins (CoinInfo + Merkle tree index)
- `pendingSpends`: Coins committed to pending transactions
- `pendingOutputs`: Coins created by pending but unconfirmed transactions

**Spending a coin:** `CoreWallet.spendCoins()` → `localState.spend(secretKey, qualifiedCoinInfo, segment)` → creates `ZswapOffer.fromInput()` with nullifier + pre-proof.

**Receiving a coin:** The wallet syncs with the indexer, which streams new commitments. The wallet tries to decrypt each `CoinCiphertext` with its secret key. Success means the coin is for us.

**Balancing:** Uses the `Balancer` from `packages/capabilities/`:
1. Compute imbalances (tokenType → deficit/surplus)
2. For each deficit: select smallest coin of that type as input
3. For each surplus: create change output to self
4. Iterate until balanced (adding inputs may create new imbalances due to fee overhead)

**v3.0.0 improvement:** Shielded wallet now clears pending coins on transaction failure, fixing a v2.0.0 issue where coins remained "spent" locally after failed transactions.

### 9.3 Unshielded Wallet Deep Dive

**State:** UTXO set queried from the indexer. Uses `HashMap` for O(1) lookups.

**Critical design choice:** Initialized with **public key only**. Signing is done externally via a callback (`signSegment`). This separation allows hardware wallet integration — the signing key never enters the wallet.

**Spending a UTXO:** Creates `UtxoSpend { value, owner: verifyingKey, type_, intent_hash, output_no }`. The `intent_hash` is computed from the erased intent, binding the signature to the specific transaction.

**Night token specificity:** When transferring Night, outputs go in the **fallible** section. Other custom tokens go in guaranteed.

**v2.0.0 improvement:** `rollbackSpendByUtxo()` no longer throws on missing UTXOs — handles race conditions between sync and revert.

### 9.4 Dust Wallet Deep Dive

**State:** `CoreWallet { state, publicKey, protocolVersion, progress, networkId, pendingDust }` — refactored from class to plain object + namespace pattern in v2.0.0.

**Dust generation lifecycle:**
1. User holds Night UTXOs
2. User registers them for dust generation → `DustRegistration` transaction
3. Dust accumulates: `generated_value = f(initial_night_value, time_elapsed, params)`
4. After ~1 week, dust reaches cap (5 Dust per Night)
5. User spends dust to pay fees → `DustSpend` in `DustActions`
6. After Night UTXO is spent, 3-hour grace period before dust becomes invalid

**Fee calculation (v3.0.0 split):**
```typescript
// Context-free: just looks at transaction data
fee = calculateFee(transactions)

// Wallet-aware: includes balancing overhead, may throw InsufficientFundsError
fee = estimateFee(secretKey, transactions, ttl?, currentTime?)
```

**Coin selection change (v3.0.0):** `CoinSelection` now returns a single coin (smallest available) or undefined, instead of an array.

**Dust coin selection refinements (dust-wallet v4.0.0):** `CoinSelection<TInput>` simplified to polymorphic `CoinSelection` (no type parameter). Local `chooseCoin` now skips zero-value coins. `computeBalancingRecipe` identifies coins by `token.nonce` rather than `value` to prevent cohort-collapse when dust UTXOs share `generatedNow`.

### 9.5 How All Three Cooperate

```
┌──────────────────┐   ┌─────────────────────┐   ┌──────────────┐
│  Shielded Wallet │   │  Unshielded Wallet   │   │  Dust Wallet │
│                  │   │                      │   │              │
│ • Select coins   │   │ • Select UTXOs       │   │ • Calc fee   │
│ • Create ZswapIn │   │ • Create UtxoSpend   │   │ • Select dust│
│ • Create ZswapOut│   │ • Create UtxoOutput  │   │ • DustSpend  │
│ • Change output  │   │ • Change UTXO        │   │              │
│                  │   │ • (needs signing)     │   │              │
└────────┬─────────┘   └──────────┬───────────┘   └──────┬───────┘
         │                        │                       │
         └────────────┬───────────┘                       │
                      │ merge                             │
                      ▼                                   │
              UnprovenTransaction                         │
                      │                                   │
                      └──────────────┬────────────────────┘
                                     │ merge
                                     ▼
                        Final UnprovenTransaction
                                     │
                                     ▼ sign (unshielded parts)
                                     ▼ prove (HTTP server or WASM)
                                     ▼ bind (Pedersen binding)
                                     ▼
                          FinalizedTransaction
                                     │
                                     ▼ submit to node
```

### 9.6 Proving Service Architecture (v2.0.0+)

The wallet now supports three proving modes via `ProvingService`:

| Mode | Implementation | Use Case |
|------|---------------|----------|
| **Server** | `HttpProverClient` | Production: external proof server |
| **WASM** | `WasmProver` (Web Worker) | In-browser proving without server |
| **Simulator** | Mock proofs | Testing/development |

The WASM prover runs in a Web Worker with 10-minute timeout per operation. Key material is loaded via `KeyMaterialProvider`.

---

## 10. Contract Interactions

### 10.1 Contract State Model

```rust
ContractState {
    data: StateValue,                          // On-chain state (runtime value)
    operations: Map<EntryPoint, ZkVerifierKey>, // Circuit verifier keys
    maintenance_authority: ContractMaintenanceAuthority,
    balance: Map<TokenType, u128>,             // Tokens held by contract
}
```

**Contract address:** `SHA-256(tagged_serialize(ContractDeploy { initial_state, nonce }))` — deterministic from the initial state + random nonce.

### 10.2 How Contracts Own Coins

Contracts can own both shielded and unshielded coins:
- **Shielded:** `Recipient::Contract(address)` — commitment uses contract address instead of user public key
- **Unshielded:** `UtxoOutput.owner = contract_address`
- **Spending contract coins:** `SenderEvidence::Contract(address)` — no secret key, just the address (since the contract call itself authorizes the spend via ZK proof)

### 10.3 The Compact Language → Transaction Bridge

Compact is the DSL for writing Midnight smart contracts. When compiled:

1. **Compact source** → `compactc` compiler
2. **Outputs:**
   - JavaScript file: circuit execution logic, constructor, state conversion
   - TypeScript declarations: `Contract`, `Witnesses`, `Ledger` types
3. **At runtime:** The JS SDK creates a `ContractExecutable`, executes the circuit locally, and the outputs become transaction components:
   - `contractState` → new public state (in transcript)
   - `zswapLocalState` → coin inputs/outputs (becomes ZswapOffer)
   - `partitionedTranscript[0/1]` → guaranteed/fallible transcripts
   - `input`/`output` → ZK-aligned values for proof generation

### 10.4 BlockContext (v2)

When a contract executes, it now receives an enhanced `BlockContext[v2]`:
```rust
pub struct BlockContext {
    pub tblock: Timestamp,
    pub tblock_err: u32,
    pub parent_block_hash: HashOutput,
    pub last_block_time: Timestamp,  // NEW in v2
}
```

The `last_block_time` field was added to enable contracts to reason about time between blocks.

### 10.5 Effects Verification

The contract's ZK proof includes **Effects** — a declaration of what the contract will do:
- `claimed_nullifiers`, `claimed_shielded_receives/spends`
- `shielded_mints`, `unshielded_mints`
- `unshielded_inputs`, `unshielded_outputs`

The ledger verifies that these Effects **exactly match** the actual ZSwap inputs/outputs and UTXO changes in the transaction.

---

## 11. Cross-Cutting Concerns: Proofs, Fees, Balancing, Privacy

### 11.1 Zero-Knowledge Proofs

**What needs proofs:**
| Proof Type | Proves | Size |
|-----------|--------|------|
| Spend proof | "I know a coin in the Merkle tree that this nullifier corresponds to, and I'm authorized to spend it" | 4,832 bytes, 68 public inputs |
| Output proof | "This commitment correctly encodes a valid coin, and the value commitment is consistent" | 4,832 bytes, 77 public inputs |
| Contract call proof | "I correctly executed the circuit and the Effects match my declared operations" | Varies by circuit |
| Dust spend proof | "I own this dust token and it has the claimed generated value at this time" | Varies |
| Binding proof | "The sum of all value commitments is zero (transaction is balanced)" | Fiat-Shamir (non-interactive) |

**Proof flow:**
1. Wallet/SDK constructs `ProofPreimage` (all witness data)
2. Sent to proof server (HTTP `/prove` endpoint) or DApp Connector wallet or WASM prover
3. Proof server/prover runs the ZK circuit, generates proof
4. Returns `Proof` (replaces `ProofPreimage`)
5. Proofs are bound to specific transaction data (ciphertexts, segments)

### 11.2 Fee Model

- **Fees are paid in Dust**, not Night
- Fee = `base_fee + per_input_cost * num_inputs + per_output_cost * num_outputs + size_cost * tx_size`
- The dust wallet now has two modes:
  - `calculateFee(transactions)` — context-free, transaction-only
  - `estimateFee(secretKey, transactions, ttl?)` — wallet-aware, includes balancing overhead, may throw `InsufficientFundsError`
- At the ledger level, fee verification checks that the total Dust spent >= computed fee

**Transaction Cost Model (v4):**
```rust
pub struct TransactionCostModel {
    pub runtime_cost_model: onchain_runtime::cost_model::CostModel,
    pub parallelism_factor: u64,         // Default: 4
    pub baseline_cost: RunningCost,       // Default: 100ms compute
}
```

**Dust generation economics:**
- 5 Dust per Night (at cap)
- ~1 week to reach cap from registration
- 3-hour grace period after Night UTXO is spent (dust remains valid briefly)
- Parameters: `nightDustRatio`, `generationDecayRate`, `dustGracePeriodSeconds`

### 11.3 Balancing In Depth

**Why balancing is needed:** A contract call may produce coin operations (mint, transfer, burn) that create value imbalances. The user's wallet must supply coins to cover deficits and collect change for surpluses.

**The balancing algorithm** (from `packages/capabilities/src/balancer/`):

```
function balance(transaction):
    imbalances = computeImbalances(transaction)  // Map<TokenType, i128>

    // Phase 1: Balance non-native tokens
    while nonNativeImbalances exist:
        for each (tokenType, amount) in imbalances:
            if amount < 0:   // Deficit → need input
                coin = selectSmallestCoin(tokenType)
                addInput(coin)
            if amount > 0:   // Surplus → create change output
                addOutput(tokenType, amount, selfAddress)

    // Phase 2: Balance native token
    while nativeImbalance != 0:
        same logic for native token

    return balancedTransaction
```

**Pedersen binding verification (ledger side):**
The homomorphic property of Pedersen commitments allows the ledger to verify balance without knowing values:
- Each input has `value_commitment = h^v * g^r`
- Each output has `value_commitment = h^v * g^r`
- Sum of input commitments - sum of output commitments should equal a point provably on the generator `g` only (no `h` component → values cancel)
- The `PureGeneratorPedersen` (Fiat-Shamir proof) proves this

### 11.4 Privacy Model

| What | Shielded | Unshielded | Dust |
|------|----------|-----------|------|
| **Amount visible?** | No (hidden in commitment) | Yes | No (hidden in ZK proof) |
| **Owner visible?** | No (encrypted) | Yes (public key hash) | No (Poseidon-hashed key) |
| **Token type visible?** | No (hidden in commitment) | Yes | N/A (always Dust) |
| **Which coin spent?** | No (nullifier unlinkable to commitment) | Yes (UTXO explicitly referenced) | Partially (ZK proof) |
| **Transaction graph?** | Broken (ZK mixing) | Fully traceable | Partially obscured |
| **Smart contract state?** | Contract state is public, but coin movements private | Public | N/A |

---

## 12. ZK Proof System (midnight-zk)

### 12.1 Architecture

```
zk_stdlib (standard library for circuit developers)             [v2.1.0]
    ↓ uses
circuits (gadgets: hash, ECC, field, parsing/scanner, verifier) [v7.0.0]
    ↓ uses
proofs (PLONK prover/verifier, KZG commitments)                 [v0.8.0]
    ↓ uses
curves (BLS12-381, K256, Curve25519, Jubjub, P-256, BN256)      [v0.3.0]

aggregation (IVC framework + multi-circuit aggregator)          [v0.1.2]
    ↓ uses
circuits + proofs
```

The `zkir` crate is no longer a midnight-zk workspace member (workspace = `["proofs", "curves", "circuits", "aggregation", "zk_stdlib"]`). ZKIR continues to ship from the midnight-ledger repo (`zkir` 2.1.0 stable / `zkir-v3` 3.0.0-rc.1 unpublished).

### 12.2 LogUp Lookup Arguments (replacing old lookup)

The proof system now uses **LogUp** (Logarithmic Derivative) lookup arguments:

**Core idea:** `Σ 1/(f_j + β) = Σ m_i/(t_i + β)` characterizes table membership.
- If all `f_j ∈ T`, equality holds with high probability over random β
- If any `f_j ∉ T`, equality fails with high probability

**Key features:**
- Supports optional selectors to restrict which rows participate
- Running sum accumulator encodes the check incrementally
- More efficient than traditional lookup arguments

### 12.3 Linearization (replacing vanishing)

A new linearization module computes the linearization polynomial, which is a key optimization:

```
S_0(T) * id_0(x) + y * S_1(T) * id_1(x) + ... - (h_0(T) + x^{n-1} * h_1(T) + ...) * (x^n - 1)
```

This subsumes the old vanishing argument — instead of separately checking quotient polynomial vanishing, the linearization polynomial directly encodes that the full expression evaluates to zero.

### 12.4 IVC (Incrementally Verifiable Computation)

The `aggregation` crate (renamed from `aggregator`) provides IVC:

- **Proof size and verification time are constant** regardless of number of steps
- Prover folds each new step into existing proof incrementally
- Number of steps N is not revealed by the proof
- Framework: `IvcTransition` (step function) + `IvcIO` (state assignment) traits
- New `IvcError::InvalidWitness` variant; `Ivc` convenience trait; module rebased onto standalone `zk_stdlib`

### 12.5 Multi-Circuit Aggregation (new in aggregation)

Beyond single-circuit IVC, the `aggregation/src/multi_circuit_aggregator/` module aggregates proofs across **distinct** circuits in one combined verifier:

- `aggregator.rs` — top-level aggregator entry point
- `circuit.rs` — the aggregator circuit itself
- `claims.rs` — per-input-circuit claim representation
- `utils.rs` — shared utilities
- Example: `aggregation/examples/multi_circuit_aggregation.rs`

Use case: produce a single succinct proof that vouches for the correct execution of several heterogeneous circuits, instead of attaching one proof per circuit. Companion examples for aggregatable Poseidon and SHA preimages live under `aggregation/examples/circuits/aggregatable/`.

### 12.6 Curves

| Curve | Module | Purpose |
|-------|--------|---------|
| **BLS12-381** | `bls12_381` | Main proof curve |
| **K256** | `k256` | Bitcoin signature verification |
| **Curve25519** | `curve25519` | Edwards curve, Ed25519 signature verification |
| **Jubjub** | `jubjub` | Embedded curve for Pedersen commitments |
| **P-256 (NIST secp256r1, new in v0.3.0)** | `p256` | NIST P-256 / Ethereum signature verification in-circuit |
| **BN256** | `bn256` (dev only) | Development/testing |

### 12.7 Foreign Curve Chips (new in circuits v7.0.0)

Foreign-field arithmetic now supports both Weierstrass and twisted-Edwards-class curves natively in-circuit. The `circuits/src/ecc/foreign/` tree was reorganized:

```
circuits/src/ecc/foreign/
├── common.rs                  (shared helpers, new)
├── weierstrass_chip.rs        (renamed from ecc_chip.rs)
├── edwards_chip.rs            (NEW — ~1,600 lines)
└── gates/
    ├── weierstrass/           (lambda_squared, on_curve, slope, tangent)
    └── edwards/               (addition.rs — custom Edwards point addition gate)
```

- **Foreign Weierstrass P-256 chip** (PR #291) enables operations on NIST P-256 inside BLS12-381 circuits — the basis for ECDSA-over-P-256 verification used in Ethereum sigs
- **Foreign Edwards chip** (PR #241, #242) enables twisted-Edwards operations (Ed25519, Edwards-class signatures). Example: `zk_stdlib/examples/cardano_signature.rs` and an Ed25519 in-circuit verification example (PR #310)
- New `assign_without_subgroup_check` method on `EccInstructions`

### 12.8 Scanner Chip & Identity Parsing (new in circuits v7.0.0)

A parsing/scanner subsystem in `circuits/src/parsing/scanner/` now supports variable-length and substring matching with static automaton specs:

```
circuits/src/parsing/scanner/
├── automaton.rs            (DFA core)
├── automaton_chip.rs       (in-circuit DFA execution)
├── substring.rs            (NEW — fixed-length substring match)
├── substring_varlen.rs     (NEW — variable-length substring match)
├── varlen.rs               (NEW — variable-length scanner)
└── static_specs/
    ├── icao9303_td3_dg1.rs    (NEW — ICAO 9303 TD3 DG1 passport spec)
    ├── jwt.rs                  (NEW — JWT spec)
    ├── automaton_cache/        (precomputed Icao9309Td3Dg1, Jwt caches)
    └── examples/
        ├── icao9303_td3_dg1/   (valid & invalid credentials, gen.rs)
        └── jwt/                (full.txt, minimal.txt)
```

Enables identity-document parsing (ICAO-9303-compliant passport MRZ chips) and JWT decoding **inside** a zero-knowledge circuit — selectively disclosing or proving facts about credentials without revealing the underlying document.

### 12.9 Hash Circuits

| Hash | Rows | Lookups | Purpose |
|------|------|---------|---------|
| Poseidon | 702 | 1 | ZK-friendly, Dust, Merkle trees |
| SHA-256 | 9,314 | 3 | Persistent data, commitments |
| SHA-512 | 22,686 | - | Extended hash operations |
| RIPEMD-160 | 13,715 | 4 | Bitcoin address compatibility |

### 12.10 CircuitField Trait

Trait extending `PrimeField` with integer conversion for generic circuit operations:

```rust
pub trait CircuitField: PrimeField {
    const NUM_BYTES: usize;
    type Bytes: Copy + Send + Sync + ...;
    fn to_biguint(&self) -> BigUint;
    fn from_biguint(n: &BigUint) -> Option<Self>;
}
```

Implemented for k256, Curve25519, P-256, and BN256 fields.

### 12.11 Optimization Features

| Feature | Purpose | Trade-off |
|---------|---------|-----------|
| `single-h-commitment` (proofs 0.8.0, PR #276) | Commit to quotient polynomial H as one piece | Requires larger KZG params |
| `fewer-point-sets` (proofs 0.8.0, PR #281) | Reduce verifier MSM length | May slightly increase proof size |
| `LagrangeDelta` / `LagrangeDoubleDelta` (PR #379) | New commit bases | Specialized commit forms |
| Linearization commitment split (PR #313) | Split into non-constant and constant parts; removes generator from MSM | Smaller verifier MSM |
| Configurable `NB_ARITH_COLS` (PR #287) | Was a compile-time constant, now runtime-configurable | More columns = faster proving, more memory |
| `truncated-challenges` | More efficient recursion | Standard optimization |
| Prover/verifier linearization | Reduced proof size, subsumes vanishing checks | N/A (strict improvement) |
| LogUp with selectors | Restricts which rows participate in lookups | Better constraint efficiency |

### 12.12 ZKIR (note)

The `zkir` crate has been **removed** from the midnight-zk workspace. The Zero-Knowledge Intermediate Representation continues to ship from the midnight-ledger repo:

- `zkir` 2.1.0 (stable in workspace)
- `zkir-v3` 3.0.0-rc.1 (RC, `publish = false`) — adds typed inputs:
  ```rust
  pub enum IrType {
      Native,       // BLS12-381 scalar field element
      JubjubPoint,  // Jubjub elliptic curve point
  }
  ```
  with new instruction set: `add`, `assign`, `decode`, `encode`.

For ZKIR documentation, see the midnight-ledger repo at `/home/erick/midnight/midnight-ledger/zkir-v3/` and the `CHANGELOG_zkir.md` there.

---

## 13. Cross-Layer Concept Mapping

### 13.1 Type Mapping Across Layers

| Concept | Ledger (Rust) | JS SDK | Wallet |
|---------|--------------|--------|--------|
| Transaction (pre-proof) | `Tx<Sig, PreProof, PedersenRand>` | `UnprovenTransaction` | `UnprovenTransaction` |
| Transaction (proved) | `Tx<Sig, Proof, PedersenRand>` | `UnboundTransaction` | After `proveTransaction()` |
| Transaction (final) | `Tx<Sig, Proof, PureGenPedersen>` | `FinalizedTransaction` | After `.bind()` |
| Shielded coin data | `CoinInfo { nonce, type_, value }` | `ShieldedCoinInfo` (via WASM) | `coin: QualifiedShieldedCoinInfo` in `AvailableCoin` |
| Shielded coin on-chain | `Commitment` in Merkle tree | N/A (queried via indexer) | Tracked in `ZswapLocalState.coins` |
| Coin spending (shielded) | `zswap::Input { nullifier, proof, ... }` | `ZswapInput.newContractOwned()` | `CoreWallet.spendCoins()` → `localState.spend()` |
| Coin creation (shielded) | `zswap::Output { coin_com, proof, ... }` | `ZswapOutput.new()` | `CoreWallet.watchCoins()` → `localState.watchFor()` |
| Same-tx spend+create | `zswap::Transient` | `ZswapTransient.newFromContractOwnedOutput()` | Created by `zswapStateToOffer()` matching |
| Transparent UTXO | `UtxoSpend` / `UtxoOutput` | `UnshieldedUtxo` | UTXO set from indexer |
| Fee payment | `DustActions { spends }` in Intent | N/A (wallet handles) | `dust.estimateFee()` or `dust.calculateFee()` |
| Contract call | `ContractCall { address, entry_point, transcripts, proof }` | `ContractCallPrototype` → `createUnprovenLedgerCallTx()` | N/A (SDK handles) |
| Intent | `Intent { offers, actions, dust, ttl, binding }` | `Intent.new(ttl).addCall/Deploy()` | Composed by merging wallet outputs |
| Balancing | Pedersen homomorphic verification | `walletProvider.balanceTx()` | `facade.balanceUnprovenTransaction()` → 3-wallet orchestration |
| Token type | `TokenType { Unshielded, Shielded, Dust }` | Re-exported from WASM | Used in `Imbalances` map |
| Contract address | `SHA-256(tagged_serialize(Deploy))` | `ContractDeploy.address` | Used as key for state storage |
| WASM bridge | `ledger-v8` (Rust) | `@midnight-ntwrk/ledger-v8` | `@midnight-ntwrk/ledger-v8` |
| Runtime | `onchain-runtime-v3` (Rust) | `@midnight-ntwrk/onchain-runtime-v3` | N/A |

### 13.2 The Complete Coin Lifecycle

**Birth (Minting/Receiving):**
```
Contract emits shielded output → Output{coin_com, ciphertext, proof} in ZswapOffer
  → Ledger adds commitment to Merkle tree at index N
  → Indexer broadcasts new commitment + ciphertext
  → Wallet decrypts ciphertext with secret key → recovers CoinInfo
  → Wallet stores {CoinInfo, mt_index: N} in ZswapLocalState.coins
```

**Life (Holding):**
```
Coin exists as commitment in Merkle tree (on-chain)
Wallet knows: CoinInfo + mt_index (off-chain)
Wallet can compute: commitment (verify) and nullifier (to spend)
CoinHashesMap caches these computations
```

**Death (Spending):**
```
Wallet: CoreWallet.spendCoins(secretKey, qualifiedCoinInfo, segment)
  → localState.spend() creates ZswapOffer.fromInput()
  → Input{nullifier, value_commitment, merkle_tree_root, proof_preimage}
  → After proving: Input{..., proof: REAL_ZK_PROOF}
  → Submitted in transaction's guaranteed_coins or fallible_coins
  → Ledger: adds nullifier to nullifier set (prevents reuse)
  → Wallet: removes coin from state after confirmation
```

### 13.3 The Balancing Bridge

When the JS SDK calls `walletProvider.balanceTx(unboundTx)`:

1. **SDK side:** Has an `UnboundTransaction` (proved but unbalanced) — may have deficits from contract operations
2. **Wallet facade receives it:** Calls three sub-wallets in sequence
3. **Unshielded wallet:** Modifies intent's `UnshieldedOffer` in-place — adds UTXO inputs + change outputs
4. **Shielded wallet:** Computes `Imbalances` from tx, creates separate `UnprovenTransaction` with ZSwap inputs + outputs
5. **Dust wallet:** Computes fee from the combined transaction (via `estimateFee`), creates separate `UnprovenTransaction` with `DustActions`
6. **Merges:** All three parts merged via `tx.merge()` → single `UnprovenTransaction`
7. **Proves:** Sent to proof server or WASM prover → `UnboundTransaction`
8. **Binds:** `.bind()` → `FinalizedTransaction` (Pedersen binding sealed)
9. **Returns** to SDK as `FinalizedTransaction`

### 13.4 Transaction Merge Mechanics

From `midnight-ledger/ledger/src/structure.rs`, `Transaction.merge()` performs four operations:

1. **Intents**: Merges intent maps. **Fails with `MergeError::IntentSegmentIdCollision`** if both transactions have intents on the same segment ID.
2. **Guaranteed coins**: Merged via `Offer.merge()` (concatenates inputs, outputs, transients, and deltas).
3. **Fallible coins**: Merged per segment key.
4. **Binding randomness**: `PedersenRandomness` values are **added together** (homomorphic addition).

---

## 14. Transaction Variants and Combinations

### 14.1 All Transaction Types

| Type | Components | Use Case |
|------|-----------|----------|
| **Pure shielded transfer** | ZswapOffer (inputs + outputs) + DustActions | Private value transfer |
| **Pure unshielded transfer** | UnshieldedOffer (UTXOs) + DustActions | Transparent value transfer |
| **Mixed transfer** | ZswapOffer + UnshieldedOffer + DustActions | Transfer with both private and public components |
| **Contract deploy** | Intent with `ContractDeploy` action + optional ZswapOffer | Deploy new smart contract |
| **Contract call** | Intent with `ContractCall` action + ZswapOffer + optional UnshieldedOffer + DustActions | Invoke contract circuit |
| **Multi-contract call** | Multiple `ContractCall` actions (via TransactionContext batching) | Atomic multi-contract interaction |
| **Dust registration** | UnshieldedOffer (consolidate Night) + DustRegistration | Register Night UTXOs for dust generation |
| **Contract maintenance** | Intent with `MaintenanceUpdate` action | Add/remove verifier keys, change authority |
| **Claim rewards** | `ClaimRewardsTransaction` (separate enum variant) | Claim block rewards |
| **System transactions** | Various `SystemTransaction` variants | Governance: parameter changes, distributions |

### 14.2 Constants Reference

| Constant | Value | Meaning |
|----------|-------|---------|
| MAX_SUPPLY | 24,000,000,000 * 10^6 Stars | Total Night supply |
| STARS_PER_NIGHT | 1,000,000 | Night atomic units |
| SPECKS_PER_DUST | 10^15 | Dust atomic units |
| ZSWAP_TREE_HEIGHT | 32 | Merkle tree supports ~4 billion commitments |
| Night-Dust ratio | 5:1 | 5 Dust per Night at cap |
| Generation time | ~1 week | Time to reach dust cap |
| Dust grace period | 3 hours | Dust validity after Night spent |
| Merkle root TTL | 1 hour | Past roots valid for 1 hour |
| Default TTL | 1 hour | Transaction intent expiry |
| HD coin type | 2400 | Midnight's BIP44 coin type |
| Input proof size | 4,832 bytes | ZK proof for shielded spend |
| Output proof size | 4,832 bytes | ZK proof for shielded output |
| Parallelism factor | 4 | Cost model parallelism |

### 14.3 Version Matrix (Current)

| Component | Version | Notes |
|-----------|---------|-------|
| midnight-ledger | 8.0.3 | Rust edition 2024 |
| ledger-wasm (WASM bridge) | ledger-v8 | Upgraded from v7 |
| onchain-runtime-wasm | onchain-runtime-v3 | Upgraded from v2 |
| midnight-js | 4.0.4 | TypeScript SDK (v4.0.3 unpublished, succeeds v4.0.2) |
| midnight-wallet | 3.0.0 | Wallet SDK |
| midnight-zk (proofs) | 0.7.0 | Proof system |
| midnight-zk (circuits) | 6.0.0 | Circuit library |
| midnight-zk (curves) | varies | Curve implementations |
| midnight-zk (aggregation) | 0.1.2 | IVC framework |
| storage-core | 1.1.0 | New crate (split from storage) |
| storage | 2.0.1 | High-level storage |

---

*Generated by cross-repo research. Sources: midnight-ledger (Rust v8.0.3 main / v8.1.0 released / v9.0.1.0-alpha.1 on ledger-9), midnight-js (TypeScript v4.1.0), midnight-wallet (Wallet SDK facade v4.0.0 / wallet-sdk barrel v1.0.0), midnight-zk (proofs 0.8.0 / circuits 7.0.0 / curves 0.3.0 / zk_stdlib 2.1.0 / aggregation 0.1.2).*
