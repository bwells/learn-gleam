# Day 13: Tuples, Dicts & Other Data Structures

## Beyond Lists

Both languages have more than just lists. Let's compare the data structure
ecosystems.

## Tuples

```gleam
// Gleam: tuples use #()
let pair = #(1, "hello")
let triple = #(1, 2.0, True)

// Access by index (0-based)
pair.0  // 1
pair.1  // "hello"

// Destructure
let #(x, y) = pair
```

```elm
-- Elm: tuples use ()
pair = (1, "hello")
triple = (1, 2.0, True)  -- Elm limits to 3-element tuples

-- Destructure
(x, y) = pair
-- Elm has Tuple.first, Tuple.second for pairs
```

**Differences:**
- Gleam uses `#(a, b)` syntax, Elm uses `(a, b)`
- Gleam has no tuple size limit; Elm caps at 3
- Gleam has `.0`, `.1` index access; Elm has `Tuple.first`, `Tuple.second`

**When to use tuples:** Quick groupings, returning multiple values. For anything
with meaning, use a custom type with labelled fields instead.

## Dict (Dictionary/Map)

```gleam
import gleam/dict

// Create
let scores = dict.from_list([#("alice", 100), #("bob", 85)])

// Get
dict.get(scores, "alice")  // Ok(100)
dict.get(scores, "carol")  // Error(Nil)

// Insert
let updated = dict.insert(scores, "carol", 90)

// Delete
let smaller = dict.delete(scores, "bob")

// Update
let bumped = dict.upsert(scores, "alice", fn(current) {
  case current {
    Some(n) -> n + 10
    None -> 0
  }
})

// Keys and values
dict.keys(scores)    // ["alice", "bob"] (unordered!)
dict.values(scores)  // [100, 85]

// Map over values
dict.map_values(scores, fn(_key, value) { value * 2 })

// Size
dict.size(scores)  // 2

// Fold
dict.fold(scores, 0, fn(acc, _key, value) { acc + value })  // 185
```

```elm
-- Elm
import Dict

scores = Dict.fromList [("alice", 100), ("bob", 85)]
Dict.get "alice" scores  -- Just 100
Dict.insert "carol" 90 scores
Dict.remove "bob" scores
Dict.update "alice" (Maybe.map (\n -> n + 10)) scores
```

**Key differences:**
- Elm's `Dict` requires `comparable` keys (String, Int, etc.)
- Gleam's `dict` works with any type as key
- `dict.get` returns `Result(v, Nil)` not `Maybe v`
- Function signatures differ in argument order (Gleam: value-first for piping)

## Set

```gleam
import gleam/set

let s = set.from_list([1, 2, 3, 2, 1])  // {1, 2, 3}
set.contains(s, 2)  // True
set.insert(s, 4)    // {1, 2, 3, 4}
set.union(s, set.from_list([3, 4, 5]))  // {1, 2, 3, 4, 5}
set.intersection(s, set.from_list([2, 3, 4]))  // {2, 3}
```

Works the same as Elm's `Set` module, but without the `comparable` constraint.

## Iterator (Lazy Sequences)

Gleam has `gleam/iterator` for lazy evaluation — something Elm doesn't have:

```gleam
import gleam/iterator

// Create an infinite sequence
let naturals = iterator.unfold(0, fn(n) { iterator.Next(n, n + 1) })

// Take from it
naturals
|> iterator.take(5)
|> iterator.to_list  // [0, 1, 2, 3, 4]

// Lazy operations (nothing computed until to_list)
iterator.range(1, 1000000)
|> iterator.filter(fn(x) { x % 2 == 0 })
|> iterator.map(fn(x) { x * x })
|> iterator.take(5)
|> iterator.to_list  // [4, 16, 36, 64, 100]
```

## StringBuilder

For efficient string building (like Elm doesn't really have):

```gleam
import gleam/string_builder

let html =
  string_builder.new()
  |> string_builder.append("<div>")
  |> string_builder.append("Hello")
  |> string_builder.append("</div>")
  |> string_builder.to_string
```

On the BEAM, this is significantly more efficient than string concatenation
for building large strings.

## Quick Reference

| Data Structure | Elm | Gleam |
|---------------|-----|-------|
| Tuple | `(a, b)` max 3 | `#(a, b)` unlimited |
| Dict | `Dict comparable v` | `dict.Dict(k, v)` any key |
| Set | `Set comparable` | `set.Set(a)` any type |
| Array (indexed) | `Array a` | Not built-in (use list) |
| Lazy sequence | Not available | `iterator` |
| String builder | Not available | `string_builder` |

## Exercise

Build a word frequency counter:

```gleam
import gleam/dict.{type Dict}
import gleam/list
import gleam/string
import gleam/int
import gleam/io

pub fn word_frequencies(text: String) -> Dict(String, Int) {
  text
  |> string.lowercase
  |> string.split(" ")
  |> list.filter(fn(w) { w != "" })
  |> list.fold(dict.new(), fn(counts, word) {
    dict.upsert(counts, word, fn(current) {
      case current {
        Some(n) -> n + 1
        None -> 1
      }
    })
  })
}

/// Return the top N most frequent words
pub fn top_words(
  freqs: Dict(String, Int),
  n: Int,
) -> List(#(String, Int)) {
  todo
}

pub fn main() {
  let text = "the cat sat on the mat the cat liked the mat"
  let freqs = word_frequencies(text)

  freqs
  |> dict.to_list
  |> list.each(fn(pair) {
    let #(word, count) = pair
    io.println(word <> ": " <> int.to_string(count))
  })
}
```

Implement `top_words` and try it with longer text!
