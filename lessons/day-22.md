# Day 22: The BEAM Runtime — Why It Matters

## Leaving the Browser Behind

As an Elm developer, your code runs in the browser's JavaScript engine.
Gleam code (by default) runs on the **BEAM** — the Erlang virtual machine.
This is a fundamentally different execution environment with different
superpowers.

## What Is the BEAM?

The BEAM (Bogdan/Bjorn's Erlang Abstract Machine) is the VM that runs
Erlang, Elixir, and Gleam. It was designed by Ericsson in the 1980s for
telephone switches, which needed to:

- Handle millions of concurrent connections
- Never go down (99.9999999% uptime — "nine nines")
- Be updated while running (hot code reloading)
- Isolate failures so one crash doesn't take down the system

These requirements shaped everything about the BEAM.

## BEAM vs JavaScript Runtime

| Feature | JavaScript (Elm) | BEAM (Gleam) |
|---------|-----------------|--------------|
| Concurrency | Single-threaded + event loop | Millions of lightweight processes |
| Isolation | Shared memory | Process isolation |
| Failure handling | Try/catch, Promise rejection | "Let it crash" + supervisors |
| Scheduling | Cooperative (event loop) | Preemptive (fair scheduling) |
| Memory | Per-tab/worker | Per-process GC |
| Hot reload | Page refresh | Code swapping while running |
| Distribution | Not built-in | Built-in clustering |

## Lightweight Processes

The BEAM's killer feature is lightweight processes (not OS threads):

```
JavaScript:
  1 thread -> event loop -> callbacks/promises -> one thing "at a time"

BEAM:
  Thousands of OS threads -> millions of processes -> truly parallel
  Each process has its own memory and mailbox
  Processes communicate by sending messages
```

A single BEAM node can run **millions** of processes simultaneously.
Each process uses about 2KB of memory. Compare that to OS threads (~1MB each)
or JavaScript's single thread.

## "Let It Crash"

In Elm, you work hard to make impossible states impossible. The compiler
prevents most errors. But what about the errors you can't prevent — network
failures, disk errors, corrupted data?

The BEAM philosophy: **let it crash, then restart cleanly**.

```
Elm approach:
  Prevent all errors at compile time -> Result/Maybe everywhere
  Runtime errors = bugs to fix

BEAM approach:
  Prevent what you can at compile time (Gleam does this!)
  Accept that some failures are inevitable
  Isolate failures to individual processes
  Automatically restart failed processes via supervisors
```

Gleam gets the best of both worlds: Elm-like type safety PLUS BEAM-style
fault tolerance.

## Preemptive Scheduling

JavaScript's event loop is cooperative — a long-running computation blocks
everything. The BEAM uses preemptive scheduling — every process gets a fair
slice of CPU time. No single process can hog the system.

This means:
- No more `setTimeout(0)` hacks to avoid blocking the UI
- Long computations don't freeze other requests
- The system stays responsive under load

## Garbage Collection

JavaScript has one garbage collector for the whole page. When it runs,
everything pauses.

The BEAM has a garbage collector **per process**. When one process's GC runs,
only that process pauses. This leads to much more predictable latency.

## What This Means for You

As an Elm developer moving to Gleam:

1. **You're building servers now, not UIs.** Think HTTP servers, APIs,
   WebSocket handlers, background job processors.

2. **Concurrency is natural.** Each incoming request can be its own process.
   No shared state to worry about (sound familiar? Elm avoids shared
   mutable state too!).

3. **Failures are localized.** If one request crashes, other requests
   are unaffected.

4. **You can build distributed systems.** Multiple BEAM nodes can form a
   cluster and communicate transparently.

## A Glimpse Ahead

```gleam
// This is what a Gleam OTP actor looks like (we'll learn this tomorrow)
import gleam/erlang/process

pub fn start_counter() {
  // Spawns a new lightweight process
  let subject = process.new_subject()
  process.start(fn() {
    counter_loop(subject, 0)
  }, True)
  subject
}
```

## No Exercise Today

Today is conceptual. Instead, do some reading:
1. Read about the BEAM on Wikipedia
2. Watch "The Soul of Erlang and Elixir" by Sasa Juric (YouTube, ~15 min)
3. Think about: what problems could you solve with millions of concurrent
   processes that you couldn't solve easily in Elm/JavaScript?

## Key Takeaway

The BEAM is not just "another runtime." It's a fundamentally different approach
to building reliable, concurrent software. Gleam gives you access to this
world with the type safety you loved in Elm.
