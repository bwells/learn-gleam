# Day 19: String Handling & String Builder

## Strings: Familiar but with BEAM Superpowers

String operations are similar across both languages, but Gleam has some
extra tools thanks to the BEAM runtime.

## Basic String Operations

```gleam
import gleam/string

// Length
string.length("hello")  // 5

// Concatenation
"hello" <> " " <> "world"  // "hello world"

// Case conversion
string.uppercase("hello")    // "HELLO"
string.lowercase("HELLO")    // "hello"
string.capitalise("hello")   // "Hello"

// Trimming
string.trim("  hello  ")        // "hello"
string.trim_start("  hello  ")  // "hello  "
string.trim_end("  hello  ")    // "  hello"

// Contains / starts / ends
string.contains("hello world", "world")    // True
string.starts_with("hello", "hel")         // True
string.ends_with("hello", "llo")           // True

// Split and join
string.split("a,b,c", ",")       // ["a", "b", "c"]
string.join(["a", "b", "c"], ",") // "a,b,c"

// Replace
string.replace("hello world", each: "world", with: "gleam")

// Slice
string.slice("hello", at_index: 1, length: 3)  // "ell"

// Reverse
string.reverse("hello")  // "olleh"

// Repeat
string.repeat("ha", 3)  // "hahaha"

// Pad
string.pad_start("42", to: 5, with: "0")  // "00042"
string.pad_end("hi", to: 5, with: ".")    // "hi..."
```

### Elm Equivalents

| Elm | Gleam |
|-----|-------|
| `String.length` | `string.length` |
| `String.append` / `++` | `<>` |
| `String.toUpper` | `string.uppercase` |
| `String.toLower` | `string.lowercase` |
| `String.trim` | `string.trim` |
| `String.contains` | `string.contains` |
| `String.startsWith` | `string.starts_with` |
| `String.split` | `string.split` |
| `String.join` | `string.join` |
| `String.replace` | `string.replace` |
| `String.slice` | `string.slice` |
| `String.reverse` | `string.reverse` |
| `String.repeat` | `string.repeat` |
| `String.padLeft` | `string.pad_start` |

## String Inspection and Conversion

```gleam
import gleam/int
import gleam/float

// Int to String
int.to_string(42)        // "42"
int.parse("42")          // Ok(42)

// Float to String
float.to_string(3.14)    // "3.14"
float.parse("3.14")      // Ok(3.14)

// Debug representation of any value
string.inspect([1, 2, 3])      // "[1, 2, 3]"
string.inspect(Ok("hello"))    // "Ok(\"hello\")"
```

`string.inspect` is like Elm's `Debug.toString` — great for debugging.

## Grapheme Clusters

Both languages handle Unicode properly:

```gleam
// Iterate over grapheme clusters (not bytes)
string.to_graphemes("hello")  // ["h", "e", "l", "l", "o"]

// Pop a grapheme from the front
string.pop_grapheme("hello")  // Ok(#("h", "ello"))
```

## StringBuilder: Efficient String Building

This is something Elm doesn't have. On the BEAM, string concatenation with `<>`
creates new strings each time. For building large strings, use `string_builder`:

```gleam
import gleam/string_builder.{type StringBuilder}

pub fn build_html(items: List(String)) -> String {
  string_builder.new()
  |> string_builder.append("<ul>\n")
  |> append_items(items)
  |> string_builder.append("</ul>")
  |> string_builder.to_string
}

fn append_items(sb: StringBuilder, items: List(String)) -> StringBuilder {
  list.fold(items, sb, fn(builder, item) {
    builder
    |> string_builder.append("  <li>")
    |> string_builder.append(item)
    |> string_builder.append("</li>\n")
  })
}
```

**Why this matters:** On the BEAM, `string_builder` uses IO lists under the
hood — a tree structure that avoids copying. For building HTTP responses,
HTML, or any large string output, this is significantly faster.

## Regular Expressions

```gleam
import gleam/regexp

pub fn is_valid_email(email: String) -> Bool {
  let assert Ok(re) = regexp.from_string("^[\\w.]+@[\\w]+\\.[\\w]+$")
  regexp.check(re, email)
}

pub fn extract_numbers(text: String) -> List(String) {
  let assert Ok(re) = regexp.from_string("\\d+")
  regexp.scan(re, text)
  |> list.map(fn(match) { match.content })
}
```

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Concat operator | `++` | `<>` |
| Module | `String` | `gleam/string` |
| Efficient building | Not needed (JS) | `string_builder` (BEAM) |
| Unicode | Proper grapheme handling | Proper grapheme handling |
| Interpolation | Not available | Not available |
| Debug print | `Debug.toString` | `string.inspect` |

## Exercise

Build a simple template engine:

```gleam
import gleam/string
import gleam/string_builder
import gleam/list
import gleam/dict.{type Dict}

/// Replace {{key}} placeholders with values from a dict
pub fn render(template: String, values: Dict(String, String)) -> String {
  dict.fold(values, template, fn(result, key, value) {
    string.replace(result, each: "{{" <> key <> "}}", with: value)
  })
}

/// Build an HTML table from a list of rows (using string_builder)
pub fn html_table(
  headers: List(String),
  rows: List(List(String)),
) -> String {
  // Implement using string_builder for efficiency
  todo
}

pub fn main() {
  let template = "Hello, {{name}}! Welcome to {{place}}."
  let values = dict.from_list([#("name", "Alice"), #("place", "Gleamland")])
  io.println(render(template, values))
  // "Hello, Alice! Welcome to Gleamland."
}
```
