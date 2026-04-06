# Gleam for Elm Devs

A 30-day learning program for experienced Elm developers picking up Gleam.

## Why This Exists

You know Elm. You love its type safety, its compiler messages, and the confidence
it gives you. Gleam shares that DNA — statically typed, functional, no nulls, no
exceptions — but opens up a whole new world: the BEAM (Erlang VM), concurrency,
fault tolerance, and a backend-first ecosystem.

This program bridges the gap, leveraging what you already know to learn Gleam fast.

## How It Works

- **30 daily lessons**, each designed to take 15-30 minutes
- Each lesson has a **concept explanation** comparing Gleam to Elm
- **Code examples** showing both Elm and Gleam side by side
- **Exercises** to practice (with solutions)
- Organized into 4 themed weeks + a capstone

## Daily Delivery

You can have Claude deliver your daily lesson each morning. Just start a
conversation and say:

> "Give me today's Gleam lesson"

Claude will check your progress and deliver the next lesson in sequence.
Your progress is tracked in `progress.json`.

## Curriculum Overview

### Week 1: Foundations — What's Familiar, What's Different
| Day | Topic | Key Elm Comparison |
|-----|-------|--------------------|
| 1 | Hello Gleam — Setup & First Program | `elm init` vs `gleam new` |
| 2 | Let Bindings & Basic Types | Nearly identical! |
| 3 | Functions & the Pipe Operator | `|>` works the same way |
| 4 | Custom Types | `type` in Elm = `type` in Gleam |
| 5 | Pattern Matching with `case` | Very similar, some new powers |
| 6 | Records vs Labelled Constructors | Biggest mental shift of Week 1 |
| 7 | **Exercise:** Build a Card Game Data Model | Putting it all together |

### Week 2: The Type System Deep Dive
| Day | Topic | Key Elm Comparison |
|-----|-------|--------------------|
| 8 | Generic Types & Type Variables | Elm's `a` → Gleam's `a` |
| 9 | Result Type & Error Handling | `Result` in both, different ergonomics |
| 10 | Option Type & Working with `Option` | Elm's `Maybe` = Gleam's `Option` |
| 11 | The `use` Expression | No Elm equivalent — game changer |
| 12 | Lists and List Operations | `List.map` vs `list.map` |
| 13 | Tuples, Dicts & Other Data Structures | Elm's Dict vs Gleam's dict |
| 14 | **Exercise:** Error-Handling Pipeline | Chaining Results with `use` |

### Week 3: Modules, Packages & the Ecosystem
| Day | Topic | Key Elm Comparison |
|-----|-------|--------------------|
| 15 | Module System — `pub`, `import`, Qualified Access | `exposing` vs `pub` |
| 16 | Package Management — Hex vs elm packages | `gleam add` vs `elm install` |
| 17 | Testing with `gleeunit` | No built-in test runner in Elm |
| 18 | Working with JSON (`gleam_json`) | Elm's `Json.Decode` vs Gleam |
| 19 | String Handling & String Builder | `String` module comparison |
| 20 | Bit Arrays & Binary Data | Nothing like this in Elm! |
| 21 | **Exercise:** Build a Config File Parser | Modules + JSON + testing |

### Week 4: The BEAM & Beyond Elm's World
| Day | Topic | Key Elm Comparison |
|-----|-------|--------------------|
| 22 | The BEAM Runtime — Why It Matters | JS runtime vs BEAM |
| 23 | OTP & Processes — Concurrency Basics | Elm has no concurrency model |
| 24 | Erlang/Elixir Interop | Like Elm's JS interop, but richer |
| 25 | JavaScript Target — Gleam in the Browser | Full circle! |
| 26 | HTTP Servers with Wisp | From Elm frontend to Gleam backend |
| 27 | Building a REST API | Complete server-side Gleam |
| 28 | **Exercise:** Build a Simple Web Service | Full-stack thinking |

### Capstone
| Day | Topic | Key Elm Comparison |
|-----|-------|--------------------|
| 29 | Architecture Patterns — Life Without TEA | Elm Architecture vs Gleam patterns |
| 30 | Where to Go Next & Community | Your learning roadmap |

## Prerequisites

- Comfort with Elm (types, pattern matching, The Elm Architecture)
- A terminal and text editor
- [Install Gleam](https://gleam.run/getting-started/installing/)
- [Install Erlang/OTP](https://gleam.run/getting-started/installing/)

## Progress Tracking

Your progress is saved in `progress.json`. It tracks which day you're on
and when you completed each lesson.
