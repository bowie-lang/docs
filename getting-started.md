# Getting Started

## Requirements

- C11 compiler (`cc`, `clang`, or compatible)
- `make`
- Optional:
  - `libpq` for PostgreSQL builtins (`pg_connect`, `pg_close`, `pg_query`)
  - `libcurl` for HTTPS-capable `fetch` and async fetch integration

## Build

From the `bowie` project directory:

```sh
make
```

Output binary:

- `./bowie`

## Install

```sh
sudo make install
```

Installs to:

- `/usr/local/bin/bowie`

## Clean

```sh
make clean
```

## Optional Dependency Behavior

The Makefile auto-detects optional dependencies.

### PostgreSQL (`libpq`)

- If detected, `src/postgres.c` is compiled and real PostgreSQL support is enabled.
- If not detected, `src/postgres_disabled.c` is used, and `pg_*` builtins return runtime errors.
- Force-disable even when present:

```sh
FORCE_POSTGRES_STUB=1 make
```

### `libcurl`

- If detected, `BOWIE_CURL` is enabled.
- `fetch()` supports HTTPS and full curl-based behavior.
- Async coroutines can use event-loop-backed non-blocking fetch.
- If not detected:
  - `fetch()` still exists.
  - Only `http://` URLs are supported (no HTTPS).
  - Async fetch in coroutines falls back to immediate resolved promises.
- Force-disable:

```sh
FORCE_CURL_STUB=1 make
```

## Running Bowie

### Run a script

```sh
./bowie script.bow
```

### Read from stdin

```sh
echo 'println("hello")' | ./bowie -
```

### Start REPL

```sh
./bowie
```

REPL prompt:

- `>>`

Exit REPL:

- `exit()`
- EOF (Ctrl-D on Unix-like systems)

## Exit Codes

- `0`: success
- `1`: parse/runtime/usage/file open failures

## Error Reporting

Script mode:

- Parse errors: printed with source file context
- Runtime errors: printed with error type and message

REPL mode:

- Parse and runtime errors are printed and session continues

## First Script

```bowie
let name = "Bowie"
println("Hello,", name)

let nums = range(1, 6)
println("sum:", nums[0] + nums[1] + nums[2] + nums[3] + nums[4])
```

Run:

```sh
./bowie hello.bow
```
