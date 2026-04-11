---
name: convex-guidelines
displayName: Convex Coding Guidelines
description: Comprehensive Convex coding guidelines covering function syntax, validators, schemas, TypeScript patterns, and best practices with examples.
version: 1.0.0
author: Custom
tags: [convex, guidelines, best-practices, reference]
---

# Convex Coding Guidelines

This skill provides access to comprehensive Convex coding guidelines and best practices. The guidelines are stored locally and cover all aspects of Convex development.

## How It Works

This skill references a local file `convex_rules.txt` that contains:
- Function syntax and patterns (queries, mutations, actions)
- Validator usage and examples
- Schema design guidelines
- TypeScript typing patterns
- Database query best practices
- File storage patterns
- Scheduling and cron jobs
- Complete example implementations

## Instructions for Claude

When this skill is invoked:

1. **Read the guidelines file** - Always read the local `convex_rules.txt` file located in this skill directory
2. **Understand the context** - Identify which sections are relevant to the user's question
3. **Apply the guidelines** - Use the rules and examples to answer questions or generate code
4. **Reference examples** - The file includes complete example implementations that demonstrate best practices

## File Location

The guidelines are stored at:
```
.claude/skills/convex-guidelines/convex_rules.txt
```

**IMPORTANT:** Always read this file when the skill is invoked to ensure you have the most up-to-date guidelines.

## What's Covered

### Core Concepts
- **Function Guidelines** - New function syntax, HTTP endpoints, validators, function registration and calling
- **Function References** - Using `api` and `internal` objects, file-based routing
- **API Design** - Organizing public vs internal functions
- **Pagination** - Implementing paginated queries

### Data & Schema
- **Validator Guidelines** - All Convex types, discriminated unions, records, arrays
- **Schema Guidelines** - Schema definition, system fields, index naming conventions
- **TypeScript Guidelines** - Id types, Record types, strict typing patterns

### Database Operations
- **Query Guidelines** - Index usage, ordering, filtering, unique queries
- **Mutation Guidelines** - replace, patch, insert operations
- **Full Text Search** - Search index usage

### Advanced Features
- **Action Guidelines** - Node.js usage, database access restrictions
- **Scheduling Guidelines** - Cron jobs with interval and cron syntax
- **File Storage Guidelines** - File handling, metadata access, Blob conversion

### Examples
- Complete chat application with AI integration
- Real-world implementation patterns
- Public and internal function design
- Schema and index organization

## Usage Examples

**Request:** "How do I define a Convex function?"
- Read: `convex_rules.txt`
- Focus: "Function guidelines" section
- Show: New function syntax with validators

**Request:** "What's the correct validator for an array of strings?"
- Read: `convex_rules.txt`
- Focus: "Validators" section
- Show: `v.array(v.string())` example

**Request:** "How do I create a schema with indexes?"
- Read: `convex_rules.txt`
- Focus: "Schema guidelines" section
- Show: Index naming conventions and usage

**Request:** "Show me a complete Convex example"
- Read: `convex_rules.txt`
- Focus: "Examples" section (chat-app)
- Show: Full implementation with analysis

## Key Rules to Enforce

When writing Convex code, always:
1. Use the new function syntax with `args`, `returns`, and `handler`
2. Include validators for ALL arguments and return values
3. Use `v.null()` for functions that don't return anything
4. Import from `./_generated/server` for function definitions
5. Use `api` and `internal` objects for function references
6. Define schemas in `convex/schema.ts`
7. Use indexes instead of filters in queries
8. Add `"use node";` for actions using Node.js modules
9. Use strict TypeScript types (especially for Ids)
10. Follow file-based routing conventions

## Context Optimization

The `convex_rules.txt` file is comprehensive (~700 lines) but contains:
- Quick reference sections for common patterns
- Detailed examples for complex scenarios
- Complete implementation examples

**Strategy:** Read the entire file once when invoked, then reference specific sections based on the user's needs.

## Notes

- These guidelines represent official Convex best practices and patterns
- The examples are production-ready and follow all guidelines
- Always prefer these guidelines over general knowledge when they conflict
- The file includes both simple examples and complete application implementations
