# Midnight Starter Template — Structure Reference

> Standard project structure for building DApps on Midnight Network.
> Repository: https://github.com/eddalabs/midnight-starter-template
> License: Apache 2.0

---

## 1. What This Template Defines

This is the canonical starter template for Midnight DApps. It establishes the standard monorepo structure, file organization, module boundaries, build pipeline, testing conventions, and deployment setup. All new Midnight projects should follow this structure.

The template ships with a working counter DApp as a reference implementation across all three layers (contract, CLI, frontend).

---

## 2. Monorepo Structure

### Package Manager & Build System

- **pnpm workspaces** for package management
- **Turbo** for build orchestration
- **ES Modules** throughout (`"type": "module"`)

### Three Workspaces

```
midnight-starter-template/
├── counter-contract/           # Smart contract
├── counter-cli/                # CLI + SDK integration
├── frontend-vite-react/        # React frontend
├── educational-material/       # Learning resources
├── turbo.json                  # Build pipeline
├── pnpm-workspace.yaml         # Workspace definitions
├── package.json                # Root config + shared dependencies
├── vercel.json                 # Deployment config
├── DEPLOYMENT_PROCEDURE.md     # Deployment guide
└── .gitattributes              # Git LFS for contract keys
```

### Naming Convention

When creating a new DApp, replace `counter` with your project name:

```
your-project/
├── yourapp-contract/
├── yourapp-cli/
└── frontend-vite-react/        # Frontend name stays generic
```

---

## 3. Build Pipeline (Turbo)

Tasks run in dependency order:

```
compact → build → test / lint
```

- **`compact`**: Compiles `.compact` contracts → generates TypeScript bindings in `src/managed/`
- **`build`**: Compiles TypeScript, copies managed files to `dist/`
- **`test`** and **`lint`**: Run after compact and upstream builds

The `^build` notation means "build upstream workspace dependencies first" — so the contract compiles before the CLI and frontend.

See: `turbo.json` in repo root

---

## 4. Contract Package Structure

```
yourapp-contract/
├── src/
│   ├── yourapp.compact           # Compact smart contract source
│   ├── witnesses.ts              # Witness definitions for ZK proofs
│   ├── index.ts                  # Barrel exports
│   ├── config.ts                 # Test/logging configuration
│   ├── logger.ts                 # Pino-based logging utility
│   ├── managed/                  # (Generated) Compact compiler output
│   │   └── yourapp/
│   │       ├── contract/
│   │       │   └── index.js      # Generated contract bindings
│   │       ├── keys/             # Prover/verifier keys (Git LFS)
│   │       └── zkir/             # ZK intermediate representation
│   └── test/
│       ├── yourapp.test.ts       # Contract tests
│       ├── simulators/           # Test simulators
│       └── utils/                # Test utilities
├── dist/                         # Built output
├── package.json
├── tsconfig.json                 # Full config (includes tests)
├── tsconfig.build.json           # Build config (excludes tests)
├── vitest.config.ts              # Test configuration
├── eslint.config.mjs
└── .prettierrc
```

### Key conventions

- **`src/managed/`** is generated — never edit manually, always regenerate with `npm run compact`
- **`src/managed/*/keys/`** contains large binary files tracked via Git LFS
- **`index.ts`** re-exports the managed contract and witnesses as barrel exports
- **`witnesses.ts`** provides private data accessors for ZK proof generation
- **`config.ts`** implements a `Config` interface with `logDir` for timestamped logging
- **Tests** live in `src/test/` with `simulators/` and `utils/` subdirectories

### Build scripts

```
compact       → Compile .compact files
build         → Clean dist, compile TS, copy managed/ to dist/
test          → Run vitest
test:compile  → Compile then test
lint          → ESLint
typecheck     → tsc --noEmit
```

---

## 5. CLI Package Structure

```
yourapp-cli/
├── src/
│   ├── api.ts                    # Core wallet & contract operations
│   ├── cli.ts                    # Interactive menu-driven CLI
│   ├── common-types.ts           # Shared type definitions
│   ├── config.ts                 # Network configurations
│   ├── index.ts                  # Barrel exports
│   ├── logger.ts                 # Pino logging utility
│   ├── setup/
│   │   └── standalone.ts         # Local network setup
│   ├── tui_standalone.ts         # Standalone TUI entry
│   ├── tui_preview.ts            # Preview network TUI entry
│   ├── tui_preprod.ts            # Pre-prod TUI entry
│   └── test/
│       ├── yourapp.test.ts       # Integration tests
│       ├── indexer-client.test.ts
│       ├── private-provider.test.ts
│       ├── public-provider.test.ts
│       ├── wallet.test.ts
│       ├── zk-provider.test.ts
│       ├── simulators/
│       └── utils/
├── .env_template                 # Environment variable template
├── proof-server.yml              # Docker Compose for proof server
├── standalone.yml                # Docker Compose for local network
├── package.json
├── tsconfig.json
├── tsconfig.build.json
├── vitest.config.ts
└── vitest.setup.ts
```

### Key conventions

- **`api.ts`** is the core SDK integration layer — wallet creation, contract deploy/join, circuit calls, provider configuration, balance monitoring
- **`cli.ts`** is the interactive menu — delegates to `api.ts` for all operations
- **`common-types.ts`** defines circuit types, provider types, contract types, private state ID, user actions, and derived state
- **`config.ts`** defines network configs with a shared interface: `{ logDir, indexerUri, indexerWsUri, substrateNodeUri, proverServerUri }` (note: the Lace wallet's `Configuration` type uses these exact property names — not `indexer`, `indexerWS`, `node`, `proofServer`)
- **One TUI entry file per environment** (`tui_standalone.ts`, `tui_preview.ts`, `tui_preprod.ts`) — each handles Docker orchestration and health checks
- **`.env_template`** documents required environment variables (mnemonic, addresses)
- **Docker Compose files** for proof server and standalone network

### Network configurations

| Config | Use | Indexer | Node | Proof Server |
|--------|-----|---------|------|-------------|
| Undeployed | Local dev | localhost:8088 | localhost:9944 | localhost:6300 |
| Preview | Testnet | indexer.preview.midnight.network | rpc.preview.midnight.network | localhost:6300 |
| Preprod | Staging | indexer.preprod.midnight.network | rpc.preprod.midnight.network | localhost:6300 |
| Mainnet | Production | indexer.midnight.network | rpc.midnight.network | localhost:6300 |

### Test structure

The CLI has granular test files for each provider/component:
- `yourapp.test.ts` — Contract integration tests
- `wallet.test.ts` — Wallet operations
- `indexer-client.test.ts` — Indexer connectivity
- `private-provider.test.ts` — Private state provider
- `public-provider.test.ts` — Public data provider
- `zk-provider.test.ts` — ZK config provider

---

## 6. Frontend Package Structure

```
frontend-vite-react/
├── public/
│   └── favicon.svg
├── src/
│   ├── main.tsx                  # Entry point (lazy load App)
│   ├── App.tsx                   # Router provider (TanStack Router)
│   ├── globals.ts                # Node polyfills (Buffer, process)
│   ├── index.css                 # Global styles
│   ├── components/
│   │   ├── ui/                   # Reusable UI component library
│   │   ├── loading.tsx           # Loading fallback
│   │   ├── mode-toggle.tsx       # Dark/light theme toggle
│   │   └── theme-provider.tsx    # Theme context provider
│   ├── layouts/
│   │   └── layout.tsx            # Main layout (header, nav, footer)
│   ├── lib/
│   │   └── utils.ts              # Utility functions (cn() for Tailwind)
│   ├── modules/
│   │   └── midnight/
│   │       ├── counter-sdk/      # Contract-specific module
│   │       │   ├── api/          # Contract interaction logic
│   │       │   ├── contexts/     # React contexts for state
│   │       │   └── hooks/        # Custom hooks for operations
│   │       └── wallet-widget/    # Wallet integration module
│   │           ├── api/          # Wallet provider APIs
│   │           ├── contexts/     # Wallet state contexts
│   │           ├── hooks/        # Wallet hooks
│   │           ├── ui/           # Wallet UI components
│   │           └── utils/        # Wallet utilities
│   ├── pages/
│   │   ├── home/
│   │   │   └── index.tsx
│   │   ├── counter/
│   │   │   └── index.tsx
│   │   └── wallet-ui/
│   ├── routes/
│   │   ├── __root.tsx            # Root route/layout
│   │   ├── index.tsx             # Home route
│   │   ├── counter.tsx           # Counter route
│   │   └── wallet-ui.tsx         # Wallet route
│   └── vite-env.d.ts
├── index.html
├── .env_template                 # VITE_CONTRACT_ADDRESS
├── components.json               # UI component config
├── vite.config.ts
├── tsconfig.json
├── tsconfig.app.json
└── tsconfig.node.json
```

### Key conventions

**Entry point pattern:**
- `main.tsx` → lazy-loads `App` with `Suspense` + `Loading` fallback
- `App.tsx` → wraps everything in TanStack `RouterProvider`
- `globals.ts` → polyfills Buffer and process for browser

**Module organization (`src/modules/midnight/`):**
Each Midnight feature is a self-contained module with:
- `api/` — Network/contract interaction logic
- `contexts/` — React context providers for state
- `hooks/` — Custom hooks for consuming contexts
- `ui/` — Visual components (where applicable)
- `utils/` — Helper functions

**When adding a new contract feature:** Create a new module under `src/modules/midnight/yourfeature-sdk/` following the same `api/contexts/hooks/` pattern.

**Routing:**
- TanStack Router with file-based route generation
- Routes in `src/routes/`, pages in `src/pages/`
- `__root.tsx` defines the root layout

**Styling:**
- Tailwind CSS with Radix UI primitives
- `cn()` utility for class merging (clsx + tailwind-merge)
- Theme provider with dark/light/system modes, persisted to localStorage

**Vite config essentials:**
- Node polyfills (buffer, process) — **`buffer` must be installed as a dependency** and configured in Vite:
  - `pnpm add buffer`
  - Add `buffer: 'buffer/'` to `resolve.alias`
  - Add `'buffer'` to `optimizeDeps.include`
  - Without this, you'll get `Module "buffer" has been externalized for browser compatibility`
- WASM support
- CommonJS compatibility
- TanStack Router plugin for route generation
- Excludes `@midnight-ntwrk/onchain-runtime-v2` and `@midnight-ntwrk/ledger-v7` from pre-bundling
- Dev server on port 5174

---

## 7. Shared Conventions

### TypeScript

- **Strict mode** everywhere
- **ES2022** target
- **ESNext** modules
- **Declaration files** generated for all packages
- **Path alias**: `@/*` → `./src/*` (frontend)

### Code Quality

- **Prettier**: semicolons, trailing commas, single quotes, 120 char width
- **ESLint**: extends `@eslint/js` + `@typescript-eslint`, ignores `src/managed/`
- **Vitest**: node environment, 45-minute timeout, coverage thresholds (branches 50%, functions 73%, lines 72%)

### Logging

All packages use Pino with a shared pattern:
- Pretty-printed console output with colorization
- Simultaneous file logging
- Level configurable via `DEBUG_LEVEL` env var
- Auto-creates log directories with timestamps

### Git LFS

Contract prover/verifier keys and ZK IR files are tracked via Git LFS. The `.gitattributes` file in the repo root defines the patterns. **Git LFS must be enabled before cloning.**

---

## 8. Deployment

### Vercel

The template is Vercel-ready:
- `vercel.json` defines build command, output directory, install command
- Build copies contract keys from `counter-contract/src/managed/` to `dist/midnight/`
- Requires Git LFS enabled in Vercel dashboard
- `VITE_CONTRACT_ADDRESS` environment variable needed

### Key steps

1. Enable Git LFS in Vercel settings
2. Set `VITE_CONTRACT_ADDRESS` env var
3. Push to main — Vercel auto-deploys
4. Verify contract keys are accessible (HTTP 200)
5. Test wallet connection and operations

See: `DEPLOYMENT_PROCEDURE.md` and `vercel.json` in repo root

---

## 9. How to Use This Template

**Starting a new project:**
1. Clone the template repo
2. Rename workspace directories (`counter-*` → `yourapp-*`)
3. Update `pnpm-workspace.yaml` with new directory names
4. Update `package.json` names (`@eddalabs/counter-*` → `@yourorg/yourapp-*`)
5. Replace `counter.compact` with your contract
6. Run `npm run compact` to generate bindings
7. Update `common-types.ts` with your circuit types
8. Build SDK methods in CLI `api.ts`
9. Create frontend modules under `src/modules/midnight/`

**Adding a new contract circuit:**
1. Add circuit in `.compact` file
2. Run `npm run compact`
3. Add types to `common-types.ts`
4. Add SDK method to CLI `api.ts`
5. Wire into CLI menu in `cli.ts`
6. Create frontend module with `api/contexts/hooks/` structure
7. Add route and page
8. Add tests

**Important:** See `docs/integration-gotchas.md` for hard-won lessons about buffer polyfills, wallet discovery, proof server CORS, React render loops, and other non-obvious pitfalls.

For current setup instructions and dependency versions, always refer to the repository: https://github.com/eddalabs/midnight-starter-template
