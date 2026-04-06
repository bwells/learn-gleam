# Day 5: Pattern Matching with `case`

## Pattern Matching on Steroids

You already love Elm's pattern matching. Gleam's is nearly identical but with
a few extra features that you'll appreciate.

## Basic Case Expressions

```gleam
// Gleam
case value {
  0 -> "zero"
  1 -> "one"
  _ -> "other"
}
```

```elm
-- Elm
case value of
    0 -> "zero"
    1 -> "one"
    _ -> "other"
```

Only difference: `case x {` vs `case x of`.

## Destructuring Custom Types

```gleam
pub type Shape {
  Circle(radius: Float)
  Rectangle(width: Float, height: Float)
}

pub fn area(shape: Shape) -> Float {
  case shape {
    Circle(radius:) -> 3.14159 *. radius *. radius
    Rectangle(width:, height:) -> width *. height
  }
}
```

**Note:** When destructuring labelled fields, you write `radius:` (with colon)
to bind the value to a variable of the same name. You can also rename:
`Circle(radius: r)` binds the radius to `r`.

## Guards (Gleam Has Them, Elm Doesn't!)

```gleam
pub fn classify_age(age: Int) -> String {
  case age {
    a if a < 0 -> "invalid"
    a if a < 13 -> "child"
    a if a < 20 -> "teenager"
    _ -> "adult"
  }
}
```

In Elm, you'd need an `if/else` chain instead:

```elm
classifyAge : Int -> String
classifyAge age =
    if age < 0 then "invalid"
    else if age < 13 then "child"
    else if age < 20 then "teenager"
    else "adult"
```

Guards in Gleam let you add conditions to pattern match arms. This keeps
related logic in one `case` expression.

## Multiple Patterns

```gleam
pub fn is_weekend(day: String) -> Bool {
  case day {
    "Saturday" | "Sunday" -> True
    _ -> False
  }
}
```

Gleam uses `|` to combine patterns; Elm requires separate arms.

## Matching Multiple Values

```gleam
// Gleam — match on multiple values with a tuple-like syntax
pub fn describe(x: Bool, y: Bool) -> String {
  case x, y {
    True, True -> "both true"
    True, False -> "first true"
    False, True -> "second true"
    False, False -> "both false"
  }
}
```

```elm
-- Elm — must use a tuple
describe : Bool -> Bool -> String
describe x y =
    case ( x, y ) of
        ( True, True ) -> "both true"
        ( True, False ) -> "first true"
        ( False, True ) -> "second true"
        ( False, False ) -> "both false"
```

Gleam makes multi-value matching cleaner — no tuple wrapper needed.

## String Prefix Matching

Gleam can match on string prefixes:

```gleam
pub fn greet(name: String) -> String {
  case name {
    "Dr. " <> rest -> "Hello, Doctor " <> rest
    "Mr. " <> rest -> "Hello, Mister " <> rest
    name -> "Hi, " <> name
  }
}
```

Elm can't do this — you'd need `String.startsWith` with `if/else`.

## As Patterns

Bind the whole value while also destructuring:

```gleam
case shape {
  Circle(radius:) as original if radius >. 100.0 ->
    io.debug(original)
    0.0
  Circle(radius:) -> 3.14159 *. radius *. radius
  Rectangle(width:, height:) -> width *. height
}
```

Elm has `as` patterns too: `((Circle r) as shape)`.

## Exhaustiveness Checking

Both languages require exhaustive pattern matching. The compiler will tell
you if you forgot a case. This is one of the best features of both languages.

## Key Takeaways

| Feature | Elm | Gleam |
|---------|-----|-------|
| Basic syntax | `case x of` | `case x {` |
| Guards | Not in case | `if condition` after pattern |
| Multiple patterns | Separate arms | `Pat1 \| Pat2 ->` |
| Multi-value | `case (a, b) of` | `case a, b {` |
| String prefix | Not supported | `"prefix" <> rest` |
| As patterns | `(Pat as name)` | `Pat as name` |
| Exhaustiveness | Yes | Yes |

## Exercise

```gleam
import gleam/io
import gleam/int

pub type Expr {
  Num(Int)
  Add(Expr, Expr)
  Mul(Expr, Expr)
  Neg(Expr)
}

pub fn eval(expr: Expr) -> Int {
  // Implement this using pattern matching!
  // Hint: it's recursive
  todo
}

pub fn show(expr: Expr) -> String {
  // Implement: produce a string like "((1 + 2) * 3)"
  // Use pattern matching and string concatenation
  todo
}

pub fn main() {
  let expr = Mul(Add(Num(1), Num(2)), Num(3))
  io.println(show(expr) <> " = " <> int.to_string(eval(expr)))
  // Should print: ((1 + 2) * 3) = 9
}
```

Bonus challenges:
1. Add a `Div(Expr, Expr)` variant — what should happen for division by zero?
2. Try using guards to optimize: `Mul(Num(0), _)` should short-circuit to 0
