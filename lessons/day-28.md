# Day 28: Week 4 Exercise — Build a Simple Web Service

Build a URL shortener combining BEAM processes, Erlang interop, and HTTP handling:
- POST /api/shorten -> create short link
- GET /r/:code -> redirect to original URL
- GET /api/stats/:code -> visit count JSON
- GET /api/links -> list all links

Use an actor to store links as a Dict of code -> {url, visit_count}. Generate random short codes. Add URL validation and duplicate detection.

## Bonus Challenges

1. Rate limiting with an actor tracking requests per IP
2. Expiring links with TTL
3. Custom short codes
