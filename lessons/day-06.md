# Day 6: Records vs Labelled Constructors

## The Biggest Mental Shift

In Elm, records are a fundamental, distinct concept. You use them everywhere:
for models, for messages, for any structured data. Gleam doesn't have records
as a separate concept. Instead, it uses **custom types with labelled fields**.

## Elm Records

```elm
-- Elm: records are structural types
type alias User =
    { name : String
    , email : String
    , age : Int
    }

-- Created with record syntax:
alice = { name = "Alice", email = "alice@example.com", age = 30 }

-- Accessed with dot notation:
alice.name  -- "Alice"

-- Updated with record update syntax:
olderAlice = { alice | age = 31 }

-- Record accessor functions:
.name alice  -- "Alice"
List.map .name [alice, bob]  -- ["Alice", "Bob"]
```

## Gleam's Approach

```gleam
// Gleam: single-constructor custom types with labels
pub type User {
  User(name: String, email: String, age: Int)
}

// Created with the constructor:
let alice = User(name: "Alice", email: "alice@example.com", age: 30)

// Accessed with dot notation:
alice.name  // "Alice"

// Updated with spread syntax:
let older_alice = User(..alice, age: 31)

// No accessor functions — use anonymous functions:
list.map(users, fn(u) { u.name })
```

## Key Differences

### 1. No Structural Typing

Elm records are **structural** — any record with a `name` field can be
passed to a function that expects `{ a | name : String }`:

```elm
-- Elm: works with ANY record that has a .name field
getName : { a | name : String } -> String
getName record = record.name

-- Works with User, Pet, Company — anything with .name
```

Gleam types are **nominal** — a `User` is a `User`, period:

```gleam
// Gleam: only works with User
pub fn get_name(user: User) -> String {
  user.name
}

// Won't accept a Pet even if it also has a .name field
```

**This is a real trade-off.** Elm's extensible records are more flexible.
Gleam's approach is simpler and more explicit.

### 2. Record Update Syntax

```gleam
// Gleam: spread with ..
let updated = User(..alice, age: 31, email: "new@example.com")
```

```elm
-- Elm: pipe with |
updated = { alice | age = 31, email = "new@example.com" }
```

Both work the same way — create a new value with some fields changed.
Gleam uses `..` spread, Elm uses `|` pipe.

### 3. No Accessor Functions

Elm auto-generates `.fieldName` accessor functions. Gleam doesn't. You'll write
slightly more verbose mapping code, but it's always clear what's happening.

```gleam
// Instead of Elm's: List.map .name users
list.map(users, fn(user) { user.name })
```

### 4. Multiple Constructors

Since Gleam "records" are just custom types, you can have multiple constructors:

```gleam
pub type Shape {
  Circle(x: Float, y: Float, radius: Float)
  Rectangle(x: Float, y: Float, width: Float, height: Float)
}

// Both have .x and .y fields accessible with dot notation!
let s = Circle(x: 0.0, y: 0.0, radius: 5.0)
s.x  // 0.0
```

If all constructors of a type share a field name and type, you can access
that field directly. This is something Elm can't do.

## Patterns for Record-Like Usage

### The "Smart Constructor" Pattern

```gleam
pub opaque type Email {
  Email(value: String)
}

pub fn new(raw: String) -> Result(Email, String) {
  case string.contains(raw, "@") {
    True -> Ok(Email(value: raw))
    False -> Error("Invalid email: " <> raw)
  }
}

pub fn to_string(email: Email) -> String {
  email.value
}
```

This is the same pattern you'd use in Elm with opaque types!

### Nested "Records"

```gleam
pub type Address {
  Address(street: String, city: String, zip: String)
}

pub type User {
  User(name: String, age: Int, address: Address)
}

let user = User(
  name: "Alice",
  age: 30,
  address: Address(street: "123 Main", city: "Portland", zip: "97201"),
)

// Nested access:
user.address.city  // "Portland"

// Nested update (slightly more verbose than Elm):
let moved = User(..user, address: Address(..user.address, city: "Seattle"))
```

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| "Record" definition | `type alias Foo = { ... }` | `type Foo { Foo(...) }` |
| Structural typing | Yes (`{ a \| name : String }`) | No (nominal only) |
| Field access | `.field` and `record.field` | `value.field` |
| Update syntax | `{ r \| field = val }` | `Type(..r, field: val)` |
| Accessor functions | Auto-generated `.field` | Not available |
| Multiple constructors with fields | Not possible | Yes |

## Exercise

Convert this Elm model to Gleam:

```elm
type alias Model =
    { todos : List Todo
    , filter : Filter
    , nextId : Int
    }

type alias Todo =
    { id : Int
    , text : String
    , completed : Bool
    }

type Filter
    = All
    | Active
    | Completed
```

Then implement:
1. A `new_model` function that creates an empty model
2. An `add_todo` function that adds a todo and increments `nextId`
3. A `toggle_todo` function that flips a todo's `completed` by `id`
4. A `filtered_todos` function that applies the filter
