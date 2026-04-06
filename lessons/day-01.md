# Day 1: Hello Gleam — Setup & First Program

## The Elm Parallel

Remember `elm init`? It created an `elm.json` and a `src/` directory, and you were
off to the races. Gleam's setup is just as smooth.

## Setting Up

```sh
# Install Gleam (macOS)
brew install gleam

# Or see https://gleam.run/getting-started/installing/ for other platforms

# Create a new project
gleam new hello_gleam
cd hello_gleam
```

This creates:

```
hello_gleam/
├── gleam.toml        # Like elm.json — project config
├── src/
│   └── hello_gleam.gleam   # Your main module
└── test/
    └── hello_gleam_test.gleam
```

**Elm comparison:** `gleam.toml` is your `elm.json`. But notice — Gleam gives you
a `test/` directory out of the box. Elm has no built-in test story; Gleam does.

## Your First Module

```gleam
// src/hello_gleam.gleam
import gleam/io

pub fn main() {
  io.println("Hello from Gleam!")
}
```

**Elm comparison:**

```elm
-- src/Main.elm
module Main exposing (main)

import Html exposing (text)

main =
    text "Hello from Elm!"
```

Key differences to notice:
- `//` comments instead of `--`
- `pub fn` instead of exposing in the module declaration
- `import gleam/io` — no `exposing` clause needed (qualified access by default)
- Gleam has a `main` function that just runs — no need for `Browser.sandbox` or any architecture

## Run It

```sh
gleam run
# Output: Hello from Gleam!
```

**Elm comparison:** `elm reactor` starts a dev server; `gleam run` just... runs your program.
Gleam is not browser-first. It runs on the BEAM (Erlang VM) by default.

## Build It

```sh
gleam build
```

This compiles your Gleam to Erlang (by default) in `build/`.

## Key Takeaways

| Elm | Gleam |
|-----|-------|
| `elm init` | `gleam new project_name` |
| `elm.json` | `gleam.toml` |
| `elm make` | `gleam build` |
| `elm reactor` | `gleam run` |
| Compiles to JavaScript | Compiles to Erlang (or JavaScript!) |
| Browser-first | Server-first |
| `-- comment` | `// comment` |

## Exercise

1. Install Gleam on your machine
2. Run `gleam new hello_gleam && cd hello_gleam`
3. Modify `src/hello_gleam.gleam` to print your name
4. Run it with `gleam run`
5. Try `gleam test` — it should run the generated test

## Bonus: REPL

Gleam doesn't have a REPL like `elm repl` (yet). Instead, use `gleam run` as
your feedback loop, or try the [Gleam Playground](https://playground.gleam.run/).

---
