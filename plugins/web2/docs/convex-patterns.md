# Convex Patterns for Midnight DApps

> How to use Convex as the real-time coordination layer between a React frontend, bot workers, and the Midnight blockchain.
> Reference implementation: https://github.com/eddalabs/midnight-starter-template-full-stack/tree/main/packages/backend

---

## 1. Role of Convex in Midnight DApps

Convex acts as the **real-time middleware** between the browser and blockchain:

```
Browser (React)  ←→  Convex (real-time DB)  ←→  Bot Server (Midnight SDK)
                          ↕
                    Inngest Cloud (durable workflows)
```

**Why not call the blockchain directly from the browser?**
- ZK proof generation requires a local proof server (CORS blocks remote servers)
- Proof generation is CPU-intensive and slow (~30s–2min)
- Bot wallets need server-side key management
- Users shouldn't wait for blockchain finality — they see real-time status updates instead

---

## 2. Schema Design Pattern

### Intent-Based Architecture

The core pattern is **intent tracking** — users create intents, bots fulfill them:

```typescript
// packages/backend/convex/schema.ts
export default defineSchema({
  // State synced from blockchain by reader bot (1 row per contract)
  latestBlockchainState: defineTable({
    contractAddress: v.string(),
    round: v.string(),            // BigInt as string (Convex doesn't support bigint)
    timestamp: v.number(),
    botId: v.string(),
    syncedAt: v.number(),
    previousRound: v.optional(v.string()),
  }).index("by_contract", ["contractAddress"]),

  // User requests with lifecycle tracking
  transactionIntents: defineTable({
    userId: v.string(),           // Clerk subject ID
    type: v.string(),             // "increment_counter"
    status: v.string(),           // "pending" → "processing" → "submitted" / "failed"
    botId: v.optional(v.string()),
    contractAddress: v.optional(v.string()),
    counterBefore: v.optional(v.number()),
    counterAfter: v.optional(v.number()),
    errorMessage: v.optional(v.string()),
    inngestEventId: v.optional(v.string()),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_user_and_status", ["userId", "status"])
    .index("by_user_and_created", ["userId", "createdAt"]),
});
```

### Key Decisions

- **BigInt as string:** Convex doesn't support BigInt natively. Store blockchain values (round, balance) as strings and parse in the frontend.
- **Upsert for blockchain state:** The `latestBlockchainState` table is upserted (not appended) — one row per contract address, always the latest value.
- **Index for queries:** Always add indexes that match your query patterns. `by_user_and_created` enables pagination of user history.

---

## 3. Function Patterns

### Atomic Intent Creation + Event Sending

The `submitIntent` action creates the database record and sends the Inngest event in a single server-side action. This prevents the browser from creating an intent without sending the event (page refresh, network issues).

```typescript
// "use node" required for Inngest SDK (Node.js runtime)
"use node";

export const submitIntent = action({
  args: { type: v.string(), botId: v.string() },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");

    // Step 1: Create intent in Convex
    const { intentId, botId } = await ctx.runMutation(
      internal.transactionIntents.createIntent,
      { userId: identity.subject, type: args.type, botId: args.botId },
    );

    // Step 2: Send event to Inngest
    const result = await inngest.send({
      name: "blockchain/increment.requested",
      data: { intentId, userId: identity.subject, type: args.type, botId },
    });

    // Step 3: Store Inngest event ID for tracking
    if (result.ids?.[0]) {
      await ctx.runMutation(internal.transactionIntents.updateIntentInngestId, {
        intentId, inngestEventId: result.ids[0],
      });
    }

    return { success: true, intentId, botId };
  },
});
```

### HTTP Actions for Bot Server Communication

Bot server needs to update Convex from outside the Convex runtime. Use `httpAction` with bearer token auth:

```typescript
export const updateIntentStatusHttp = httpAction(async (ctx, request) => {
  // Verify shared API secret
  const authHeader = request.headers.get("Authorization");
  if (authHeader !== `Bearer ${process.env.BOT_API_SECRET}`) {
    return new Response(JSON.stringify({ error: "Unauthorized" }), { status: 401 });
  }

  const body = await request.json();
  await ctx.runMutation(internal.transactionIntents.updateIntentStatus, { ...body });

  return new Response(JSON.stringify({ success: true }), { status: 200 });
});
```

### Reactive Queries for Real-Time UI

The frontend subscribes to queries that auto-update when data changes:

```typescript
// Convex query
export const getActiveIntent = query({
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) return null;

    const latest = await ctx.db
      .query("transactionIntents")
      .withIndex("by_user_and_created", (q) => q.eq("userId", identity.subject))
      .order("desc")
      .first();

    return latest?.status === "pending" || latest?.status === "processing" ? latest : null;
  },
});

// React component — auto-updates when Convex data changes
function CounterPage() {
  const activeIntent = useQuery(api.transactionIntents.getActiveIntent);
  const blockchainState = useQuery(api.blockchainReader.getLatestBlockchainState, {
    contractAddress: CONTRACT_ADDRESS,
  });
  // UI re-renders automatically when intent status or blockchain state changes
}
```

### HTTP Router

```typescript
// packages/backend/convex/http.ts
const http = httpRouter();

http.route({ path: "/api/syncBlockchainState", method: "POST", handler: syncBlockchainState });
http.route({ path: "/api/updateIntentStatus", method: "POST", handler: updateIntentStatusHttp });

export default http;
```

---

## 4. Authentication with Clerk

Convex integrates with Clerk for user identity:

```typescript
// convex/auth.config.js
export default {
  providers: [{ domain: "https://your-clerk-domain.clerk.accounts.dev" }],
};

// In queries/mutations — get authenticated user
const identity = await ctx.auth.getUserIdentity();
const userId = identity.subject; // Clerk user ID
```

**Frontend setup:**

```tsx
// App.tsx — Clerk + Convex providers
<ClerkProvider publishableKey={CLERK_KEY}>
  <ConvexProviderWithClerk client={convex} useAuth={useAuth}>
    <RouterProvider router={router} />
  </ConvexProviderWithClerk>
</ClerkProvider>
```

---

## 5. Anti-Patterns to Avoid

- **Don't poll from the frontend.** Convex reactive queries handle real-time updates automatically.
- **Don't store private keys in Convex.** Keys belong in the bot server's environment, not the database.
- **Don't call blockchain from Convex actions.** Convex actions have a 10-second timeout. Blockchain operations can take minutes. Use Inngest for durable execution.
- **Don't use BigInt directly.** Store as strings, parse when needed.
- **Don't skip the shared secret.** All HTTP endpoints from bot server must verify `BOT_API_SECRET`.
