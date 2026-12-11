---
name: typescript-exhaustive-switch
description: When switching on a TypeScript union or enum.
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.mts"
  - "**/*.cts"
---

# Exhaustive TypeScript switches

In TypeScript, a switch over a discriminated union or enum gets a `never`
assertion in the default case, so a newly added variant is a compile error
until every branch handles it.
