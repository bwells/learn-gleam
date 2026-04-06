# Day 28: Week 4 Exercise — Build a Simple Web Service

## The Capstone for Week 4

Combine everything from this week: BEAM processes, Erlang interop,
and HTTP handling into a working service.

## The Project: A URL Shortener

Build a URL shortener with these features:
- **POST /shorten** — accepts `{"url": "https://..."}`, returns a short code
- **GET /:code** — redirects to the original URL
- **GET /stats/:code** — returns JSON with visit count
- **GET /api/links** — lists all shortened URLs

## Architecture

```
Request -> Router -> Handler -> Store (Actor)
                                ↓
                           State: Dict of code -> {url, visit_count}
```

## Starter Code

### Types

```gleam
// src/models/link.gleam
import gleam/json
import gleam/dynamic/decode

pub type Link {
  Link(code: String, url: String, visits: Int, created_at: Int)
}

pub fn encode(link: Link) -> json.Json {
  json.object([
    #("code", json.string(link.code)),
    #("url", json.string(link.url)),
    #("visits", json.int(link.visits)),
    #("created_at", json.int(link.created_at)),
    #("short_url", json.string("/r/" <> link.code)),
  ])
}

pub fn create_decoder() -> decode.Decoder(String) {
  decode.field("url", decode.string)
}
```

### Store

```gleam
// src/store/link_store.gleam
import gleam/dict.{type Dict}
import gleam/option.{type Option, None, Some}
import gleam/otp/actor
import gleam/erlang/process.{type Subject}
import models/link.{type Link, Link}

pub type Msg {
  Create(url: String, code: String, timestamp: Int, reply_to: Subject(Link))
  Lookup(code: String, reply_to: Subject(Option(Link)))
  Visit(code: String, reply_to: Subject(Option(Link)))
  ListAll(reply_to: Subject(List(Link)))
}

pub fn start() -> Result(Subject(Msg), actor.StartError) {
  actor.start(dict.new(), handle)
}

fn handle(msg: Msg, links: Dict(String, Link)) -> actor.Next(Msg, Dict(String, Link)) {
  case msg {
    Create(url, code, timestamp, reply_to) -> {
      let link = Link(code: code, url: url, visits: 0, created_at: timestamp)
      process.send(reply_to, link)
      actor.continue(dict.insert(links, code, link))
    }

    Lookup(code, reply_to) -> {
      process.send(reply_to, dict.get(links, code) |> option.from_result)
      actor.continue(links)
    }

    Visit(code, reply_to) -> {
      case dict.get(links, code) {
        Ok(link) -> {
          let updated = Link(..link, visits: link.visits + 1)
          process.send(reply_to, Some(updated))
          actor.continue(dict.insert(links, code, updated))
        }
        Error(_) -> {
          process.send(reply_to, None)
          actor.continue(links)
        }
      }
    }

    ListAll(reply_to) -> {
      process.send(reply_to, dict.values(links))
      actor.continue(links)
    }
  }
}
```

## Your Tasks

### 1. Generate Short Codes

Write a function that generates random short codes:

```gleam
// src/utils/code_gen.gleam
import gleam/string
import gleam/list
import gleam/int

/// Generate a random alphanumeric code of given length
pub fn generate(length: Int) -> String {
  // Use Erlang's :crypto.strong_rand_bytes or
  // gleam/int.random for randomness
  todo
}
```

### 2. Build the Router

```gleam
// Handle these routes:
// POST /api/shorten     -> create short link
// GET  /r/:code         -> redirect (302) to original URL
// GET  /api/stats/:code -> return link stats as JSON
// GET  /api/links       -> list all links
```

### 3. Add URL Validation

Don't accept invalid URLs. Check that the URL starts with `http://` or `https://`.

### 4. Add Duplicate Detection

If the same URL is shortened twice, return the existing short code instead
of creating a new one.

### 5. Test It

```sh
# Shorten a URL
curl -X POST -d '{"url":"https://gleam.run"}' http://localhost:8080/api/shorten
# -> {"code":"abc123","url":"https://gleam.run","short_url":"/r/abc123",...}

# Visit the short URL
curl -L http://localhost:8080/r/abc123
# -> Redirects to https://gleam.run

# Check stats
curl http://localhost:8080/api/stats/abc123
# -> {"code":"abc123","visits":1,...}

# List all
curl http://localhost:8080/api/links
```

## Bonus Challenges

1. **Rate limiting:** Use an actor to track requests per IP, reject if too many
2. **Expiring links:** Add a TTL and clean up expired links
3. **Custom codes:** Allow `{"url": "...", "code": "my-custom-code"}`

## Reflection

Compare this to what you'd build with Elm:
- Elm would be the **frontend** consuming this API
- Gleam handles **concurrency** (each request is independent)
- The **actor model** manages state without a database
- Pattern matching makes routing clean and exhaustive
- Type safety catches errors at compile time, just like Elm

You've gone from building UIs to building servers. The thinking is the same —
types, functions, immutable data — but the capabilities are vastly different.
