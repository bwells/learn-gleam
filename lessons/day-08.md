# Day 8: Generic Types & Type Variables

## Same Concept, Slightly Different Syntax

Both Elm and Gleam support parametric polymorphism (generic types). If you
understand `Maybe a` in Elm, you'll understand `Option(a)` in Gleam.

## Generic Functions

```gleam
// Gleam
pub fn identity(value: a) -> a {
  value
}

pub fn first(a: a, _b: b) -> a {
  a
}
```

```elm
-- Elm
identity : a -> a
identity value = value

first : a -> b -> a
first a b = a
```

Type variables work the same way: lowercase letters represent any type,
and the compiler ensures consistency.

## Generic Custom Types

```gleam
// Gleam
pub type Pair(a, b) {
  Pair(first: a, second: b)
}

pub type Box(a) {
  Box(value: a)
  Empty
}
```

```elm
-- Elm
type Pair a b = Pair a b

type Box a
    = Box a
    | Empty
```

**Syntax difference:** Gleam uses parentheses for type parameters `Pair(a, b)`,
Elm uses spaces `Pair a b`.

## The Standard Generic Types

### Option (Elm's Maybe)

```gleam
// Gleam — from gleam/option
pub type Option(a) {
  Some(a)
  None
}
```

```elm
-- Elm
type Maybe a
    = Just a
    | Nothing
```

| Elm | Gleam |
|-----|-------|
| `Just 5` | `Some(5)` |
| `Nothing` | `None` |
| `Maybe a` | `Option(a)` |

### Result

```gleam
// Gleam — built into the language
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

**Note the parameter order!** Gleam puts the success type first `Result(value, error)`.
Elm puts the error type first `Result error value`. And Gleam uses `Error` where
Elm uses `Err`.

### List

```gleam
// Both use the same concept
let numbers: List(Int) = [1, 2, 3]
```

```elm
numbers : List Int
numbers = [1, 2, 3]
```

`List(Int)` vs `List Int` — just the parentheses difference.

## Constrained Type Variables

Elm has special type variables like `number`, `comparable`, and `appendable`.
Gleam does **not** have these. Instead, you pass comparison functions explicitly:

```elm
-- Elm: works with any comparable
List.sort [3, 1, 2]  -- [1, 2, 3]
```

```gleam
// Gleam: must provide a comparison function
list.sort([3, 1, 2], int.compare)  // [1, 2, 3]
```

This means more explicit code, but no magic type variables to learn.

## Phantom Types

Both languages support phantom types for extra type safety:

```gleam
pub type Validated
pub type Unvalidated

pub type Form(status) {
  Form(email: String, name: String)
}

pub fn validate(form: Form(Unvalidated)) -> Result(Form(Validated), String) {
  case string.contains(form.email, "@") {
    True -> Ok(Form(email: form.email, name: form.name))
    False -> Error("Invalid email")
  }
}

pub fn submit(form: Form(Validated)) -> String {
  // This function can ONLY receive a validated form!
  "Submitted: " <> form.name
}
```

Same pattern as in Elm — the phantom type parameter exists only at compile time.

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Type variables | `a`, `b` (lowercase) | `a`, `b` (lowercase) |
| Generic type syntax | `Maybe a` | `Option(a)` |
| Special variables | `number`, `comparable` | None — explicit functions |
| Result params | `Result error value` | `Result(value, error)` |
| Maybe/Option | `Just x` / `Nothing` | `Some(x)` / `None` |
| Error constructor | `Err` | `Error` |

## Exercise

Build a generic `Stack` type:

```gleam
import gleam/io
import gleam/int
import gleam/string

pub type Stack(a) {
  Stack(elements: List(a))
}

pub fn new() -> Stack(a) {
  Stack(elements: [])
}

pub fn push(stack: Stack(a), value: a) -> Stack(a) {
  Stack(elements: [value, ..stack.elements])
}

pub fn pop(stack: Stack(a)) -> Result(#(a, Stack(a)), String) {
  case stack.elements {
    [] -> Error("Stack is empty")
    [top, ..rest] -> Ok(#(top, Stack(elements: rest)))
  }
}

pub fn peek(stack: Stack(a)) -> Result(a, String) {
  case stack.elements {
    [] -> Error("Stack is empty")
    [top, ..] -> Ok(top)
  }
}

pub fn size(stack: Stack(a)) -> Int {
  list.length(stack.elements)
}

pub fn main() {
  let stack =
    new()
    |> push(1)
    |> push(2)
    |> push(3)

  // Try popping and printing values!
}
```

Extend with:
1. A `map` function: `fn map(stack: Stack(a), f: fn(a) -> b) -> Stack(b)`
2. A `to_list` function
3. A `from_list` function
