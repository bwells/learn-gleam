# Day 18: Working with JSON (`gleam_json`)

Both languages use explicit decoders/encoders — no auto-derivation. Gleam encoding is very similar to Elm's `Json.Encode`. For decoding, Gleam uses `decode.into` with `use` instead of Elm's `map2`/`map3` — scales to any number of fields without separate mapN functions.

| Concept | Elm | Gleam |
|---------|-----|-------|
| Encode module | `Json.Encode` | `gleam/json` |
| Decode module | `Json.Decode` | `gleam/dynamic/decode` |
| Build object | `E.object [("k", v)]` | `json.object([#("k", v)])` |
| N-field decode | `D.map2`, `D.map3`... | `decode.into` + `use` |
| Optional | `D.maybe` | `decode.optionally` |
| Run decoder | `D.decodeString` | `json.parse` |

## Exercise

Build a JSON round-trip for a todo list with `encode_todo`, `todo_decoder`,
`encode_todo_list`, and `decode_todo_list`.
