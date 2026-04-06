# Day 11: The `use` Expression — Gleam's Secret Weapon

## Something Elm Doesn't Have

This is the most important new concept in this entire curriculum. Gleam's `use`
expression has no Elm equivalent, and it fundamentally changes how you write
code that chains operations.

## The Problem

In Elm, chaining `Result` values gets deeply nested:

```elm
-- Elm: the nesting problem
createUser rawEmail rawAge =
    case validateEmail rawEmail of
        Err e -> Err e
        Ok email ->
            case String.toInt rawAge of
                Nothing -> Err "Invalid age"
                Just age ->
                    case validateAge age of
                        Err e -> Err e
                        Ok validAge -> Ok (User email validAge)
```

## The `use` Solution

```gleam
pub fn create_user(raw_email: String, raw_age: String) -> Result(User, String) {
  use email <- result.try(validate_email(raw_email))
  use age <- result.try(
    int.parse(raw_age) |> result.replace_error("Invalid age")
  )
  use valid_age <- result.try(validate_age(age))
  Ok(User(email: email, age: valid_age))
}
```

Flat. Readable. Sequential. No nesting.

## How `use` Works

`use` is syntactic sugar for callback functions. This:

```gleam
use x <- some_function(arg)
rest_of_code_using(x)
```

Desugars to:

```gleam
some_function(arg, fn(x) {
  rest_of_code_using(x)
})
```

That's it! `use` takes the **rest of the function** and passes it as the
**last argument** (a callback) to the function on the right side of `<-`.

## Why This Is Powerful

### With Result (most common)

`use value <- result.try(some_result)` means:
- If `some_result` is `Ok(x)`, bind `x` to `value` and continue
- If `some_result` is `Error(e)`, short-circuit and return `Error(e)`

### With Option

```gleam
pub fn full_name(first: Option(String), last: Option(String)) -> Option(String) {
  use f <- option.then(first)
  use l <- option.then(last)
  Some(f <> " " <> l)
}
```

### With List (like list comprehensions!)

```gleam
let pairs = {
  use x <- list.flat_map([1, 2, 3])
  use y <- list.map(["a", "b"])
  #(x, y)
}
// [#(1, "a"), #(1, "b"), #(2, "a"), #(2, "b"), #(3, "a"), #(3, "b")]
```

### With Bool (early returns!)

```gleam
import gleam/bool

pub fn process(value: Int) -> Result(Int, String) {
  use <- bool.guard(when: value < 0, return: Error("negative"))
  use <- bool.guard(when: value > 100, return: Error("too large"))
  Ok(value * 2)
}
```

## Key Takeaways

- `use x <- f(args)` is sugar for `f(args, fn(x) { ... })`
- Most commonly used with `result.try` for error handling chains
- Also useful with `option.then`, `list.flat_map`, `bool.guard`
- Eliminates the "pyramid of doom" nesting problem
- Elm has no equivalent — this is genuinely new

## Exercise

Refactor nested `case` validation code to use `use`, `result.try`, and `bool.guard`
to make it flat and readable.
