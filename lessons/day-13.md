# Day 13: Tuples, Dicts & Other Data Structures

## Beyond Lists

Gleam tuples use `#(a, b)` syntax (Elm uses `(a, b)`), have no size limit (Elm caps at 3), and support `.0`, `.1` index access. Dict uses `gleam/dict` with any type as key (Elm's `Dict` requires `comparable`). `dict.get` returns `Result(v, Nil)` not `Maybe v`. Gleam also has `set`, `iterator` (lazy sequences — Elm doesn't have these), and `string_builder` for efficient string building on the BEAM.

| Data Structure | Elm | Gleam |
|---------------|-----|-------|
| Tuple | `(a, b)` max 3 | `#(a, b)` unlimited |
| Dict | `Dict comparable v` | `dict.Dict(k, v)` any key |
| Set | `Set comparable` | `set.Set(a)` any type |
| Array (indexed) | `Array a` | Not built-in (use list) |
| Lazy sequence | Not available | `iterator` |
| String builder | Not available | `string_builder` |

## Exercise

Build a word frequency counter using `dict.upsert` and implement `top_words`.
