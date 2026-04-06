# Day 4: Custom Types

## Elm's Best Feature, Gleam Has It Too

Custom types (algebraic data types / tagged unions) are the heart of both
languages. The good news: they work almost identically.

## Defining Custom Types

```gleam
// Gleam
pub type Color {
  Red
  Green
  Blue
  Custom(r: Int, g: Int, b: Int)
}
```

```elm
-- Elm
type Color
    = Red
    | Green
    | Blue
    | Custom Int Int Int
```

**Differences:**
- Gleam uses `{ }` braces instead of `=` and `|`
- Gleam constructors can have **labelled fields** (like `r:`, `g:`, `b:`)
- `pub type` exposes the type; `pub type` with `pub` constructors exposes constructors too (more on this in the modules lesson)

## Using Custom Types

```gleam
let color = Custom(r: 255, g: 128, b: 0)
let simple = Red
```

```elm
color = Custom 255 128 0
simple = Red
```

**Differences:**
- Gleam uses parentheses for constructor arguments: `Custom(255, 128, 0)`
- Elm uses spaces: `Custom 255 128 0`
- Gleam supports labels: `Custom(r: 255, g: 128, b: 0)`

## Pattern Matching on Custom Types

```gleam
pub fn to_hex(color: Color) -> String {
  case color {
    Red -> "#FF0000"
    Green -> "#00FF00"
    Blue -> "#0000FF"
    Custom(r:, g:, b:) -> {
      "#" <> int_to_hex(r) <> int_to_hex(g) <> int_to_hex(b)
    }
  }
}
```

```elm
toHex : Color -> String
toHex color =
    case color of
        Red -> "#FF0000"
        Green -> "#00FF00"
        Blue -> "#0000FF"
        Custom r g b ->
            "#" ++ intToHex r ++ intToHex g ++ intToHex b
```

Almost identical! Notice:
- `case value {` vs `case value of`
- `->` on the same line in both
- Destructuring syntax differs slightly

## Type Aliases? Nope.

Elm has `type alias`:

```elm
type alias User =
    { name : String
    , age : Int
    }
```

Gleam doesn't have type aliases. Instead, you use a custom type with a single
constructor:

```gleam
pub type User {
  User(name: String, age: Int)
}
```

This is actually closer to how it works under the hood in Elm too. The
difference is Gleam's version creates an explicit constructor function.

```gleam
let user = User(name: "Alice", age: 30)
// Access fields:
user.name   // "Alice"
user.age    // 30
```

**Key insight:** In Gleam, a custom type with one constructor and labelled
fields IS your "record type." You access fields with dot notation, just like
Elm records.

## Opaque Types

Both languages support opaque types (exposed type, hidden constructors):

```gleam
// Gleam — don't use `pub` on constructors
pub opaque type Email {
  Email(String)
}

pub fn new(value: String) -> Result(Email, String) {
  case string.contains(value, "@") {
    True -> Ok(Email(value))
    False -> Error("Invalid email")
  }
}
```

```elm
-- Elm — expose the type but not the constructor
module Email exposing (Email, new)

type Email = Email String
```

Same pattern, different syntax.

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Define type | `type Color = Red \| Blue` | `type Color { Red Blue }` |
| Constructor args | `Custom 1 2 3` | `Custom(1, 2, 3)` |
| Labelled fields | Not on constructors | `Custom(x: 1, y: 2)` |
| Type alias / record | `type alias Foo = { ... }` | Single-constructor type with labels |
| Field access | `user.name` | `user.name` |
| Opaque types | Module `exposing` control | `pub opaque type` |

## Exercise

Model a simple todo item system:

```gleam
import gleam/io

pub type Priority {
  Low
  Medium
  High
}

pub type TodoItem {
  TodoItem(title: String, priority: Priority, done: Bool)
}

pub fn describe(item: TodoItem) -> String {
  let priority_label = case item.priority {
    Low -> "[Low]"
    Medium -> "[Med]"
    High -> "[HIGH]"
  }
  let status = case item.done {
    True -> " (done)"
    False -> ""
  }
  priority_label <> " " <> item.title <> status
}

pub fn main() {
  let items = [
    TodoItem(title: "Learn Gleam", priority: High, done: False),
    TodoItem(title: "Buy groceries", priority: Low, done: True),
  ]

  // Try: use list.map and io.println to print each item's description
}
```

Extend this with:
1. A `DueDate` type (today, tomorrow, or a specific date string)
2. Add `due` as a field on `TodoItem`
3. Update `describe` to include the due date
