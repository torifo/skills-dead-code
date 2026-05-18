---
name: dead-code
description: Use when finding unused code in a codebase - detects unused exports, imports, functions, and variables, confirms each removal with user before deleting
---

# Dead Code Detector

## Overview

Find code that is defined but never used. Report findings with location.
ALWAYS confirm with user before removing — apparent dead code may be
referenced dynamically or exported for external use.

## When to Use

- Periodic codebase hygiene
- Before major refactor or migration
- After completing a large feature (cleanup)
- Reducing bundle size

## What to Detect

### Unused Imports

```bash
# TypeScript / JavaScript
npx tsc --noEmit --noUnusedLocals --noUnusedParameters
# or
npx eslint . --rule 'no-unused-vars: error'
```

### Unused Exports

```bash
# TypeScript
npx ts-prune
# or
npx knip
```

### Unused Functions/Variables (within file)

Use linters: ESLint, ruff, golangci-lint, etc.

### Unused Files

```bash
npx unimported
# or
npx knip --include files
```

## Workflow

### Step 1: Run Detection Tools

Use the appropriate tool for the language. Capture full output.

### Step 2: Categorize Findings

| Category | Action |
|----------|--------|
| Unused imports | Safe to remove (confirm) |
| Unused local variables | Safe to remove (confirm) |
| Unused private functions | Likely safe (confirm) |
| Unused exports | DANGER — may be public API |
| Unused files | DANGER — may be entry point |

### Step 3: Verify Each Finding

For exports/public functions, search for dynamic references:
```bash
# String references (e.g., dynamic imports, route registration)
grep -r "functionName" src/
grep -r "fileName" src/

# Check tests reference
grep -r "import.*functionName" tests/

# Check config files
grep -r "functionName" *.config.*
```

### Step 4: Present for Confirmation

```
Dead code findings:

SAFE to remove (15):
  src/utils.ts:23      unused import 'fs'
  src/api.ts:45        unused local var 'temp'
  ...

REVIEW NEEDED (3):
  src/lib/exports.ts:12  exported 'oldHelper' (no internal usage)
                          ⚠️ may be used by external consumers

  src/legacy/parse.ts    unused file (no imports found)
                          ⚠️ check route registration, dynamic imports

Confirm removals:
  a) Remove all SAFE
  b) Remove SAFE + selected REVIEW
  c) Cancel
```

### Step 5: Remove + Verify

After removal:
1. Run tests: `npm test`
2. Run build: `npm run build`
3. Run type check: `npx tsc --noEmit`
4. If anything fails: revert and re-investigate

## Rules

1. NEVER delete dead code without user confirmation
2. ALWAYS verify dynamic references for exports/public functions
3. ALWAYS run tests + build after removal
4. NEVER batch-remove without categorization
5. PRESERVE intentionally unused code with comments (e.g., scaffolding)

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Removing exports used by external packages | Check `package.json` exports field |
| Deleting files referenced dynamically | Search for string matches first |
| Removing test fixtures as "unused" | Tests reference them at runtime |
| Trusting tools without verification | Tools miss dynamic and meta references |

## Red Flags — STOP

- "Tool says it's dead, just delete" → verify dynamic references first
- "The export has no callers, remove it" → may be public API for consumers
- "This file isn't imported anywhere" → may be an entry point or webpack chunk
- "Tests don't fail, it's safe" → tests may not cover all usage
