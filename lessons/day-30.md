# Day 30: Where to Go Next & Community

## Congratulations!

You've completed the 30-day Gleam for Elm Devs program.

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
| `camelCase` | `snake_case` |
| `exposing` | `pub` |
| `Cmd` | Direct effects / `Effect` in Lustre |
| `--` comments | `//` comments |

## Where to Go Next

- [Gleam Language Tour](https://tour.gleam.run/) — Interactive tutorial
- [Gleam Documentation](https://gleam.run/documentation/) — Reference
- [Gleam Standard Library](https://hexdocs.pm/gleam_stdlib/) — API docs
- [Gleam Packages](https://packages.gleam.run/) — Package search

**Build Ideas:** Full-stack app (Wisp + Lustre), CLI tool, Discord bot, data pipeline.

**Key Libraries:** Wisp (web), Lustre (frontend/TEA), Mist (HTTP server), Sqlight (SQLite), Gleam OTP (actors).

**Community:** [Discord](https://discord.gg/Fm8Pwmy), [GitHub](https://github.com/gleam-lang), [Awesome Gleam](https://github.com/gleam-lang/awesome-gleam).

**BEAM Books:** "Designing for Scalability with Erlang/OTP", "Programming Erlang" by Joe Armstrong, "Elixir in Action" by Sasa Juric.

Your Elm instincts — type safety, immutability, pure functions — translate directly. You're not starting over; you're expanding. Happy hacking!
