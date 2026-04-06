# Day 25: JavaScript Target — Gleam in the Browser

Gleam compiles to JavaScript too! **Lustre** is the Elm Architecture reimplemented in Gleam. If you know Elm, you know Lustre.

```gleam
import lustre
import lustre/element.{text}
import lustre/element/html
import lustre/event

pub type Model { Model(count: Int) }
pub type Msg { Increment  Decrement  Reset }

fn init(_flags) -> Model { Model(count: 0) }

fn update(model: Model, msg: Msg) -> Model {
  case msg {
    Increment -> Model(count: model.count + 1)
    Decrement -> Model(count: model.count - 1)
    Reset -> Model(count: 0)
  }
}

fn view(model: Model) -> element.Element(Msg) {
  html.div([], [
    html.button([event.on_click(Increment)], [text("+")]),
    text(int.to_string(model.count)),
    html.button([event.on_click(Decrement)], [text("-")]),
  ])
}
```

The full-stack dream: same language, same types, same patterns on frontend and backend.

## Exercise

Build a Lustre counter app targeting JavaScript.
