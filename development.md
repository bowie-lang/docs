# Development Guide

## Project Layout

Inside `bowie`:

- `src/main.c` - CLI, file runner, REPL
- `src/lexer.c/.h` - tokenization
- `src/parser.c/.h` - parsing to AST
- `src/ast.c/.h` - AST allocation/free
- `src/interpreter.c/.h` - evaluator + module loader
- `src/object.c/.h` - object model and memory management
- `src/env.c/.h` - scope environment
- `src/builtins.c/.h` - builtin registration and implementations
- `src/http.c/.h` - HTTP server + fetch
- `src/coro.c/.h` - coroutines (non-Windows)
- `src/event_loop.c/.h` - event loop and promises (non-Windows)
- `src/postgres.c` - `libpq` implementation
- `src/postgres_disabled.c` - PostgreSQL stubs
- `Makefile` - build orchestration and optional dependency detection

## Build Matrix

`make` compiles:

- Core interpreter always
- PostgreSQL module:
  - real (`postgres.c`) if `libpq` found
  - stub (`postgres_disabled.c`) otherwise
- Curl support:
  - enabled via `-DBOWIE_CURL` if `libcurl` found
  - disabled otherwise

## Adding Language Features

Typical change sequence:

1. Add token/keyword in `lexer.h` + lexing logic in `lexer.c`.
2. Add AST node in `ast.h` and memory handling in `ast.c`.
3. Extend parser in `parser.c`:
   - prefix/infix parsing or statement parser
   - precedence if needed
4. Extend evaluator in `interpreter.c`.
5. Update docs in `docs/language-reference.md`.

## Adding Builtins

1. Implement builtin function in `builtins.c` with `ObjList *args`.
2. Validate arity/types and return `obj_error_typef(...)` on failures.
3. Register in `builtins_register`.
4. Document signature and behavior in `docs/builtins-and-apis.md`.

If builtin needs interpreter context (for example `serve`), use `builtins_set_interp`.

## Error Type Conventions

Prefer explicit typed errors using `obj_error_typef`:

- `ArityError`
- `TypeMismatchError`
- `ValueError`
- `ImportError`
- `NetworkError`
- etc.

Consistent typed errors improve `try/catch` and `is_error_type`.

## Memory Management Guidelines

- Retain when storing references in containers or long-lived structs.
- Release on all error paths to avoid leaks.
- For returned objects, maintain ownership contract consistently.
- Watch for temporary `obj_inspect` strings; always `free`.

Useful pattern:

- evaluate child node
- early-return on `OBJ_ERROR`
- release temporaries before returning

## Module System Guidelines

When touching imports/exports:

- preserve path resolution semantics (`@/` alias, relative paths)
- keep module cache coherent
- avoid breaking AST lifetime assumptions in cache

## Async/Event Loop Guidelines

Non-Windows only currently:

- async function calls create promises and enqueue coroutines
- `await` can yield only when inside running coroutine
- promise settlement must wake waiters and enqueue resumes

If updating async fetch:

- keep both curl-enabled and no-curl paths functioning

## HTTP Runtime Guidelines

When changing server behavior:

- preserve request hash shape consumed by user handlers
- keep response hash contract stable (`status`, `body`, `headers`)
- ensure defaults remain safe (`Content-Type`, status 200 fallback)

## Suggested Manual Test Checklist

After non-trivial changes, run:

1. Build:

```sh
make clean && make
```

2. REPL sanity:

```sh
./bowie
```

3. Script execution:

```sh
./bowie your_test.bow
```

4. Module imports:

- relative import
- `@/` alias import
- named export import

5. Error handling:

- `throw`
- `try/catch/finally`
- builtin arity/type errors

6. Async/fetch:

- `await` in async function
- top-level `await`

7. HTTP server:

- route matching
- query-key route syntax
- non-200 status response

8. PostgreSQL:

- with and without `libpq` builds (if environment permits)

## Documentation Maintenance

When behavior changes:

- Update affected docs in this folder in same PR/commit.
- Prefer implementation-backed notes over aspirational docs.
- Document constraints and edge cases explicitly.
