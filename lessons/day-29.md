# Day 29: Architecture Patterns — Life Without TEA

Gleam doesn't prescribe an architecture. Choose based on your problem:

1. **Request/Response** (web APIs) — each request is independent, like a single TEA update
2. **Actor-Based State** (OTP) — each actor is a mini TEA app without the view
3. **Pipeline/Transform** (data processing) — pure function chains, most Elm-like
4. **Supervision Trees** (fault tolerance) — automatic restart on crash
5. **Lustre** (frontend) — actual TEA in Gleam

| Elm Pattern | Gleam Equivalent |
|-------------|-----------------|
| Model | Actor state / Database |
| Msg | Actor messages / HTTP requests |
| Update | Actor handler / Request handler |
| View | JSON response / HTML template |
| Cmd | Direct side effects / Actor messages |
| init | Actor start / Server start |

The "Context" pattern threads dependencies (db, cache, config) through your app — like threading your Elm Model through everything.

## Exercise

Design (on paper) the architecture for a real-time chat application using actors.
