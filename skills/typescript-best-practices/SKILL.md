---
name: typescript-best-practices
description: TypeScript type-system and boundary rules. Use when reading, writing, or reviewing .ts or .tsx files.
---

# TypeScript Best Practices

Make illegal states unrepresentable, brand semantic primitives, parse external data at boundaries, and exhaust variants.

| Rule | Summary |
| --- | --- |
| Discriminated unions | Model variants with a `kind` literal discriminant; avoid optional-field bags. |
| Branded types | Brand primitives (`& { readonly __brand: "X" }`) via verifying type guards (`input is X`), never `as`. |
| Constructive modeling | Make illegal values unconstructable (`[T, ...T[]]` for non-empty, `start` + `duration` for ranges). |
| Simplest total type | Keep `T[]` while operations remain total; strengthen only where loose types force `!`, casts, or throws. |
| `unknown` over `any` | Untrusted external data starts as `unknown`. |
| Schemas before guards | Prefer the repo's schema library (`z.infer`, TypeBox, etc.) over hand-rolled property guards. |
| No `as` casts | Validate instead of casting; use `satisfies` to check shapes without widening literals. |
| Narrowing hierarchy | Discriminant `switch` > `in` > `typeof`/`instanceof` > verifying type guard (`isX`/`hasX`) > `as`. |
| Exhaustiveness | Use `const _exhaustive: never = x;` in default arms so new variants fail at compile time. |
| Boundary validation | Parse `Record<string, unknown>` once at system boundaries into domain types; trust types internally. |
| Schema-derived types | Prefer `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` over duplicate interfaces. |
| Object args | Use object parameters for self-documenting call sites (skip on hot render/parser loops). |
| Real tests & logs | Prefer real tests over heavy mocks; use structured logger diagnostics, never `console.log` in shipped code. |

Concrete examples: [references/patterns.md](references/patterns.md).
