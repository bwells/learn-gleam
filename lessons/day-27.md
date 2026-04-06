# Day 27: Building a REST API

## Putting It All Together: A Complete API

Yesterday we saw the basics. Today we build a complete, well-structured
REST API — the kind of backend your Elm app would talk to.

## Project Structure

```
src/
├── app.gleam              # Entry point
├── router.gleam           # Route handling
├── models/
│   └── todo.gleam         # Data types + JSON codecs
├── handlers/
│   └── todo_handler.gleam # Request handlers
└── store/
    └── todo_store.gleam   # In-memory storage (actor)
```

## Data Model (`src/models/todo.gleam`)

```gleam
import gleam/json
import gleam/dynamic/decode
import gleam/option.{type Option, None, Some}

pub type Todo {
  Todo(id: Int, title: String, completed: Bool, tags: List(String))
}

pub fn encode(todo: Todo) -> json.Json {
  json.object([
    #("id", json.int(todo.id)),
    #("title", json.string(todo.title)),
    #("completed", json.bool(todo.completed)),
    #("tags", json.array(todo.tags, json.string)),
  ])
}

pub fn create_decoder() -> decode.Decoder(#(String, List(String))) {
  decode.into({
    use title <- decode.parameter
    use tags <- decode.parameter
    #(title, tags)
  })
  |> decode.field("title", decode.string)
  |> decode.optionally("tags", decode.list(decode.string), [])
}
```

## Storage Actor (`src/store/todo_store.gleam`)

```gleam
import gleam/list
import gleam/option.{type Option, None, Some}
import gleam/otp/actor
import gleam/erlang/process.{type Subject}
import models/todo.{type Todo, Todo}

pub type StoreMsg {
  GetAll(reply_to: Subject(List(Todo)))
  GetOne(id: Int, reply_to: Subject(Option(Todo)))
  Create(title: String, tags: List(String), reply_to: Subject(Todo))
  Delete(id: Int, reply_to: Subject(Bool))
}

type State {
  State(todos: List(Todo), next_id: Int)
}

pub fn start() -> Result(Subject(StoreMsg), actor.StartError) {
  actor.start(State(todos: [], next_id: 1), handle_message)
}

fn handle_message(msg: StoreMsg, state: State) -> actor.Next(StoreMsg, State) {
  case msg {
    GetAll(reply_to) -> {
      process.send(reply_to, state.todos)
      actor.continue(state)
    }

    GetOne(id, reply_to) -> {
      let found = list.find(state.todos, fn(t) { t.id == id })
      process.send(reply_to, case found {
        Ok(t) -> Some(t)
        Error(_) -> None
      })
      actor.continue(state)
    }

    Create(title, tags, reply_to) -> {
      let new_todo = Todo(
        id: state.next_id,
        title: title,
        completed: False,
        tags: tags,
      )
      process.send(reply_to, new_todo)
      actor.continue(State(
        todos: [new_todo, ..state.todos],
        next_id: state.next_id + 1,
      ))
    }

    Delete(id, reply_to) -> {
      let original_len = list.length(state.todos)
      let filtered = list.filter(state.todos, fn(t) { t.id != id })
      process.send(reply_to, list.length(filtered) < original_len)
      actor.continue(State(..state, todos: filtered))
    }
  }
}
```

## Request Handlers (`src/handlers/todo_handler.gleam`)

```gleam
import gleam/int
import gleam/json
import gleam/option.{None, Some}
import gleam/otp/actor
import gleam/erlang/process.{type Subject}
import wisp.{type Request, type Response}
import models/todo
import store/todo_store.{type StoreMsg}

const timeout = 5000

pub fn list_todos(store: Subject(StoreMsg)) -> Response {
  let todos = actor.call(store, todo_store.GetAll, timeout)
  let body = json.preprocessed_array(todos, todo.encode)
    |> json.to_string_builder
  wisp.json_response(body, 200)
}

pub fn get_todo(store: Subject(StoreMsg), raw_id: String) -> Response {
  case int.parse(raw_id) {
    Error(_) -> wisp.bad_request()
    Ok(id) -> {
      let result = actor.call(store, todo_store.GetOne(id, _), timeout)
      case result {
        Some(t) -> {
          let body = todo.encode(t) |> json.to_string_builder
          wisp.json_response(body, 200)
        }
        None -> wisp.not_found()
      }
    }
  }
}

pub fn create_todo(store: Subject(StoreMsg), req: Request) -> Response {
  use body <- wisp.require_string_body(req)
  case json.parse(body, todo.create_decoder()) {
    Error(_) -> wisp.bad_request()
    Ok(#(title, tags)) -> {
      let created = actor.call(
        store,
        todo_store.Create(title, tags, _),
        timeout,
      )
      let body = todo.encode(created) |> json.to_string_builder
      wisp.json_response(body, 201)
    }
  }
}

pub fn delete_todo(store: Subject(StoreMsg), raw_id: String) -> Response {
  case int.parse(raw_id) {
    Error(_) -> wisp.bad_request()
    Ok(id) -> {
      let deleted = actor.call(store, todo_store.Delete(id, _), timeout)
      case deleted {
        True -> wisp.no_content()
        False -> wisp.not_found()
      }
    }
  }
}
```

## Router (`src/router.gleam`)

```gleam
import gleam/http
import gleam/erlang/process.{type Subject}
import wisp.{type Request, type Response}
import store/todo_store.{type StoreMsg}
import handlers/todo_handler

pub fn handle_request(req: Request, store: Subject(StoreMsg)) -> Response {
  use req <- wisp.log_request(req)
  use <- wisp.rescue_crashes

  case wisp.path_segments(req), req.method {
    ["api", "todos"], http.Get ->
      todo_handler.list_todos(store)
    ["api", "todos"], http.Post ->
      todo_handler.create_todo(store, req)
    ["api", "todos", id], http.Get ->
      todo_handler.get_todo(store, id)
    ["api", "todos", id], http.Delete ->
      todo_handler.delete_todo(store, id)
    _, _ -> wisp.not_found()
  }
}
```

## Main (`src/app.gleam`)

```gleam
import gleam/io
import gleam/erlang/process
import mist
import wisp
import router
import store/todo_store

pub fn main() {
  wisp.configure_logger()
  let secret = wisp.random_string(64)

  let assert Ok(store) = todo_store.start()

  let assert Ok(_) =
    fn(req) { router.handle_request(req, store) }
    |> wisp.mist_handler(secret)
    |> mist.new
    |> mist.port(8080)
    |> mist.start_http

  io.println("API running on http://localhost:8080")
  process.sleep_forever()
}
```

## Testing the API

```sh
# List todos (empty)
curl http://localhost:8080/api/todos

# Create a todo
curl -X POST -d '{"title":"Learn Gleam","tags":["programming"]}' \
  http://localhost:8080/api/todos

# Get specific todo
curl http://localhost:8080/api/todos/1

# Delete a todo
curl -X DELETE http://localhost:8080/api/todos/1
```

## Elm Connection

Imagine your Elm frontend talking to this Gleam backend:

```elm
-- Elm frontend fetching from the Gleam API
fetchTodos : Cmd Msg
fetchTodos =
    Http.get
        { url = "/api/todos"
        , expect = Http.expectJson GotTodos todosDecoder
        }
```

Same types, same JSON structure, different languages. Full-stack type safety.

## Exercise

Extend the API with:
1. **PATCH /api/todos/:id** — partial updates (title and/or completed)
2. **GET /api/todos?completed=true** — filter by completion status
3. **GET /api/todos?tag=programming** — filter by tag
4. Add proper error responses as JSON: `{"error": "Not found"}`
