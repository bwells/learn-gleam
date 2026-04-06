# Day 9: Result Type & Error Handling

## Your Old Friend, Slightly Evolved

Elm taught you to love `Result`. Gleam takes the same approach but makes error
handling even more ergonomic with pipeline-friendly functions.

## Result Basics

```gleam
// Gleam
pub type Result(value, error) {
  Ok(value)
  Error(error)
}
```

```elm
-- Elm
type Result error value
    = Ok value
    | Err error
```

Remember: parameter order is swapped, and `Err` becomes `Error`.

## Chaining Results — The Elm Way vs The Gleam Way

### Elm: `andThen`

```elm
parseAndDouble : String -> Result String Int
parseAndDouble input =
    String.toInt input
        |> Result.andThen (\n -> Ok (n * 2))
        |> Result.andThen (\n ->
            if n > 100 then Err "Too large"
            else Ok n
        )
```

### Gleam: `result.try`

```gleam
import gleam/result

pub fn parse_and_double(input: String) -> Result(Int, String) {
  int.parse(input)
  |> result.replace_error("Not a number")
  |> result.try(fn(n) { Ok(n * 2) })
  |> result.try(fn(n) {
    case n > 100 {
      True -> Error("Too large")
      False -> Ok(n)
    }
  })
}
```

`result.try` is Gleam's equivalent of Elm's `Result.andThen`. Same
concept — short-circuits on the first `Error`.

## Useful Result Functions

```gleam
import gleam/result

// Map over the Ok value (like Result.map in Elm)
Ok(5) |> result.map(fn(n) { n * 2 })  // Ok(10)
Error("oops") |> result.map(fn(n) { n * 2 })  // Error("oops")

// Provide a default (like Result.withDefault in Elm)
Ok(5) |> result.unwrap(0)  // 5
Error("oops") |> result.unwrap(0)  // 0

// Transform the error
Error("bad") |> result.map_error(string.uppercase)  // Error("BAD")

// Flatten nested Results
Ok(Ok(5)) |> result.flatten  // Ok(5)
Ok(Error("no")) |> result.flatten  // Error("no")

// Collect a list of Results into a Result of a list
[Ok(1), Ok(2), Ok(3)] |> result.all  // Ok([1, 2, 3])
[Ok(1), Error("no"), Ok(3)] |> result.all  // Error("no")
```

## Let Assert (For When You're Sure)

```gleam
// When you KNOW it should succeed (e.g., in tests)
let assert Ok(value) = some_operation()
// Panics if it's Error — only use in tests or truly impossible cases
```

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Success | `Ok value` | `Ok(value)` |
| Failure | `Err error` | `Error(error)` |
| Chain/bind | `Result.andThen` | `result.try` |
| Map | `Result.map` | `result.map` |
| Default | `Result.withDefault` | `result.unwrap` |
| Map error | `Result.mapError` | `result.map_error` |
| Collect | N/A (write manually) | `result.all` |
| Type params | `Result error value` | `Result(value, error)` |

## Exercise

Build a simple config parser using `result.try` to chain parsing of host, port, and debug fields from key=value lines. See the full exercise in the sandbox lesson file.
