# Day 24: Erlang/Elixir Interop

## Like Elm's Ports, But Way More Powerful

Elm communicates with JavaScript through ports — a typed boundary layer.
Gleam communicates with Erlang/Elixir through FFI (Foreign Function Interface),
which is more direct and more capable.

## Elm Ports vs Gleam FFI

```elm
-- Elm: ports are one-way typed channels
port sendToJS : String -> Cmd msg
port receiveFromJS : (String -> msg) -> Sub msg
```

```gleam
// Gleam: directly call Erlang/Elixir functions
@external(erlang, "erlang", "system_time")
pub fn system_time() -> Int
```

**Key difference:** Elm ports are async message passing. Gleam FFI is direct
function calls. Gleam can call any Erlang or Elixir function as if it were
a Gleam function.

## Basic Erlang FFI

### Calling Built-in Erlang Functions

```gleam
// Declare an external function
@external(erlang, "erlang", "system_time")
pub fn system_time() -> Int

// Use it like any Gleam function
pub fn main() {
  let time = system_time()
  io.println("Time: " <> int.to_string(time))
}
```

### Calling Erlang Library Functions

```gleam
// Call :crypto.hash from Erlang's crypto module
@external(erlang, "crypto", "hash")
fn crypto_hash(algorithm: atom, data: BitArray) -> BitArray

// Wrap it in a nice Gleam API
pub fn sha256(data: String) -> BitArray {
  crypto_hash(Sha256, <<data:utf8>>)
}
```

## Writing Erlang FFI Modules

For more complex interop, you write a thin Erlang wrapper:

```erlang
%% src/my_ffi.erl
-module(my_ffi).
-export([read_file/1, sleep/1]).

read_file(Path) ->
    file:read_file(Path).

sleep(Ms) ->
    timer:sleep(Ms).
```

```gleam
// src/my_lib.gleam
@external(erlang, "my_ffi", "read_file")
pub fn read_file(path: String) -> Result(BitArray, dynamic.Dynamic)

@external(erlang, "my_ffi", "sleep")
pub fn sleep(milliseconds: Int) -> Nil
```

## The `Dynamic` Type

When calling Erlang functions, return types might not be known at compile
time. Gleam uses `Dynamic` (similar to Elm's `Json.Decode.Value`):

```gleam
import gleam/dynamic

// Erlang might return anything
@external(erlang, "some_lib", "get_value")
fn raw_get_value(key: String) -> dynamic.Dynamic

// Decode it safely
pub fn get_string_value(key: String) -> Result(String, dynamic.DecodeErrors) {
  raw_get_value(key)
  |> dynamic.string
}
```

**Elm parallel:** This is exactly like `Json.Decode.Value` -> `Json.Decode.string`.
You get an opaque value and decode it into a known type.

## JavaScript FFI (When Targeting JS)

Gleam can also target JavaScript, and the FFI works similarly:

```javascript
// src/my_ffi.mjs
export function get_timestamp() {
  return Date.now();
}

export function random_float() {
  return Math.random();
}
```

```gleam
// src/my_lib.gleam
@external(javascript, "./my_ffi.mjs", "get_timestamp")
pub fn get_timestamp() -> Int

@external(javascript, "./my_ffi.mjs", "random_float")
pub fn random_float() -> Float
```

## Dual-Target FFI

You can provide both Erlang and JavaScript implementations:

```gleam
// Works on both targets!
@external(erlang, "my_ffi", "get_time")
@external(javascript, "./my_ffi.mjs", "get_time")
pub fn get_time() -> Int
```

## Safety Considerations

FFI is an escape hatch from Gleam's type safety — just like Elm's ports:

1. **The compiler trusts your type annotations.** If you say an Erlang function
   returns `String` but it actually returns an atom, you'll get a runtime error.

2. **Use `Dynamic` when unsure.** Decode values just like you'd decode JSON in Elm.

3. **Wrap FFI in safe Gleam APIs.** Expose a clean, typed interface and keep
   the FFI calls internal.

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Interop mechanism | Ports (async) | FFI (direct calls) |
| Type safety | Ports are typed | Annotations trusted, use Dynamic |
| Scope | JS only | Erlang + JS |
| Erlang ecosystem | Not accessible | Fully accessible |
| Complexity | Simple but limited | More powerful but more responsibility |

## Exercise

1. Create a module that wraps some Erlang standard library functions:

```gleam
// src/system.gleam

/// Get the current OS timestamp in seconds
@external(erlang, "os", "system_time")
fn os_system_time(unit: atom) -> Int

/// Wrap it nicely
pub fn now_seconds() -> Int {
  os_system_time(Second)
}

/// Get environment variable
@external(erlang, "os", "getenv")
fn os_getenv(name: String) -> dynamic.Dynamic

pub fn get_env(name: String) -> Result(String, Nil) {
  // Erlang's os:getenv returns false or a charlist
  // You'll need to handle this!
  todo
}
```

2. Try calling an Erlang function and decoding its `Dynamic` result
3. Think about: what Erlang/Elixir libraries would be useful for a project
   you're considering?
