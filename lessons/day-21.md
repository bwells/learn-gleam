# Day 21: Week 3 Exercise — Build a Config File Parser

## Combining Modules, Testing, and String Handling

This exercise brings together Week 3's lessons into a practical project:
a TOML-like config file parser with proper module structure and tests.

## Project Structure

```
src/
├── config.gleam              # Public API
├── config/
│   ├── parser.gleam          # Parsing logic
│   ├── types.gleam           # Type definitions
│   └── validator.gleam       # Validation
test/
├── config_test.gleam         # Main test entry
├── config/
│   ├── parser_test.gleam     # Parser tests
│   └── validator_test.gleam  # Validator tests
```

## Step 1: Define Types (`src/config/types.gleam`)

```gleam
import gleam/dict.{type Dict}

pub type ConfigValue {
  StringVal(String)
  IntVal(Int)
  FloatVal(Float)
  BoolVal(Bool)
  ListVal(List(ConfigValue))
}

pub type Config {
  Config(sections: Dict(String, Dict(String, ConfigValue)))
}

pub type ParseError {
  InvalidLine(line_number: Int, content: String)
  InvalidValue(line_number: Int, raw: String)
  DuplicateKey(section: String, key: String)
  EmptyConfig
}
```

## Step 2: Build the Parser (`src/config/parser.gleam`)

```gleam
import gleam/string
import gleam/int
import gleam/float
import gleam/list
import gleam/dict
import gleam/result
import gleam/bool
import config/types.{
  type Config, type ConfigValue, type ParseError,
  Config, StringVal, IntVal, FloatVal, BoolVal,
  InvalidLine,
}

/// Parse a config string into a Config
pub fn parse(input: String) -> Result(Config, ParseError) {
  let lines =
    input
    |> string.split("\n")
    |> list.index_map(fn(line, idx) { #(idx + 1, string.trim(line)) })
    |> list.filter(fn(pair) {
      let #(_, line) = pair
      line != "" && !string.starts_with(line, "#")
    })

  use <- bool.guard(
    when: list.is_empty(lines),
    return: Error(types.EmptyConfig),
  )

  parse_lines(lines, "default", dict.new())
}

fn parse_lines(
  lines: List(#(Int, String)),
  current_section: String,
  sections: dict.Dict(String, dict.Dict(String, ConfigValue)),
) -> Result(Config, ParseError) {
  case lines {
    [] -> Ok(Config(sections: sections))
    [#(line_num, line), ..rest] -> {
      case parse_line(line) {
        Ok(Section(name)) ->
          parse_lines(rest, name, sections)
        Ok(KeyValue(key, value)) -> {
          let section_dict =
            dict.get(sections, current_section)
            |> result.unwrap(dict.new())
            |> dict.insert(key, value)
          let new_sections = dict.insert(sections, current_section, section_dict)
          parse_lines(rest, current_section, new_sections)
        }
        Error(_) -> Error(InvalidLine(line_number: line_num, content: line))
      }
    }
  }
}

type LineResult {
  Section(String)
  KeyValue(String, ConfigValue)
}

fn parse_line(line: String) -> Result(LineResult, Nil) {
  case line {
    "[" <> rest -> {
      case string.ends_with(rest, "]") {
        True -> Ok(Section(string.drop_end(rest, 1) |> string.trim))
        False -> Error(Nil)
      }
    }
    _ -> {
      case string.split_once(line, "=") {
        Ok(#(key, raw_value)) -> {
          let value = parse_value(string.trim(raw_value))
          Ok(KeyValue(string.trim(key), value))
        }
        Error(_) -> Error(Nil)
      }
    }
  }
}

fn parse_value(raw: String) -> ConfigValue {
  case raw {
    "true" -> BoolVal(True)
    "false" -> BoolVal(False)
    _ ->
      case int.parse(raw) {
        Ok(n) -> IntVal(n)
        Error(_) ->
          case float.parse(raw) {
            Ok(f) -> FloatVal(f)
            Error(_) -> StringVal(string.trim(raw))
          }
      }
  }
}
```

## Step 3: Add a Public API (`src/config.gleam`)

```gleam
import gleam/dict
import gleam/result
import config/types.{type Config, type ConfigValue}
import config/parser

pub fn parse(input: String) -> Result(Config, types.ParseError) {
  parser.parse(input)
}

pub fn get(
  config: Config,
  section: String,
  key: String,
) -> Result(ConfigValue, Nil) {
  use section_dict <- result.try(dict.get(config.sections, section))
  dict.get(section_dict, key)
}

pub fn get_string(config: Config, section: String, key: String) -> Result(String, Nil) {
  use value <- result.try(get(config, section, key))
  case value {
    types.StringVal(s) -> Ok(s)
    _ -> Error(Nil)
  }
}

pub fn get_int(config: Config, section: String, key: String) -> Result(Int, Nil) {
  use value <- result.try(get(config, section, key))
  case value {
    types.IntVal(n) -> Ok(n)
    _ -> Error(Nil)
  }
}
```

## Step 4: Write Tests

```gleam
// test/config/parser_test.gleam
import config
import gleeunit/should

pub fn parse_simple_config_test() {
  let input = "
[server]
host = localhost
port = 8080
debug = true
"
  let assert Ok(cfg) = config.parse(input)
  config.get_string(cfg, "server", "host")
  |> should.be_ok
  |> should.equal("localhost")

  config.get_int(cfg, "server", "port")
  |> should.be_ok
  |> should.equal(8080)
}

pub fn parse_comments_test() {
  let input = "
# This is a comment
[app]
name = my_app
# Another comment
version = 1
"
  let assert Ok(cfg) = config.parse(input)
  config.get_string(cfg, "app", "name")
  |> should.be_ok
  |> should.equal("my_app")
}

pub fn parse_empty_config_test() {
  config.parse("")
  |> should.be_error
}
```

## Your Tasks

1. **Type and run** the code above in a real Gleam project
2. **Add these features:**
   - Support quoted strings: `name = "hello world"` (strip quotes)
   - Support list values: `tags = [web, api, gleam]`
   - Add a `get_bool` helper function
3. **Write tests** for every new feature
4. **Add validation** (`src/config/validator.gleam`):
   - Check for required keys in a section
   - Validate that specific keys have the right type

## Reflection

This exercise demonstrates the "Gleam way" of structuring code:
- **Types module** for data definitions (like Elm's model)
- **Parser module** for transformation logic
- **Public API** module that re-exports a clean interface
- **Tests** alongside the code

The module system is more flexible than Elm's — you can split code across
more files without ceremony. But the core idea is the same: types drive
the design, functions transform data, and the compiler catches your mistakes.
