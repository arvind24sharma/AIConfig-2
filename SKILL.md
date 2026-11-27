---
name: safe-feature
description: End-to-end workflow for implementing a new feature or bug fix with tests and self-review. Use when building a feature, shipping a PR, or running /safe-feature.
---

# Safe Feature Implementation Workflow

## When to Use
- Implementing a non-trivial feature across multiple files.
- Fixing a bug where regression tests are required.

## Step-by-Step Instructions
1. **Map Impact:** Identify affected modules, schemas, and tests. Summarize the plan in 3–5 bullets before editing code.
2. **Implement Incrementally:** Build backend/data layer changes first, followed by UI/API consumers.
3. **Add Tests:** Write unit or integration tests covering the happy path and at least two edge/error cases.
4. **Verify & Self-Review:**
   - Run the test suite and linter via terminal.
   - Review `git diff` for leftover debug logs, hardcoded secrets, or unhandled promise rejections.
5. **Summarize:** Report changed files, test results, and any manual follow-up steps (migrations, env vars).
