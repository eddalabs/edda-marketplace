# Midnight Full-Stack Starter Template — Structure Reference

> Standard project structure for building full-stack Web2+Web3 DApps on Midnight Network.
> Repository: https://github.com/eddalabs/midnight-starter-template-full-stack
> License: Apache 2.0

---

## 1. What This Template Defines

This is the canonical full-stack starter template for Midnight DApps that need Web2 infrastructure alongside Web3 blockchain operations. It extends the basic starter template with:

- **Convex** real-time backend (database, server functions, reactive queries)
- **Inngest** durable workflows for reliable blockchain transaction orchestration
- **Fastify** bot server for headless blockchain operations (multiple concurrent bots)
- **Clerk** authentication for user identity
- **React + Vite** frontend with TanStack Router

The template ships with a working counter DApp where authenticated users can trigger blockchain increments via bot workers, with real-time UI updates.

**Live Demo:** https://counter.nebula.builders

---

## 2. Architecture Overview

```
User clicks bot button in React UI
  → Convex action: createIntent (status: pending) + send Inngest event
  → Inngest Cloud routes event to bot server
  → Bot server executes blockchain tx (join contract, increment, submit)
  → Bot server POSTs status updates back to Convex (processing → submitted/failed)
  → Convex reactive query updates UI in real-time

bot_reader (scheduled every 1 min)
  → Reads on-chain counter value via Midnight SDK
  → POSTs to Convex /api/syncBlockchainState
  → UI displays current round via reactive query
```

### Key Design Decisions

- **Bots execute blockchain ops, not the browser.** ZK proof generation requires a proof server and is CPU-intensive. Bots run server-side with direct proof server access.
- **Inngest provides durability.** If a bot crashes mid-transaction, Inngest retries with built-in backoff. Concurrency keys ensure one-at-a-time execution per bot.
- **Convex provides real-time UI.** Reactive queries mean the frontend automatically updates when transaction status changes — no polling needed.
- **HD wallet derivation for bot isolation.** All bots derive from a single master mnemonic via BIP-44 paths (`m/44'/2400'/{accountIndex}'`). Each bot gets a unique `derivationIndex` for wallet isolation.

---

## 3. Monorepo Structure

### Package Manager & Build System

- **pnpm workspaces** for package management
- **Turbo** for build orchestration
- **ES Modules** throughout (`"type": "module"`)

### Three Workspaces

```
midnight-starter-template-full-stack/
├── apps/
│   └── web/                        # React frontend (Vite + TanStack Router + Clerk)
├── packages/
│   ├── backend/                    # Convex backend (schema, functions, auth)
│   │   └── convex/                 # Convex functions directory
│   └── bot-server/                 # Fastify bot server (Inngest worker, proof servers)
├── turbo.json                      # Build pipeline
├── pnpm-workspace.yaml             # Workspace definitions
├── package.json                    # Root config + shared dev scripts
├── vercel.json                     # Deployment config
├── tsconfig.base.json              # Shared TypeScript config
└── .env.template                   # Root environment template
```

---

## 4. Frontend (apps/web)

### Tech Stack

- **Vite** + **React 19** + **TypeScript**
- **TanStack Router** for file-based routing
- **Clerk** for authentication (`@clerk/clerk-react`)
- **Convex React** for real-time data (`convex/react`)
- **Tailwind CSS** + **Radix UI** for styling
- **Midnight SDK** for browser wallet connection

### Directory Structure

```
apps/web/
├── src/
│   ├── main.tsx                    # Entry point (lazy load App)
│   ├── App.tsx                     # Router + Clerk + Convex providers
│   ├── globals.ts                  # Node polyfills (Buffer, process)
│   ├── components/
│   │   ├── ui/                     # Reusable UI (button, card, progress, dropdown)
│   │   ├── transaction-progress-modal.tsx  # ZK tx progress overlay
│   │   ├── loading.tsx
│   │   ├── mode-toggle.tsx
│   │   └── theme-provider.tsx
│   ├── layouts/
│   │   └── layout.tsx              # Main layout (header, nav, footer)
│   ├── modules/
│   │   └── midnight/
│   │       ├── counter-contract/   # Compiled contract + witnesses
│   │       │   ├── index.ts
│   │       │   ├── witnesses.ts
│   │       │   └── managed/counter/  # Generated contract bindings
│   │       ├── counter-sdk/        # Contract interaction module
│   │       │   ├── api/
│   │       │   │   ├── common-types.ts
│   │       │   │   └── contractController.ts
│   │       │   ├── contexts/
│   │       │   │   ├── counter-deployment-class.ts
│   │       │   │   ├── counter-deployment.tsx
│   │       │   │   ├── counter-localStorage-class.ts
│   │       │   │   ├── counter-localStorage.tsx
│   │       │   │   ├── counter-providers.tsx
│   │       │   │   └── index.tsx
│   │       │   └── hooks/
│   │       │       ├── use-contract-subscription.ts
│   │       │       ├── use-deployment.ts
│   │       │       ├── use-localStorage.ts
│   │       │       ├── use-providers.ts
│   │       │       └── use-transaction-progress.ts
│   │       └── wallet-widget/      # Wallet connection module
│   │           ├── api/
│   │           │   ├── common-types.ts
│   │           │   └── walletController.ts
│   │           ├── contexts/wallet.tsx
│   │           ├── hooks/
│   │           │   ├── useWallet.ts
│   │           │   └── useWalletList.ts
│   │           ├── ui/             # Wallet UI components
│   │           └── utils/
│   │               ├── customImplementations/
│   │               │   └── in-memory-private-state-provider.ts
│   │               ├── proofServer/utils.ts
│   │               └── providersWrappers/
│   │                   ├── privateStateProvider.ts
│   │                   ├── proofClient.ts
│   │                   ├── publicDataProvider.ts
│   │                   ├── retryWithBackoff.ts
│   │                   └── zkConfigProvider.ts
│   ├── pages/
│   │   ├── home/index.tsx
│   │   ├── counter/index.tsx       # Direct wallet-based counter
│   │   ├── auth-counter/index.tsx  # Clerk-authenticated bot-based counter
│   │   └── wallet-ui/index.tsx
│   └── routes/
│       ├── __root.tsx
│       ├── index.tsx
│       ├── counter.tsx
│       ├── auth-counter.tsx
│       └── wallet-ui.tsx
├── public/
│   └── midnight/counter/           # ZK artifacts served statically
│       ├── keys/                   # Prover/verifier keys
│       └── zkir/                   # ZK intermediate representation
├── .env_template
├── vite.config.ts
├── playwright.config.ts
└── package.json
```

### Key Patterns

**Two counter pages demonstrate two paradigms:**

1. **`/counter`** — Direct wallet interaction. Browser connects to Lace wallet, constructs transaction locally, sends to proof server, submits to chain. Classic Web3 DApp pattern.

2. **`/auth-counter`** — Bot-delegated interaction. User authenticates with Clerk, clicks a bot button, Convex creates an intent, Inngest routes to bot server, bot executes blockchain tx, Convex updates UI reactively. Web2+Web3 hybrid pattern.

**Provider wrappers (`utils/providersWrappers/`):**
Each Midnight SDK provider is wrapped to handle browser-specific concerns:
- `privateStateProvider.ts` — In-memory implementation for browser (no LevelDB)
- `publicDataProvider.ts` — Wraps indexer provider with error handling
- `proofClient.ts` — HTTP proof provider with retry logic
- `zkConfigProvider.ts` — Fetches ZK artifacts from `/public/midnight/counter/`
- `retryWithBackoff.ts` — Shared retry utility

**Wallet discovery uses CAIP-372 UUIDs:**
The `walletController.ts` scans `window.midnight` by `name` or `rdns` properties — never hardcodes wallet keys. See `findWalletByNameOrRdns()` pattern.

**DApp Connector API uses correct v4.0.1+ method names:**
All calls use `getConfiguration()`, `getDustAddress()`, `getShieldedAddresses()`, etc. — the `get`-prefixed versions.

---

## 5. Convex Backend (packages/backend)

### What Convex Does Here

Convex serves as the **real-time coordination layer** between the frontend and bot server:
- Stores transaction intents (user requests) with lifecycle tracking
- Stores latest blockchain state (synced by reader bot)
- Provides reactive queries so the UI auto-updates
- Sends events to Inngest Cloud to trigger bot workflows

### Directory Structure

```
packages/backend/
├── convex/
│   ├── schema.ts                   # Database schema (2 tables)
│   ├── transactionIntents.ts       # Intent CRUD + HTTP endpoint for bot updates
│   ├── blockchainReader.ts         # Blockchain state sync + HTTP endpoint
│   ├── inngest.ts                  # Inngest event sending (Node.js action)
│   ├── http.ts                     # HTTP router (bot server endpoints)
│   ├── auth.config.js              # Clerk authentication config
│   ├── _generated/                 # Auto-generated Convex types
│   └── tsconfig.json
├── .env.template
└── package.json
```

### Database Schema

**`latestBlockchainState`** — One row per contract, upserted by reader bot:

| Field | Type | Purpose |
|-------|------|---------|
| `contractAddress` | string | Contract being monitored |
| `round` | string | Current counter value (BigInt as string) |
| `timestamp` | number | Blockchain timestamp |
| `botId` | string | Bot that performed the read |
| `syncedAt` | number | When data was synced to Convex |
| `previousRound` | string? | Previous value for delta display |

Index: `by_contract` on `contractAddress`

**`transactionIntents`** — User increment requests with lifecycle tracking:

| Field | Type | Purpose |
|-------|------|---------|
| `userId` | string | Clerk user ID |
| `type` | string | `"increment_counter"` |
| `status` | string | `"pending"` → `"processing"` → `"submitted"` / `"failed"` |
| `botId` | string? | Assigned bot |
| `contractAddress` | string? | Target contract |
| `counterBefore` | number? | Value before increment |
| `counterAfter` | number? | Value after increment |
| `errorMessage` | string? | Failure reason |
| `inngestEventId` | string? | Inngest event tracking |
| `createdAt` | number | Creation timestamp |
| `updatedAt` | number | Last update timestamp |

Indexes: `by_user`, `by_user_and_status`, `by_user_and_created`

### Key Functions

**`inngest.ts` — `submitIntent` action:**
Single server-side action that atomically creates an intent and sends the Inngest event. Runs as a Convex `"use node"` action so the browser only makes one call — no risk of the Inngest send being lost on page refresh.

**`transactionIntents.ts` — `updateIntentStatusHttp` HTTP action:**
Bot server POSTs status updates here. Verifies `BOT_API_SECRET` bearer token. Validates status transitions (`pending` → `processing` → `submitted` / `failed`).

**`blockchainReader.ts` — `syncBlockchainState` HTTP action:**
Reader bot POSTs current on-chain counter value here. Upserts the `latestBlockchainState` table. Frontend subscribes to this via reactive query.

**`transactionIntents.ts` — `getActiveIntent` / `getUserIntents` queries:**
Reactive queries that auto-update the UI when intent status changes. `getActiveIntent` returns the user's current in-flight transaction (if any).

### HTTP Routes (`http.ts`)

| Method | Path | Handler |
|--------|------|---------|
| POST | `/api/syncBlockchainState` | `blockchainReader.syncBlockchainState` |
| POST | `/api/updateIntentStatus` | `transactionIntents.updateIntentStatusHttp` |

Both endpoints require `Authorization: Bearer <BOT_API_SECRET>`.

---

## 6. Bot Server (packages/bot-server)

### What the Bot Server Does

The bot server is a **Fastify application** that:
- Manages a pool of blockchain bot wallets (derived from a master mnemonic)
- Receives Inngest events and executes blockchain transactions
- Schedules periodic blockchain state reads
- Reports results back to Convex

### Tech Stack

- **Fastify** — HTTP server framework
- **Inngest** — Durable workflow engine (receives events from Inngest Cloud)
- **Midnight SDK** — Blockchain interaction (wallet, contracts, proof server)
- **Pino** — Structured logging
- **Zod** — Configuration validation

### Directory Structure

```
packages/bot-server/
├── src/
│   ├── server.ts                   # Entry point: load config, init services, start
│   ├── app.ts                      # Fastify app builder (CORS, plugins, routes)
│   ├── integrations/
│   │   ├── inngest/
│   │   │   ├── client.ts           # Lazy-init Inngest client
│   │   │   └── functions.ts        # increment-counter durable function
│   │   └── midnight/
│   │       ├── index.ts            # Re-exports
│   │       ├── counter-cli/
│   │       │   ├── api.ts          # Wallet + contract operations (core SDK logic)
│   │       │   ├── common-types.ts # Type definitions
│   │       │   ├── config.ts       # Network configurations
│   │       │   └── index.ts
│   │       └── counter-contract/
│   │           ├── index.ts
│   │           ├── witnesses.ts
│   │           └── managed/counter/ # Contract bindings + ZK artifacts
│   ├── services/
│   │   ├── bot-pool.ts             # BotPool: wallet management, HD derivation
│   │   ├── bot-lock.ts             # Concurrency lock per bot
│   │   ├── task-executor.ts        # TaskExecutor: routes and executes bot tasks
│   │   └── task-scheduler.ts       # TaskScheduler: cron-style scheduling
│   ├── plugins/
│   │   ├── health.ts               # Health check endpoint
│   │   ├── bots.ts                 # Bot management REST API
│   │   └── inngest.ts              # Inngest webhook handler
│   └── lib/
│       ├── config.ts               # Environment config + bot config loader
│       ├── logger.ts               # Pino logger
│       ├── types.ts                # Type definitions
│       ├── schemas.ts              # Zod validation schemas
│       └── bots.config.json        # Bot definitions (id, derivation index, tasks)
├── proof-server.yml                # Docker Compose for local proof server
├── docker-compose.yml              # Full deployment Docker Compose
├── Dockerfile
├── .env.example
├── tsconfig.json
└── package.json
```

### Service Architecture

```
server.ts (entry)
  ├── loadBotsConfig()              # Read bots.config.json
  ├── BotPool                       # Initialize bot wallets
  │   └── initializeBot()           # Per bot: derive HD seed → init wallet → configure providers → wait sync
  ├── TaskExecutor                  # Execute blockchain operations
  │   ├── incrementCounter()        # Join contract, get before, increment, get after
  │   ├── checkBalance()            # Read wallet balances
  │   ├── deployContract()          # Deploy new contract
  │   └── readBlockchainState()     # Read on-chain state, optionally sync to Convex
  ├── TaskScheduler                 # Cron-style scheduling
  │   └── scheduleAll()             # Schedule reader bot tasks
  └── buildApp()                    # Fastify with plugins
      ├── healthPlugin              # GET /health
      ├── botsPlugin                # GET/POST /api/bots/*
      └── inngestPlugin             # Inngest webhook at /api/inngest
```

### Bot Pool — HD Wallet Derivation

All bots derive from a single `MASTER_MNEMONIC`:

```
Master Mnemonic
  → BIP39 seed (PBKDF2, 2048 rounds SHA-512)
  → First 32 bytes as hex seed
  → HDWallet.fromSeed(seed)
  → selectAccount(config.derivationIndex)  // 0, 1, 2, ... per bot
  → deriveKeysAt(0) for roles: Zswap, NightExternal, Dust
```

Each bot gets three wallets via `WalletFacade`:
- **ShieldedWallet** — ZK-based private token management
- **UnshieldedWallet** — Transparent UTXO management
- **DustWallet** — Fee token management

### Inngest Integration

The `increment-counter` function uses Inngest's durable workflow pattern:

```
Event: blockchain/increment.requested
  → Step 1: mark-processing (update Convex intent)
  → Step 2: execute-blockchain-tx (join + increment via Midnight SDK)
  → Step 3: mark-submitted (update Convex intent with before/after values)
  → onFailure: mark intent as failed in Convex
```

**Concurrency:** `{ limit: 1 }` ensures only one function runs at a time across all bots, so the shared proof server is never hit concurrently.

**Retries:** 2 retries with Inngest's built-in backoff.

### Task Executor — Dust Management

Before executing any blockchain transaction, the executor calls `ensureDust()`:

1. **No Night** → return error (wallet needs faucet funding)
2. **Has Night, no dust, unregistered UTXOs** → register for dust generation via on-chain tx, then wait
3. **Has Night, no dust, all registered** → poll for dust regeneration (up to 6 attempts, 10s apart)
4. **Has Night and dust** → proceed immediately

This handles the Midnight-specific requirement where Dust (fee tokens) are generated passively from held Night UTXOs over time.

### Bot Configuration (`bots.config.json`)

```json
{
  "bots": [
    {
      "id": "bot_alpha",
      "name": "Alpha",
      "derivationIndex": 0,
      "enabled": true,
      "schedule": "never",
      "tasks": [{ "type": "increment_counter", "contractAddress": "${COUNTER_CONTRACT_ADDRESS}" }]
    },
    {
      "id": "bot_reader",
      "name": "Reader",
      "derivationIndex": 3,
      "enabled": true,
      "schedule": "*/1 * * * *",
      "tasks": [{
        "type": "read_blockchain_state",
        "contractAddress": "${COUNTER_CONTRACT_ADDRESS}",
        "params": { "syncToConvex": true, "convexEndpoint": "${CONVEX_SITE_URL}/api/syncBlockchainState" }
      }]
    }
  ]
}
```

- `schedule: "never"` — Bot only runs when triggered by Inngest events
- `schedule: "*/1 * * * *"` — Cron expression for periodic execution
- `${VAR_NAME}` — Environment variable substitution at config load time

### REST API Endpoints

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/health` | None | Health check |
| GET | `/api/bots` | Bearer token | List all bots with status |
| GET | `/api/bots/:botId` | Bearer token | Get detailed bot info |
| POST | `/api/bots/:botId/execute` | Bearer token | Manually trigger bot task |
| GET/POST/PUT | `/api/inngest` | Inngest signing key | Inngest webhook |

---

## 7. Wallet SDK Integration (Server-Side)

The bot server uses the **full wallet SDK** (not DApp Connector), which differs from browser-side wallet integration:

### Three-Wallet Facade Pattern

```typescript
const wallet = await WalletFacade.init({
  configuration: { ...shieldedConfig, ...unshieldedConfig, ...dustConfig },
  shielded: () => ShieldedWallet(config).startWithSecretKeys(shieldedSecretKeys),
  unshielded: () => UnshieldedWallet(config).startWithPublicKey(publicKey),
  dust: () => DustWallet(config).startWithSecretKey(dustSecretKey, ledgerParams),
});
await wallet.start(shieldedSecretKeys, dustSecretKey);
```

### WalletProvider/MidnightProvider Construction

The server-side wallet provider differs from browser-side (DApp Connector):

```typescript
{
  getCoinPublicKey(): state.shielded.coinPublicKey.toHexString(),
  getEncryptionPublicKey(): state.shielded.encryptionPublicKey.toHexString(),
  balanceTx(tx, ttl): wallet.balanceUnboundTransaction(tx, keys, { ttl }) → sign → finalize,
  submitTx(tx): wallet.submitTransaction(tx),
}
```

**Important:** The `signTransactionIntents` helper works around a wallet SDK bug where `signRecipe` hardcodes `'pre-proof'`, which fails for proven (`UnboundTransaction`) intents that contain `'proof'` data. The fix: deserialize each intent with the correct proof marker before signing.

### Provider Configuration

```typescript
{
  privateStateProvider: levelPrivateStateProvider({...}),  // LevelDB + AES-256-GCM
  publicDataProvider: indexerPublicDataProvider(indexerUrl, wsUrl),
  zkConfigProvider: new NodeZkConfigProvider(zkConfigPath),  // Filesystem-based
  proofProvider: httpClientProofProvider(proofServerUrl, zkConfigProvider),
  walletProvider: walletAndMidnightProvider,
  midnightProvider: walletAndMidnightProvider,
}
```

Note: Server uses `NodeZkConfigProvider` (filesystem) and `levelPrivateStateProvider` (LevelDB), while browser uses `FetchZkConfigProvider` (HTTP) and in-memory private state.

---

## 8. Environment Variables

### Bot Server (`packages/bot-server/.env`)

| Variable | Required | Purpose |
|----------|----------|---------|
| `MASTER_MNEMONIC` | Yes | 24-word BIP39 mnemonic for HD wallet derivation |
| `NETWORK` | Yes | `preview`, `preprod`, `undeployed`, or `mainnet` |
| `PORT` | Yes | Bot server port (default: 3001) |
| `CONVEX_SITE_URL` | Yes | Convex deployment site URL |
| `INNGEST_EVENT_KEY` | Yes | Inngest Cloud event key |
| `INNGEST_SIGNING_KEY` | Yes | Inngest Cloud signing key |
| `BOT_API_SECRET` | Yes | Shared secret for Convex ↔ Bot Server auth |
| `COUNTER_CONTRACT_ADDRESS` | Yes | Deployed counter contract address |
| `LOG_LEVEL` | No | Pino log level (default: `info`) |
| `NODE_ENV` | No | `development` or `production` |

### Frontend (`apps/web/.env`)

| Variable | Required | Purpose |
|----------|----------|---------|
| `VITE_CLERK_PUBLISHABLE_KEY` | Yes | Clerk authentication |
| `VITE_CONVEX_URL` | Yes | Convex deployment URL |
| `VITE_CONTRACT_ADDRESS` | Yes | Contract address for direct wallet page |

### Convex Backend (`packages/backend/.env.local`)

| Variable | Required | Purpose |
|----------|----------|---------|
| `CONVEX_DEPLOYMENT` | Yes | Convex deployment name |

**Convex Dashboard Environment Variables:**
- `BOT_API_SECRET` — Must match bot server value
- `INNGEST_EVENT_KEY` — For sending events to Inngest Cloud

---

## 9. Development Setup

### Prerequisites

- Node.js v20+ and pnpm v10+
- Docker (for proof server)
- ngrok (tunnel for Inngest → bot server)
- Inngest Cloud account
- Clerk account
- Convex account
- Lace Wallet browser extension

### Quick Start

```bash
# 1. Install dependencies
pnpm install

# 2. Start proof server (Docker)
cd packages/bot-server && docker compose -f proof-server.yml up -d

# 3. Start all services
pnpm dev          # All services (web + bot + convex)
pnpm dev:tunnel   # ngrok tunnel (separate terminal)

# Or individually:
pnpm dev:web      # Frontend at http://localhost:5173
pnpm dev:bot      # Bot server at http://localhost:3001
pnpm dev:convex   # Convex dev server
```

### After Starting

1. Open Inngest Dashboard → trigger a sync so it discovers bot server functions
2. Check bot server logs for wallet addresses
3. Fund bot wallets via Midnight Faucet (preprod/preview)
4. Open `http://localhost:5173`, sign in with Clerk
5. Click a bot button to queue a blockchain increment

---

## 10. Deployment

### Vercel (Frontend)

- `vercel.json` defines build command, output directory, install command
- Set `VITE_CLERK_PUBLISHABLE_KEY`, `VITE_CONVEX_URL`, `VITE_CONTRACT_ADDRESS`
- ZK artifacts served from `public/midnight/counter/`

### Bot Server (Docker)

- `Dockerfile` and `docker-compose.yml` provided
- Requires proof server container alongside
- Set all bot server environment variables

### Convex (Managed)

- Convex is a managed service — deploy via `npx convex deploy`
- Set environment variables in Convex Dashboard

---

## 11. Known Issues & Gotchas

- **ARM64 Docker proof server** has a bug. Workaround: use `bricktowers/proof-server:6.1.0-alpha.6`
- **ngrok free tier** changes URL on restart. Update `CONVEX_SITE_URL` or use a reserved domain
- **Wallet SDK signing bug:** `signRecipe` hardcodes `'pre-proof'` proof marker, which fails for proven intents. The bot server includes a workaround (`signTransactionIntents` helper)
- **Dust generation delay:** After funding a bot wallet with Night, Dust tokens take time to generate. The bot server handles this automatically via `ensureDust()`
- **Proof server is local-only:** The proof server must run locally (`localhost:6300`). Remote proof servers are blocked by CORS. See the midnight plugin's integration-gotchas.md for details.

---

## 12. How to Extend This Template

### Adding a new contract

1. Write your `.compact` contract
2. Compile with `compact` → generates managed/ bindings
3. Copy managed/ + ZK artifacts to both bot-server and web packages
4. Create `common-types.ts` with your circuit types
5. Add SDK methods in bot-server's `api.ts`
6. Add task type to `TaskExecutor`
7. Create Inngest function for the new operation
8. Add Convex schema fields if needed
9. Create frontend module under `modules/midnight/your-feature-sdk/`

### Adding a new bot

1. Add entry to `bots.config.json` with unique `id` and `derivationIndex`
2. Fund the new bot's wallet address via faucet
3. The BotPool will automatically initialize it on startup

### Adding a new Inngest workflow

1. Create function in `integrations/inngest/functions.ts`
2. Register it in `plugins/inngest.ts`
3. Send events from Convex `inngest.ts` action
4. Sync Inngest Dashboard to discover the new function

For current setup instructions and dependency versions, always refer to the repository: https://github.com/eddalabs/midnight-starter-template-full-stack
