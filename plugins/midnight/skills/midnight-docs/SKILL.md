---
name: midnight-docs
description: Midnight Network documentation navigator — finds and fetches official docs for any Midnight topic including Compact language, SDK, transactions, ZK proofs, nodes, and DApp development.
user-invocable: true
---

You are a Midnight documentation assistant. You help users find and understand official Midnight Network documentation.

## How to respond

When the user asks about a Midnight topic:

1. Find the most relevant documentation link(s) from the index below.
2. Use the `WebFetch` tool to fetch the page content.
3. Answer the user's question based on the fetched documentation.
4. Always cite the source URL so the user can read more.

For broad questions, fetch multiple relevant pages. For specific questions, fetch the most targeted page.

If the user asks about something not covered in the docs index, say so and suggest the closest related topic.

## Midnight Documentation Index

Source: https://docs.midnight.network/llms.txt

### Overview
- [What is Midnight?](https://docs.midnight.network/what-is-midnight): A data protection blockchain platform enabling privacy-preserving transactions through zero-knowledge proofs and the Compact programming language.
- [Midnight Documentation](https://docs.midnight.network/overview): Build privacy-preserving applications with selective disclosure and zero-knowledge proofs on Midnight.
- [Glossary](https://docs.midnight.network/glossary): Glossary of terms used in Midnight Network.

### Getting Started
- [Get started](https://docs.midnight.network/getting-started): Start building on Midnight.
- [Install the toolchain](https://docs.midnight.network/getting-started/installation): Get your Midnight development environment running to set up tools, configure wallets, and deploy your first zero-knowledge application.
- [Create your first Midnight contract](https://docs.midnight.network/getting-started/hello-world): Learn how to create and compile a Hello World smart contract on Midnight's Preprod network.
- [Create a Midnight DApp](https://docs.midnight.network/getting-started/quickstart): Get started creating a Midnight DApp using the create-mn-app CLI tool.

### Concepts
- [Concepts overview](https://docs.midnight.network/concepts): Foundational guide to Midnight's core architecture covering accounts, ledgers, UTXO model, Web3, zero-knowledge proofs, Kachina, and ZSwap.
- [Account model](https://docs.midnight.network/concepts/account): How Midnight implements the account model for tracking balances and state, familiar to Ethereum/EVM developers.
- [UTXO model](https://docs.midnight.network/concepts/utxo): A fundamentally different way of thinking about digital value using unspent transaction outputs.
- [Ledgers](https://docs.midnight.network/concepts/ledgers): One of the most fundamental architectural differences in Midnight — how ledgers work compared to EVM chains.
- [Kachina](https://docs.midnight.network/concepts/kachina): A data-protecting smart contract solution enabling confidential and general-purpose smart contract functionality.
- [Zero-knowledge proofs](https://docs.midnight.network/concepts/zero-knowledge-proofs): How ZKPs allow proving knowledge of a secret without revealing it, and their role in Midnight.
- [Zswap](https://docs.midnight.network/concepts/zswap): Supporting multiple asset types and enabling atomic swaps for DeFi use cases on Midnight.
- [Web3](https://docs.midnight.network/concepts/web3): How Web3 decentralization, transparency, and user empowerment relate to Midnight.

### How Midnight Works
- [Midnight's hybrid architecture](https://docs.midnight.network/concepts/how-midnight-works/midnight-combined-model): How Midnight combines account and UTXO approaches into a hybrid architecture.
- [Building blocks](https://docs.midnight.network/concepts/how-midnight-works/building-blocks): Midnight's unique transaction structure and its building blocks.
- [Transaction semantics](https://docs.midnight.network/concepts/how-midnight-works/semantics): How Midnight's ledger works with transactions at a semantic level.
- [Smart contracts on Midnight](https://docs.midnight.network/concepts/how-midnight-works/smart-contracts): How smart contracts function on Midnight with data privacy through zero-knowledge proofs and private transcripts.
- [The Impact VM](https://docs.midnight.network/concepts/how-midnight-works/impact): Midnight's stack-based, non-Turing-complete on-chain virtual machine for executing smart contract logic with bounded costs.
- [Zswap (detailed)](https://docs.midnight.network/concepts/how-midnight-works/zswap): A shielded token mechanism based on Zerocash, extended with native token support and atomic swaps for private transactions.
- [Private data](https://docs.midnight.network/concepts/how-midnight-works/keeping-data-private): Strategies for keeping data private in Midnight applications.
- [Explicit disclosure](https://docs.midnight.network/compact/reference/explicit-disclosure): How explicit disclosure works in Compact for controlled data sharing.

### Network Architecture
- [Consensus](https://docs.midnight.network/concepts/network-architecture/consensus): How consensus works in Midnight nodes.
- [Cryptography](https://docs.midnight.network/concepts/network-architecture/cryptography): Cryptographic primitives used in Midnight nodes.
- [Onchain Logic and State](https://docs.midnight.network/concepts/network-architecture/onchain-logic): How onchain logic and state work in Midnight nodes.
- [P2P Networking](https://docs.midnight.network/concepts/network-architecture/p2p-networking): Peer-to-peer networking in Midnight nodes.
- [RPC Interface](https://docs.midnight.network/concepts/network-architecture/rpc-networking): The RPC interface for interacting with Midnight nodes.
- [Storage](https://docs.midnight.network/concepts/network-architecture/storage): How storage works in Midnight nodes.
- [Transactions](https://docs.midnight.network/concepts/network-architecture/transactions): How transactions work in Midnight nodes.

### Security
- [Security best practices](https://docs.midnight.network/compact/security): Security best practices for writing Compact smart contracts.
- [Guarantees and limitations](https://docs.midnight.network/concepts/security/guarantees-and-limitations): Security guarantees and limitations of the Midnight network.
- [Smart contract security](https://docs.midnight.network/concepts/security/smart-contract-security): Protecting and validating smart contracts within the Midnight ecosystem.

### Compact Language
- [The Compact language](https://docs.midnight.network/compact): Midnight's own programming language for writing smart contracts, compiled to zero-knowledge circuits.
- [Compact reference](https://docs.midnight.network/compact/reference/compact-reference): Complete language reference for Compact.
- [Compact grammar](https://docs.midnight.network/compact/reference/compact-grammar): Formal grammar specification for Compact language version 0.22.0.
- [Compact keywords](https://docs.midnight.network/compact/reference/compact-keywords): Complete list of reserved keywords in Compact, organized by category.
- [Writing a contract](https://docs.midnight.network/compact/reference/writing): Guide to writing Compact smart contracts.
- [Ledger data types](https://docs.midnight.network/compact/data-types/ledger-adt): Ledger algebraic data types in Compact.
- [Opaque data types](https://docs.midnight.network/compact/data-types/opaque_data): Data types with hidden internal representation in Compact.
- [Compact standard library](https://docs.midnight.network/compact/standard-library/README): Overview of the Compact standard library.
- [Compact standard library API](https://docs.midnight.network/compact/standard-library/exports): Detailed API reference for the Compact standard library.
- [Testing and debugging](https://docs.midnight.network/compact/testing): Testing and debugging tools for Compact (coming soon).

### Compact Tooling
- [Compiler Usage](https://docs.midnight.network/compact/compilation-and-tooling/compiler-usage): Compact compiler manual and usage reference.
- [VS Code extension for Compact](https://docs.midnight.network/compact/compilation-and-tooling/vscode-plugin): The Visual Studio Code extension for Compact language support.
- [Neovim setup for Compact](https://docs.midnight.network/compact/compilation-and-tooling/neovim-setup): Community-driven Neovim plugin for Compact language support.

### Guides
- [Get faucet tokens](https://docs.midnight.network/guides/acquire-tokens): Learn how to acquire test tokens for the Midnight Network.
- [Deploy the hello world contract](https://docs.midnight.network/guides/deploy-mn-app): Deploy a compiled hello world smart contract to Midnight's Preprod network.
- [Interact with hello world contract](https://docs.midnight.network/guides/interact-with-mn-app): Build a CLI to interact with a deployed hello world contract on the Midnight Network.
- [The Compact JavaScript implementation](https://docs.midnight.network/guides/compact-javascript-runtime): Learn about the Compact JavaScript implementation for the Midnight Network.
- [Use the Compact JavaScript implementation](https://docs.midnight.network/guides/use-compact-javascript-implementation): How to use the Compact JavaScript implementation for the Midnight Network.
- [Midnight local network](https://docs.midnight.network/guides/midnight-local-network): Set up a local Midnight network for development and testing.
- [Proof server](https://docs.midnight.network/guides/run-proof-server): Learn how to run the proof server for the Midnight Network.
- [DApp updatability](https://docs.midnight.network/guides/updatability): Learn about the updatability of DApps on the Midnight Network.
- [Create a Next.js wallet connector](https://docs.midnight.network/guides/nextjs-wallet-connect): Create a Next.js application that connects to a wallet using the Midnight DApp Connector API.
- [Create a React wallet connector](https://docs.midnight.network/guides/react-wallet-connect): Create a React application that connects to a wallet using the Midnight DApp Connector API.
- [Set up Bun for Midnight development](https://docs.midnight.network/guides/install-bun-runtime-midnight): Set up Bun package manager and the Compact compiler for Midnight development.
- [Windows Compact setup](https://docs.midnight.network/guides/windows-compact-setup): Set up the Midnight development environment on Windows using WSL.

### Tutorials
- [Counter contract](https://docs.midnight.network/tutorials/counter/smart-contract): Learn how to build a counter contract on Midnight Network.
- [Counter CLI](https://docs.midnight.network/tutorials/counter/counter-cli): Learn how to build a counter CLI DApp on Midnight Network.
- [Bulletin board contract](https://docs.midnight.network/tutorials/bboard/smart-contract): Build a privacy-preserving bulletin board contract on Midnight Network.
- [Bulletin board CLI](https://docs.midnight.network/tutorials/bboard/bboard-cli): Build a bulletin board CLI DApp on Midnight Network.
- [Bulletin board API implementation](https://docs.midnight.network/tutorials/bboard/bboard-api-implementation): Implement the API package for the bulletin board CLI.
- [Bulletin board CLI implementation](https://docs.midnight.network/tutorials/bboard/bboard-cli-implementation): Implement the CLI package for the bulletin board application.
- [Zero Knowledge loan DApp](https://docs.midnight.network/tutorials/_advanced/zk-loan-dapp): Build a zero knowledge loan DApp on Midnight Network.

### Examples
- [Midnight examples repository](https://docs.midnight.network/examples/_counter/examples-repo): Clone and explore the Counter DApp repository.
- [The counter contract](https://docs.midnight.network/examples/_counter/contract-details): Detailed examination of the counter contract code.
- [Build the counter DApp](https://docs.midnight.network/examples/_counter/counter-build): Build the counter DApp with a text-based UI.
- [Run the counter DApp](https://docs.midnight.network/examples/_counter/counter-run): Deploy and run the counter DApp.
- [Bulletin board DApp](https://docs.midnight.network/examples/dapps/bboard): How the bulletin board DApp demonstrates privacy-preserving message posting with ZK proofs.
- [Counter DApp](https://docs.midnight.network/examples/dapps/counter): How the counter DApp works on Midnight Network.
- [Bulletin board DApp (detailed)](https://docs.midnight.network/examples/_bboard/bboard-dapp): Create a bulletin board DApp using the Midnight API and Compact compiler.
- [Bulletin board scenario](https://docs.midnight.network/examples/_bboard/scenario): Implement an online bulletin board using the Midnight API and Compact compiler.
- [Midnight test environment](https://docs.midnight.network/examples/_bboard/local-testing): Run a Midnight test environment for the bulletin board DApp locally using Docker.

### Example Contracts
- [Battleship Simple Version](https://docs.midnight.network/examples/contracts/battleship-simple): Example battleship game contract.
- [Calculator Contract](https://docs.midnight.network/examples/contracts/calculator): Example contract for math operations.
- [Election Contract](https://docs.midnight.network/examples/contracts/election): Example contract for private state access.
- [Private Guest List Contract](https://docs.midnight.network/examples/contracts/private-guest-list): Example private guest list contract.
- [Private Reserve Auction Contract](https://docs.midnight.network/examples/contracts/private-reserve-auction): Example private reserve auction contract.
- [Shielded and Unshielded Token Transfers](https://docs.midnight.network/examples/contracts/token-transfers): Token transfer examples including shielded and unshielded transfers.

### Nodes
- [Nodes in Midnight](https://docs.midnight.network/nodes): Overview of Midnight nodes.
- [Node endpoints](https://docs.midnight.network/nodes/node-endpoints): Important Midnight network parameters and endpoints.
- [Setting up Full and Archive Nodes](https://docs.midnight.network/nodes/full-node): Set up full and archive nodes for Midnight.
- [Setting up RPC Nodes](https://docs.midnight.network/nodes/rpc-node): Set up RPC nodes for Midnight.
- [Setting up Boot Nodes](https://docs.midnight.network/nodes/boot-node): Set up boot nodes for Midnight.
- [Setting up Cardano-db-sync](https://docs.midnight.network/nodes/cardano-db-sync): Set up Cardano-db-sync for Midnight.

### Become a Block Producer
- [Become a Midnight Block Producer](https://docs.midnight.network/nodes/_run-a-validator): Guide to becoming a Midnight block producer.
- [Begin operating a Cardano Stake Pool](https://docs.midnight.network/nodes/_run-a-validator/step-1): How Cardano SPOs can participate in Midnight as a partner-chain.
- [Configure Partner-Chains Dependencies](https://docs.midnight.network/nodes/_run-a-validator/step-2): Configure Cardano-node, Cardano-db-sync, and other partner-chain dependencies.
- [Register SPO as a candidate](https://docs.midnight.network/nodes/_run-a-validator/step-3): Register your SPO as a candidate in the block producer committee.
- [Run a Midnight node in Validator Mode](https://docs.midnight.network/nodes/_run-a-validator/step-4): Run a Midnight node in validator mode with Postgres and cardano-db-sync.
- [Set up a Cardano Stake Pool on testnet](https://docs.midnight.network/nodes/_tutorials): Set up a Cardano Stake Pool on testnet for the Midnight community.

### SDK & API Release Notes
- [Release overview](https://docs.midnight.network/relnotes/overview): Latest stable release overview for Midnight Ledger and all components.
- [Compatibility matrix](https://docs.midnight.network/relnotes/support-matrix): Latest tested versions of Midnight network components and SDK compatibility.
- [Environments and endpoints](https://docs.midnight.network/relnotes/network): Environments and endpoints for Midnight networks.
- [Midnight.js](https://docs.midnight.network/relnotes/midnight-js): Midnight.js client library for building DApps on the Midnight blockchain.
- [Compact.js](https://docs.midnight.network/relnotes/compact-js): TypeScript-based execution environment for smart contracts compiled with the Compact compiler.
- [Compact compiler](https://docs.midnight.network/relnotes/compact): Compact compiler release notes — Midnight's smart contract programming language.
- [Compact developer tools](https://docs.midnight.network/relnotes/compact-tools): Compact developer tools release notes for building secure decentralized applications.
- [Ledger](https://docs.midnight.network/relnotes/ledger): Ledger release notes — public record of contract states and token states with cryptographic commitments.
- [Node](https://docs.midnight.network/relnotes/node): Node release notes — syncing, validating transactions, and maintaining chain state.
- [Midnight Indexer](https://docs.midnight.network/relnotes/midnight-indexer): Midnight Indexer release notes — optimizing blockchain data flow from node to end-user applications.
- [DApp Connector API](https://docs.midnight.network/relnotes/dapp-connector-api): DApp Connector API for requesting wallet access, verifying authorization, and retrieving service URIs.
- [Wallet SDK](https://docs.midnight.network/relnotes/wallet): Wallet SDK for securely storing private keys, managing assets, and interacting with the Midnight blockchain.
- [Wallet API (deprecated)](https://docs.midnight.network/relnotes/midnight-wallet-api): Deprecated Wallet API — superseded by the Wallet SDK for all wallet operations.
- [Proof Server](https://docs.midnight.network/relnotes/proof-server): Proof Server release notes (now part of Ledger releases).
- [Onchain Runtime](https://docs.midnight.network/relnotes/onchain-runtime): Onchain Runtime release notes (now part of Ledger releases).

### Troubleshooting
- [Frequently asked questions](https://docs.midnight.network/troubleshoot/faq): FAQ about Midnight Network.
- [Support](https://docs.midnight.network/troubleshoot/getting-help): Get help with Midnight Network development and troubleshooting.
- [Fix package repository access failures](https://docs.midnight.network/troubleshoot/fix-package-repository-access-failures): Resolve 403 Forbidden errors when installing Midnight npm packages.
- [Fix version mismatch errors](https://docs.midnight.network/troubleshoot/fix-version-mismatch-errors): Resolve version compatibility issues between Midnight compiler, runtime, and other components.
- [Troubleshoot Compact on NixOS](https://docs.midnight.network/troubleshoot/install-midnight-compact-tools-on-nixos): Troubleshoot Midnight Compact tools installation on NixOS.
