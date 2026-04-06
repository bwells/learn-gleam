# Day 26: HTTP Servers with Wisp

In Elm you consume APIs; in Gleam you build them. Wisp is Gleam's web framework. Routing IS pattern matching:

```gleam
fn handle_request(req: Request) -> Response {
  case wisp.path_segments(req), req.method {
    [], http.Get -> home_page()
    ["api", "users"], http.Get -> list_users()
    ["api", "users", id], http.Get -> get_user(id)
    ["api", "users"], http.Post -> create_user(req)
    _, _ -> wisp.not_found()
  }
}
```

The `use` expression makes middleware composition clean. JSON responses use the same `gleam_json` encoding from Day 18.

| Concept | Elm | Gleam + Wisp |
|---------|-----|--------------|
| Role | API consumer | API server |
| Routing | URL parser | Pattern matching on path |
| JSON | Decoders for responses | Encoders for responses |
| Architecture | TEA | Request -> Response functions |

## Exercise

Build a bookmarks API with GET/POST endpoints, using an actor for state.
