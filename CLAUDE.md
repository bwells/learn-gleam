# Gleam for Elm Devs — Daily Lessons

## Daily Lesson Delivery

When the user asks for their daily Gleam lesson (e.g., "give me today's lesson",
"next lesson", "daily Gleam lesson"), do the following:

1. Read `progress.json` to find their `current_day`
2. Read the corresponding lesson file from `lessons/day-{NN}.md` (zero-padded, e.g., `day-01.md`)
3. Present the lesson content in a conversational way — don't just dump the raw markdown.
   Summarize the key points, show the code examples, and highlight the Elm comparisons.
4. After delivering the lesson, update `progress.json`:
   - Increment `current_day`
   - Add the completed day to `lessons_completed` with today's date
   - Set `started_at` if this is day 1
5. End by asking if they have questions or want to try the exercise.

If `current_day` > 30, congratulate them on completing the program and suggest
next steps from Day 30's lesson.

## Progress File Format

```json
{
  "current_day": 1,
  "started_at": "2026-04-06",
  "lessons_completed": [
    {"day": 1, "completed_at": "2026-04-06"},
    {"day": 2, "completed_at": "2026-04-07"}
  ]
}
```

## Lesson Files

All lessons are in `lessons/day-01.md` through `lessons/day-30.md`.
Each lesson is designed for 15-30 minutes and includes:
- Concept explanation with Elm comparisons
- Side-by-side code examples (Elm and Gleam)
- A comparison table
- An exercise

## Curriculum Overview

- **Week 1 (Days 1-7):** Foundations — syntax, types, functions, pattern matching
- **Week 2 (Days 8-14):** Type system — generics, Result, Option, `use`, data structures
- **Week 3 (Days 15-21):** Ecosystem — modules, packages, testing, JSON, strings
- **Week 4 (Days 22-28):** BEAM — runtime, OTP, interop, HTTP servers, REST APIs
- **Days 29-30:** Capstone — architecture patterns, next steps
