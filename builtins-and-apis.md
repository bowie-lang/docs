# Builtins and Runtime APIs

This document lists all registered builtins and their behavior.

## Error Conventions

- Most builtin failures return an `error` object (typed error where implemented).
- Common types: `ArityError`, `TypeMismatchError`, `ValueError`, `IOError`, `FormatError`, `NetworkError`, `URLParseError`, `JsonError`.
- Use:
  - `type(x) == "error"`
  - `error_type(x)`
  - `is_error_type(x, "SomeError")`

## I/O

### `print(...values) -> null`

Prints values to stdout with spaces, no trailing newline.

### `println(...values) -> null`

Prints values to stdout with spaces and a trailing newline.

### `eprint(...values) -> null`

Prints values to stderr with spaces and trailing newline.

### `printf(format, ...values) -> null`

C-style formatted output to stdout.

Notes:

- First arg must be string format.
- `%n` is forbidden.
- `*` width/precision is not supported.
- Raises `FormatError` on invalid format/arity.

### `sprintf(format, ...values) -> string`

Like `printf`, but returns formatted string.

### `input([prompt]) -> string`

Optional prompt is printed first; reads one line from stdin (without trailing newline).

## Type Conversion and Introspection

### `str(value) -> string`

Stringifies value using interpreter inspection rules.

### `int(value) -> int | error`

Converts from:

- `int` -> unchanged
- `float` -> truncating cast
- `bool` -> `0` / `1`
- numeric `string` -> parsed integer

### `float(value) -> float | error`

Converts from:

- `float` -> unchanged
- `int` -> numeric cast
- numeric `string` -> parsed float

### `bool(value) -> bool`

Uses Bowie truthiness.

### `type(value) -> string`

Returns runtime type name.

### `error_type(value) -> string | null`

- If `value` is an error object: its error type string
- If `value` is a hash with `"type"` string field: that string
- Otherwise `null`

### `is_error_type(value, expectedType) -> bool | error`

Compares error type (or hash `"type"` field) to given string.

## Collections

### `len(value) -> int | error`

Supported:

- string length
- array size
- hash entry count

### `push(array, value) -> null | error`

Appends to array (mutating).

### `pop(array) -> value | null | error`

Pops and returns last array element; returns `null` if empty.

### `keys(hash) -> array<string> | error`

Returns hash keys as array.

### `values(hash) -> array | error`

Returns hash values as array.

### `range(end) -> array<int>`
### `range(start, end[, step]) -> array<int> | error`

Half-open behavior:

- Positive step: `start <= i < end`
- Negative step: `start >= i > end`

`step = 0` -> `ValueError`.

### `slice(arrayOrString, start[, end]) -> array|string|error`

Supports negative `start`, optional `end`, bounds clamping.

## String Utilities

### `split(string, delimiter) -> array<string> | error`

Important implementation detail:

- Uses C `strtok`, so delimiter is treated as a *set of separator characters*, not an exact substring delimiter.

### `join(array, separator) -> string | error`

Joins stringified array elements with separator.

### `trim(string) -> string | error`

Trims leading/trailing whitespace.

### `upper(string) -> string | error`
### `lower(string) -> string | error`

ASCII case mapping.

### `contains(container, value) -> bool | error`

Supported:

- `contains(string, substring)`
- `contains(array, value)` (uses Bowie equality)

### `replace(string, old, new) -> string | error`

Replaces all occurrences.

### `starts_with(string, prefix) -> bool | error`
### `ends_with(string, suffix) -> bool | error`

### `index_of(container, needle) -> int | error`

Supported:

- string + string: first byte index or `-1`
- array + value: first element index or `-1`

### `lookup(root, key, value) -> hash | null | error`

Depth-first recursive search over nested arrays/hashes.
Returns first hash where `hash[key] == value`.

## Math

### `floor(number) -> int | error`
### `ceil(number) -> int | error`
### `abs(number) -> int|float | error`
### `sqrt(number) -> float`
### `pow(a, b) -> float`

### `max(a, b) -> number`
### `max(array<number>) -> number | null`

Array form returns `null` for empty arrays.

### `min(a, b) -> number`
### `min(array<number>) -> number | null`

Array form returns `null` for empty arrays.

## Environment

### `env(name) -> string | null | error`

Reads environment variable.

### `env_or(name, fallback) -> value | error`

Returns env value if present and non-empty; otherwise fallback value.

## File I/O

### `read_file(path) -> string | error`

Reads full file contents as string.

### `write_file(path, content) -> null | error`

Overwrites file with content.

### `append_file(path, content) -> null | error`

Appends bytes to file.

## JSON

### `json_encode(value[, pretty]) -> string`

Encodes supported value types (scalars, arrays, hashes).

Notes:

- Unsupported runtime types encode as `null`.
- `pretty` truthy enables indentation/newlines.

### `json_decode(string) -> value | error`

Parses JSON into Bowie values.

Supports:

- objects, arrays, strings, numbers, booleans, null

## HTTP Client

### `fetch(url[, options]) -> response | error | promise`

`options` hash fields:

- `method` (string, default `"GET"`)
- `headers` (hash)
- `body` (string)

Response hash fields:

- `status` (int)
- `ok` (bool, `status` in 200..299)
- `headers` (hash)
- `body` (string)

Async behavior:

- Inside coroutine context, with curl-enabled build: returns pending promise and completes via event loop.
- Without curl, async path returns already-resolved promise.
- Outside coroutine context: returns response synchronously.

Fallback mode (no curl):

- Only `http://` URLs are supported.
- `https://` returns `URLParseError`.

## HTTP Server

### `create_server(port[, onListen]) -> server | error`

`port` must be int.
Optional callback is invoked when server starts; first arg is port.

### `route(server, method, pathPattern, handler) -> null | error`

Registers route handler.

Path pattern supports:

- exact path (`"/users"`)
- query-key mode (`"/users:id"`)
- wildcard path (`"*"` with method matching rules in server matcher)

### `serve(server) -> null | error`

Starts blocking server loop.

Handler signature:

```bowie
fn(req) { ... }
```

Handler return handling:

- string -> 200 body
- hash `{status, body, headers}`
- any other value -> stringified 200
- error -> 500

Request hash shape:

- `method`
- `path`
- `headers`
- `query`
- `body`

## PostgreSQL

Availability depends on build with `libpq`.

### `pg_connect(connInfo) -> pg_conn | error`

Accepts libpq connection string.

### `pg_close(conn) -> null | error`

Closes connection (idempotent for open connection object).

### `pg_query(conn, sql) -> array|hash|error`

For row results (`SELECT`): returns `array<hash>`, with string (or null) column values.

For command results (`INSERT/UPDATE/...`): returns hash:

- `command` (status string)
- `rows` (affected rows if available)

Without `libpq`:

- all three functions return a runtime error indicating PostgreSQL support was not compiled in.

## Misc

### `exit([code]) -> never`

Terminates interpreter process.

### `assert(condition[, message]) -> null | never`

Exits process with `AssertionError` on falsy condition.

### `is_null(value) -> bool`

Checks null value.
