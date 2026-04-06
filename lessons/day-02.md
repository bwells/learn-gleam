# Day 2: Let Bindings & Basic Types

## The Good News

Gleam's basic types will feel very familiar coming from Elm. Both languages are
statically typed, and both refuse to do implicit conversions.

## Basic Types

```gleam
// Gleam
let name = "Alice"          // String
let age = 30                // Int
let height = 1.75           // Float
let is_cool = True          // Bool
```

```elm
-- Elm
name = "Alice"              -- String
age = 30                    -- Int
height = 1.75               -- Float
isCool = True               -- Bool
```

**Differences:**
- Gleam uses `let` for all bindings (Elm uses `let...in` inside functions, or
  top-level declarations)
- Gleam uses `snake_case` for variables (Elm uses `camelCase`)
- Both capitalize `True` and `False`

## Type Annotations

```gleam
// Gleam — annotations go on a separate line above
let name: String = "Alice"
let age: Int = 30
```

```elm
-- Elm — annotations also go above
name : String
name = "Alice"
```

**Key difference:** Gleam's annotations are inline with `let`, while Elm separates
the annotation from the binding. Both are optional — the compiler infers types.

## Immutability

Both languages are fully immutable. Once you bind a value, it never changes.

```gleam
let x = 1
// x = 2  // This won't compile!
```

But Gleam allows **shadowing** (rebinding the same name):

```gleam
let x = 1
let x = x + 1  // This is fine! x is now 2
// The old x is gone
```

**Elm comparison:** Elm does NOT allow shadowing. Gleam does. This is a design
choice — Gleam finds it practical, Elm finds it error-prone. You'll get used to it.

## No Automatic Number Conversion

Both languages refuse to mix `Int` and `Float`:

```gleam
// Gleam
let x = 1 + 2        // Int arithmetic: Ok
let y = 1.0 +. 2.0   // Float arithmetic: Ok (note the dot!)
// let z = 1 + 2.0    // Error! Can't mix.
```

```elm
-- Elm
x = 1 + 2           -- Int arithmetic
y = 1.0 + 2.0       -- Float arithmetic (same operator)
-- z = 1 + 2.0      -- Error in Elm too!
```

**Key difference:** Gleam uses DIFFERENT OPERATORS for float arithmetic: `+.` `-.` `*.` `/.`
Elm uses the same operators but infers the type. Gleam makes it explicit.

## Strings

```gleam
// Gleam
let greeting = "Hello, " <> "world!"   // Concatenation with <>
```

```elm
-- Elm
greeting = "Hello, " ++ "world!"       -- Concatenation with ++
```

**Same idea, different operator:** `<>` in Gleam, `++` in Elm.

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Variable style | `camelCase` | `snake_case` |
| Let bindings | `let x = 1 in ...` | `let x = 1` |
| Shadowing | Not allowed | Allowed |
| Float operators | Same as Int (`+`, `-`) | Different (`+.`, `-.`) |
| String concat | `++` | `<>` |
| Bool values | `True`, `False` | `True`, `False` |
| Type inference | Yes | Yes |

## Exercise

Create a file `src/day02.gleam` in a Gleam project:

```gleam
import gleam/io
import gleam/int
import gleam/float

pub fn main() {
  let name = "your name"
  let birth_year = 1990
  let current_year = 2026
  let age = current_year - birth_year

  // Convert Int to String with int.to_string
  io.println("Hi, " <> name <> "! You are " <> int.to_string(age) <> " years old.")

  // Try float arithmetic
  let height_m = 1.75
  let height_cm = height_m *. 100.0
  io.println("Height: " <> float.to_string(height_cm) <> " cm")
}
```

Run it and experiment with:
1. What happens if you try `1 + 1.0`?
2. What happens if you try to reassign without `let`?
3. Try shadowing a variable — does it work?

---
