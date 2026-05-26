# Midnight.js SDK - Complete Repository Investigation Report

## 1. Project Identity

| Field | Value |
|-------|-------|
| **Name** | `@midnight-ntwrk/midnight-js` |
| **Description** | Midnight application development framework |
| **Version** | 4.1.0 |
| **License** | Apache-2.0 |
| **Node.js** | >= 22 |
| **Package Manager** | Yarn 4.14.1 |
| **Build System** | Turbo v2.8.21 |
| **Test Framework** | Vitest 4.1.2 |
| **Language** | TypeScript 6.0.2 |
| **Bundler** | Rollup 4.59.0 |
| **Linter** | ESLint 10.1.0 |

Midnight.js is analogous to Web3.js (Ethereum) or polkadot.js (Polkadot) -- it is the official TypeScript SDK for building applications on the **Midnight blockchain**, a privacy-focused network using zero-knowledge proofs.

---

## 2. Monorepo Structure

### Core Packages (`/packages/` -- 14 packages)

| Package | NPM Name | Purpose |
|---------|----------|---------|
| **midnight-js** | `@midnight-ntwrk/midnight-js` | Barrel package re-exporting contracts, networkId, types, utils under one import |
| **types** | `@midnight-ntwrk/midnight-js-types` | Shared data types, interfaces, and provider contracts |
| **contracts** | `@midnight-ntwrk/midnight-js-contracts` | Smart contract interaction: deploy, call, state, maintenance |
| **protocol** | `@midnight-ntwrk/midnight-js-protocol` | **NEW in v4.1.0** Barrel re-exporting protocol / ledger / compact-runtime types (subpaths: `/ledger`, `/compact-runtime`). Introduced via Protocol ACL work (PR #832) |
| **compact** | `@midnight-ntwrk/midnight-js-compact` | Compact compiler fetcher/runner CLI (`fetch-compactc`, `run-compactc`); compactc 0.31.0 |
| **utils** | `@midnight-ntwrk/midnight-js-utils` | Hex encoding, assertions, date helpers |
| **network-id** | `@midnight-ntwrk/midnight-js-network-id` | Network identifier management for runtime config |
| **logger-provider** | `@midnight-ntwrk/midnight-js-logger-provider` | Pino-based structured logging |
| **indexer-public-data-provider** | `@midnight-ntwrk/midnight-js-indexer-public-data-provider` | GraphQL + WebSocket indexer client (Apollo 4.1.6, up from 3.14.0) |
| **http-client-proof-provider** | `@midnight-ntwrk/midnight-js-http-client-proof-provider` | HTTP proof server client with retry logic |
| **dapp-connector-proof-provider** | `@midnight-ntwrk/midnight-js-dapp-connector-proof-provider` | Wallet-delegated proving via DApp Connector API |
| **fetch-zk-config-provider** | `@midnight-ntwrk/midnight-js-fetch-zk-config-provider` | HTTP-based ZK artifact retrieval (browser + Node); path-traversal hardened (v4.1.0) |
| **node-zk-config-provider** | `@midnight-ntwrk/midnight-js-node-zk-config-provider` | Filesystem-based ZK artifact loading (Node.js only); path-traversal hardened (v4.1.0) |
| **level-private-state-provider** | `@midnight-ntwrk/midnight-js-level-private-state-provider` | Encrypted private state storage (LevelDB + AES-256-GCM). **v4.1.0 swaps SHA-256 password verifier for PBKDF2** (breaking for pre-existing stores) |

### Testing Packages (`/testkit-js/` -- 2 packages)

| Package | Purpose |
|---------|---------|
| **testkit-js** | Testing toolkit: environment setup, wallet helpers, assertions, Docker containers |
| **testkit-js-e2e** | End-to-end tests with sample Compact contracts (counter, simple, block-time, unshielded) |

---

## 3. Architecture Overview

```
+-----------------------------------------------------------+
|                   Your DApp / Application                  |
+-----------------------------+-----------------------------+
                              |
               +--------------v--------------+
               | @midnight-ntwrk/midnight-js |  (barrel package)
               | Contracts . Types . Utils   |
               +--------------+--------------+
                              |
+-----------------------------v-----------------------------+
|            @midnight-ntwrk/midnight-js-contracts           |
| deployContract() . submitCallTx() . findDeployedContract() |
| getStates() . submitInsertVerifierKeyTx() . ...            |
+-----------------------------+-----------------------------+
                              |
          +-------------------+-------------------+
          |                   |                   |
+---------v--------+ +-------v----------+ +------v-----------+
|  Wallet          | |  PublicData       | |  Proof           |
|  Provider        | |  Provider         | |  Provider        |
|  (balance,       | |  (GraphQL indexer | |  (HTTP server    |
|   sign,          | |   queries &       | |   OR DApp        |
|   submit)        | |   subscriptions)  | |   Connector)     |
+---------+--------+ +-------+----------+ +------+-----------+
          |                   |                   |
+---------v--------+ +-------v----------+ +------v-----------+
| ZKConfig         | |  PrivateState    | |  Logger          |
| Provider         | |  Provider        | |  Provider        |
| (prover/         | |  (LevelDB +      | |  (pino)          |
|  verifier        | |   AES-256-GCM)   | |                  |
|  keys, ZKIR)     | |                  | |                  |
+------------------+ +------------------+ +------------------+
          |                   |                   |
+---------v-------------------v-------------------v---------+
|              External Midnight Services                    |
|  Midnight Node . Indexer . Proof Server . Ledger WASM v8   |
|  Compact Runtime . Wallet SDK Facade . Onchain Runtime v3  |
+-----------------------------------------------------------+
```

### Provider Pattern

All external dependencies are abstracted via the `MidnightProviders` interface:

```typescript
interface MidnightProviders<ICK, PSI, PS> {
  privateStateProvider: PrivateStateProvider<PSI, PS>;
  publicDataProvider:   PublicDataProvider;
  zkConfigProvider:     ZKConfigProvider<ICK>;
  proofProvider:        ProofProvider;
  walletProvider:       WalletProvider;
  midnightProvider:     MidnightProvider;
  loggerProvider?:      LoggerProvider;
}
```

Each provider has a well-defined interface (in `types`) and one or more concrete implementations.

### Key WASM Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `@midnight-ntwrk/ledger-v8` | 8.0.3 | Core ledger types, transaction structs, validation. **Note:** midnight-js v4.1.0 still pins 8.0.3 — the midnight-wallet 4.0.0 ecosystem has moved to 8.1.0 |
| `@midnight-ntwrk/onchain-runtime-v3` | 3.0.0 | Contract runtime (upgraded from v2) |
| `@midnight-ntwrk/compact-js` | 2.5.1 | Compact language compiler integration |
| `@midnight-ntwrk/compact-runtime` | 0.16.0 | Compact runtime execution |
| `@midnight-ntwrk/wallet-sdk` | 1.0.0 | **NEW** Wallet SDK barrel (replaces direct facade dependency) |

---

## 4. All Transaction Types You Can Create

### 4.1 Deploy Transaction

Deploys a new smart contract to the Midnight blockchain.

| Function | Description |
|----------|-------------|
| `createUnprovenDeployTx()` | Build an unproven deployment transaction |
| `createUnprovenDeployTxFromVerifierKeys()` | Build from pre-existing verifier keys |
| `submitDeployTx()` | Full pipeline: prove -> balance -> submit -> finalize |
| `deployContract()` | High-level helper returning a `DeployedContract` with callable interfaces |

**What happens:** Runs the contract constructor, creates initial public + private state, generates ZK proof, balances fees, submits to chain, and waits for finalization.

### 4.2 Call Transaction (Circuit Execution)

Executes a circuit function on a deployed contract, updating state.

| Function | Description |
|----------|-------------|
| `createUnprovenCallTx()` | Build an unproven call transaction |
| `createUnprovenCallTxFromInitialStates()` | Build from specific initial states |
| `submitCallTx()` | Full pipeline: prove -> balance -> submit -> wait for finalization |
| `submitCallTxAsync()` | Non-blocking: submit and return immediately |

**What happens:** Executes the circuit locally with witness functions, produces public + private outputs, generates ZK proof, balances fees, submits, and returns the result.

### 4.3 Insert Verifier Key Transaction

Adds a new verifier key to a deployed contract (circuit maintenance).

| Function | Description |
|----------|-------------|
| `submitInsertVerifierKeyTx()` | Submit a verifier key insertion for a circuit |

**Use case:** Upgrading circuit logic, adding new circuits to an existing contract.

### 4.4 Remove Verifier Key Transaction

Removes a verifier key from a deployed contract.

| Function | Description |
|----------|-------------|
| `submitRemoveVerifierKeyTx()` | Submit a verifier key removal for a circuit |

**Use case:** Deactivating old circuits, security maintenance.

### 4.5 Replace Maintenance Authority Transaction

Changes the signing key that controls contract maintenance.

| Function | Description |
|----------|-------------|
| `submitReplaceAuthorityTx()` | Submit an authority replacement |

**Use case:** Governance transfers, key rotation.

### 4.6 Scoped (Batched) Transactions

Multiple circuit calls batched into a single on-chain transaction.

| Function | Description |
|----------|-------------|
| `withContractScopedTransaction()` | Execute multiple calls in a single transaction scope |

**What happens:** Multiple circuit calls share state and are atomically submitted together. Now includes **identity validation** (`ScopedTransactionIdentityMismatchError`) to prevent silent state mismatches when batching calls across contracts.

### Transaction Execution Phases

Every transaction has two phases:

| Phase | On Failure |
|-------|------------|
| **Guaranteed** | Transaction is rejected entirely (not included on-chain) |
| **Fallible** | Transaction is included but marked with `FailFallible` status |

Final statuses: `SucceedEntirely`, `FailEntirely`, `FailFallible`

---

## 5. Token / Coin Operations (Zswap Protocol)

Midnight uses the **Zswap** protocol for token management with both private and public coins.

### Shielded (Private) Coins

- Ownership is encrypted and hidden on-chain
- Operations: create, spend, merge, split
- Types: `ShieldedCoinInfo`, `QualifiedShieldedCoinInfo`

### Unshielded (Public) Coins

- Ownership is visible on-chain (like standard UTXOs)
- Types: `UnshieldedUtxo`, `UnshieldedBalance`
- Query: `getUnshieldedBalances()`, `queryUnshieldedBalances()`

### Key Zswap Functions (`zswap-utils.ts`)

| Function | Purpose |
|----------|---------|
| `createZswapOutput()` | Create a coin output for a recipient |
| `zswapStateToOffer()` | Convert local state to inputs/outputs/transients |
| `zswapStateToNewCoins()` | Extract newly created coins |
| `serializeCoinInfo()` / `deserializeCoinInfo()` | Coin serialization |
| `encryptionPublicKeyForZswapState()` | Get encryption key |

**Note (v4.1.0 update, PR #876):** `zswap-utils.ts` is now **segment-aware**. New helpers — `segmentForCommitment`, `segmentForNullifier`, `segmentForMatch` — derive the correct segment for each ZSwap item from the partitioned transcript. Items without transcript context still fall back to the guaranteed segment (0) for backwards compatibility, and contract-owned outputs probe with segment 0 first (commitments are segment-independent). The long-standing "all ZSwap items pinned to segment 0" hardcode is partially fixed.

### Wallet Operations

| Method | Purpose |
|--------|---------|
| `walletProvider.balanceTx()` | Add fee inputs, change outputs, balance the transaction |
| `walletProvider.getCoinPublicKey()` | Get Zswap coin public key |
| `walletProvider.getEncryptionPublicKey()` | Get encryption public key |

---

## 6. Smart Contract Features

### Compact Language Support

- **Compact** is Midnight's privacy-preserving smart contract language
- Compiles to JavaScript runtime + TypeScript declarations
- CLI tools: `fetch-compactc` (download compiler) and `run-compactc` (run compilation)
- Output includes: circuit logic, state constructors, type definitions, artifact paths

### Contract Lifecycle

```
1. COMPILE    ->  Compact source -> JS runtime + ZK artifacts
2. DEPLOY     ->  deployContract() -> on-chain contract + initial state
3. DISCOVER   ->  findDeployedContract() -> load existing contract
4. EXECUTE    ->  submitCallTx() -> run circuit, update state
5. MAINTAIN   ->  Insert/remove verifier keys, replace authority
6. QUERY      ->  getStates(), getUnshieldedBalances()
7. SUBSCRIBE  ->  contractStateObservable(), unshieldedBalancesObservable()
```

### Contract State Model

| State Type | Storage | Visibility |
|------------|---------|------------|
| **Contract State** (Ledger) | On-chain | Public |
| **Zswap Chain State** | On-chain | Public (shielded coins are encrypted) |
| **Private State** (Witness) | Local LevelDB | Private (AES-256-GCM encrypted) |

### Example Contracts in the Repo

| Contract | Location | Features |
|----------|----------|----------|
| **Counter** | `testkit-js-e2e/src/contract/` | Private state, witnesses, increment/decrement/reset |
| **Simple** | `testkit-js-e2e/` | Basic contract without private state |
| **Double-Counter** | `testkit-js-e2e/` | Multiple circuits |
| **Block-Time** | `testkit-js-e2e/` | Block height tracking |
| **Shielded** | `testkit-js-e2e/` | **NEW** Shielded token ops (mintAndBurnShielded, mintAndSendImmediateShielded) |
| **Unshielded** | `testkit-js-e2e/` | Public token handling (mint, send variants, balance comparisons) |

---

## 7. Zero-Knowledge Proof System

### ZK Artifacts

| Artifact | File Extension | Purpose |
|----------|---------------|---------|
| **Prover Key** | `.prover` | Used to generate proofs |
| **Verifier Key** | `.verifier` | Used to verify proofs on-chain |
| **ZKIR** | `.bzkir` | Zero-Knowledge Intermediate Representation |

### Proof Generation Flow

```
1. Execute circuit locally -> produces UnprovenTransaction
2. proofProvider.proveTx(unprovenTx) -> sends to proof server or DApp Connector
3. Proof server POST /prove -> returns UnboundTransaction (proven)
   OR DApp Connector wallet proves locally (WASM)
4. walletProvider.balanceTx(provenTx) -> FinalizedTransaction
5. midnightProvider.submitTx(finalizedTx) -> TransactionId
```

### Proof Providers

| Provider | Environment | Source |
|----------|-------------|--------|
| `HttpClientProofProvider` | Browser + Node | HTTP proof server (`/check`, `/prove`) |
| `DappConnectorProofProvider` | Browser | **NEW** Wallet-delegated proving via DApp Connector API |
| `createProofProvider()` | Any | **NEW** Factory from ProvingProvider with optional CostModel |

### ZK Config Providers

| Provider | Environment | Source |
|----------|-------------|--------|
| `FetchZkConfigProvider` | Browser + Node | HTTP endpoint (`/keys/*.prover`, `/keys/*.verifier`, `/zkir/*.bzkir`) |
| `NodeZkConfigProvider` | Node.js only | Local filesystem |

---

## 8. Blockchain Query & Streaming Capabilities

### Query Methods (immediate)

| Method | Returns |
|--------|---------|
| `queryContractState(address)` | Contract ledger state |
| `queryZSwapAndContractState(address)` | Token balances + contract state |
| `queryDeployContractState(address)` | Initial deployment state |
| `queryUnshieldedBalances(address)` | Public token balances |

### Watch Methods (wait indefinitely)

| Method | Waits For |
|--------|-----------|
| `watchForContractState(address)` | Contract to appear on-chain |
| `watchForUnshieldedBalances(address)` | Unshielded balance updates |
| `watchForDeployTxData(address)` | Deployment transaction finalization |
| `watchForTxData(txId)` | Any transaction finalization |

### Observable Streams (RxJS)

| Observable | Streams |
|------------|---------|
| `contractStateObservable(address, config)` | Contract state changes |
| `unshieldedBalancesObservable(address, config)` | Balance updates |

**Important:** Both observable methods require a `config` parameter (e.g., `{ type: 'latest' }`). Omitting it causes a runtime error. The `PublicDataProvider` interface requires all query, watch, and observable methods — custom wrappers must delegate all of them.

### GraphQL Subscriptions (WebSocket)

| Subscription | Streams |
|-------------|---------|
| `blocks(offset?)` | New blocks |
| `contractActions(address, offset?)` | Contract state changes |
| `shieldedTransactions(sessionId)` | Wallet-relevant transactions |
| `unshieldedTransactions(address)` | Unshielded transaction events |
| `zswapLedgerEvents(id?)` | Zswap state events |
| `dustLedgerEvents(id?)` | DUST token events |

---

## 9. Private State & Security

### Encryption

| Property | Value |
|----------|-------|
| Algorithm | AES-256-GCM |
| Password Verifier | **PBKDF2 (as of v4.1.0)** — replaces SHA-256 (PR #883); breaking for stores created on v4.0.x |
| Storage Backend | LevelDB |
| Default Password | Wallet's encryption public key |
| Min Password Length | 16 characters |
| Custom Password | Supported via `PrivateStoragePasswordProvider` |
| Browser compat | Constant-time XOR fallback for `crypto.timingSafeEqual` (added v4.0.4) |
| `decryptValue` | Fails closed on unrecognized data as of v4.1.0 (PR #885) — previously could silently return undefined |

### Private State Provider API

```typescript
// Basic CRUD
setContractAddress(address)        // Scope to contract (called by SDK during deploy/join)
set(privateStateId, state)         // Store private state
get(privateStateId)                // Retrieve private state
remove(privateStateId)             // Delete private state
setSigningKey(address, key)        // Store maintenance key
getSigningKey(address)             // Retrieve maintenance key
clear()                            // Wipe all state

// NEW in v4.0.2 — required additional methods
exportPrivateStates(options?)      // Export private states for backup/migration
importPrivateStates(data, options?) // Import previously exported states
exportSigningKeys(options?)        // Export signing keys for backup
importSigningKeys(data, options?)  // Import previously exported signing keys
```

**Note:** In-memory providers must implement all methods. The export/import methods can be stubs that throw for development, but `setContractAddress` must be functional — the SDK calls it during contract deployment and joining.

---

## 10. Network Connectivity

| Service | Protocol | Purpose |
|---------|----------|---------|
| **Indexer (queries)** | HTTP/HTTPS + GraphQL | Query chain state |
| **Indexer (subscriptions)** | WebSocket + GraphQL-WS | Stream chain events |
| **Proof Server** | HTTP/HTTPS (`/check`, `/prove`) | Generate ZK proofs |
| **DApp Connector** | In-process | **NEW** Wallet-delegated proof generation |
| **ZK Artifact Repo** | HTTP/HTTPS or filesystem | Prover/verifier keys |
| **Midnight Node** | Via Wallet SDK Facade | Submit transactions |

---

## 11. Available Scripts

| Command | Purpose |
|---------|---------|
| `yarn build` | Build all packages (Turbo) |
| `yarn build:core` | Build core packages only |
| `yarn build:testkit` | Build testkit only |
| `yarn test` | Run all tests |
| `yarn test:unit` | Run unit tests (exclude testkit) |
| `yarn it` | Run integration tests |
| `yarn e2e` | Run end-to-end tests (Docker) |
| `yarn lint` / `yarn lint:fix` | ESLint |
| `yarn check` | Type check + lint |
| `yarn clean` | Clean build artifacts |
| `yarn deploy` | Publish packages to npm |

---

## 12. Testing Infrastructure

### Test Coverage

- **26+ unit test files** across all packages
- **14+ integration/E2E test files** covering complete flows
- Test environments: Local (Docker), TestNet v2, QANet

### Test Environments Supported

| Environment | Type | Configuration |
|-------------|------|---------------|
| `local-test-environment` | Docker-based | Full local blockchain |
| `testnet2-test-environment` | Remote | Midnight TestNet v2 |
| `qanet-test-environment` | Remote | QA network |
| `env-var-remote-test-environment` | Remote | Custom via env vars |

### E2E Flows Tested

1. Full contract lifecycle (deploy -> execute -> verify state)
2. Scoped/batched transactions with identity validation
3. Block time tracking contracts
4. Stateless contracts
5. SNARK/proof system upgrades
6. Indexer observable subscriptions
7. Unshielded token flows (mint + send variants + balance comparisons)
8. Direct proof server integration
9. Custom color token operations
10. **NEW** Shielded advanced operations (mint+burn, mint+send immediate)
11. **NEW** Per-recipient encryption key resolution

---

## 13. Error Handling

| Error Type | Trigger |
|------------|---------|
| `TxFailedError` | Base transaction failure |
| `CallTxFailedError` | Circuit call fails |
| `DeployTxFailedError` | Deployment fails |
| `InsertVerifierKeyTxFailedError` | Verifier key insertion fails |
| `RemoveVerifierKeyTxFailedError` | Verifier key removal fails |
| `ReplaceMaintenanceAuthorityTxFailedError` | Authority change fails |
| `ContractTypeError` | Verifier key mismatch with on-chain state |
| `IncompleteCallTxPrivateStateConfig` | Missing private state config |
| `IncompleteFindContractPrivateStateConfig` | Private state ID/data mismatch |
| `ScopedTransactionIdentityMismatchError` | **NEW** State mismatch during batched calls |

---

## 14. DApp Connector API — Correct Method Names (v4.0.1+)

The `@midnight-ntwrk/dapp-connector-api` v4.0.1 renamed all methods to use `get` prefixes. The old names no longer exist at runtime.

### Connected API Methods

| Method | Returns |
|--------|---------|
| `connectedAPI.getDustAddress()` | Dust wallet address |
| `connectedAPI.getDustBalance()` | Dust token balance |
| `connectedAPI.getShieldedAddresses()` | `{ shieldedCoinPublicKey, ... }` |
| `connectedAPI.getShieldedBalances()` | Shielded token balances |
| `connectedAPI.getUnshieldedAddress()` | Unshielded wallet address |
| `connectedAPI.getUnshieldedBalances()` | Unshielded token balances |
| `connectedAPI.getConnectionStatus()` | Connection status |
| `connectedAPI.getConfiguration()` | `{ indexerUri, indexerWsUri, proverServerUri, substrateNodeUri }` |
| `connectedAPI.getProvingProvider()` | Wallet-delegated proving (newer API, see §15 caveats) |
| `connectedAPI.balanceUnsealedTransaction(tx, {})` | Balance a transaction (second `{}` arg is required) |
| `connectedAPI.submitTransaction(tx)` | Submit a finalized transaction |

### Configuration Property Names

The `Configuration` object returned by `getConfiguration()` uses these exact names:

| Property | Purpose |
|----------|---------|
| `indexerUri` | HTTP indexer endpoint |
| `indexerWsUri` | WebSocket indexer endpoint |
| `proverServerUri` | Proof server endpoint (usually local) |
| `substrateNodeUri` | Substrate node RPC endpoint |

### Wallet Discovery (CAIP-372)

Lace injects under `window.midnight` using **UUID keys** per CAIP-372 — not the string `"lace"`. Discover wallets by scanning `name` or `rdns` properties:

```typescript
function findWallet(nameOrRdns: string): DAppConnectorWalletAPI | undefined {
  const lower = nameOrRdns.toLowerCase();
  return Object.values(window.midnight ?? {}).find(
    (w) => w.name?.toLowerCase().includes(lower) || w.rdns?.toLowerCase().includes(lower),
  );
}
```

---

## 15. New in v4.x: DApp Connector Proof Provider

The new `@midnight-ntwrk/midnight-js-dapp-connector-proof-provider` enables proof generation without a standalone proof server by delegating to the wallet via the DApp Connector API.

**Caveat:** `getProvingProvider()` has known issues in some versions — the proxy object may be missing the `check` method, causing WASM unreachable traps. For reliable proving, use `HttpClientProofProvider` with a local proof server (see §14 Configuration for `proverServerUri`). Direct HTTP calls to remote proof servers (e.g., `https://proof-server.preprod.midnight.network`) from localhost are blocked by CORS.

### Two Abstraction Levels

```typescript
// High-level: full ProofProvider (prove + cost model)
const proofProvider = dappConnectorProofProvider(walletApi, zkConfigProvider, costModel);

// Low-level: just the ProvingProvider
const provingProvider = dappConnectorProvingProvider(walletApi, zkConfigProvider);
```

### Key Properties

- Uses minimal interface coupling: `Pick<WalletConnectedAPI, 'getProvingProvider'>`
- Proving provider obtained once and cached (not per-call)
- Enables fully in-browser dApp operation without external proof server

---

## 15. New in v4.x: Barrel Package

The new `@midnight-ntwrk/midnight-js` barrel package provides a single import point:

```typescript
// Namespace import
import { contracts, types, utils, networkId } from '@midnight-ntwrk/midnight-js';

// Sub-path import (tree-shakeable)
import { deployContract } from '@midnight-ntwrk/midnight-js/contracts';
import { NetworkId } from '@midnight-ntwrk/midnight-js/network-id';
```

Intentionally excludes provider packages to keep imports granular for tree-shaking.

---

## 16. WalletProvider / MidnightProvider Construction Pattern

Building the wallet and midnight providers from the DApp Connector API is the most error-prone area. Key patterns:

### getCoinPublicKey

Comes from `getShieldedAddresses()`, not a direct method:

```typescript
const shieldedAddresses = await connectedAPI.getShieldedAddresses();
const coinPublicKey = shieldedAddresses.shieldedCoinPublicKey;
```

### balanceTx

Requires serialize → wallet call → deserialize. The empty `{}` second arg to `balanceUnsealedTransaction` is critical:

```typescript
const serializedTx = toHex(tx.serialize());
const balanced = await connectedAPI.balanceUnsealedTransaction(serializedTx, {});
return Transaction.deserialize(balanced.signature, balanced.proof, balanced.binding, fromHex(balanced.tx));
```

### submitTx

```typescript
const serializedTx = toHex(tx.serialize());
await connectedAPI.submitTransaction(serializedTx);
const txId = tx.identifiers()[0];
```

### Minting — Recipient Address

Contract circuits reject zero-byte addresses (`"Invalid Receiver"`). Use the wallet's real key:

```typescript
const shieldedAddresses = await connectedAPI.getShieldedAddresses();
const to = { left: { bytes: fromHex(shieldedAddresses.shieldedCoinPublicKey) } };
```

---

## 17. v4.0.4: Security Fix — Per-Recipient Encryption Keys

> **Note:** v4.0.3 was never published (release pipeline issues). v4.0.4 succeeds v4.0.2 directly.

### The Phantom Balance Bug (#745)

`zswapStateToOffer()` encrypted ALL coin outputs using the wallet's own encryption key, regardless of the actual recipient. When a contract called `shieldedBurnAddress()` to burn coins, the wallet discovered those burned coins as spendable balance, leading to "Failed to prove transaction" errors when users tried to spend phantom coins.

### New Types & Constants

```typescript
// Resolves a CoinPublicKey to its encryption key
type EncryptionPublicKeyResolver = (coinPublicKey: CoinPublicKey) => EncPublicKey | undefined;

// Well-known shielded burn address (all zeros)
const SHIELDED_BURN_COIN_PUBLIC_KEY: CoinPublicKey = '0'.repeat(64);

// Valid Jubjub curve point for burn outputs (derived via SHA-256)
const BURN_ENCRYPTION_PUBLIC_KEY: EncPublicKey =
  'f5b9fa49d3c4f06582dab6ba45c85f6b1927873105b4c8cf363b9b57ca910f65';
```

### New Functions

```typescript
// Creates a resolver that handles wallet's key, burn address, and optional additional mappings
createEncryptionPublicKeyResolver(
  walletCoinPublicKey: CoinPublicKey,
  walletEncryptionPublicKey: EncPublicKey,
  additionalCoinEncPublicKeyMappings?: ReadonlyMap<CoinPublicKey, EncPublicKey>
): EncryptionPublicKeyResolver;

// Creates a resolver from a ZswapLocalState, validating the coin public key
encryptionPublicKeyResolverForZswapState(
  zswapState: ZswapLocalState,
  walletCoinPublicKey: CoinPublicKey,
  walletEncryptionPublicKey: EncPublicKey,
  additionalCoinEncPublicKeyMappings?: ReadonlyMap<CoinPublicKey, EncPublicKey>
): EncryptionPublicKeyResolver;
```

### Resolver Behavior

1. Wallet's own key → wallet's encryption key
2. Shielded burn address (`'0'.repeat(64)`) → `BURN_ENCRYPTION_PUBLIC_KEY`
3. Additional mappings → user-provided encryption key for third-party recipients
4. Unmapped key → throws "Unable to resolve encryption public key for recipient"

### Updated API (Backward-Compatible)

`zswapStateToOffer()` second parameter widened from `EncPublicKey` to `EncPublicKey | EncryptionPublicKeyResolver`. Passing a plain `EncPublicKey` preserves v4.0.2 behavior.

New optional `additionalCoinEncPublicKeyMappings` field added to:
- `CallOptionsBase` — for circuit call transactions
- `DeployTxOptionsBase` / `DeployContractOptionsBase` — for deploy transactions
- `ScopedTransactionOptions` — for batched scoped transactions
- `TransactionContext.getAdditionalMappings()` — retrieves scoped mappings

---

## 18. v4.0.4: Browser Compatibility & Compact Fetch

### Browser `timingSafeEqual` Fallback

`crypto.timingSafeEqual` is unavailable in browser contexts. The `level-private-state-provider` now includes a constant-time XOR comparison fallback, eliminating the need for browser polyfills.

### GitHub Token for Compact Fetch

The `fetchCompact` utility now reads the `GITHUB_TOKEN` environment variable:
- Increases GitHub API rate limit from 60 → 5,000 requests/hour
- Enables access to private Compact releases
- No code changes required — environment variable is picked up automatically

```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
# Compact fetch automatically uses the token
```

---

## 19. Key File Locations

### Core Contract System

| File | Purpose |
|------|---------|
| `packages/contracts/src/deploy-contract.ts` | High-level contract deployment |
| `packages/contracts/src/find-deployed-contract.ts` | Contract discovery |
| `packages/contracts/src/submit-call-tx.ts` | Call transaction submission |
| `packages/contracts/src/submit-deploy-tx.ts` | Deploy transaction submission |
| `packages/contracts/src/submit-insert-vk-tx.ts` | Verifier key insertion |
| `packages/contracts/src/submit-remove-vk-tx.ts` | Verifier key removal |
| `packages/contracts/src/submit-replace-authority-tx.ts` | Authority replacement |
| `packages/contracts/src/submit-tx.ts` | Core transaction submission (blocking + async) |
| `packages/contracts/src/unproven-call-tx.ts` | Unproven call construction |
| `packages/contracts/src/unproven-deploy-tx.ts` | Unproven deploy construction |
| `packages/contracts/src/get-states.ts` | State retrieval |
| `packages/contracts/src/get-unshielded-balances.ts` | Balance queries |
| `packages/contracts/src/transaction.ts` | Scoped transaction context |
| `packages/contracts/src/internal/transaction.ts` | Scoped tx internals + identity validation |
| `packages/contracts/src/tx-interfaces.ts` | Circuit/maintenance interfaces |
| `packages/contracts/src/utils/zswap-utils.ts` | Token/coin operations (segment-aware as of v4.1.0) |
| `packages/contracts/src/utils/ledger-utils.ts` | Ledger utilities |
| `packages/protocol/src/index.ts` | **NEW (v4.1.0)** Protocol barrel main entry |
| `packages/protocol/src/ledger.ts` | **NEW (v4.1.0)** Protocol → ledger type re-exports |
| `packages/protocol/src/compact-runtime.ts` | **NEW (v4.1.0)** Protocol → compact-runtime type re-exports |

### Type Definitions

| File | Purpose |
|------|---------|
| `packages/types/src/midnight-types.ts` | Core blockchain types |
| `packages/types/src/providers.ts` | Provider interface bundle |
| `packages/types/src/public-data-provider.ts` | Public data queries/streams |
| `packages/types/src/private-state-provider.ts` | Private state storage |
| `packages/types/src/wallet-provider.ts` | Wallet operations |
| `packages/types/src/proof-provider.ts` | Proof generation + `createProofProvider()` factory |
| `packages/types/src/zk-config-provider.ts` | ZK artifact management |
| `packages/types/src/midnight-provider.ts` | Node submission |
| `packages/types/src/contract.ts` | Contract runtime types |
| `packages/types/src/errors.ts` | Error types |

### Provider Implementations

| File | Purpose |
|------|---------|
| `packages/indexer-public-data-provider/src/indexer-public-data-provider.ts` | GraphQL indexer |
| `packages/indexer-public-data-provider/schema.graphql` | GraphQL schema |
| `packages/http-client-proof-provider/src/http-client-proof-provider.ts` | Proof server client |
| `packages/dapp-connector-proof-provider/src/dapp-connector-proof-provider.ts` | **NEW** DApp Connector prover |
| `packages/level-private-state-provider/src/level-private-state-provider.ts` | Encrypted state storage |
| `packages/fetch-zk-config-provider/src/fetch-zk-config-provider.ts` | HTTP ZK artifacts |
| `packages/node-zk-config-provider/src/node-zk-config-provider.ts` | Filesystem ZK artifacts |

### Testing

| File | Purpose |
|------|---------|
| `testkit-js/testkit-js/src/index.ts` | Testkit main exports |
| `testkit-js/testkit-js/src/contract/providers.ts` | Provider initialization helpers |
| `testkit-js/testkit-js/src/assertions.ts` | Test assertion utilities |
| `testkit-js/testkit-js-e2e/test/contracts.it.test.ts` | Core contract lifecycle E2E |
| `testkit-js/testkit-js-e2e/test/contracts.scopedtx.it.test.ts` | Scoped transaction E2E |
| `testkit-js/testkit-js-e2e/test/unshielded.it.test.ts` | Unshielded token E2E |
| `testkit-js/testkit-js-e2e/test/shielded.advanced.it.test.ts` | **NEW** Shielded mint+burn, mint+send E2E |
| `testkit-js/testkit-js-e2e/test/unshielded.balance.it.test.ts` | **NEW** Unshielded balance comparison E2E |
| `packages/contracts/src/test/enc-pub-key-resolver.test.ts` | **NEW** Encryption key resolver unit tests |
| `testkit-js/testkit-js-e2e/src/contract/witnesses.ts` | Example witness functions |

---

## 20. Summary -- What You Can Do With This Repo

1. **Deploy smart contracts** to the Midnight blockchain with privacy-preserving ZK proofs
2. **Call contract circuits** with typed arguments and get typed results back
3. **Manage shielded (private) and unshielded (public) tokens** via the Zswap protocol
4. **Query blockchain state** (contract state, token balances) via GraphQL
5. **Stream real-time updates** via WebSocket subscriptions (blocks, contract events, balances)
6. **Store encrypted private state** locally with AES-256-GCM (PBKDF2 password verifier as of v4.1.0)
7. **Generate and verify zero-knowledge proofs** via HTTP proof server or DApp Connector wallet
8. **Maintain deployed contracts** (insert/remove verifier keys, replace authority)
9. **Batch multiple operations** in scoped transactions with identity validation
10. **Find and reconnect** to previously deployed contracts
11. **Compile Compact contracts** via the CLI tool
12. **Run comprehensive tests** (unit, integration, E2E) with Docker-based local environments
13. **Build cross-platform dApps** -- the SDK works in both browser and Node.js environments (with `timingSafeEqual` fallback and noble crypto backend fallback)
14. **Import from a single barrel package** for simplified project setup
15. **Handle per-recipient encryption** for shielded outputs (burn addresses, third-party recipients)
16. **Consume protocol / ledger / compact-runtime types** via the new `@midnight-ntwrk/midnight-js-protocol` barrel (v4.1.0)

---

## 21. v4.0.4 → v4.1.0 Changes

### New Package
- **`@midnight-ntwrk/midnight-js-protocol`** — Protocol type re-exports for midnight-js framework (Protocol ACL work, PR #832). Subpath exports for `/ledger` and `/compact-runtime`.

### Features
- **Crypto backend abstraction with noble fallback** (PR #827) — allows non-Web-Crypto environments
- **Web Crypto migration** (PR #798) — primary crypto routes through Web Crypto
- **testkit-js**: `DAppConnectorWalletAdapter` and `DAppConnectorInitialAPI` added (PR #855) for adapter-based DApp Connector tests
- **Segment-aware ZSwap helpers** in `contracts/src/utils/zswap-utils.ts` (PR #876) — `segmentForCommitment`, `segmentForNullifier`, `segmentForMatch` derive the correct segment from the partitioned transcript

### Security Fixes
- **Path-traversal blocking** in `FetchZkConfigProvider`, `NodeZkConfigProvider`, and `VersionManager` (PR #875)
- **PBKDF2 password verifier** replacing SHA-256 in `level-private-state-provider` (PR #883) — **breaking** for stores created on prior versions
- **HTML response rejection** in `FetchZkConfigProvider` (PR #785) — prevents misinterpreting error pages as ZK artifacts
- **`decryptValue` fails closed** on unrecognized data (PR #885)

### API / Logic Fixes
- `assertDefined` / `assertUndefined` now correctly handle falsy values (`0`, `''`, `false`) — uses strict `=== undefined` (PR #900)
- Removed `fs` / `path` imports from `contracts/src/submit-tx.ts` (PR #869) — improves browser bundling

### Dependency Bumps
- `@midnight-ntwrk/compact-runtime`: 0.15.0 → **0.16.0**
- `@midnight-ntwrk/compact-js`: 2.5.0 → **2.5.1**
- `compactc`: → **0.31.0**
- `@apollo/client`: 3.14.0 → **4.1.6**
- `yarn`: 4.12.0 → **4.14.1**
- `@midnight-ntwrk/wallet-sdk`: → **1.0.0** (new barrel; replaces direct `wallet-sdk-facade` dependency)
- `@midnight-ntwrk/ledger-v8`: still **8.0.3** (not yet bumped to 8.1.0 — note skew with wallet 4.0.0)

### Unpublished Versions
- `v4.0.3` was never published (release pipeline). v4.0.4 succeeded v4.0.2 directly; v4.1.0 follows v4.0.4.
