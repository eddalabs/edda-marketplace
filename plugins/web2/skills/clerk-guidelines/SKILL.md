---
name: clerk-guidelines
displayName: Clerk + React (Vite) Integration Guidelines
description: Comprehensive guidelines for integrating Clerk authentication into React (Vite) applications with current best practices and correct patterns.
version: 1.0.0
author: Custom
tags: [clerk, react, vite, authentication, guidelines, best-practices]
---

# Clerk + React (Vite) Integration Guidelines

This skill provides access to comprehensive guidelines for correctly integrating Clerk authentication into React applications using Vite. The guidelines enforce current, correct patterns and prevent common mistakes.

## How It Works

This skill references a local file `clerk_rules.txt` that contains:
- Official Clerk + React (Vite) setup instructions
- Correct code examples with TypeScript
- Environment variable configuration
- ClerkProvider setup patterns
- Component usage examples (SignedIn, SignedOut, UserButton, etc.)
- Critical do's and don'ts for AI models
- Verification steps to ensure correct implementation
- Common pitfalls and their consequences

## Instructions for Claude

When this skill is invoked:

1. **Read the guidelines file** - Always read the local `clerk_rules.txt` file located in this skill directory
2. **Understand the context** - Identify which sections are relevant to the user's question
3. **Apply the guidelines** - Use the rules and examples to answer questions or generate code
4. **Verify correctness** - Always check against the verification steps before providing solutions
5. **Enforce standards** - Reject or correct any outdated patterns or incorrect usage

## File Location

The guidelines are stored at:
```
.claude/skills/clerk-guidelines/clerk_rules.txt
```

**IMPORTANT:** Always read this file when the skill is invoked to ensure you follow the most up-to-date guidelines.

## What's Covered

### Official Setup
- **Step-by-step setup** - Complete setup flow from project creation to deployment
- **Package installation** - Correct package name and installation command
- **Environment variables** - Proper naming and configuration in `.env.local`
- **Provider setup** - Correct placement and configuration of `<ClerkProvider>`
- **Component usage** - All prebuilt Clerk React components

### Code Examples
- **TypeScript examples** - Fully working TypeScript code for main.tsx
- **Component examples** - Usage of SignedIn, SignedOut, SignInButton, SignUpButton, UserButton
- **Error handling** - Proper validation of publishable key
- **Configuration** - afterSignOutUrl and other ClerkProvider props

### Critical Rules
- **ALWAYS DO** - Required patterns and practices
- **NEVER DO** - Deprecated patterns to avoid
- **Verification steps** - Checklist before providing solutions
- **Consequences** - Why incorrect patterns cause issues

## Usage Examples

**Request:** "How do I add Clerk to my React Vite app?"
- Read: `clerk_rules.txt`
- Focus: Section 1 (Official setup)
- Show: Complete step-by-step code examples

**Request:** "What's the correct environment variable name?"
- Read: `clerk_rules.txt`
- Focus: Section 1.3 (Environment variables)
- Show: `VITE_CLERK_PUBLISHABLE_KEY` in `.env.local`

**Request:** "Where should I put ClerkProvider?"
- Read: `clerk_rules.txt`
- Focus: Section 1.4 (Provider setup)
- Show: main.tsx example with ClerkProvider

**Request:** "How do I show/hide content based on auth state?"
- Read: `clerk_rules.txt`
- Focus: Section 1.5 (Component usage)
- Show: SignedIn/SignedOut examples

## Key Rules to Enforce

When writing Clerk + React (Vite) code, always:
1. Use `@clerk/clerk-react@latest` package
2. Use `VITE_CLERK_PUBLISHABLE_KEY` environment variable in `.env.local`
3. Place `<ClerkProvider>` in `main.tsx` or `main.jsx`
4. Use `publishableKey` prop (NEVER `frontendApi`)
5. Import components from `@clerk/clerk-react`
6. Use prebuilt components (SignedIn, SignedOut, UserButton, etc.)
7. Validate publishable key exists before rendering
8. Set `afterSignOutUrl` prop as needed
9. Reference official docs at https://clerk.com/docs/react/getting-started/quickstart
10. Reject outdated patterns (frontendApi, wrong env var names, etc.)

## Verification Checklist

Before providing any Clerk solution, verify:
- ✅ Environment variable is `VITE_CLERK_PUBLISHABLE_KEY`
- ✅ `<ClerkProvider>` is in `main.tsx` or `main.jsx`
- ✅ Using `publishableKey` prop (not `frontendApi`)
- ✅ Using `@clerk/clerk-react@latest` package
- ✅ Following current documentation patterns

## Common Mistakes to Prevent

**WRONG:**
```typescript
// ❌ Wrong environment variable name
const key = import.meta.env.REACT_APP_CLERK_FRONTEND_API;

// ❌ Wrong prop name
<ClerkProvider frontendApi={key}>

// ❌ Wrong placement (in App.tsx instead of main.tsx)
function App() {
  return <ClerkProvider>...</ClerkProvider>
}
```

**CORRECT:**
```typescript
// ✅ Correct environment variable name
const PUBLISHABLE_KEY = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY;

// ✅ Correct prop name
<ClerkProvider publishableKey={PUBLISHABLE_KEY}>

// ✅ Correct placement (in main.tsx)
createRoot(document.getElementById("root")!).render(
  <ClerkProvider publishableKey={PUBLISHABLE_KEY}>
    <App />
  </ClerkProvider>
);
```

## Context Optimization

The `clerk_rules.txt` file is concise and focused on:
- Quick reference for setup steps
- Code examples that can be used directly
- Clear do's and don'ts
- Verification checklist

**Strategy:** Read the entire file when invoked (it's short), then reference specific sections based on the user's needs.

## Notes

- These guidelines represent current official Clerk + React (Vite) best practices
- The examples are production-ready and follow all current patterns
- Always prefer these guidelines over general knowledge when they conflict
- The file is designed to prevent common integration mistakes
- Link to official docs: https://clerk.com/docs/react/getting-started/quickstart
