# Inngest + Bot Server Patterns for Midnight DApps

> How to use Inngest durable workflows and a Fastify bot server for reliable blockchain operations.
> Reference implementation: https://github.com/eddalabs/midnight-starter-template-full-stack/tree/main/packages/bot-server

---

## 1. Why Inngest for Blockchain Operations

Blockchain transactions are **unreliable and slow**:
- ZK proof generation takes 30s–2min
- Network submission can timeout
- Block confirmation takes additional time
- Proof server or indexer can be temporarily unavailable

Inngest provides:
- **Durable execution:** If a step fails, it retries from where it left off
- **Concurrency control:** Limit parallel execution per bot or globally
- **Visibility:** Dashboard shows function runs, failures, and retries
- **Event-driven:** Loosely couples the frontend from blockchain execution

---

## 2. Event Flow

```
Frontend (React + Clerk)
  → useAction(api.inngest.submitIntent)
  → Convex action: create intent + inngest.send({ name: "blockchain/increment.requested", data: {...} })
  → Inngest Cloud receives event
  → Routes to bot server webhook: POST /api/inngest
  → Bot server Inngest handler runs the increment-counter function
  → Each step updates Convex with status (processing → submitted/failed)
```

### Inngest Client Setup

```typescript
// Lazy-init because env vars aren't available at import time (ES module hoisting)
let _inngest: Inngest | null = null;

export function getInngest(): Inngest {
  if (!_inngest) {
    _inngest = new Inngest({
      id: "midnight-bot-server",
      isDev: !process.env.INNGEST_SIGNING_KEY,
    });
  }
  return _inngest;
}
```

### Durable Function Pattern

```typescript
export function createIncrementFunction() {
  return getInngest().createFunction(
    {
      id: "increment-counter",
      concurrency: [{ limit: 1 }],  // One at a time globally
      retries: 2,
      onFailure: async ({ event, error }) => {
        // Mark intent as failed in Convex on permanent failure
        await updateConvexIntent({ intentId, status: "failed", errorMessage: error.message });
      },
    },
    { event: "blockchain/increment.requested" },
    async ({ event, step }) => {
      const { intentId, botId } = event.data;

      // Step 1: Mark as processing (idempotent — safe to retry)
      await step.run("mark-processing", async () => {
        await updateConvexIntent({ intentId, status: "processing", botId });
      });

      // Step 2: Execute blockchain transaction (the heavy step)
      const txResult = await step.run("execute-blockchain-tx", async () => {
        const bot = botPool.getBot(botId);
        const result = await taskExecutor.executeTask(bot, task);
        if (!result.success) throw new Error(result.error);
        return result.data;
      });

      // Step 3: Report success to Convex
      await step.run("mark-submitted", async () => {
        await updateConvexIntent({
          intentId, status: "submitted", botId,
          contractAddress: txResult.contractAddress,
          counterBefore: txResult.counterBefore,
          counterAfter: txResult.counterAfter,
        });
      });
    },
  );
}
```

### Key Design Points

- **`step.run()` provides checkpointing.** If step 2 succeeds but step 3 fails, Inngest retries from step 3 only.
- **`concurrency: [{ limit: 1 }]`** ensures the shared proof server isn't hit concurrently. For per-bot concurrency, use `concurrency: [{ limit: 1, key: "event.data.botId" }]`.
- **`onFailure`** runs after all retries are exhausted — use it to update external state (Convex) with the failure.

---

## 3. Bot Pool Architecture

### HD Wallet Derivation

All bots derive from a single master mnemonic for operational simplicity:

```
MASTER_MNEMONIC (24 words)
  → BIP39 seed (PBKDF2 with 2048 rounds of SHA-512)
  → HDWallet.fromSeed(first 32 bytes)
  → Per bot:
      selectAccount(derivationIndex)  // 0 for alpha, 1 for beta, etc.
      selectRoles([Zswap, NightExternal, Dust])
      deriveKeysAt(0)
```

### BotPool Lifecycle

```
server.ts startup:
  1. loadBotsConfig()          → Read bots.config.json
  2. BotPool.initializeAllBots(configs)
     → For each enabled bot:
        a. Derive HD seed at bot's account index
        b. Initialize wallet (Shielded + Unshielded + Dust via WalletFacade)
        c. Configure Midnight SDK providers
        d. Wait for wallet to sync with network
        e. Store BotContext in Map<botId, BotContext>
  3. TaskScheduler.scheduleAll()  → Schedule periodic tasks (reader bot)
  4. buildApp() + listen()        → Start Fastify HTTP server
```

### BotContext

```typescript
interface BotContext {
  config: BotConfig;            // id, name, derivationIndex, tasks, schedule
  wallet: WalletContext;        // wallet facade + secret keys + keystore
  providers: CounterProviders;  // Midnight SDK providers
  address: string;              // Unshielded bech32m address (for faucet funding)
  stats: BotStats;              // Run counts, timing, errors
  contract?: DeployedCounterContract;  // Cached contract reference
  status: BotStatus;            // idle, running, error, stopped
}
```

---

## 4. Task Execution Pattern

### Dust Management (Critical for Midnight)

Every blockchain transaction requires Dust (fee tokens). The executor automatically handles this:

```typescript
async ensureDust(ctx: BotContext): Promise<{ success: boolean; error?: string }> {
  const state = await wallet.state();
  const night = state.unshielded.balances[nativeToken()] + state.shielded.balances[nativeToken()];
  const dust = state.dust.balance(new Date());

  if (night === 0n) return { success: false, error: "No NIGHT — needs funding" };
  if (dust > 0n) return { success: true };  // Ready

  // Register unshielded UTXOs for dust generation (on-chain tx)
  await registerNightForDust(wallet, keystore);

  // Poll for dust to appear (up to 60s)
  for (let i = 0; i < 6; i++) {
    const currentDust = await wallet.state().dust.balance(new Date());
    if (currentDust > 0n) return { success: true };
    await sleep(10_000);
  }

  return { success: false, error: "Dust not available after waiting" };
}
```

### Increment Counter Flow

```
1. ensureDust()                    → Verify fee tokens available
2. joinContract(providers, address) → Find contract on-chain, create local reference
3. displayCounterValue()            → Read before-value
4. increment(contract)              → Execute circuit: prove → balance → submit → finalize
5. displayCounterValue()            → Read after-value
6. Return { contractAddress, counterBefore, counterAfter }
```

### Contract Reference Caching

The `BotContext` caches the contract reference after first join:

```typescript
let contract = ctx.contract;
if (!contract || contract.deployTxData.public.contractAddress !== task.contractAddress) {
  contract = await joinContract(ctx.providers, task.contractAddress);
  ctx.contract = contract;  // Cache for reuse
}
```

---

## 5. Fastify Plugin Pattern

### Dependency Injection via Decorators

```typescript
// app.ts — decorate Fastify with services
app.decorate('botPool', botPool);
app.decorate('taskExecutor', taskExecutor);
app.decorate('taskScheduler', taskScheduler);

// plugins/bots.ts — access via fastify instance
const botRoutes: FastifyPluginAsync = async (fastify) => {
  const botPool = fastify.botPool;
  // ...routes
};
```

### Inngest Webhook Registration

```typescript
// plugins/inngest.ts
const inngestPlugin: FastifyPluginAsync = async (fastify) => {
  initInngestDependencies({ botPool: fastify.botPool, taskExecutor: fastify.taskExecutor, ... });

  fastify.route({
    method: ['GET', 'POST', 'PUT'],
    url: '/inngest',
    handler: inngestServe({ client: getInngest(), functions: [createIncrementFunction()], signingKey }),
  });
};
```

### ngrok Requirement

Inngest Cloud needs to reach the bot server via HTTP. In development, use ngrok:

```bash
pnpm dev:tunnel  # ngrok http 3001
```

The ngrok URL must be set as the bot server's public URL in the Inngest Dashboard. The free tier changes URLs on restart — use a reserved domain for stability.

---

## 6. Convex ↔ Bot Server Communication

### Bot Server → Convex (Status Updates)

```typescript
async function updateConvexIntent(data: { intentId, status, ... }) {
  await fetch(`${CONVEX_SITE_URL}/api/updateIntentStatus`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${process.env.BOT_API_SECRET}`,
    },
    body: JSON.stringify(data),
  });
}
```

### Bot Server → Convex (Blockchain State Sync)

```typescript
// Reader bot posts current on-chain value
await fetch(`${CONVEX_SITE_URL}/api/syncBlockchainState`, {
  method: "POST",
  headers: { "Authorization": `Bearer ${BOT_API_SECRET}` },
  body: JSON.stringify({
    botId: "bot_reader",
    contractAddress,
    round: round.toString(),  // BigInt as string
    timestamp: Date.now(),
  }),
});
```

### Retry Logic

The `syncToConvex` method uses exponential backoff (1s, 2s, 4s) with 3 attempts.

---

## 7. Configuration Management

### Environment Variables

The `config.ts` validates required env vars at startup and fails fast:

```typescript
const required = ['MASTER_MNEMONIC', 'NETWORK', 'PORT'];
for (const key of required) {
  if (!process.env[key]) throw new Error(`Missing: ${key}`);
}
```

### Bot Config with Env Substitution

`bots.config.json` supports `${VAR_NAME}` placeholders that are resolved at load time:

```json
{ "contractAddress": "${COUNTER_CONTRACT_ADDRESS}" }
```

The `substituteEnvVars` function recursively replaces all `${...}` patterns.

### Zod Schema Validation

Bot configuration is validated with Zod schemas at startup, catching misconfigurations before wallet initialization.
