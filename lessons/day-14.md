# Day 14: Week 2 Exercise — Error-Handling Pipeline

## Putting `use`, `Result`, and Data Structures Together

Build a CSV parser with validation that parses rows into typed `Student` records,
using `use` with `result.try` and `bool.guard` for flat error handling. Collect
errors for invalid rows while successfully parsing valid ones.

Key patterns demonstrated:
- Custom error types (`EmptyRow`, `WrongColumnCount`, `InvalidAge`, `InvalidGrade`)
- `use <- bool.guard(when:, return:)` for early returns
- `use value <- result.try(...)` for chaining fallible operations
- Collecting errors vs failing fast

## Extension Challenges

1. Add age validation with `TooYoung` and `TooOld` error variants
2. Build summary statistics with `Dict` for grade counts
3. Implement strict mode that fails on the first error using `list.try_map`
