# Day 10: Option Type & Working with `Option`

## Maybe by Another Name

Elm's `Maybe` is Gleam's `Option`. Same concept, different name.

## Side by Side

```gleam
// Gleam — from gleam/option
import gleam/option.{type Option, None, Some}

let name: Option(String) = Some("Alice")
let empty: Option(String) = None
```

```elm
-- Elm
name : Maybe String
name = Just "Alice"

empty : Maybe String
empty = Nothing
```

| Elm | Gleam |
|-----|-------|
| `Maybe a` | `Option(a)` |
| `Just x` | `Some(x)` |
| `Nothing` | `None` |

## Why Option Is Less Common in Gleam

**Gleam uses `Option` far less than Elm uses `Maybe`**.

Why? Because Gleam prefers `Result` with a meaningful error:

```gleam
// Gleam: Result is more common
list.first([1, 2, 3])  // Ok(1)
list.first([])          // Error(Nil)
dict.get(d, "key")      // Result(value, Nil)
int.parse("42")         // Result(Int, Nil)
```

Many functions that return `Maybe` in Elm return `Result(value, Nil)` in Gleam.

## When Option IS Used

Option is used when a value is genuinely optional — not an error, just absent:

```gleam
pub type UserProfile {
  UserProfile(
    name: String,
    bio: Option(String),
    website: Option(String),
  )
}
```

## Working with Option

```gleam
import gleam/option

// Map
Some(5) |> option.map(fn(n) { n * 2 })  // Some(10)
None |> option.map(fn(n) { n * 2 })     // None

// Default value (like Maybe.withDefault)
Some(5) |> option.unwrap(0)   // 5
None |> option.unwrap(0)      // 0

// Chain (like Maybe.andThen)
Some(5) |> option.then(fn(n) {
  case n > 0 {
    True -> Some(n)
    False -> None
  }
})

// Convert to/from Result
Some(5) |> option.to_result("was none")  // Ok(5)
None |> option.to_result("was none")     // Error("was none")
```

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Type name | `Maybe a` | `Option(a)` |
| Has value | `Just x` | `Some(x)` |
| No value | `Nothing` | `None` |
| Default | `Maybe.withDefault` | `option.unwrap` |
| Chain | `Maybe.andThen` | `option.then` |
| Usage frequency | Very common | Less common (prefer Result) |

**The mental model:** In Gleam, reach for `Result` first. Use `Option` only
when absence is a normal, expected state — not an error condition.

## Exercise

Build a user search system with `find_user(users, query)` that searches by
name first, then by nickname, returning `Option(User)`.
