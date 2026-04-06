# Day 23: OTP & Processes — Concurrency Basics

The Actor Model: like having thousands of Elm apps running simultaneously, each with their own model and update function, sending messages to each other.

```gleam
// Messages the counter can receive (like Elm's Msg)
pub type CounterMsg {
  Increment
  Decrement
  GetCount(reply_to: Subject(Int))
}

// Handle each message (like Elm's update function!)
fn handle_message(message: CounterMsg, count: Int) -> actor.Next(CounterMsg, Int) {
  case message {
    Increment -> actor.continue(count + 1)
    Decrement -> actor.continue(count - 1)
    GetCount(reply_to) -> {
      process.send(reply_to, count)
      actor.continue(count)
    }
  }
}
```

| Concept | Elm | Gleam/BEAM |
|---------|-----|------------|
| Architecture | The Elm Architecture | Actor Model |
| State container | Model | Process state |
| Messages | Msg type | Message type |
| State update | `update` function | Message handler |
| Concurrency | None (single-threaded) | Millions of processes |

## Exercise

Build a simple chat room using actors with Join, Leave, Send, and GetHistory messages.
