# Day 23: OTP & Processes — Concurrency Basics

## The Actor Model

If Elm's architecture is "The Elm Architecture" (Model-Update-View), the
BEAM's architecture is the **Actor Model**: independent processes that
communicate by passing messages.

## Elm Architecture vs Actor Model

```
Elm (TEA):                    BEAM (Actors):
  Model -> View -> Msg          Process has state
  Update takes Msg + Model      Process receives messages
  Returns new Model + Cmd       Updates state, sends messages
  Single update loop            Many independent loops
```

It's like having **thousands of Elm apps** running simultaneously, each with
their own model and update function, sending messages to each other.

## Spawning Processes

```gleam
import gleam/erlang/process
import gleam/io

pub fn main() {
  // Spawn a new process
  process.start(fn() {
    io.println("Hello from another process!")
  }, True)  // True = linked to parent

  // This runs concurrently!
  io.println("Hello from main process!")
}
```

## Subjects: Typed Message Passing

Gleam uses `Subject` for type-safe message passing between processes:

```gleam
import gleam/erlang/process.{type Subject}
import gleam/io

pub fn main() {
  // Create a subject (typed mailbox)
  let subject: Subject(String) = process.new_subject()

  // Spawn a process that sends a message
  process.start(fn() {
    process.send(subject, "Hello from child!")
  }, True)

  // Receive the message (with timeout)
  let assert Ok(msg) = process.receive(subject, 1000)
  io.println(msg)  // "Hello from child!"
}
```

**Elm comparison:** This is like Elm's `Cmd`/`Sub` system, but more direct.
In Elm, you dispatch commands and subscribe to events through the runtime.
In Gleam, you directly send and receive messages between processes.

## Building a Stateful Actor

Here's a counter actor — compare it to an Elm component:

```gleam
import gleam/erlang/process.{type Subject}
import gleam/otp/actor

// Messages the counter can receive
pub type CounterMsg {
  Increment
  Decrement
  GetCount(reply_to: Subject(Int))
}

// Start the counter actor
pub fn start() -> Result(Subject(CounterMsg), actor.StartError) {
  actor.start(0, handle_message)  // Initial state = 0
}

// Handle each message (like Elm's update function!)
fn handle_message(
  message: CounterMsg,
  count: Int,
) -> actor.Next(CounterMsg, Int) {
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

**Using it:**
```gleam
pub fn main() {
  let assert Ok(counter) = start()

  // Send messages (like Elm's Cmd!)
  actor.send(counter, Increment)
  actor.send(counter, Increment)
  actor.send(counter, Increment)
  actor.send(counter, Decrement)

  // Get the current count
  let count = actor.call(counter, GetCount, 1000)
  io.println("Count: " <> int.to_string(count))  // Count: 2
}
```

## The Elm Architecture Comparison

```elm
-- Elm
type Msg = Increment | Decrement

update : Msg -> Model -> (Model, Cmd Msg)
update msg model =
    case msg of
        Increment -> (model + 1, Cmd.none)
        Decrement -> (model - 1, Cmd.none)
```

```gleam
// Gleam actor
fn handle_message(msg: CounterMsg, state: Int) -> actor.Next(CounterMsg, Int) {
  case msg {
    Increment -> actor.continue(state + 1)
    Decrement -> actor.continue(state - 1)
    GetCount(reply_to) -> {
      process.send(reply_to, state)
      actor.continue(state)
    }
  }
}
```

Almost identical! The big differences:
- Gleam actors are **concurrent** — many can run at once
- Gleam actors can **communicate** with each other
- No `Cmd` — side effects happen directly
- No `View` — actors are headless

## Multiple Actors Communicating

```gleam
pub type LogMsg {
  Log(String)
}

pub fn start_logger() -> Result(Subject(LogMsg), actor.StartError) {
  actor.start(Nil, fn(msg, _state) {
    case msg {
      Log(text) -> {
        io.println("[LOG] " <> text)
        actor.continue(Nil)
      }
    }
  })
}

// Counter that logs changes
pub type LoggedCounterMsg {
  Inc
  Dec
  Get(Subject(Int))
}

pub fn start_logged_counter(
  logger: Subject(LogMsg),
) -> Result(Subject(LoggedCounterMsg), actor.StartError) {
  actor.start(0, fn(msg, count) {
    case msg {
      Inc -> {
        actor.send(logger, Log("Incremented to " <> int.to_string(count + 1)))
        actor.continue(count + 1)
      }
      Dec -> {
        actor.send(logger, Log("Decremented to " <> int.to_string(count - 1)))
        actor.continue(count - 1)
      }
      Get(reply_to) -> {
        process.send(reply_to, count)
        actor.continue(count)
      }
    }
  })
}
```

## Key Takeaways

| Concept | Elm | Gleam/BEAM |
|---------|-----|------------|
| Architecture | The Elm Architecture | Actor Model |
| State container | Model | Process state |
| Messages | Msg type | Message type |
| State update | `update` function | Message handler |
| Side effects | `Cmd` | Direct in actor |
| Concurrency | None (single-threaded) | Millions of processes |
| Communication | Ports (JS interop) | Message passing |

## Exercise

Build a simple chat room using actors:

1. A `Room` actor that holds a list of messages and connected users
2. Messages: `Join(name, reply_to)`, `Leave(name)`, `Send(name, text)`, `GetHistory(reply_to)`
3. When someone sends a message, it's added to history
4. `GetHistory` returns the last 10 messages

This is like building Elm's Model/Update, but the "model" lives in a
concurrent process that multiple clients can interact with simultaneously.
