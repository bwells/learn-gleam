# Day 29: Architecture Patterns — Life Without TEA

## The Elephant in the Room

Elm gives you The Elm Architecture (TEA) — a single, blessed way to structure
applications. Gleam doesn't prescribe an architecture. This is both liberating
and initially disorienting.

## TEA Recap

```
Elm Architecture:
  Model  -> the state
  View   -> render state to HTML
  Update -> handle messages, return new state + effects
  Cmd    -> side effects
  Sub    -> subscriptions
```

Everything flows through one update loop. There's one Model, one Update, one
source of truth. It's beautiful for UI applications.

## Gleam Doesn't Need TEA (for backend)

On the server, there's no UI to render. The architecture depends on what
you're building:

### Pattern 1: Request/Response (Most Common)

For web services, the pattern is simple:

```
Request -> Router -> Handler -> Response
                      |
                    State (actors/database)
```

```gleam
// Each request is independent — no shared model
fn handle_request(req: Request) -> Response {
  case wisp.path_segments(req) {
    ["api", "users"] -> handle_users(req)
    _ -> wisp.not_found()
  }
}
```

This is like having an `update` function that only handles one message at a
time, with no view.

### Pattern 2: Actor-Based State (OTP)

For stateful services, actors hold state:

```
Actor 1 (user sessions)  <->  Actor 2 (cache)
         |                            |
Actor 3 (database pool)  <->  Actor 4 (metrics)
```

Each actor is like a mini TEA app:
- Has state (like Model)
- Receives messages (like Msg)
- Updates state based on messages (like update)
- No view (it's a server!)

### Pattern 3: Pipeline/Transform

For data processing:

```gleam
pub fn process(input: RawData) -> Result(Output, Error) {
  input
  |> validate
  |> parse
  |> transform
  |> enrich
  |> format
}
```

Pure function pipelines. No state, no actors. This is the most "Elm-like"
pattern — just data transformation.

### Pattern 4: Supervision Trees

For fault-tolerant systems:

```
Supervisor
├── Web Server
├── Database Pool
├── Cache Actor
└── Background Worker
    ├── Email Sender
    └── Cleanup Job
```

Supervisors restart children if they crash. This is the BEAM's answer to
"what happens when something goes wrong?"

## Comparing Patterns

| Elm Pattern | Gleam Equivalent |
|-------------|-----------------|
| Model | Actor state / Database |
| Msg | Actor messages / HTTP requests |
| Update | Actor handler / Request handler |
| View | JSON response / HTML template |
| Cmd | Direct side effects / Actor messages |
| Sub | Process monitoring / WebSocket handlers |
| init | Actor start / Server start |

## When You DO Want TEA: Use Lustre

For frontend Gleam (targeting JavaScript), Lustre gives you TEA:

```gleam
// This IS TEA, just in Gleam
lustre.application(init, update, view)
```

## Architecture Decision Guide

**Building a web API?**
-> Request/Response + Actors for state

**Building a frontend app?**
-> Lustre (TEA in Gleam)

**Building a data pipeline?**
-> Pure function chains

**Building a long-running service?**
-> Supervision tree + Actors

**Building a CLI tool?**
-> Simple main function with pipeline

## The "Context" Pattern

A common Gleam pattern is passing a context through your application:

```gleam
pub type Context {
  Context(
    db: Subject(DbMsg),
    cache: Subject(CacheMsg),
    config: Config,
  )
}

fn handle_request(req: Request, ctx: Context) -> Response {
  case wisp.path_segments(req) {
    ["api", "users"] -> list_users(ctx)
    _ -> wisp.not_found()
  }
}

fn list_users(ctx: Context) -> Response {
  // Use ctx.db, ctx.cache, etc.
  let users = actor.call(ctx.db, GetUsers, 5000)
  // ...
}
```

This is like threading your Elm `Model` through everything, but you choose
exactly what context each function needs.

## Key Takeaways

1. **There is no one architecture** — choose based on your problem
2. **Actors = mini TEA apps** without the view
3. **Request/Response is the bread and butter** for web services
4. **Pipelines** for data transformation (most Elm-like)
5. **Lustre** when you want actual TEA
6. **Supervision trees** for reliability

## Exercise

Design (don't build, just plan) the architecture for a real-time chat application:

1. What actors would you need?
2. How would messages flow?
3. Where would state live?
4. How would you handle a user disconnecting?
5. How would you broadcast a message to all users in a room?

Draw it out on paper or describe it in comments:

```gleam
// Your architecture design here:
//
// Actor: RoomManager
//   State: Dict(String, Subject(RoomMsg))
//   Messages: CreateRoom, JoinRoom, LeaveRoom
//
// Actor: Room
//   State: { users: List(User), messages: List(Message) }
//   Messages: ...
//
// Flow:
//   WebSocket connection -> RoomManager -> Room -> Broadcast to users
```

Compare this to how you'd structure the same thing in Elm (spoiler: you
can't build a chat server in Elm — it's frontend only!).
