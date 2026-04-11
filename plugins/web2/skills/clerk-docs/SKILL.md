---
name: clerk-docs
displayName: Clerk Documentation Fetcher
description: Fetch specific Clerk documentation pages on demand. Always downloads latest docs from clerk.com/docs.
version: 1.0.0
author: Custom
tags: [clerk, authentication, documentation, reference]
---

# Clerk Documentation Fetcher

This skill provides quick access to Clerk documentation pages by fetching them directly from clerk.com/docs.

## How It Works

1. **Documentation Index:** https://clerk.com/docs/llms.txt (always download fresh when needed)
2. **Documentation Pages:** https://clerk.com{path}

### URL Construction Pattern

```
llms.txt path: /docs/nextjs/getting-started/quickstart
Final URL: https://clerk.com/docs/nextjs/getting-started/quickstart
```

**Important:** The paths in llms.txt already include `/docs`, so construct the URL as `https://clerk.com{path}`.

## Instructions for Claude

When this skill is invoked:

1. **Understand the request** - Identify which documentation topics are relevant

2. **Download llms.txt** (always, for up-to-date paths)
   - Fetch https://clerk.com/docs/llms.txt (small file)
   - This ensures you have the latest documentation structure and paths
   - Search llms.txt for the relevant topic paths

3. **Fetch ONLY necessary documentation pages** (context-efficient)
   - Based on llms.txt, identify the specific pages needed
   - Fetch 1-3 documentation pages maximum
   - DO NOT fetch entire sections or multiple unrelated pages
   - Use the full path from llms.txt: `https://clerk.com{path}`

4. **Provide context** - Explain the content and how it applies to the user's question

**Context Optimization Strategy:**
- llms.txt: Always download (small, ensures accuracy)
- Documentation pages: Minimize fetches (large, fetch only what's needed)
- Example efficient flow: Download llms.txt → Find relevant path → Fetch only that page → Answer

## Quick Reference: Common Topics

| Topic | URL Path |
|-------|----------|
| Overview & Getting Started | /docs/getting-started/quickstart/overview |
| Next.js Quickstart | /docs/nextjs/getting-started/quickstart |
| React Quickstart | /docs/react/getting-started/quickstart |
| UI Components | /docs/reference/components/overview |
| SDK Reference | /docs/reference/overview |
| Authentication Strategies | /docs/guides/configure/auth-strategies/sign-up-sign-in-options |
| User Management | /docs/guides/users/managing |
| Organizations | /docs/guides/organizations/overview |
| Customization | /docs/guides/customizing-clerk/appearance-prop/overview |
| Billing | /docs/guides/billing/overview |
| Waitlist | /docs/guides/secure/waitlist |
| Security & Authorization | /docs/guides/secure/authorization-checks |
| Environment Variables | /docs/guides/development/clerk-environment-variables |
| Integrations | /docs/guides/development/integrations/overview |

## Main Documentation Sections

Based on llms.txt structure, Clerk docs are organized into:

- **getting-started** - Quickstart overview and general guides
- **{framework}/** - Framework-specific quickstarts (nextjs, react, astro, vue, remix, expo, etc.)
  - Frontend: Next.js, React, Astro, Vue, Remix, React Router, Nuxt, Chrome Extension, Expo, iOS, Android, TanStack Start
  - Backend: JavaScript, Express, Fastify, Go, Ruby on Rails
- **reference** - SDK reference and UI components/views documentation
- **guides/configure** - Authentication strategies and configuration
- **guides/users** - User management
- **guides/organizations** - Organization management
- **guides/customizing-clerk** - UI customization, appearance, theming, email templates
- **guides/secure** - Authorization, waitlist, security best practices
- **guides/billing** - Billing integration and management
- **guides/development** - Environment variables, integrations, development workflow
- **guides/dashboard** - Dashboard usage and management
- **guides/how-clerk-works** - Conceptual guides and architecture

## Usage Examples

**Request:** "How do I set up Clerk with Next.js?"
- Fetch: https://clerk.com/docs/nextjs/getting-started/quickstart
- Fetch: https://clerk.com/docs/reference/components/overview (if UI components needed)

**Request:** "How to configure authentication strategies?"
- Fetch: https://clerk.com/docs/guides/configure/auth-strategies/sign-up-sign-in-options

**Request:** "Set up organizations in Clerk"
- Fetch: https://clerk.com/docs/guides/organizations/overview

**Request:** "Customize Clerk UI appearance"
- Fetch: https://clerk.com/docs/guides/customizing-clerk/appearance-prop/overview

**Request:** "React component reference"
- Fetch: https://clerk.com/docs/reference/components/overview

## Notes

- **Always fetch llms.txt first** - It's small and ensures up-to-date paths
- **Be selective with documentation pages** - Each page can be large, fetch only what's needed (1-3 max)
- Paths in llms.txt already include the `/docs` prefix
- Documentation is always up-to-date from the source
- Clerk also has MCP server integration available at https://mcp.clerk.com/mcp

**Efficiency pattern:**
```
User request → Download llms.txt (small) → Find paths → Fetch 1-3 specific pages → Answer
```
