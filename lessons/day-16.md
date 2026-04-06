# Day 16: Package Management — Hex vs Elm Packages

## Different Ecosystems, Same Idea

Elm has its own package registry at package.elm-lang.org. Gleam uses **Hex**,
the package manager shared with Erlang and Elixir.

## Adding Dependencies

```sh
# Gleam
gleam add gleam_json
gleam add lustre       # A frontend framework

# Elm
elm install elm/json
elm install mdgriffith/elm-ui
```

Both modify the project config file:

```toml
# gleam.toml
[dependencies]
gleam_stdlib = ">= 0.44.0 and < 2.0.0"
gleam_json = ">= 2.0.0 and < 3.0.0"
```

```json
// elm.json
"dependencies": {
    "elm/json": "1.1.3",
    "elm/core": "1.0.5"
}
```

**Gleam uses semantic version ranges** by default. Elm pins exact versions.

## Dev Dependencies

```sh
# Gleam — separate dev dependencies
gleam add --dev gleeunit
```

```toml
# gleam.toml
[dev-dependencies]
gleeunit = ">= 1.0.0 and < 2.0.0"
```

Elm doesn't distinguish dev/prod dependencies in `elm.json`.

## Lock Files

Gleam generates a `manifest.toml` lock file (like `package-lock.json`).
Elm generates `elm-stuff/` with cached builds. Both ensure reproducible builds.

## Finding Packages

- **Gleam:** [hex.pm](https://hex.pm) — search for packages tagged "gleam"
- **Gleam:** [packages.gleam.run](https://packages.gleam.run) — Gleam-specific package search
- **Elm:** [package.elm-lang.org](https://package.elm-lang.org)

## Popular Packages Compared

| Purpose | Elm | Gleam |
|---------|-----|-------|
| JSON | `elm/json` (core) | `gleam_json` |
| HTTP client | `elm/http` | `gleam_httpc` |
| HTTP types | `elm/http` | `gleam_http` |
| Web framework | `elm/browser` | `lustre` (frontend) / `wisp` (backend) |
| Testing | `elm-explorations/test` | `gleeunit` / `startest` |
| Time | `elm/time` | `birl` |
| UUID | Community | `gleam_uuid` |
| Regex | `elm/regex` | `gleam_regexp` |

## The gleam.toml File

```toml
name = "my_project"
version = "1.0.0"
target = "erlang"  # or "javascript"

# Optional metadata
description = "My cool project"
licences = ["MIT"]
repository = { type = "github", user = "me", repo = "my_project" }

[dependencies]
gleam_stdlib = ">= 0.44.0 and < 2.0.0"
gleam_json = ">= 2.0.0 and < 3.0.0"

[dev-dependencies]
gleeunit = ">= 1.0.0 and < 2.0.0"
```

## Dual-Target Packages

Some Gleam packages work on BOTH Erlang and JavaScript targets. The package
docs will tell you. This is unique to Gleam — Elm only targets JavaScript.

## Key Differences from Elm

1. **Larger ecosystem:** Hex has thousands of Erlang/Elixir packages you can
   use from Gleam (via FFI). Elm's ecosystem is self-contained.

2. **No enforced semver:** Elm enforces semantic versioning at the type level.
   Gleam/Hex follows semver by convention but doesn't enforce it.

3. **No enforced documentation:** Elm requires docs for published packages.
   Gleam encourages but doesn't require them.

4. **Interop packages:** Gleam packages can wrap Erlang/Elixir libraries,
   giving you access to battle-tested code.

## Exercise

1. Create a new project: `gleam new package_practice`
2. Add these dependencies:
   ```sh
   gleam add gleam_json
   gleam add gleam_http
   gleam add --dev gleeunit
   ```
3. Look at the generated `gleam.toml` and `manifest.toml`
4. Import and use `gleam/json` in your main module:

```gleam
import gleam/io
import gleam/json

pub fn main() {
  let data = json.object([
    #("name", json.string("Alice")),
    #("age", json.int(30)),
    #("active", json.bool(True)),
  ])
  io.println(json.to_string(data))
}
```

5. Browse [packages.gleam.run](https://packages.gleam.run) and find a package
   that interests you. Add it and try it out!
