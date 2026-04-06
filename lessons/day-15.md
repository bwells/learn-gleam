# Day 15: Module System — `pub`, `import`, Qualified Access

Gleam determines module names from file paths (`src/math/vector.gleam` -> `math/vector`). Everything is private by default; add `pub` to export. Both languages default to qualified access. Gleam uses `import module.{value}` for selective unqualified imports; Elm uses `exposing`. Gleam supports `import x as y` for renaming. Opaque types use `pub opaque type`.

| Concept | Elm | Gleam |
|---------|-----|-------|
| Module declaration | `module Foo exposing (...)` | Inferred from filename |
| Public by default | No (must expose) | No (must use `pub`) |
| Qualified access | `Module.function` | `module.function` |
| Selective import | `exposing (foo, bar)` | `.{foo, bar}` |
| Opaque type | `exposing (MyType)` no `(..)` | `pub opaque type` |
| Module naming | `Dot.Separated` | `slash/separated` |
| Rename import | Not supported | `import x as y` |

## Exercise

Create a multi-module project with `models/user.gleam`, `models/post.gleam`,
`utils/validation.gleam`, and `main.gleam`. Practice imports and visibility.
