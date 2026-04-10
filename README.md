# Edda Labs Marketplace

Private Claude Code plugin marketplace by Edda Labs. Install the plugins you need — each one provides specialized skills, agents, and documentation.

## Available Plugins

### `midnight` — Midnight Blockchain Development

Skills and agents for building on the Midnight blockchain.

**Skill: `/midnight-dev`**
- Conversational assistant for Midnight development
- Covers all abstraction layers: Rust ledger, WASM bindings, JS SDK, wallet facade
- Auto-triggers on Midnight-related questions or invoke manually

**Agent: `midnight-dev`**
- Research agent for deep investigation tasks
- Debugs transaction construction, balancing, and proving issues
- Cross-references types across abstraction layers
- Searches your project code for Midnight SDK usage patterns

**Documentation included:**

| Document | Covers |
|----------|--------|
| `midnight-overview.md` | Architecture, repositories, navigation guide |
| `midnight-transactions-deep-dive.md` | Full transaction lifecycle across all layers |
| `midnight-transaction-cheat-sheet.md` | Quick reference for transaction anatomy and gotchas |
| `midnightjs-REPOSITORY_REPORT.md` | midnight-js SDK v4.0.4 monorepo structure |

Targets: ledger v8.0.3, midnight-js v4.0.4, midnight-wallet v3.0.0

## Installation

```bash
# Add the marketplace (one-time)
/plugin marketplace add eddalabs/edda-marketplace

# Install plugins
/plugin install midnight
```

Requires read access to this repository.

## Usage

```
# Ask directly — the skill auto-triggers on Midnight questions
How does transaction balancing work in midnight-js?

# Or invoke explicitly
/midnight-dev explain the ZSwap offer structure
```

## For maintainers

### Adding docs to an existing plugin

Drop markdown files in `plugins/<plugin-name>/docs/` and add them to the knowledge base lists in the plugin's SKILL.md and AGENT.md.

### Adding a new plugin

1. Create `plugins/<name>/` with `.claude-plugin/plugin.json`, `skills/`, `agents/`, `docs/`
2. Add the plugin entry to `.claude-plugin/marketplace.json`
3. Update this README
