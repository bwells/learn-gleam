# Day 27: Building a REST API

Build a complete, well-structured REST API with proper project structure: `models/todo.gleam` for types and JSON codecs, `store/todo_store.gleam` for an actor-based in-memory store, `handlers/todo_handler.gleam` for request handlers, `router.gleam` for routing, and `app.gleam` as entry point.

The store actor handles GetAll, GetOne, Create, Update, and Delete messages — each like a mini TEA update function. Handlers decode JSON requests and encode responses. The router pattern-matches on path segments and HTTP methods.

```sh
curl http://localhost:8080/api/todos
curl -X POST -d '{"title":"Learn Gleam","tags":["programming"]}' http://localhost:8080/api/todos
curl http://localhost:8080/api/todos/1
curl -X DELETE http://localhost:8080/api/todos/1
```

## Exercise

Extend with PATCH for partial updates, query parameter filtering, and JSON error responses.
