# Day 15: Module System — `pub`, `import`, Qualified Access

## Modules: Similar Goals, Different Mechanics

Both Elm and Gleam have module systems that control what code is visible to
the outside world. The mechanisms are quite different.

## Defining a Module

```gleam
// Gleam: filename IS the module name
// src/math/vector.gleam → module "math/vector"

pub fn add(a: #(Float, Float), b: #(Float, Float)) -> #(Float, Float) {
  #(a.0 +. b.0, a.1 +. b.1)
}

fn helper() {  // Private — no pub
  // ...
}
```

```elm
-- Elm: explicit module declaration
module Math.Vector exposing (add)

add : (Float, Float) -> (Float, Float) -> (Float, Float)
add (ax, ay) (bx, by) = (ax + bx, ay + by)

helper = -- Private, not in exposing list
```

**Key difference:** Gleam determines the module name from the file path.
No `module` declaration needed. Elm requires an explicit `module X exposing (...)`.

## Visibility with `pub`

In Gleam, every function, type, and constant is **private by default**. Add
`pub` to make it public:

```gleam
// Public function
pub fn greet(name: String) -> String { ... }

// Private function (no pub)
fn format_name(name: String) -> String { ... }

// Public type with public constructors
pub type Color {
  Red
  Green
  Blue
}

// Public type with HIDDEN constructors (opaque)
pub opaque type Email {
  Email(String)
}

// Public constant
pub const max_retries = 3

// Private constant
const internal_limit = 100
```

In Elm, visibility is controlled by `exposing`:
```elm
module MyModule exposing (Color(..), greet, Email, maxRetries)
-- Color(..) exposes constructors, Email without (..) is opaque
```

## Importing

```gleam
// Gleam: qualified by default (like Elm!)
import gleam/list
list.map([1, 2], fn(x) { x * 2 })

// Rename the module
import gleam/string as str
str.uppercase("hello")

// Import specific values/types to use unqualified
import gleam/option.{type Option, Some, None}
let x: Option(Int) = Some(5)
```

```elm
-- Elm
import List
List.map (\x -> x * 2) [1, 2]

-- Expose specific values
import Maybe exposing (Maybe(..))
```

**Key similarity:** Both languages default to qualified access. You write
`list.map` (Gleam) or `List.map` (Elm), not just `map`.

**Key difference:** Gleam uses `import module.{value}` to selectively unqualify.
Elm uses `import Module exposing (value)`.

## Importing Types vs Values

```gleam
// Import just the type (for annotations)
import gleam/option.{type Option}
// Now you can write Option(Int) without the gleam/option prefix

// Import constructors too
import gleam/option.{type Option, Some, None}

// The `type` keyword distinguishes type imports from value imports
```

## File Structure

```
src/
├── app.gleam              → module "app"
├── app/
│   ├── router.gleam       → module "app/router"
│   └── handler.gleam      → module "app/handler"
└── utils/
    └── string_utils.gleam → module "utils/string_utils"
```

Elm uses dots: `App.Router`. Gleam uses slashes: `app/router`.

```gleam
import app/router
import utils/string_utils

pub fn main() {
  router.handle_request(request)
}
```

## Internal Modules

Gleam has a convention: modules inside an `internal/` directory are considered
private to the package. They can be imported within the package but not by
external consumers.

```
src/
├── my_lib.gleam
└── my_lib/
    └── internal/
        └── parser.gleam  → usable within package, not by consumers
```

Elm doesn't have this — all exposed modules are public.

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Module declaration | `module Foo exposing (...)` | Inferred from filename |
| Public by default | No (must expose) | No (must use `pub`) |
| Qualified access | `Module.function` | `module.function` |
| Selective import | `exposing (foo, bar)` | `.{foo, bar}` |
| Import type | `exposing (MyType(..))` | `.{type MyType, Constructor}` |
| Opaque type | `exposing (MyType)` no `(..)` | `pub opaque type` |
| Module naming | `Dot.Separated` | `slash/separated` |
| Rename import | Not supported | `import x as y` |

## Exercise

Create a small multi-module project:

```
src/
├── main.gleam
├── models/
│   ├── user.gleam
│   └── post.gleam
└── utils/
    └── validation.gleam
```

1. `models/user.gleam`: Define a `User` type with an opaque `Email` type
2. `models/post.gleam`: Define a `Post` type that references `User`
3. `utils/validation.gleam`: Validation functions used by both models
4. `main.gleam`: Import and use everything

Focus on getting the imports and visibility right!
