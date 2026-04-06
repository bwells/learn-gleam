# Day 3: Functions & the Pipe Operator

## Functions: Almost the Same, But With Braces

If you can write Elm functions, you can write Gleam functions. The main
differences are syntactic.

## Named Functions

```gleam
// Gleam
pub fn add(a: Int, b: Int) -> Int {
  a + b
}
```

```elm
-- Elm
add : Int -> Int -> Int
add a b =
    a + b
```

**Differences:**
- Gleam uses `fn` keyword and curly braces `{}`
- Parameters have inline type annotations
- Return type follows `->`
- `pub` makes it public (vs Elm's `exposing`)
- The last expression is the return value (no `return` keyword — just like Elm!)

## No Currying!

This is the **biggest functional difference** from Elm.

```elm
-- Elm: all functions are curried
add : Int -> Int -> Int
add a b = a + b

addFive = add 5       -- Partial application, returns a function
addFive 3              -- 8
```

```gleam
// Gleam: functions are NOT curried
pub fn add(a: Int, b: Int) -> Int {
  a + b
}

// let add_five = add(5)  // Error! add expects 2 arguments
// Instead, use an anonymous function:
let add_five = fn(b) { add(5, b) }
add_five(3)  // 8
```

**This is a big mental shift.** In Elm, every function is automatically curried.
In Gleam, you must explicitly create partial applications with anonymous functions.

## Anonymous Functions

```gleam
// Gleam
let double = fn(x) { x * 2 }
double(5)  // 10
```

```elm
-- Elm
double = \x -> x * 2
double 5  -- 10
```

**Syntax difference:** `fn(x) { body }` instead of `\x -> body`.

## The Pipe Operator `|>`

This works almost identically to Elm!

```gleam
// Gleam
import gleam/string
import gleam/list

pub fn format_names(names: List(String)) -> String {
  names
  |> list.map(string.uppercase)
  |> list.sort(string.compare)
  |> string.join(", ")
}
```

```elm
-- Elm
formatNames : List String -> String
formatNames names =
    names
        |> List.map String.toUpper
        |> List.sort
        |> String.join ", "
```

**Key difference:** Because Gleam doesn't curry, the pipe feeds into the
**first argument** of the next function. Elm also pipes to the last argument
of partially applied functions, but since everything is curried, it feels
different.

In Gleam, `x |> f(y)` becomes `f(x, y)`. The piped value goes first.

## Labelled Arguments

Gleam has a feature Elm doesn't: **labelled arguments**.

```gleam
pub fn replace(
  in string: String,
  each pattern: String,
  with replacement: String,
) -> String {
  // ...
}

// Call with labels (order doesn't matter for labelled args):
replace(in: "hello world", each: "world", with: "gleam")
replace(each: "world", with: "gleam", in: "hello world")  // Same!
```

Elm doesn't have this — you'd use a record for named parameters, or just
remember argument order.

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Function syntax | `f a b = ...` | `fn f(a, b) { ... }` |
| Currying | Automatic | Not supported |
| Partial application | Free with currying | Manual with `fn` |
| Anonymous functions | `\x -> x + 1` | `fn(x) { x + 1 }` |
| Pipe operator | `\|> f` (last arg) | `\|> f()` (first arg) |
| Labelled arguments | Not available | Supported |
| Return | Last expression | Last expression |

## Exercise

```gleam
import gleam/io
import gleam/int
import gleam/list
import gleam/string

pub fn main() {
  // 1. Write a function that takes a list of ints and returns their sum
  let numbers = [1, 2, 3, 4, 5]
  io.println("Sum: " <> int.to_string(sum(numbers)))

  // 2. Use pipes to transform a string
  let result =
    "hello world"
    |> string.uppercase
    |> string.replace(each: " ", with: "-")
  io.println(result)  // "HELLO-WORLD"

  // 3. Create an anonymous function and use it with list.map
  let doubled = list.map(numbers, fn(x) { x * 2 })
  io.println("Doubled: " <> string.inspect(doubled))
}

pub fn sum(numbers: List(Int)) -> Int {
  list.fold(numbers, 0, fn(acc, x) { acc + x })
}
```

Try it! Then experiment:
1. Try to partially apply `add(5)` — what error do you get?
2. Rewrite it with an anonymous function wrapper
3. Try reordering labelled arguments in `string.replace`
