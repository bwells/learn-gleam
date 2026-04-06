# Day 17: Testing with `gleeunit`

## Tests Built In

One of the nicest things about Gleam compared to Elm: testing is a first-class
part of the toolchain. No separate test runner to install.

## Setup

When you run `gleam new`, you already get a test file:

```
test/
└── my_project_test.gleam
```

And `gleeunit` is already in your dev dependencies.

## Writing Tests

```gleam
// test/my_project_test.gleam
import gleeunit
import gleeunit/should
import my_project

pub fn main() {
  gleeunit.main()
}

pub fn hello_world_test() {
  my_project.hello_world()
  |> should.equal("Hello, World!")
}
```

**Convention:** Any public function ending in `_test` is a test case.

## Running Tests

```sh
gleam test
```

That's it. No `elm-test` to install separately.

## Assertion Functions

```gleam
import gleeunit/should

// Equality
should.equal(actual, expected)

// Boolean
should.be_true(value)
should.be_false(value)

// Result assertions
should.be_ok(result)   // Passes if Ok, returns the value
should.be_error(result) // Passes if Error, returns the error

// Failure
should.fail()  // Always fails — useful for marking incomplete tests
```

## Elm Testing Comparison

```elm
-- Elm (elm-explorations/test)
module MyTest exposing (..)

import Expect
import Test exposing (Test, describe, test)

suite : Test
suite =
    describe "Math"
        [ test "addition" <|
            \_ -> Expect.equal 4 (2 + 2)
        , test "string" <|
            \_ -> Expect.equal "hello" (String.toLower "HELLO")
        ]
```

```gleam
// Gleam (gleeunit)

pub fn addition_test() {
  { 2 + 2 }
  |> should.equal(4)
}

pub fn string_test() {
  string.lowercase("HELLO")
  |> should.equal("hello")
}
```

**Key differences:**
- No `describe` / `test` wrappers — just functions ending in `_test`
- No `\_ ->` thunk — tests are regular functions
- Simpler, but less structured grouping

## Testing Results

```gleam
import gleam/int

pub fn parse_valid_int_test() {
  int.parse("42")
  |> should.be_ok
  |> should.equal(42)
}

pub fn parse_invalid_int_test() {
  int.parse("abc")
  |> should.be_error
}
```

Note how `should.be_ok` returns the unwrapped value, so you can chain
`should.equal` after it!

## Testing Custom Types

```gleam
pub type Direction {
  North
  South
  East
  West
}

pub fn opposite(dir: Direction) -> Direction {
  case dir {
    North -> South
    South -> North
    East -> West
    West -> East
  }
}

// Test:
pub fn opposite_north_test() {
  opposite(North)
  |> should.equal(South)
}

pub fn opposite_roundtrip_test() {
  North
  |> opposite
  |> opposite
  |> should.equal(North)
}
```

## Organizing Tests

Tests can be in multiple files:

```
test/
├── my_project_test.gleam     # Main test file with gleeunit.main()
├── parser_test.gleam          # Parser tests
└── validation_test.gleam      # Validation tests
```

Each file just needs public `_test` functions. The main test file calls
`gleeunit.main()` which discovers all test functions.

## Practical Example

```gleam
// src/calculator.gleam
pub type CalcError {
  DivisionByZero
  InvalidInput(String)
}

pub fn divide(a: Float, b: Float) -> Result(Float, CalcError) {
  case b == 0.0 {
    True -> Error(DivisionByZero)
    False -> Ok(a /. b)
  }
}
```

```gleam
// test/calculator_test.gleam
import calculator.{DivisionByZero}
import gleeunit/should

pub fn divide_normal_test() {
  calculator.divide(10.0, 2.0)
  |> should.be_ok
  |> should.equal(5.0)
}

pub fn divide_by_zero_test() {
  calculator.divide(10.0, 0.0)
  |> should.be_error
  |> should.equal(DivisionByZero)
}
```

## Key Takeaways

| Concept | Elm | Gleam |
|---------|-----|-------|
| Test runner | `elm-test` (separate install) | `gleam test` (built-in) |
| Test framework | `elm-explorations/test` | `gleeunit` |
| Test definition | `test "name" \_ -> ...` | `pub fn name_test() { ... }` |
| Grouping | `describe` blocks | Separate files |
| Assertions | `Expect.equal` | `should.equal` |
| Result testing | Manual pattern match | `should.be_ok`, `should.be_error` |

## Exercise

Write tests for the card game from Day 7:

```gleam
// test/cards_test.gleam
import gleeunit/should
import cards.{Card, Hand, Ace, King, Ten, Spades, Hearts}

pub fn rank_value_ace_test() {
  cards.rank_value(Ace)
  |> should.equal(11)
}

pub fn hand_value_test() {
  let hand = Hand(cards: [
    Card(rank: Ace, suit: Spades),
    Card(rank: Ten, suit: Hearts),
  ])
  cards.hand_value(hand)
  |> should.equal(21)
}

pub fn highest_card_empty_hand_test() {
  let hand = Hand(cards: [])
  cards.highest_card(hand)
  |> should.be_error
}

// Add more tests!
```

Write at least 5 tests covering normal cases and edge cases.
