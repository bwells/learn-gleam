# Day 12: Lists and List Operations

## The Workhorse Data Structure

Lists work almost identically in both languages. Both are singly-linked
immutable lists. The operations are familiar — just different module names.

## Creating Lists

```gleam
let numbers = [1, 2, 3, 4, 5]
let empty: List(Int) = []
let prepended = [0, ..numbers]  // [0, 1, 2, 3, 4, 5]
```

**Key difference:** Gleam uses `[head, ..tail]` spread syntax instead of Elm's
`head :: tail` cons operator.

## Common Operations Compared

```gleam
import gleam/list
import gleam/int

// Map
[1, 2, 3] |> list.map(fn(x) { x * 2 })  // [2, 4, 6]

// Filter
[1, 2, 3, 4] |> list.filter(fn(x) { x > 2 })  // [3, 4]

// Fold (Elm's foldl)
[1, 2, 3] |> list.fold(from: 0, with: fn(acc, x) { acc + x })  // 6
```

**Important:** In Gleam's `list.fold`, the accumulator comes first in the
callback `fn(acc, x)`. Elm's `foldl` puts the element first `\x acc ->`.

### Elm Equivalents

| Elm | Gleam |
|-----|-------|
| `List.head` -> `Maybe a` | `list.first` -> `Result(a, Nil)` |
| `List.tail` -> `Maybe (List a)` | `list.rest` -> `Result(List(a), Nil)` |
| `List.map` | `list.map` |
| `List.filter` | `list.filter` |
| `List.foldl` | `list.fold` |
| `List.foldr` | `list.fold_right` |
| `List.concatMap` | `list.flat_map` |
| `List.concat` | `list.flatten` |
| `List.sort` | `list.sort` (needs comparator) |
| `List.member` | `list.contains` |
| `List.indexedMap` | `list.index_map` |

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Cons/prepend | `x :: xs` | `[x, ..xs]` |
| Module | `List.map` | `list.map` |
| Head returns | `Maybe a` | `Result(a, Nil)` |
| Sort | Auto for comparable | Needs compare fn |
| Fold arg order | `\elem acc -> ...` | `fn(acc, elem) { ... }` |

## Exercise

Implement `group_consecutive`, `chunk`, and `interleave` list utilities
using recursion with pattern matching.
