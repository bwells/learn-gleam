# Day 22: The BEAM Runtime — Why It Matters

The BEAM (Erlang VM) runs Erlang, Elixir, and Gleam. Designed for telephone switches needing millions of concurrent connections, 99.9999999% uptime, hot code reloading, and fault isolation.

| Feature | JavaScript (Elm) | BEAM (Gleam) |
|---------|-----------------|--------------|
| Concurrency | Single-threaded + event loop | Millions of lightweight processes |
| Isolation | Shared memory | Process isolation |
| Failure handling | Try/catch | "Let it crash" + supervisors |
| Scheduling | Cooperative (event loop) | Preemptive (fair scheduling) |
| Memory | Per-tab/worker | Per-process GC |
| Distribution | Not built-in | Built-in clustering |

Gleam gets Elm-like type safety PLUS BEAM-style fault tolerance. Each process uses ~2KB of memory. Per-process GC means predictable latency.

## No Exercise Today

Read about the BEAM, watch "The Soul of Erlang and Elixir" by Sasa Juric, and think about what problems you could solve with millions of concurrent processes.
