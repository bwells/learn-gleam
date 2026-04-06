# Day 17: Testing with `gleeunit`

Testing is first-class in Gleam — `gleam test` works out of the box. Any public function ending in `_test` is a test case. Use `should.equal`, `should.be_true`, `should.be_ok`, `should.be_error` from `gleeunit/should`. Note `should.be_ok` returns the unwrapped value for chaining.

| Concept | Elm | Gleam |
|---------|-----|-------|
| Test runner | `elm-test` (separate install) | `gleam test` (built-in) |
| Test framework | `elm-explorations/test` | `gleeunit` |
| Test definition | `test "name" \_ -> ...` | `pub fn name_test() { ... }` |
| Grouping | `describe` blocks | Separate files |
| Assertions | `Expect.equal` | `should.equal` |
| Result testing | Manual pattern match | `should.be_ok`, `should.be_error` |

## Exercise

Write tests for the card game from Day 7 covering normal cases and edge cases.
