# Available Tools (Educational Examples)

These built-in tools are **educational only** — they illustrate how MCP endpoints are shaped in .NET. Replace/extend them with your **real business tools**.

## General
- `sum.hello` → Returns a greeting (optionally using `name`).
- `sum.echo` → Echoes back provided `text`.

## Time
- `sum.time.now` → Returns current UTC time and (optionally) local by IANA time zone.
- `sum.time.parse` → Parses ISO/Unix/relative inputs and returns normalized values.

## UUID
- `sum.uuid.new` → Generates a UUID.

## Math
- `sum.math.add` → Adds two numbers.
- `sum.math.sum` → Sums a list.
- `sum.math.avg` → Averages a list.

## Text
- `sum.text.slugify` → Converts text into a URL-friendly slug.
- `sum.text.extract_emails` → Extracts email addresses from text.

## JSON
- `sum.json.validate` → Validates and pretty-prints JSON.

> You can safely remove these examples in production and register only your own tools.
