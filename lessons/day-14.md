# Day 14: Week 2 Exercise — Error-Handling Pipeline

## Putting `use`, `Result`, and Data Structures Together

This exercise combines everything from Week 2 into a practical mini-project:
a CSV parser with validation.

## The Challenge

Build a pipeline that:
1. Parses CSV text into rows
2. Validates each row's structure
3. Converts raw strings into typed records
4. Collects errors for invalid rows

## Starter Code

```gleam
import gleam/int
import gleam/io
import gleam/list
import gleam/result
import gleam/string
import gleam/option.{type Option, None, Some}
import gleam/bool

// --- Types ---

pub type Student {
  Student(
    name: String,
    age: Int,
    grade: Grade,
    email: Option(String),
  )
}

pub type Grade {
  A
  B
  C
  D
  F
}

pub type ParseError {
  EmptyRow
  WrongColumnCount(expected: Int, got: Int)
  InvalidAge(raw: String)
  InvalidGrade(raw: String)
}

// --- Implement these ---

/// Parse a grade string like "A", "B", etc.
pub fn parse_grade(raw: String) -> Result(Grade, ParseError) {
  case string.uppercase(raw) {
    "A" -> Ok(A)
    "B" -> Ok(B)
    "C" -> Ok(C)
    "D" -> Ok(D)
    "F" -> Ok(F)
    _ -> Error(InvalidGrade(raw: raw))
  }
}

/// Parse a single CSV row into a Student
/// Expected format: "name,age,grade" or "name,age,grade,email"
pub fn parse_row(row: String) -> Result(Student, ParseError) {
  let fields = string.split(row, ",") |> list.map(string.trim)

  use <- bool.guard(
    when: fields == [""],
    return: Error(EmptyRow),
  )

  // Validate column count (3 or 4)
  let field_count = list.length(fields)
  use <- bool.guard(
    when: field_count < 3 || field_count > 4,
    return: Error(WrongColumnCount(expected: 3, got: field_count)),
  )

  // This is safe because we checked length above
  let assert [name, raw_age, raw_grade, ..rest] = fields

  // Parse age
  use age <- result.try(
    int.parse(raw_age)
    |> result.replace_error(InvalidAge(raw: raw_age))
  )

  // Parse grade
  use grade <- result.try(parse_grade(raw_grade))

  // Optional email
  let email = case rest {
    [e, ..] if e != "" -> Some(e)
    _ -> None
  }

  Ok(Student(name: name, age: age, grade: grade, email: email))
}

/// Parse entire CSV text (first line is header, skip it)
pub fn parse_csv(text: String) -> #(List(Student), List(#(Int, ParseError))) {
  text
  |> string.split("\n")
  |> list.drop(1)  // Skip header
  |> list.index_map(fn(row, idx) { #(idx + 2, row) })
  |> list.fold(#([], []), fn(acc, indexed_row) {
    let #(students, errors) = acc
    let #(line_num, row) = indexed_row
    case parse_row(row) {
      Ok(student) -> #([student, ..students], errors)
      Error(e) -> #(students, [#(line_num, e), ..errors])
    }
  })
  |> fn(pair) {
    let #(students, errors) = pair
    #(list.reverse(students), list.reverse(errors))
  }
}

/// Format an error for display
pub fn format_error(line: Int, error: ParseError) -> String {
  let msg = case error {
    EmptyRow -> "Empty row"
    WrongColumnCount(expected:, got:) ->
      "Expected " <> int.to_string(expected) <> " columns, got " <> int.to_string(got)
    InvalidAge(raw:) -> "Invalid age: " <> raw
    InvalidGrade(raw:) -> "Invalid grade: " <> raw
  }
  "Line " <> int.to_string(line) <> ": " <> msg
}

// --- Main ---

pub fn main() {
  let csv = "name,age,grade,email
Alice,20,A,alice@school.edu
Bob,nineteen,B,bob@school.edu
Charlie,21,C
Diana,22,X
,
Eve,23,A,eve@school.edu
Frank,24,B,frank@school.edu"

  let #(students, errors) = parse_csv(csv)

  io.println("=== Parsed Students ===")
  list.each(students, fn(s) {
    let email_str = case s.email {
      Some(e) -> " (" <> e <> ")"
      None -> ""
    }
    io.println(s.name <> ", age " <> int.to_string(s.age) <> email_str)
  })

  io.println("\n=== Errors ===")
  list.each(errors, fn(pair) {
    let #(line, error) = pair
    io.println(format_error(line, error))
  })
}
```

## Your Tasks

1. **Read and understand** the code above — notice how `use` keeps `parse_row` flat
2. **Run it** — verify the output shows valid students and reports errors
3. **Extend it** with these features:

### Extension 1: Age Validation
Add a `TooYoung(age: Int)` and `TooOld(age: Int)` error variant. Students
must be between 16 and 99.

### Extension 2: Summary Statistics
Write a function that returns:
```gleam
pub type Summary {
  Summary(
    total: Int,
    avg_age: Float,
    grade_counts: Dict(String, Int),
  )
}

pub fn summarize(students: List(Student)) -> Summary {
  todo
}
```

### Extension 3: Strict Mode
Write an alternative that fails on the FIRST error instead of collecting all:
```gleam
pub fn parse_csv_strict(text: String) -> Result(List(Student), #(Int, ParseError)) {
  todo
}
```

Hint: Use `list.try_map` or fold with `result.try`.

## Reflection

Notice how Gleam's error handling compares to Elm:
- `Result` everywhere — same philosophy
- `use` eliminates nesting — Elm doesn't have this
- Custom error types — same pattern as Elm
- Pipeline-style with `|>` — same as Elm
- Collecting errors vs failing fast — easy to do either way
