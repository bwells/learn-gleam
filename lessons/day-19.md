# Day 19: String Handling & String Builder

String operations are very similar. Gleam uses `<>` for concat (Elm `++`), `gleam/string` module. Key addition: `string_builder` for efficient string building on BEAM (uses IO lists). Also has `string.inspect` (like Elm's `Debug.toString`), proper grapheme cluster handling, and `gleam/regexp` for regex.

| Elm | Gleam |
|-----|-------|
| `String.length` | `string.length` |
| `String.toUpper` | `string.uppercase` |
| `String.split` | `string.split` |
| `String.join` | `string.join` |
| `String.replace` | `string.replace` |
| `String.padLeft` | `string.pad_start` |

## Exercise

Build a simple template engine that replaces `{{key}}` placeholders with values from a dict,
and an HTML table builder using `string_builder`.
