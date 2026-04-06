# Day 25: JavaScript Target — Gleam in the Browser

## Coming Full Circle

Here's the twist: Gleam can compile to JavaScript too. So you could use Gleam
where you used to use Elm — in the browser. And there's a framework for it.

## Compiling to JavaScript

```toml
# gleam.toml — change the target
name = "my_frontend"
version = "1.0.0"
target = "javascript"
```

```sh
gleam build  # Now outputs JavaScript instead of Erlang
gleam run    # Runs with Node.js
```

## Lustre: Gleam's Frontend Framework

**Lustre** is the Elm Architecture, reimplemented in Gleam. If you know Elm,
you already know Lustre.

```sh
gleam new my_app
cd my_app
gleam add lustre
```

```gleam
import lustre
import lustre/element.{text}
import lustre/element/html
import lustre/event

// MODEL (same as Elm!)
pub type Model {
  Model(count: Int)
}

fn init(_flags) -> Model {
  Model(count: 0)
}

// UPDATE (same as Elm!)
pub type Msg {
  Increment
  Decrement
  Reset
}

fn update(model: Model, msg: Msg) -> Model {
  case msg {
    Increment -> Model(count: model.count + 1)
    Decrement -> Model(count: model.count - 1)
    Reset -> Model(count: 0)
  }
}

// VIEW (same as Elm!)
fn view(model: Model) -> element.Element(Msg) {
  html.div([], [
    html.h1([], [text("Counter")]),
    html.p([], [text("Count: " <> int.to_string(model.count))]),
    html.button([event.on_click(Increment)], [text("+")]),
    html.button([event.on_click(Decrement)], [text("-")]),
    html.button([event.on_click(Reset)], [text("Reset")]),
  ])
}

// MAIN
pub fn main() {
  let app = lustre.simple(init, update, view)
  let assert Ok(_) = lustre.start(app, "#app", Nil)
}
```

## Elm vs Lustre Side by Side

### Model

```elm
-- Elm
type alias Model = { count : Int }
init : () -> (Model, Cmd Msg)
init _ = ({ count = 0 }, Cmd.none)
```

```gleam
// Lustre
pub type Model { Model(count: Int) }
fn init(_flags) -> Model { Model(count: 0) }
```

### Update

```elm
-- Elm
update : Msg -> Model -> (Model, Cmd Msg)
update msg model =
    case msg of
        Increment -> ({ model | count = model.count + 1 }, Cmd.none)
```

```gleam
// Lustre (simple mode — no effects)
fn update(model: Model, msg: Msg) -> Model {
  case msg {
    Increment -> Model(count: model.count + 1)
  }
}
```

### View

```elm
-- Elm
view : Model -> Html Msg
view model =
    div []
        [ button [ onClick Increment ] [ text "+" ]
        , text (String.fromInt model.count)
        ]
```

```gleam
// Lustre
fn view(model: Model) -> element.Element(Msg) {
  html.div([], [
    html.button([event.on_click(Increment)], [text("+")]),
    text(int.to_string(model.count)),
  ])
}
```

Almost identical! The main differences are syntax, not architecture.

## Lustre with Effects

For applications that need HTTP requests, subscriptions, etc.:

```gleam
import lustre
import lustre/effect.{type Effect}

// Update returns Effect (like Elm's Cmd)
fn update(model: Model, msg: Msg) -> #(Model, Effect(Msg)) {
  case msg {
    Increment -> #(Model(count: model.count + 1), effect.none())
    FetchData -> #(model, fetch_data())
    GotData(result) -> #(
      Model(..model, data: result),
      effect.none(),
    )
  }
}

pub fn main() {
  // Use lustre.application instead of lustre.simple
  let app = lustre.application(init, update, view)
  let assert Ok(_) = lustre.start(app, "#app", Nil)
}
```

## Why Use Gleam Instead of Elm for Frontend?

**Reasons you might:**
- Full-stack Gleam (same language frontend + backend)
- Access to Gleam's ecosystem and growing community
- `use` expressions for cleaner code
- Growing Lustre ecosystem

**Reasons to stay with Elm:**
- More mature frontend ecosystem
- Better error messages (Elm's are legendary)
- Larger community for frontend-specific work
- Guaranteed no runtime exceptions
- Elm's compiler is specifically optimized for frontend

## The Full-Stack Dream

```
Browser (Gleam/Lustre)  <->  Server (Gleam/Wisp)
  Same language              Same types
  Same patterns              Same patterns
  Compiles to JS             Compiles to Erlang
```

You can share types and validation logic between frontend and backend!

## Key Takeaways

| Concept | Elm | Gleam + Lustre |
|---------|-----|----------------|
| Architecture | TEA (built-in) | TEA (via Lustre) |
| Compile target | JavaScript | JavaScript |
| Effects | `Cmd Msg` | `Effect(Msg)` |
| Subscriptions | `Sub Msg` | Coming in Lustre |
| Virtual DOM | Built-in | Via Lustre |
| Backend sharing | Ports/HTTP | Same language! |

## Exercise

Build a Lustre version of the Elm "counter" example:

1. `gleam new counter && cd counter`
2. Set `target = "javascript"` in `gleam.toml`
3. `gleam add lustre`
4. Implement: counter with increment, decrement, reset, and a display
5. **Bonus:** Add a text input that lets you set the counter to a specific value
   (practice handling input events and parsing)

If you want to see it in a browser, check the Lustre docs for the dev server setup.
