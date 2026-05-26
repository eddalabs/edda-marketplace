# Midnight Transaction Cheat Sheet

> Quick-reference companion to `midnight-transactions-deep-dive.md`.
> Covers full transaction anatomy, lifecycle, WASM API, multi-party patterns, and key gotchas.
> Updated for: ledger v8.0.3 (main; v8.1.0 released; v9.0.1.0-alpha.1 on ledger-9), midnight-js v4.1.0, midnight-wallet facade v4.0.0 / wallet-sdk barrel v1.0.0, midnight-zk (proofs 0.8.0 / circuits 7.0.0 / curves 0.3.0 / zk_stdlib 2.1.0)

---

## 1. Full Transaction Structure (Anatomy)

```
StandardTransaction<S: SignatureKind, P: ProofKind, B: Storable, D: DB>
│
├── intents: HashMap<u16, Intent>          // segment_id → Intent
│   │
│   └── Intent<S, P, B, D>
│       ├── guaranteed_unshielded_offer: Option<UnshieldedOffer>
│       │   ├── inputs:  Vec<UtxoSpend>     // { value, owner (VerifyingKey), type_, intent_hash, output_no }
│       │   ├── outputs: Vec<UtxoOutput>    // { value, owner (UserAddress), type_ }
│       │   └── signatures: Vec<Signature>  // Schnorr over IntentHash
│       │
│       ├── fallible_unshielded_offer: Option<UnshieldedOffer>
│       │   └── (same structure as above)
│       │
│       ├── actions: Vec<ContractAction>
│       │   └── ContractAction = ContractCall | ContractDeploy | MaintenanceUpdate
│       │       └── ContractCall
│       │           ├── address: ContractAddress
│       │           ├── entry_point
│       │           ├── op: ContractOperation  // { guaranteed_transcript, fallible_transcript }
│       │           ├── effects                // (inside ZK proof public inputs)
│       │           ├── proof: P               // ZK proof of correct execution
│       │           └── communication_commitment_rand
│       │
│       ├── dust_actions: Option<DustActions>
│       │   ├── registrations: Vec<DustRegistration>  // link Night UTXO → Dust key
│       │   ├── spends: Vec<DustSpend>                // { v_fee, old_nullifier, new_commitment, proof }
│       │   └── ctime: Timestamp                      // creation time for dust validation
│       │
│       ├── ttl: Timestamp                   // default 1hr, intent invalid after this
│       │
│       └── binding_commitment: B            // per-intent: PreBinding → Binding after seal()
│
├── guaranteed_coins: Option<ZswapOffer>     // ONE shared offer for segment 0
│   └── ZswapOffer<P>
│       ├── inputs: Vec<Input>               // { nullifier, proof, [coin_ciphertext] }
│       │   └── proves: "I know a coin in the Merkle tree with this nullifier"
│       ├── outputs: Vec<Output>             // { commitment, coin_ciphertext, proof }
│       │   └── proves: "I'm creating a valid coin with this commitment"
│       ├── transient: Vec<Transient>        // { commitment + nullifier + proofs }
│       │   └── created and destroyed in same tx (contract intermediaries)
│       └── deltas: Map<ShieldedTokenType, i128>
│           └── declared net shielded token flow — bridges ZSwap pool to intent balancing
│
├── fallible_coins: HashMap<u16, ZswapOffer> // segment_id → ZswapOffer (segments 1+)
│   └── (same ZswapOffer structure as above, one per fallible segment)
│
└── binding_randomness: PedersenRandomness   // transaction-level, NEVER changes type
    └── used in balance verification: io_com - deltas_com = g^binding_randomness
```

---

## 2. Type-State Matrix

The transaction carries three independent type parameters `<S, P, B>`:

```
S (Signature)          P (Proof)             B (Binding)
─────────────          ─────────             ──────────
Signature       ←──→   PreProof (preimage)   PreBinding (PedersenRandomness)
SignatureErased         Proof    (ZK proof)   Binding    (PureGeneratorPedersen)
                        NoProof  (erased)     NoBinding  (erased, Pedersen)
```

**10 valid combinations:**

| State | S | P | B | When |
|-------|---|---|---|------|
| UnprovenWithSignaturePreBinding | Sig | PreProof | PreBinding | Just constructed + signed |
| UnprovenWithSignatureBinding | Sig | PreProof | Binding | Signed + sealed (before proving) |
| UnprovenWithSignatureErasedPreBinding | Erased | PreProof | PreBinding | Sig stripped |
| UnprovenWithSignatureErasedBinding | Erased | PreProof | Binding | Sig stripped + sealed |
| ProvenWithSignaturePreBinding | Sig | Proof | PreBinding | Proven, not sealed |
| ProvenWithSignatureBinding | Sig | Proof | Binding | Proven + sealed (ready to submit) |
| ProvenWithSignatureErasedPreBinding | Erased | Proof | PreBinding | Proven, sig stripped |
| ProvenWithSignatureErasedBinding | Erased | Proof | Binding | Proven + sealed, sig stripped |
| ProofErasedWithSignatureNoBinding | Sig | NoProof | NoBinding | Fully erased (for storage) |
| ProofErasedWithSignatureErasedNoBinding | Erased | NoProof | NoBinding | Fully erased |

---

## 3. Transaction Lifecycle

```
  CONSTRUCT              SIGN                PROVE              SEAL/BIND           SUBMIT
─────────────    ─────────────────    ─────────────────    ─────────────────    ──────────────
Intent.new()     signatureData()      tx.prove(provider)   tx.bind()            tx.wellFormed()
  .addCall()     sign externally        or                   │                  submit to node
  .set offers    addSignatures()      tx.mockProve()        ▼
                                                           seal() converts
Transaction                                                per-intent B:
  .fromParts()                                             PedersenRandomness
                                                             → PureGeneratorPedersen
```

### Key observation: S, P, B are INDEPENDENT

- Signing does NOT require proofs. Proofs do NOT require signatures. Binding does NOT require either.
- Wallet order: **construct → sign → prove → bind** (but this is convention, not requirement)
- `IntentHash` (what gets signed) is computed from the erased intent — proof data is NOT part of what's signed
- This independence is what enables multi-party patterns: sign your piece, someone else proves, coordinator binds

### Proving options (v3.0.0+)

| Mode | Where | How |
|------|-------|-----|
| HTTP Server | External proof server | `HttpProverClient` → POST `/prove` |
| WASM | In-browser Web Worker | `WasmProver` (10min timeout) |
| DApp Connector | Wallet-delegated | `DappConnectorProofProvider` |
| Simulator | Testing only | Erases proofs, no real ZK |

---

## 4. Segments: Guaranteed vs Fallible

```
Segment 0 (guaranteed)              Segments 1+ (fallible)
────────────────────────             ──────────────────────
If it fails → entire tx fails        Fails independently, rest of tx succeeds
guaranteed_coins (ZswapOffer)        fallible_coins[segment_id] (ZswapOffer)
guaranteed_unshielded_offer          fallible_unshielded_offer
guaranteed_transcript                fallible_transcript
```

### Where guaranteed/fallible applies:

| Component | Has guaranteed? | Has fallible? | Notes |
|-----------|----------------|---------------|-------|
| ZSwap offers | Yes (1 shared) | Yes (per segment) | Transaction-level, outside intents |
| Unshielded offers | Yes | Yes | Inside each intent |
| Contract transcripts | Yes | Yes | Inside each ContractCall |
| Dust | No split | No split | Always in the intent, no guaranteed/fallible |

### Why ZSwap is OUTSIDE intents but unshielded is INSIDE:

- **Unshielded UTXOs** use Schnorr signatures bound to `IntentHash` — locked to a specific intent
- **Shielded ZSwap** uses ZK proofs that are self-contained — valid in any context
- Keeping ZSwap at transaction level enables:
  - Cross-intent shielded value flow (via shared pool + deltas)
  - Clean failure isolation (fallible ZSwap rolls back independently)
  - Multi-party merge without touching sealed intents
  - Coordinator sponsorship of shielded tokens

---

## 5. Balance Verification (How Sum-Zero Works)

### Per-segment, per-token-type

Each (token_type, segment) pair uses a **different Pedersen generator**:
```
h = hash_to_curve(token_type, segment)
Commitment = h^value * g^randomness
```

Different generators make cross-token-type and cross-segment value mixing impossible.

### What must balance:

```
For each segment, for each token type:

  Σ(input commitments) - Σ(output commitments) - Σ(delta commitments) = g^binding_randomness
  ──────────────────────────────────────────────────────────────────────
  io_com                  deltas_com                (value component = 0)
```

### Three separate balance domains within a segment:

| Domain | Where | How it balances |
|--------|-------|-----------------|
| Shielded (ZSwap) | Transaction-level offer | inputs - outputs = deltas (Pedersen commitments) |
| Unshielded (UTXO) | Inside intent | Σ input values = Σ output values (plaintext arithmetic) |
| Dust | Inside intent | Registration allowances cover spends (Poseidon proofs) |

### The delta bridge:

```
ZSwap offer                    Intent
───────────                    ──────
deltas[token_type] = -500  ←→  contract effects expect -500 of that token
                               (verified: ZSwap deltas match contract effects)
```

---

## 6. Binding: commitment vs randomness

| Field | Scope | Type Before Seal | Type After Seal | Purpose |
|-------|-------|-------------------|-----------------|---------|
| `binding_commitment` | Per-intent | `PedersenRandomness` (raw) | `PureGeneratorPedersen` (committed) | Seals intent structure — changes invalidate it |
| `binding_randomness` | Per-transaction | `PedersenRandomness` (raw) | `PedersenRandomness` (raw, copied as-is) | Balance verification factor |

### What seal() actually does:

```rust
// semantics.rs
seal() {
    // For each intent:
    //   binding_commitment: PedersenRandomness → PureGeneratorPedersen  (CONVERTED)

    // For the transaction:
    //   binding_randomness: PedersenRandomness → PedersenRandomness     (COPIED, unchanged)
}
```

### binding_randomness is NEVER fully protected:

- `PedersenRandomness = EmbeddedFr` — derives `Copy, Clone`, does NOT implement `ZeroizeOnDrop`
- IS serialized (no `#[skip]` attribute on `#[derive(Storable)]`)
- IS exposed via WASM (`bindingRandomness` getter returns `BigInt`)
- Required for verification — validators need it to check the balance equation
- **On-chain**: the merged binding_randomness is the sum of all sub-transaction randomnesses — only proves net balance is zero, doesn't reveal individual coin values
- **Coordinator sees**: individual sub-transaction binding_randomness — partial value leakage possible for small values via brute-force on `C / g^r = h^v`

---

## 7. Multi-Party Transaction Patterns

### Pattern A: Sealed Merge (Trustless Coordinator)

```
Party A                          Party B                     Coordinator
───────                          ───────                     ───────────
1. Build intent (segment 1)      1. Build intent (segment 2)
2. Add ZSwap items               2. Add ZSwap items
3. Sign                          3. Sign
4. seal() — bind intent          4. seal() — bind intent
5. Send sealed tx ─────────────────────────────────────────→ merge(A, B)
                                                             add own intent (dust fees)
                                                             prove()
                                                             bind()
                                                             submit()
```

**What merge() does:**
- Intents: union by segment_id (collision → error)
- Guaranteed ZSwap: concatenate inputs/outputs/transients, merge deltas
- Fallible ZSwap: merge by segment key
- binding_randomness: **add homomorphically** (r_merged = r_A + r_B + r_coordinator)

**What the coordinator CAN see:**
- Unshielded UTXOs: yes (plaintext values/addresses)
- Shielded amounts: partial leakage via binding_randomness (brute-force small values)
- Spending keys: no
- Wallet identity: no

**What the coordinator CANNOT do:**
- Modify sealed intents (binding_commitment locks them)
- Steal funds (no spending keys)
- Reorder/replace ZSwap items within a sealed intent

### Pattern B: Unsealed Swap (initSwap in wallet)

```
Party A                          Party B
───────                          ───────
1. Build partial tx (NOT sealed)
2. Send to Party B ──────────→   3. Add own items to same segment
                                 4. Sign everything
                                 5. seal()
                                 6. prove() + bind() + submit()
```

**Key difference:** Party B sees everything and seals the combined transaction. Used for direct value exchange (e.g., Night for tokens).

### Cross-party shielded value transfer in sealed merge:

**YES, it works.** The guaranteed ZSwap offer is at the transaction level, shared across all intents. All ZSwap items use default generators (segment 0). So:
- Party A adds a ZSwap input (spending their shielded coin)
- Party B adds a ZSwap output (receiving shielded value)
- After merge, the shared guaranteed offer balances across both parties
- The deltas in each party's intent account for their side of the exchange

---

## 8. Coordinator Sponsorship Capabilities

| What | Can sponsor? | How | Why |
|------|-------------|-----|-----|
| Dust (fees) | Yes | Own intent with dust spend, fee check is transaction-level | Fees aggregate across all intents |
| Shielded tokens | Yes | Add to guaranteed ZSwap offer (transaction-level) | ZSwap is outside intents, self-contained proofs |
| Unshielded UTXOs | No | Would need to be inside an intent, but Schnorr sig covers IntentHash | Changing intent invalidates signatures |
| Fallible ZSwap offers | No | Coupled to intent's binding_commitment | Sealed intents can't accept new fallible items |

### Segment allocation in sponsorship:

- Coordinator's **dust**: in their own intent (any segment), fee check is transaction-wide
- Coordinator's **shielded tokens**: in guaranteed ZSwap (segment 0 generators), shared with everyone
- Each user's intent: their own segment (1, 2, 3...)
- Segments do NOT communicate directly — shielded value flows through the shared ZSwap pool

---

## 9. Why Unshielded UTXOs Can't Work Like ZSwap

The fundamental asymmetry:

| Property | ZSwap (shielded) | UTXO (unshielded) |
|----------|------------------|-------------------|
| Authorization | ZK proof (self-contained) | Schnorr signature (context-bound) |
| What's signed/proven | "I know a valid coin" (universal) | IntentHash (specific to one intent) |
| Can move between intents? | Yes | No — invalidates signature |
| Can merge from different parties? | Yes (proofs still valid) | No (signatures invalid in new context) |
| Lives at | Transaction level (shared pool) | Intent level (locked in) |

**Root cause:** Schnorr signatures cover the `IntentHash`, which is computed from the intent's content. Moving a UTXO to a different intent changes the hash, invalidating the signature. ZK proofs have no such context dependency.

---

## 10. Effects & Contract Calls

Effects are NOT a separate transaction field — they're **embedded in the ZK proof's public inputs**.

```
ContractCall
  ├── proof: P                    // ZK proof of correct execution
  │   └── public inputs include:
  │       ├── effects             // what the contract declares it did
  │       │   ├── claimed_nullifiers
  │       │   ├── shielded_receives / shielded_spends
  │       │   ├── mints
  │       │   └── utxo_inputs / utxo_outputs
  │       └── state_root, etc.
  │
  └── op: ContractOperation
      ├── guaranteed_transcript   // reads/writes that MUST succeed
      └── fallible_transcript     // reads/writes that MAY fail independently
```

The ledger extracts effects from the proof during validation and cross-references them against the actual coin movements in the transaction. This ensures the contract can't lie about what it did.

**BlockContext[v2]** now includes `last_block_time` in addition to `tblock`, `tblock_err`, and `parent_block_hash`.

---

## 11. Dust Lifecycle

```
  Register Night UTXO          Dust Accumulates              Spend Dust
  ─────────────────────         ────────────────              ──────────
  DustRegistration              Passive, ~1 week              DustSpend in intent
  Links Night key →             5 Dust per Night cap          Pays tx fees
  Dust key                      Decelerating curve            Poseidon proofs

                    Night UTXO Spent
                    ────────────────
                    3-hour grace period starts
                    After 3hr: Dust expires
                    (change UTXO = new registration needed)
```

### Dust unfairness edge case:

If you have a large Night UTXO (e.g., 1000 Night) with max dust, and you send 1 Night to someone:
- Your change UTXO (999 Night) is a **new** UTXO
- The old dust linked to the original UTXO expires in 3 hours
- The new UTXO must re-register and re-accumulate dust from zero
- You temporarily lose your dust reserves despite holding almost the same amount

---

## 12. HD Wallet Key Derivation

```
Path: m/44'/2400'/{account}'/{role}/{index}

Role 0: NightExternal  — Unshielded receiving addresses (given to others)
Role 1: NightInternal  — Unshielded change addresses (internal use)
Role 2: Dust           — Dust key pairs (linked to Night UTXOs)
Role 3: Zswap          — Shielded coin keys (ZSwap secret/public keys)
Role 4: Metadata       — Metadata/encryption keys
```

---

## 13. WASM API Quick Reference (ledger-v8)

### Transaction Construction

```typescript
// Create transaction (segment 1 deterministic)
Transaction.fromParts(networkId, guaranteedOffer?, fallibleOffer?, intent?)

// Create transaction (random segment 2..65535)
Transaction.fromPartsRandomized(networkId, guaranteedOffer?, fallibleOffer?, intent?)

// Builder API (ledger 8.1.0 — used by wallet 4.0.0 instead of post-construction mutation)
tx.addIntent(segmentId, intent)
tx.addZswapOffer(offer, segmentId?)    // fallible-segment placement

// Add contract calls directly
tx.addCalls(segment, calls[], params, ttl, zswapInputs?, zswapOutputs?, zswapTransient?)
```

### Intent Construction

```typescript
const intent = Intent.new(ttl)
intent.addCall(callPrototype)           // contract call
intent.addDeploy(deploy)               // contract deployment
intent.addMaintenanceUpdate(update)    // maintenance
intent.guaranteedUnshieldedOffer = offer  // set unshielded (guaranteed)
intent.fallibleUnshieldedOffer = offer    // set unshielded (fallible)
intent.dustActions = dustActions          // set dust
intent.intentHash(segmentId)           // compute hash for signing
intent.signatureData(segmentId)        // raw bytes to sign
```

### ZSwap Construction

```typescript
// Build individual items
const input  = ZswapInput.newContractOwned(coin, segment?, contract, chainState)
const output = ZswapOutput.new(coin, segment?, targetCpk, targetEpk)
const output2 = ZswapOutput.newContractOwned(coin, segment?, contract)
const transient = ZswapTransient.newFromContractOwnedOutput(coin, segment?, output)

// Wrap into offers
const offer = ZswapOffer.fromInput(input, type?, value?)
const offer2 = ZswapOffer.fromOutput(output, type?, value?)
const merged = offer.merge(offer2)

// v4.0.4: Per-recipient encryption for zswapStateToOffer()
// Second param now accepts EncPublicKey | EncryptionPublicKeyResolver
const resolver = createEncryptionPublicKeyResolver(
  walletCoinPublicKey, walletEncryptionPublicKey, additionalMappings?
)
const offer3 = zswapStateToOffer(zswapLocalState, resolver, addressAndChainState?)
```

### Unshielded Construction

```typescript
const unshielded = new UnshieldedOffer(
  inputs,      // UtxoSpend[]
  outputs,     // UtxoOutput[]
  signatures   // hex string[]
)
unshielded.addSignatures(sigs)    // add/replace signatures
```

### Lifecycle

```typescript
// Prove
tx.prove(provider, costModel)   // async, real ZK proofs
tx.mockProve()                  // sync, for testing

// Bind (seal)
tx.bind()                       // PreBinding → Binding

// Merge
tx.merge(otherTx)               // combine two transactions

// Validate
tx.wellFormed(ledgerState, strictness, blockTime)

// Fees
tx.fees(params)                 // BigInt total fees
tx.feesWithMargin(params, n)    // with safety margin
tx.imbalances(segment, fees?)   // per-segment imbalances

// Serialize
tx.serialize()                                              // → Uint8Array
Transaction.deserialize(sigMarker, proofMarker, bindMarker, raw)  // ← Uint8Array
```

### Crypto Primitives

```typescript
new PreBinding(hex)        // PedersenRandomness (raw)
new Binding(hex)           // PureGeneratorPedersen (sealed)
new NoBinding(hex)         // Pedersen (erased)
new SignatureEnabled(hex)  // Schnorr signature
new PreProof(hex)          // Proof preimage
new Proof(hex)             // ZK proof
```

### Validation Strictness

```typescript
const strictness = new WellFormedStrictness()
strictness.enforceBalancing = true
strictness.verifyNativeProofs = true
strictness.verifyContractProofs = true
strictness.enforceLimits = true
strictness.verifySignatures = true
```

---

## 14. JS SDK vs Wallet Scope

| Concern | midnight-js (SDK v4.1.0) | midnight-wallet (facade v4.0.0) |
|---------|------------------|-----------------|
| Primary purpose | Contract interactions | Value transfers & multi-party |
| Who uses it | DApp developers | Wallet infrastructure |
| Transaction parties | Single user | Single or multi-party |
| Contract calls | Yes (deploy, call, maintenance, batch) | No (delegates to SDK) |
| ZSwap balancing | Delegates to wallet (WalletProvider) | Handles directly (coin selection, change) |
| Signing | Delegates to wallet | Handles directly (HD keys) |
| Fee payment | Delegates to wallet | Handles directly (calculateFee + estimateFee) |
| Multi-party swaps | No | Yes (initSwap, sealed merge) |
| `withContractScopedTransaction` | Yes — with identity validation | No |
| Key pattern | Provider interfaces | Three-wallet facade (Shielded + Unshielded + Dust) |
| Proving | Via ProofProvider (HTTP, DApp Connector, or factory) | Via ProvingService (server, WASM, simulator) |
| Address types | Raw strings | Branded types (ShieldedAddress, UnshieldedAddress, DustAddress) |
| WASM bridge | `@midnight-ntwrk/ledger-v8` | `@midnight-ntwrk/ledger-v8` |

---

## 15. ZK Proof System Quick Reference (midnight-zk)

### Proof System Stack

| Layer | Crate | Version | What It Does |
|-------|-------|---------|--------------|
| Standard Library | `zk_stdlib` | 2.1.0 | Fixed circuit config, chip instantiation, `Relation` trait. Exposes P-256 chip |
| Circuits | `circuits` | 7.0.0 | Gadgets: hash (Poseidon, SHA-256, SHA-512, RIPEMD-160), ECC (incl. foreign Edwards + P-256), field ops, parsing/scanner (ICAO 9303, JWT), in-circuit verifier |
| Proofs | `proofs` | 0.8.0 | PLONK prover/verifier, KZG commitments, LogUp lookups, linearization, `single-h-commitment`, `fewer-point-sets` |
| Curves | `curves` | 0.3.0 | BLS12-381, k256, Curve25519, Jubjub, **P-256 (NIST secp256r1, new)**, BN256 (dev) |
| Aggregation | `aggregation` | 0.1.2 | IVC framework + new multi-circuit aggregator |
| ZKIR | — | — | **Removed from midnight-zk workspace.** Still lives in midnight-ledger (`zkir` 2.1.0 / `zkir-v3` 3.0.0-rc.1) |

### Key Recent Changes

| Change | What Replaced | Impact |
|--------|--------------|--------|
| **zkir crate removed from workspace** | Was a workspace member | Workspace now: `["proofs", "curves", "circuits", "aggregation", "zk_stdlib"]`. ZKIR lives in midnight-ledger |
| **Multi-circuit aggregator** | (new) | Aggregates proofs across distinct circuits — beyond single-circuit IVC. See `aggregation/src/multi_circuit_aggregator/` |
| **Foreign Edwards curve chip** | (new) | Enables Ed25519 verification in-circuit. `circuits/src/ecc/foreign/edwards_chip.rs` |
| **NIST P-256 curve** | (new) | Ethereum signature verification in-circuit. `curves/src/p256/mod.rs`, exposed via `ZkStdLib::p256_curve` |
| **ICAO 9303 TD3 DG1 passport scanner** | (new) | Identity-document parsing in-circuit |
| **JWT scanner** | (new) | JWT parsing in-circuit |
| **Foreign ECC reorganization** | Flat `gates/` | Split into `weierstrass/` and `edwards/` subdirectories |
| **Cardano signature example** | (new) | `zk_stdlib/examples/cardano_signature.rs` |
| `single-h-commitment` feature | Multi-piece H commit | Commits quotient polynomial H as one piece (larger KZG params required) |
| `LagrangeDelta` / `LagrangeDoubleDelta` bases | (new) | New commit bases (PR #379) |
| Configurable `NB_ARITH_COLS` | Compile-time constant | Flexible performance/space trade-offs (PR #287) |
| LogUp lookup arguments | Old lookup.rs | More efficient table membership proofs with selector support |
| Linearization module | Vanishing argument | Reduced proof size, subsumes vanishing checks |
| K256 curve | Old secp256k1 | Safe field normalization, Bitcoin sig verification |
| Curve25519 | (new) | Edwards curve for additional signature schemes |
| RIPEMD-160 chip | (new) | Bitcoin address compatibility in circuits |
| CircuitField trait | (new) | Generic prime field support across curves |
| IVC framework | (new) | Constant-size proofs for chains of computations |
| LogUp with selectors | Basic LogUp | Restricts which rows participate in lookups |
| `fewer-point-sets` feature | Full point sets | Reduced verifier MSM length |

### Circuit Costs (rows)

| Circuit | Rows | Purpose |
|---------|------|---------|
| Poseidon hash | 702 | ZK-friendly hashing |
| Map Get | 2,580 | State lookups |
| Map Insert | 5,160 | State writes |
| SHA-256 | 9,314 | Persistent data hashing |
| RIPEMD-160 | 13,715 | Bitcoin compatibility |
| SHA-512 | 22,686 | Extended hashing |

---

## 16. Key Gotchas & Non-Obvious Behaviors

### Binding randomness persists after seal()
`seal()` converts per-intent `binding_commitment` from raw randomness to committed form, but `binding_randomness` at the transaction level is **copied as-is**. It's serialized, exposed via WASM, and never zeroed. This is by design — validators need it.

### Proofs are in block data, not ledger state
The ledger state stores only commitments, nullifiers, Merkle roots, contract state, and UTXO set. Full transaction data (including proofs) lives in block data. After validation, the ledger state is the "result" — the proofs were the "evidence."

### IntentHash is independent of proofs
What gets signed: `IntentHash = hash(erased_intent)`. The intent is erased (proofs stripped) before hashing. This means you can sign before proving — and the signature remains valid after proofs are added.

### Segment 0 is implicit for guaranteed
You never set `segment_id = 0` on an intent. Segment 0 is the guaranteed ZSwap offer at the transaction level. Intents start at segment 1+. If you try `intent.bind(0)`, it errors.

### ZSwap items are now segment-aware (v4.1.0 fix, PR #876)
In v4.0.4 and earlier, `DEFAULT_SEGMENT_NUMBER = 0` was hardcoded in `zswap-utils.ts` for all ZSwap items, meaning all shielded coins used segment-0 Pedersen generators regardless of fallible-segment association. **v4.1.0 added segment-aware helpers** (`segmentForCommitment`, `segmentForNullifier`, `segmentForMatch`) that derive the correct segment from the partitioned transcript. Items without transcript information still fall back to segment 0 for backwards compatibility, and contract-owned outputs still probe with segment 0 first (segment-independent commitment).

### Merge requires same type-state
You can only merge two transactions with identical `<S, P, B>` type parameters. You can't merge a proven tx with an unproven one.

### Fallible segment failure doesn't affect guaranteed
If segment 3 fails, segments 1, 2, and the guaranteed ZSwap offer all still succeed. The fallible ZSwap offer for segment 3 is rolled back. But if the guaranteed offer (segment 0) fails, the entire transaction fails.

### Dust has no guaranteed/fallible split
Dust actions are always in the intent — there's no guaranteed vs fallible distinction for dust.

### Token type in Pedersen generators
`h = hash_to_curve(token_type, segment)` — different token types produce different generators. A Night commitment and a custom-token commitment use different `h` values, making their Pedersen commitments incompatible for balance checking.

### The coordinator in sealed merge can add to guaranteed ZSwap but not fallible
Guaranteed ZSwap offer is transaction-level and not covered by any intent's binding_commitment. Fallible offers are keyed by segment_id and coupled to the intent that was sealed.

### Shielded wallet now clears pending coins on failure (v3.0.0 fix)
Previously, coins used in a failed shielded transaction remained "spent" locally until chain state sync corrected it. Now the wallet properly clears pending coins on failure.

### Fee calculation is now split (wallet v3.0.0)
`calculateFee()` is context-free (transaction data only). `estimateFee()` is wallet-aware and can throw `InsufficientFundsError`. Use `estimateFee` for user-facing estimates.

### Scoped transactions now validate identity (JS SDK v4.0.2+)
`withContractScopedTransaction` now validates `CachedStateIdentity` between calls, throwing `ScopedTransactionIdentityMismatchError` if the on-chain state changed between batched calls.

### DApp Connector proving caches the provider
When using `DappConnectorProofProvider`, the proving provider is obtained once from the wallet and cached. It is not re-fetched per proof request.

### Storage-core split doesn't change the WASM API
The `storage-core` crate extraction is an internal refactoring. The WASM API and TypeScript-facing types remain the same.

### BlockContext v2 adds last_block_time
Contracts now receive `last_block_time` in their `BlockContext`, enabling time-between-blocks reasoning. This is a v2 tag change from the original `BlockContext[v1]`.

### Transaction cost model is now v4
The cost model includes `parallelism_factor: 4` and explicit `baseline_cost` with compute time. Transaction limits are tagged `[v2]`.

### Burn outputs MUST use BURN_ENCRYPTION_PUBLIC_KEY (v4.0.4 fix)
Before v4.0.4, `zswapStateToOffer()` encrypted ALL coin outputs with the wallet's own encryption key — including burn outputs sent to `shieldedBurnAddress()`. This caused the wallet to discover burned coins as spendable balance (phantom balance bug #745), leading to "Failed to prove transaction" errors. In v4.0.4, use `EncryptionPublicKeyResolver` or `createEncryptionPublicKeyResolver()` to encrypt each output with the correct recipient's key. Burn address `'0'.repeat(64)` automatically maps to `BURN_ENCRYPTION_PUBLIC_KEY`.

### v4.0.3 was never published
Due to release pipeline issues, v4.0.3 was unpublished. v4.0.4 succeeds v4.0.2 directly. If you see v4.0.3 references in old code, treat them as v4.0.2.

### Password verifier upgraded to PBKDF2 (v4.1.0)
The `level-private-state-provider` previously used SHA-256 to derive the password verifier; v4.1.0 (PR #883) replaces this with PBKDF2. **This is a breaking change for existing encrypted state** — encrypted stores created with the SHA-256 verifier will not unlock after upgrade without migration.

### Wallet requires ledger-v8 ^8.1.0; midnight-js still pins 8.0.3
`midnight-wallet` facade 4.0.0 bumped its `@midnight-ntwrk/ledger-v8` dependency to `^8.1.0` (PR #420). `midnight-js` v4.1.0 still depends on exactly `8.0.3`. Yarn workspaces will resolve 8.1.0 for the wallet, but downstream apps that pin both directly may surface a version mismatch. Either pin to 8.1.0 globally, or let resolution pick the wallet's range.

### Dust `CoinSelection` lost its type parameter
In dust-wallet 4.0.0, `CoinSelection<TInput>` was simplified to a polymorphic `CoinSelection` (no type parameter). Callers that previously instantiated `CoinSelection<MyInput>` will fail to compile until updated.

### Transaction-history storage moved to `abstractions`
`TransactionHistoryStorage` (and its `InMemory` / `NoOp` implementations) lived in `@midnight-ntwrk/wallet-sdk-unshielded-wallet/src/storage/`. They have moved to `@midnight-ntwrk/wallet-sdk-abstractions/src/`. Custom storage implementations need to update their import paths. The shielded wallet also consumes a new `TransactionHistoryDetail` GraphQL query exposed by `indexer-client`.

### Crypto backend now has a noble fallback (v4.1.0)
Crypto operations went through a Web Crypto migration (PR #798) and gained a noble fallback for non-Web-Crypto environments (PR #827). If you previously polyfilled `crypto` for browser tests, the polyfill may now conflict — verify the backend selection.

### `assertDefined` / `assertUndefined` now respect falsy values (v4.1.0)
Previously these helpers would mishandle `0`, `''`, `false` — treating them as undefined. PR #900 fixes them to check `=== undefined` strictly. Any code relying on the old (buggy) behavior breaks.

### `decryptValue` fails closed on unrecognized data (v4.1.0)
Per PR #885, unrecognized ciphertext now throws instead of silently returning undefined. Audit callers that may have been relying on the silent failure.

### Path-traversal hardening in ZK providers (v4.1.0)
`FetchZkConfigProvider`, `NodeZkConfigProvider`, and `VersionManager` reject path traversal patterns in artifact paths (PR #875). Untrusted artifact identifiers no longer escape the artifact root.
