---
name: convex-docs
displayName: Convex Documentation Fetcher
description: Fetch specific Convex documentation pages on demand. Always downloads latest docs from docs.convex.dev.
version: 1.0.0
author: Custom
tags: [convex, documentation, reference]
---

# Convex Documentation Fetcher

This skill provides quick access to Convex documentation pages by fetching them directly from docs.convex.dev.

## How It Works

1. **Documentation Index:** https://docs.convex.dev/llms.txt (always download fresh when needed)
2. **Documentation Pages:** https://docs.convex.dev/{path}

### URL Construction Pattern

```
llms.txt path: /understanding.md
Final URL: https://docs.convex.dev/understanding
```

**Important:** Remove the `.md` extension when constructing URLs.

## Instructions for Claude

When this skill is invoked:

1. **Understand the request** - Identify which documentation topics are relevant

2. **Download llms.txt** (always, for up-to-date paths)
   - Fetch https://docs.convex.dev/llms.txt (small file, ~50KB)
   - This ensures you have the latest documentation structure and paths
   - Search llms.txt for the relevant topic paths

3. **Fetch ONLY necessary documentation pages** (context-efficient)
   - Based on llms.txt, identify the specific pages needed
   - Fetch 1-3 documentation pages maximum
   - DO NOT fetch entire sections or multiple unrelated pages
   - Convert path (e.g., `/quickstart/react.md`) to URL (`https://docs.convex.dev/quickstart/react`)

4. **Provide context** - Explain the content and how it applies to the user's question

**Context Optimization Strategy:**
- llms.txt: Always download (small, ensures accuracy)
- Documentation pages: Minimize fetches (large, fetch only what's needed)
- Example efficient flow: Download llms.txt → Find "/quickstart/react" → Fetch only that page → Answer

## Quick Reference: Common Topics

| Topic | URL Path |
|-------|----------|
| Overview | /understanding |
| React Setup | /quickstart/react |
| Next.js Setup | /quickstart/nextjs |
| Functions (Queries/Mutations/Actions) | /functions |
| Database & Schemas | /database/schemas |
| Authentication | /auth |
| AI Agents | /agents/getting-started |
| File Storage | /file-storage |
| Best Practices | /understanding/best-practices |

## Main Documentation Sections

Based on llms.txt structure, Convex docs are organized into:

- **understanding** - Overview, best practices, workflow
- **quickstart** - Setup guides for 15+ frameworks
- **functions** - Queries, mutations, actions, HTTP endpoints
- **database** - Schemas, indexes, CRUD operations, types
- **realtime** - Reactive subscriptions
- **auth** - Authentication providers (Clerk, Auth0, custom)
- **scheduling** - Cron jobs and scheduled functions
- **file-storage** - File upload/download/management
- **search** - Text and vector search
- **components** - Reusable Convex components
- **ai** - AI tool integrations (Cursor, Copilot, etc.)
- **agents** - Building AI agents with Convex
- **testing** - Testing and CI
- **production** - Deployment, hosting, environment variables
- **client** - Client libraries (React, Vue, Python, Swift, etc.)
- **api** - TypeScript API reference

## Usage Examples

**Request:** "Show me how to set up Convex with React"
- Fetch: https://docs.convex.dev/quickstart/react
- Fetch: https://docs.convex.dev/client/react

**Request:** "How do I create database schemas?"
- Fetch: https://docs.convex.dev/database/schemas
- Fetch: https://docs.convex.dev/database/types

**Request:** "Authentication with Clerk"
- Fetch: https://docs.convex.dev/auth/clerk
- Fetch: https://docs.convex.dev/auth

**Request:** "Build an AI agent"
- Fetch: https://docs.convex.dev/agents/getting-started
- Fetch: https://docs.convex.dev/agents/tools

## Notes

- **Always fetch llms.txt first** - It's small (~50KB) and ensures up-to-date paths
- The llms.txt file contains ~294 documentation pages organized by topic
- **Be selective with documentation pages** - Each page can be large, fetch only what's needed (1-3 max)
- Convex also provides a general overview at https://www.convex.dev/llms.txt
- Documentation is always up-to-date from the source

**Efficiency pattern:**
```
User request → Download llms.txt (small) → Find paths → Fetch 1-3 specific pages → Answer
```
