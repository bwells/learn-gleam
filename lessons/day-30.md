# Day 30: Where to Go Next & Community

## Congratulations!

You've completed the 30-day Gleam for Elm Devs program. Let's review what
you've learned and chart a path forward.

## What You Now Know

### Week 1: Foundations
- Gleam's syntax and how it maps to Elm
- Types, functions, pattern matching, custom types
- The pipe operator and labelled arguments
- No currying — and why that's OK

### Week 2: Type System Deep Dive
- Generics, Result, Option
- The `use` expression — Gleam's most powerful feature
- Lists, Dicts, Tuples, and more
- Error handling pipelines

### Week 3: Ecosystem
- Module system and visibility
- Package management with Hex
- Testing with gleeunit
- JSON encoding/decoding
- Strings and bit arrays

### Week 4: The BEAM
- The BEAM runtime and why it matters
- OTP actors and concurrency
- Erlang/Elixir interop
- HTTP servers with Wisp
- Architecture patterns

## Your Elm <-> Gleam Cheat Sheet

| Elm | Gleam |
|-----|-------|
| `elm init` | `gleam new` |
| `elm make` | `gleam build` |
| `elm reactor` | `gleam run` |
| `elm.json` | `gleam.toml` |
| `Maybe a` | `Option(a)` |
| `Just x` | `Some(x)` |
| `Nothing` | `None` |
| `Result err val` | `Result(val, err)` |
| `Err e` | `Error(e)` |
| `type alias` | Single-constructor type |
| `\x -> x + 1` | `fn(x) { x + 1 }` |
| `++` (strings) | `<>` |
| `::` (cons) | `[x, ..xs]` |
| `case x of` | `case x {` |
| `let x = 1 in` | `let x = 1` |
| `camelCase` | `snake_case` |
| `exposing` | `pub` |
| `Cmd` | Direct effects / `Effect` in Lustre |
| `Sub` | Process messages / WebSockets |
| `Debug.todo` | `panic` / `todo` |
| `--` comments | `//` comments |

## Where to Go Next

### 1. Official Resources
- **[Gleam Language Tour](https://tour.gleam.run/)** — Interactive tutorial
- **[Gleam Documentation](https://gleam.run/documentation/)** — Reference
- **[Gleam Standard Library](https://hexdocs.pm/gleam_stdlib/)** — API docs
- **[Gleam Packages](https://packages.gleam.run/)** — Package search

### 2. Build Something Real

**Idea 1: Full-Stack App**
- Gleam backend (Wisp) + Gleam frontend (Lustre)
- Share types between frontend and backend
- This is the dream Elm developers always wanted!

**Idea 2: CLI Tool**
- Build a command-line tool in Gleam
- Parse arguments, read files, produce output
- Try `gleam_community/ansi` for colored output

**Idea 3: Discord/Slack Bot**
- Use Gleam's HTTP client and WebSocket support
- Actors manage bot state
- Good practice for real-time communication

**Idea 4: Data Pipeline**
- Parse CSV/JSON, transform, output
- Use Gleam's pipeline style
- Most "Elm-like" project

### 3. Study the Ecosystem

- **[Wisp](https://github.com/gleam-wisp/wisp)** — Web framework
- **[Lustre](https://github.com/lustre-labs/lustre)** — Frontend framework (TEA!)
- **[Mist](https://github.com/rawhat/mist)** — HTTP server
- **[Sqlight](https://github.com/lpil/sqlight)** — SQLite bindings
- **[Glen](https://github.com/MystPi/glen)** — Lightweight web framework
- **[Gleam OTP](https://github.com/gleam-lang/otp)** — Actor framework

### 4. Community

- **[Discord](https://discord.gg/Fm8Pwmy)** — Active, friendly community
- **[GitHub](https://github.com/gleam-lang)** — Language and ecosystem repos
- **[Awesome Gleam](https://github.com/gleam-lang/awesome-gleam)** — Curated resources

### 5. Deepen Your BEAM Knowledge

If you want to go deeper into BEAM concepts:
- "Designing for Scalability with Erlang/OTP" by Cesarini & Vinoski
- "Programming Erlang" by Joe Armstrong
- "Elixir in Action" by Sasa Juric (Elixir, but the OTP concepts transfer)

## A Note on the Journey

Coming from Elm, you already have the most important foundation: **thinking
in types**. You know how to model your domain with custom types, handle
errors with Result, and build pipelines of pure functions.

What Gleam adds is a **new world of capabilities**: concurrency, fault
tolerance, distribution, and a massive ecosystem of battle-tested libraries.
Your Elm instincts — type safety, immutability, pure functions — translate
directly. You're not starting over; you're expanding.

## Thank You

You spent 30 days learning a new language. That takes commitment. Now go
build something with it.

Happy hacking!
