# Day 24: Erlang/Elixir Interop

Like Elm's ports but more powerful. Gleam uses FFI with `@external` for direct function calls to Erlang/Elixir. Use `Dynamic` type (like `Json.Decode.Value`) for unknown return types. Can also target JavaScript with the same mechanism.

```gleam
@external(erlang, "erlang", "system_time")
pub fn system_time() -> Int

// Dual-target:
@external(erlang, "my_ffi", "get_time")
@external(javascript, "./my_ffi.mjs", "get_time")
pub fn get_time() -> Int
```

| Concept | Elm | Gleam |
|---------|-----|-------|
| Interop mechanism | Ports (async) | FFI (direct calls) |
| Type safety | Ports are typed | Annotations trusted, use Dynamic |
| Scope | JS only | Erlang + JS |
| Erlang ecosystem | Not accessible | Fully accessible |

## Exercise

Wrap Erlang standard library functions (system time, env variables) with safe Gleam APIs.
