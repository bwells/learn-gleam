# Day 16: Package Management — Hex vs Elm Packages

Gleam uses Hex (shared with Erlang/Elixir). `gleam add gleam_json` vs `elm install elm/json`. Gleam uses semantic version ranges in `gleam.toml`; Elm pins exact versions. Gleam has separate dev dependencies (`gleam add --dev`). Lock file is `manifest.toml`.

| Purpose | Elm | Gleam |
|---------|-----|-------|
| JSON | `elm/json` | `gleam_json` |
| HTTP client | `elm/http` | `gleam_httpc` |
| Web framework | `elm/browser` | `lustre` (frontend) / `wisp` (backend) |
| Testing | `elm-explorations/test` | `gleeunit` / `startest` |
| Time | `elm/time` | `birl` |

Key differences: Gleam accesses the entire BEAM ecosystem via FFI; Elm's ecosystem is self-contained. Elm enforces semver at the type level; Gleam follows it by convention.

## Exercise

Create a project, add `gleam_json` and `gleam_http`, and build a simple JSON object.
