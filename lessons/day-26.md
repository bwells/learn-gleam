# Day 26: HTTP Servers with Wisp

## From Frontend to Backend

In Elm, you consume APIs. In Gleam, you build them. **Wisp** is Gleam's
most popular web framework — think of it as "the backend your Elm app
talks to."

## Setup

```sh
gleam new my_server
cd my_server
gleam add wisp
gleam add mist       # HTTP server (powers wisp)
gleam add gleam_json  # For JSON responses
```

## A Minimal Server

```gleam
// src/my_server.gleam
import gleam/io
import mist
import wisp.{type Request, type Response}
import gleam/erlang/process

pub fn main() {
  wisp.configure_logger()
  let secret_key_base = wisp.random_string(64)

  let assert Ok(_) =
    wisp.mist_handler(handle_request, secret_key_base)
    |> mist.new
    |> mist.port(8080)
    |> mist.start_http

  io.println("Server running on http://localhost:8080")
  process.sleep_forever()
}

fn handle_request(req: Request) -> Response {
  case wisp.path_segments(req) {
    [] -> wisp.ok() |> wisp.string_body("Hello from Gleam!")
    ["hello", name] -> wisp.ok() |> wisp.string_body("Hello, " <> name <> "!")
    _ -> wisp.not_found()
  }
}
```

```sh
gleam run
# Visit http://localhost:8080
# Visit http://localhost:8080/hello/world
```

## Routing with Pattern Matching

This is where Gleam shines — routing IS pattern matching:

```gleam
import wisp.{type Request, type Response}
import gleam/http

fn handle_request(req: Request) -> Response {
  case wisp.path_segments(req), req.method {
    // GET /
    [], http.Get -> home_page()

    // GET /api/users
    ["api", "users"], http.Get -> list_users()

    // GET /api/users/:id
    ["api", "users", id], http.Get -> get_user(id)

    // POST /api/users
    ["api", "users"], http.Post -> create_user(req)

    // DELETE /api/users/:id
    ["api", "users", id], http.Delete -> delete_user(id)

    // Everything else
    _, _ -> wisp.not_found()
  }
}
```

**Elm parallel:** This is like a giant `case` on `Msg` in your `update` function.
Each route is a "message" the server handles. Pattern matching makes it
exhaustive and clear.

## JSON Responses

```gleam
import gleam/json
import wisp.{type Response}

pub type User {
  User(id: Int, name: String, email: String)
}

fn encode_user(user: User) -> json.Json {
  json.object([
    #("id", json.int(user.id)),
    #("name", json.string(user.name)),
    #("email", json.string(user.email)),
  ])
}

fn list_users() -> Response {
  let users = [
    User(1, "Alice", "alice@example.com"),
    User(2, "Bob", "bob@example.com"),
  ]

  let body =
    users
    |> json.preprocessed_array(encode_user)
    |> json.to_string_builder

  wisp.json_response(body, 200)
}
```

## Reading JSON Request Bodies

```gleam
import gleam/dynamic/decode
import gleam/json

fn create_user_decoder() -> decode.Decoder(#(String, String)) {
  decode.into({
    use name <- decode.parameter
    use email <- decode.parameter
    #(name, email)
  })
  |> decode.field("name", decode.string)
  |> decode.field("email", decode.string)
}

fn create_user(req: Request) -> Response {
  use body <- wisp.require_string_body(req)

  let result = json.parse(body, create_user_decoder())

  case result {
    Ok(#(name, email)) -> {
      let user = User(id: 3, name: name, email: email)
      let body = encode_user(user) |> json.to_string_builder
      wisp.json_response(body, 201)
    }
    Error(_) -> wisp.bad_request()
  }
}
```

## Middleware

```gleam
fn handle_request(req: Request) -> Response {
  // Middleware chain
  use req <- wisp.log_request(req)
  use <- wisp.rescue_crashes
  use req <- wisp.handle_head(req)

  // Then route
  case wisp.path_segments(req) {
    [] -> wisp.ok() |> wisp.string_body("Hello!")
    _ -> wisp.not_found()
  }
}
```

The `use` expression makes middleware composition clean and flat.

## Elm's HTTP Module vs Gleam's Wisp

```elm
-- Elm: CONSUMES an API
Http.get
    { url = "/api/users"
    , expect = Http.expectJson GotUsers usersDecoder
    }
```

```gleam
// Gleam: SERVES the API
fn list_users() -> Response {
  let body = json.array(users, encode_user) |> json.to_string_builder
  wisp.json_response(body, 200)
}
```

Same JSON encoding/decoding, opposite side of the HTTP connection.

## Key Takeaways

| Concept | Elm | Gleam + Wisp |
|---------|-----|--------------|
| Role | API consumer | API server |
| Routing | URL parser | Pattern matching on path |
| JSON | Decoders for responses | Encoders for responses |
| State | Model | Processes / database |
| Architecture | TEA | Request -> Response functions |

## Exercise

Build a simple bookmarks API:

```gleam
// Endpoints:
// GET  /bookmarks        -> list all bookmarks (JSON array)
// GET  /bookmarks/:id    -> get one bookmark (JSON object or 404)
// POST /bookmarks        -> create a bookmark (accepts JSON body)

pub type Bookmark {
  Bookmark(id: Int, url: String, title: String, tags: List(String))
}
```

For now, store bookmarks in a simple list (we'll add a database later).
Use an actor from Day 23 to hold the state!

Test with:
```sh
curl http://localhost:8080/bookmarks
curl -X POST -d '{"url":"https://gleam.run","title":"Gleam","tags":["lang"]}' http://localhost:8080/bookmarks
```
