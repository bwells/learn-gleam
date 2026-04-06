# Day 18: Working with JSON (`gleam_json`)

## JSON: A Tale of Two Philosophies

Elm's JSON handling is famously explicit — decoders and encoders everywhere.
Gleam takes a similar approach but with a different API style.

## Elm's Approach (for reference)

```elm
import Json.Decode as D
import Json.Encode as E

type alias User =
    { name : String, age : Int }

decoder : D.Decoder User
decoder =
    D.map2 User
        (D.field "name" D.string)
        (D.field "age" D.int)

encode : User -> E.Value
encode user =
    E.object
        [ ("name", E.string user.name)
        , ("age", E.int user.age)
        ]
```

## Gleam's Approach

First, add the dependency:
```sh
gleam add gleam_json
```

### Encoding (Building JSON)

```gleam
import gleam/json

pub type User {
  User(name: String, age: Int)
}

pub fn encode_user(user: User) -> String {
  json.object([
    #("name", json.string(user.name)),
    #("age", json.int(user.age)),
  ])
  |> json.to_string
}

// encode_user(User("Alice", 30))
// -> {"name":"Alice","age":30}
```

Very similar to Elm's `Json.Encode`! Both build up a JSON value from primitives.

### Decoding (Parsing JSON)

```gleam
import gleam/json
import gleam/dynamic/decode

pub fn user_decoder() -> decode.Decoder(User) {
  decode.into({
    use name <- decode.parameter
    use age <- decode.parameter
    User(name: name, age: age)
  })
  |> decode.field("name", decode.string)
  |> decode.field("age", decode.int)
}

// Usage:
pub fn parse_user(json_string: String) -> Result(User, json.DecodeError) {
  json.parse(json_string, user_decoder())
}
```

### Side by Side

```elm
-- Elm decoder
decoder =
    D.map2 User
        (D.field "name" D.string)
        (D.field "age" D.int)
```

```gleam
// Gleam decoder
fn decoder() {
  decode.into({
    use name <- decode.parameter
    use age <- decode.parameter
    User(name: name, age: age)
  })
  |> decode.field("name", decode.string)
  |> decode.field("age", decode.int)
}
```

**Key differences:**
- Elm uses `map2`, `map3`, etc. for different arities
- Gleam uses `decode.into` with `use` — scales to any number of fields
- Gleam's `use` pattern eliminates the need for `mapN` functions

### Decoding Nested Objects

```gleam
pub type Address {
  Address(city: String, country: String)
}

pub type UserWithAddress {
  UserWithAddress(name: String, address: Address)
}

fn address_decoder() -> decode.Decoder(Address) {
  decode.into({
    use city <- decode.parameter
    use country <- decode.parameter
    Address(city: city, country: country)
  })
  |> decode.field("city", decode.string)
  |> decode.field("country", decode.string)
}

fn user_with_address_decoder() -> decode.Decoder(UserWithAddress) {
  decode.into({
    use name <- decode.parameter
    use address <- decode.parameter
    UserWithAddress(name: name, address: address)
  })
  |> decode.field("name", decode.string)
  |> decode.field("address", address_decoder())
}
```

### Decoding Lists

```gleam
fn users_decoder() -> decode.Decoder(List(User)) {
  decode.list(user_decoder())
}
```

### Optional Fields

```gleam
import gleam/option.{type Option}

pub type Profile {
  Profile(name: String, bio: Option(String))
}

fn profile_decoder() -> decode.Decoder(Profile) {
  decode.into({
    use name <- decode.parameter
    use bio <- decode.parameter
    Profile(name: name, bio: bio)
  })
  |> decode.field("name", decode.string)
  |> decode.optionally("bio", decode.string, option.None)
}
```

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Encode module | `Json.Encode` | `gleam/json` |
| Decode module | `Json.Decode` | `gleam/dynamic/decode` |
| Build object | `E.object [("k", v)]` | `json.object([#("k", v)])` |
| N-field decode | `D.map2`, `D.map3`... | `decode.into` + `use` |
| Field access | `D.field "name" D.string` | `decode.field("name", decode.string)` |
| Optional | `D.maybe` | `decode.optionally` |
| Run decoder | `D.decodeString` | `json.parse` |
| Philosophy | Explicit decoders | Explicit decoders |

Both languages refuse to auto-derive JSON codecs. Both make you write
explicit encoders and decoders. Gleam's `use`-based approach is arguably
more ergonomic for types with many fields.

## Exercise

Build a JSON round-trip for a todo list:

```gleam
import gleam/json
import gleam/dynamic/decode

pub type Todo {
  Todo(id: Int, title: String, done: Bool, tags: List(String))
}

pub fn encode_todo(todo: Todo) -> json.Json {
  // Implement
  todo
}

pub fn todo_decoder() -> decode.Decoder(Todo) {
  // Implement
  todo
}

pub fn encode_todo_list(todos: List(Todo)) -> String {
  // Implement
  todo
}

pub fn decode_todo_list(json_str: String) -> Result(List(Todo), json.DecodeError) {
  // Implement
  todo
}

// Test round-trip:
pub fn main() {
  let todos = [
    Todo(id: 1, title: "Learn Gleam", done: False, tags: ["programming", "learning"]),
    Todo(id: 2, title: "Buy milk", done: True, tags: ["errands"]),
  ]

  let json_str = encode_todo_list(todos)
  io.println(json_str)

  let assert Ok(decoded) = decode_todo_list(json_str)
  // decoded should equal todos!
}
```
