# Midnight DApp Integration — Gotchas & Pitfalls

> Hard-won lessons from real-world Midnight DApp development. These issues are **not obvious** from the docs and will waste hours if you hit them unprepared.
> Applies to: midnight-js v4.0.x, @midnight-ntwrk/dapp-connector-api v4.0.1+, Lace wallet

---

## 1. Buffer Polyfill Required for Vite/Browser Builds

Midnight SDK packages depend on Node.js `buffer`. In Vite (browser), you'll get:

```
Module "buffer" has been externalized for browser compatibility.
```

**Fix — three changes required:**

1. Add `buffer` as a dependency:
   ```bash
   pnpm add buffer
   ```

2. Add to `vite.config.ts`:
   ```typescript
   export default defineConfig({
     resolve: {
       alias: {
         buffer: 'buffer/',
       },
     },
     optimizeDeps: {
       include: ['buffer'],
     },
     // ... rest of config
   });
   ```

3. In your `globals.ts` (or entry point), ensure the polyfill loads:
   ```typescript
   import { Buffer } from 'buffer';
   globalThis.Buffer = Buffer;
   ```

---

## 2. DApp Connector API Method Names (v4.0.1+)

The `@midnight-ntwrk/dapp-connector-api` v4.0.1 renamed all methods to use `get` prefixes. Using the old names compiles but fails at runtime.

| Wrong (old API) | Correct (v4.0.1+) |
|---|---|
| `connectedAPI.dustAddress()` | `connectedAPI.getDustAddress()` |
| `connectedAPI.dustBalance()` | `connectedAPI.getDustBalance()` |
| `connectedAPI.shieldedAddress()` | `connectedAPI.getShieldedAddresses()` |
| `connectedAPI.shieldedBalances()` | `connectedAPI.getShieldedBalances()` |
| `connectedAPI.unshieldedAddress()` | `connectedAPI.getUnshieldedAddress()` |
| `connectedAPI.unshieldedBalances()` | `connectedAPI.getUnshieldedBalances()` |
| `connectedAPI.connectionStatus()` | `connectedAPI.getConnectionStatus()` |
| `initialAPI.serviceUriConfig()` | `connectedAPI.getConfiguration()` |

**Note:** `serviceUriConfig()` moved from the initial API to the connected API and was renamed to `getConfiguration()`.

---

## 3. Configuration Property Names

The `Configuration` type returned by `connectedAPI.getConfiguration()` uses specific URI property names that differ from what you might guess:

| Wrong (intuitive guess) | Correct (actual property) |
|---|---|
| `config.indexer` | `config.indexerUri` |
| `config.indexerWS` | `config.indexerWsUri` |
| `config.proofServer` | `config.proverServerUri` |
| `config.node` | `config.substrateNodeUri` |

When building your providers context from wallet configuration, use the correct property names:

```typescript
const config = await connectedAPI.getConfiguration();
// config.indexerUri        — HTTP indexer endpoint
// config.indexerWsUri      — WebSocket indexer endpoint
// config.proverServerUri   — Proof server endpoint
// config.substrateNodeUri  — Substrate node RPC endpoint
```

---

## 4. PrivateStateProvider Expanded Interface (v4.0.2+)

The `PrivateStateProvider` interface in v4.0.2+ requires **5 additional methods** beyond basic CRUD (`get`, `set`, `remove`, `clear`, `setSigningKey`, `getSigningKey`). If you're implementing an in-memory provider, you must implement all of them — even as stubs:

```typescript
const privateStateProvider: PrivateStateProvider<PrivateStateId, PrivateState> = {
  // Basic CRUD (existing)
  get: async (id) => stateMap.get(id) ?? null,
  set: async (id, state) => { stateMap.set(id, state); },
  remove: async (id) => { stateMap.delete(id); },
  clear: async () => { stateMap.clear(); },
  setSigningKey: async (address, key) => { signingKeys.set(address, key); },
  getSigningKey: async (address) => signingKeys.get(address) ?? null,

  // NEW in v4.0.2 — required methods
  setContractAddress: async (address) => {
    currentContractAddress = address;
  },
  exportPrivateStates: async (options?) => {
    throw new Error('exportPrivateStates not implemented');
  },
  importPrivateStates: async (exportData, options?) => {
    throw new Error('importPrivateStates not implemented');
  },
  exportSigningKeys: async (options?) => {
    throw new Error('exportSigningKeys not implemented');
  },
  importSigningKeys: async (exportData, options?) => {
    throw new Error('importSigningKeys not implemented');
  },
};
```

The export/import methods are used for state backup and migration. For development, stubs that throw are acceptable, but `setContractAddress` must be functional — the SDK calls it during contract deployment and joining.

---

## 5. PublicDataProvider Expanded Interface (v4.0.2+)

When wrapping the indexer public data provider, the v4.0.2 `PublicDataProvider` interface requires all of these methods:

| Method | Purpose |
|--------|---------|
| `queryContractState(address)` | Get current contract ledger state |
| `queryZSwapAndContractState(address)` | Get token balances + contract state combined |
| `queryDeployContractState(address)` | Get the initial deployment state |
| `queryUnshieldedBalances(address)` | Get public token balances |
| `watchForContractState(address)` | Wait for contract to appear on-chain |
| `watchForUnshieldedBalances(address)` | Wait for unshielded balance updates |
| `contractStateObservable(address, config)` | Stream contract state changes |
| `unshieldedBalancesObservable(address, config)` | Stream balance updates |

If you're creating a custom wrapper, make sure to delegate all methods — missing any one will cause runtime errors when the SDK tries to call it.

---

## 6. contractStateObservable Requires a Config Parameter

The v4.0.2+ signature for `contractStateObservable` takes a **required** second parameter:

```typescript
// Wrong — missing config
const observable = publicDataProvider.contractStateObservable(contractAddress);

// Correct
const observable = publicDataProvider.contractStateObservable(
  contractAddress,
  { type: 'latest' }  // ContractStateObservableConfig
);
```

The config parameter is a `ContractStateObservableConfig` object. The common value is `{ type: 'latest' }` which streams the latest state on each block.

The same applies to `unshieldedBalancesObservable(address, config)`.

---

## 7. Wallet Discovery Uses UUIDs, Not "lace"

Lace wallet injects under `window.midnight` using **UUID keys** per the CAIP-372 standard — **not** the string `"lace"`.

```typescript
// Wrong — hardcoded wallet key
const walletAPI = window.midnight['lace'];

// Correct — scan by name or rdns property
function findWalletByNameOrRdns(
  wallets: Record<string, DAppConnectorWalletAPI>,
  nameOrRdns: string,
): DAppConnectorWalletAPI | undefined {
  const lower = nameOrRdns.toLowerCase();
  return Object.values(wallets).find(
    (w) =>
      w.name?.toLowerCase().includes(lower) ||
      w.rdns?.toLowerCase().includes(lower),
  );
}

// Usage
const wallets = window.midnight;
const lace = findWalletByNameOrRdns(wallets, 'lace');
// or by rdns:
const lace = findWalletByNameOrRdns(wallets, 'midnight.lace');
```

The UUID keys change per installation/session. Never use them as direct connection identifiers. Always discover wallets by scanning `name` or `rdns` properties.

---

## 8. WalletProvider / MidnightProvider Construction

This is the most error-prone area. Here's the correct construction pattern:

### getCoinPublicKey

The coin public key comes from `getShieldedAddresses()`, not from a direct method on `connectedAPI`:

```typescript
const shieldedAddresses = await connectedAPI.getShieldedAddresses();
const coinPublicKey = shieldedAddresses.shieldedCoinPublicKey;
```

### balanceTx

The balance flow requires serialization, wallet communication, and deserialization:

```typescript
import { toHex, fromHex } from '@midnight-ntwrk/midnight-js-utils';
import { Transaction } from '@midnight-ntwrk/ledger';

async function balanceTx(tx: Transaction): Promise<Transaction> {
  // 1. Serialize and hex-encode
  const serializedTx = toHex(tx.serialize());

  // 2. Call wallet — the empty {} second arg is CRITICAL for Lace's message passing
  const balanced = await connectedAPI.balanceUnsealedTransaction(serializedTx, {});

  // 3. Deserialize back — extract signature, proof, binding from response
  return Transaction.deserialize(
    balanced.signature,
    balanced.proof,
    balanced.binding,
    fromHex(balanced.tx),
  );
}
```

**Critical:** The empty `{}` second argument to `balanceUnsealedTransaction` is required. Omitting it causes Lace's message passing to fail silently.

### submitTx

```typescript
async function submitTx(tx: Transaction): Promise<string> {
  const serializedTx = toHex(tx.serialize());
  await connectedAPI.submitTransaction(serializedTx);
  // Get transaction ID from the transaction's identifiers
  return tx.identifiers()[0];
}
```

---

## 9. Proof Server CORS — Local Proof Server Required

Direct HTTP calls from `localhost` to `https://proof-server.preprod.midnight.network` are **blocked by CORS** (403 Forbidden).

**What you need to know:**

- The `proverServerUri` from Lace's configuration typically points to a **local** proof server
- You must run a local proof server (e.g., via Docker: `pnpm ps-all` or `docker compose -f proof-server.yml up`)
- The proof server runs on `http://localhost:6300` by default
- `getProvingProvider()` is the newer API for wallet-delegated proving, but it has known issues (missing `check` method on the proxy object, causing WASM unreachable traps in some versions)

**Recommended approach for development:**

1. Run a local proof server via Docker
2. Use `HttpClientProofProvider` pointed at `http://localhost:6300`
3. Only use `DappConnectorProofProvider` (wallet-delegated) when the wallet explicitly supports it

---

## 10. copy-contract-keys Must Handle Missing keys/ Directory

The `keys/` directory inside `src/managed/<contract>/keys/` only exists after running a **full ZK compilation** (`compact-full`). During iterative development with `compact` (fast mode), keys are not generated.

If you have a `copy-contract-keys` script, use conditional checks:

```bash
#!/bin/bash
# copy-contract-keys.sh — safe version
SOURCE_DIR="./src/managed/yourapp/keys"
DEST_DIR="./dist/midnight/keys"

if [ -d "$SOURCE_DIR" ]; then
  mkdir -p "$DEST_DIR"
  cp -r "$SOURCE_DIR"/* "$DEST_DIR"/
  echo "Contract keys copied successfully"
else
  echo "Warning: keys/ directory not found (run compact-full to generate)"
fi
```

Do **not** let the script fail and break your build when keys don't exist yet.

---

## 11. updateFromFlowMessage Must Be in useEffect

Calling `txProgress.updateFromFlowMessage(flowMessage)` directly in a React component body (during render) causes **infinite re-renders**.

```typescript
// WRONG — causes infinite re-render loop
function TransactionStatus({ flowMessage }) {
  txProgress.updateFromFlowMessage(flowMessage);
  return <div>{txProgress.status}</div>;
}

// CORRECT — wrap in useEffect
function TransactionStatus({ flowMessage }) {
  useEffect(() => {
    txProgress.updateFromFlowMessage(flowMessage);
  }, [flowMessage]);

  return <div>{txProgress.status}</div>;
}
```

Always gate side effects behind `useEffect` with the appropriate dependency array.

---

## 12. useContractSubscription Dependency Loops

If your `onJoin` callback depends on a `deploy` object that is recreated on every `providersState` change, you'll get infinite re-join/re-render loops.

**The problem:**

```typescript
// WRONG — deploy changes on every providersState update → re-triggers effect → re-joins
const deploy = useMemo(() => createDeployManager(providersState), [providersState]);
useEffect(() => {
  onJoin(deploy);
}, [deploy]); // deploy is recreated every time providersState changes
```

**The fix — use refs:**

```typescript
// CORRECT — use useRef to break the dependency cycle
const deployRef = useRef(createDeployManager(providersState));
const joinedWithRef = useRef<ConnectedAPI | null>(null);

useEffect(() => {
  deployRef.current = createDeployManager(providersState);
}, [providersState]);

useEffect(() => {
  // Guard: don't re-join if already joined with this connection
  if (joinedWithRef.current === connectedAPI) return;
  joinedWithRef.current = connectedAPI;
  onJoin(deployRef.current);
}, [connectedAPI]);
```

Key principles:
- Use `useRef` for objects that shouldn't trigger re-renders when they change
- Guard with identity checks (`if (joinedWithRef.current === connectedAPI) return`) to prevent redundant operations
- Separate the "update reference" effect from the "perform action" effect

---

## 13. Minting — The `to` Address Must Be a Real Key

The contract rejects zero-byte addresses with `"Invalid Receiver"`. When minting tokens, the `to` address must use the wallet's actual shielded coin public key:

```typescript
// WRONG — zero-byte address causes "Invalid Receiver"
const to = { left: { bytes: new Uint8Array(32) } };

// CORRECT — use the connected wallet's shielded coin public key
import { fromHex } from '@midnight-ntwrk/midnight-js-utils';

const shieldedAddresses = await connectedAPI.getShieldedAddresses();
const to = {
  left: {
    bytes: fromHex(shieldedAddresses.shieldedCoinPublicKey),
  },
};
```

This applies to any circuit that takes a recipient address — always derive it from the wallet, never construct synthetic addresses.

---

## Quick Reference: Most Common Failures

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Module "buffer" has been externalized` | Missing buffer polyfill | See §1 |
| `connectedAPI.dustAddress is not a function` | Old API method names | See §2 |
| `Cannot read property 'indexer'` on config | Wrong config property names | See §3 |
| `xyz is not a function` on PrivateStateProvider | Missing new interface methods | See §4 |
| `contractStateObservable: expected 2 arguments` | Missing config param | See §6 |
| `Cannot read property of undefined` on wallet | Hardcoded "lace" key | See §7 |
| Silent failure on balanceTx | Missing `{}` second arg | See §8 |
| `403 Forbidden` from proof server | CORS blocking remote server | See §9 |
| Build fails on `cp keys/` | Keys not generated yet | See §10 |
| Infinite re-renders | Side effect in render body | See §11, §12 |
| `Invalid Receiver` from contract | Zero-byte address | See §13 |
