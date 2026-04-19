# Runtime and Internals

This document describes how Bowie is implemented in C.

## High-Level Pipeline

1. Source input is tokenized by `lexer.c`.
2. Tokens are parsed into AST (`ast.c`) by recursive-descent Pratt parser (`parser.c`).
3. AST is evaluated by tree-walking interpreter (`interpreter.c`).
4. Values are represented by ref-counted `Object` instances (`object.c`).
5. Variables/scopes are managed by hash-chain `Env` frames (`env.c`).

## Entry Points

`src/main.c` supports three modes:

- `bowie` (no args): REPL
- `bowie <file>`: run script
- `bowie -`: read from stdin and execute

Runtime setup per script:

- New interpreter (`interp_new`)
- Builtins already registered in globals
- `project_root` determined from entry file (used for `@/` import alias)
- Event loop initialized (non-Windows)
- AST evaluated
- Event loop drained

## AST Model

Key node categories:

- Statements:
  - `NODE_LET`, `NODE_RETURN`, `NODE_WHILE`, `NODE_FOR`, `NODE_TRY`, `NODE_BREAK`, `NODE_CONTINUE`, `NODE_THROW`, `NODE_IMPORT`, `NODE_EXPORT`
- Expressions:
  - literals, identifiers, prefix/infix, assignment, calls, indexing, `if`, function literal, `await`

Functions carry:

- parameter names
- body node
- optional function name
- `is_async` flag

## Parser Notes

Parser style:

- Pratt-style expression parser with precedence table
- Statement parser for control/module/function declarations

Special desugarings:

- `obj.field` -> `obj["field"]`
- top-level named `fn f(...) {}` -> `let f = fn f(...) {}`
- `++i`, `i++`, `--i`, `i--` -> assignment expression around `i = i +/- 1`
- `async fn named(...)` at statement level -> `let named = async fn named(...)`

## Evaluator Architecture

Core evaluator function:

- `eval_node(Interpreter *it, Node *n, Env *env)`

Notable behavior:

- `&&`/`||` short-circuit
- block/program execute in nested environment
- loop bodies execute in per-iteration child environment
- function call creates closure-derived environment
- return/break/continue implemented as control objects (`OBJ_RETURN`, `OBJ_BREAK`, `OBJ_CONTINUE`)

## Environment (`Env`)

Implementation:

- 64-bucket hash table per scope frame
- `outer` pointer for lexical parent
- reference counted

Binding operations:

- `env_define` (used by `let`/`const`)
- `env_set` (define mutable)
- `env_assign` (walks outward; detects undefined or const)

Assign outcomes:

- `ENV_ASSIGN_OK`
- `ENV_ASSIGN_UNDEFINED`
- `ENV_ASSIGN_CONST`

## Object System and Memory

All runtime values use `Object` union tagged by `ObjType`.

Reference counting:

- `obj_retain` / `obj_release`
- permanent singletons (`null`, booleans, break/continue) use high refcount sentinel

Managed structures:

- arrays (`ObjList`)
- hashes (chained buckets)
- functions (params/body/closure)
- server routes
- promises and waiters

## Error Model

Errors are values (`OBJ_ERROR`) with:

- `type`
- `msg`

They propagate explicitly through evaluator.

`try/catch/finally`:

- catches `OBJ_ERROR`
- converts to catch payload hash `{type, message}`
- `finally` can override prior outcome if it returns control/error signal

## Module System Internals

`interp_load_module` behavior:

1. Resolve and normalize module path.
2. Check module cache (`ModCache` linked list by absolute path).
3. Parse + evaluate module in fresh env whose outer is globals.
4. Collect exports into `it->exports` hash during `NODE_EXPORT`.
5. Cache both export hash and module AST.

Why AST is cached:

- function objects in module can reference body nodes; cache owns AST lifetime.

Import forms handled by `NODE_IMPORT`:

- alias to namespace
- selected names (`use`)
- import all exports into current scope

## Async Runtime

Available on non-Windows builds.

Core pieces:

- `coro.c`: coroutine abstraction over `ucontext`
- `event_loop.c`: ready queue + promise wakeups (+ optional curl multi integration)

Flow for `async fn` call:

1. Function call sees `is_async`.
2. Creates promise.
3. Wraps call in coroutine.
4. Enqueues coroutine in event loop.
5. Returns promise immediately.

`await` behavior:

- non-promise: passthrough
- fulfilled/rejected promise: immediate return
- pending:
  - in coroutine: register waiter, yield
  - top-level: run event loop until settlement

## HTTP Server Internals

Server objects hold:

- port
- linked-list routes
- optional listen callback

Serving loop (`http_serve`):

- binds IPv4 and attempts IPv6
- uses `select` for readiness
- accepts one client, reads request, dispatches handler, sends response, closes socket

Request parser:

- extracts method/path/query/headers/body
- headers normalized to lowercase
- query parsed into hash

Route matching order:

1. query-key routes (`/path:key`)
2. exact method + exact path
3. wildcard method (`*`) + exact path
4. wildcard path (`*`)

## `fetch` Internals

Two implementations:

- curl-backed (`BOWIE_CURL`)
- plain socket fallback (HTTP only)

Curl mode:

- supports HTTPS
- captures response headers/body
- async integration via curl-multi in event loop

Fallback mode:

- rejects HTTPS
- builds HTTP/1.0 request manually
- parses status/headers/body from raw response

## PostgreSQL Integration

When enabled:

- backed by `libpq`
- `pg_conn` wraps `PGconn *`
- query results mapped to Bowie values:
  - tuples -> array of hashes
  - commands -> hash with command/rows

When disabled:

- stub registration provides same function names
- always returns runtime error

## Platform Notes

- Async coroutine/event loop code is non-Windows only.
- HTTP server/client has Windows compatibility branches, but coroutine/event loop pieces are gated out.
- `ucontext` usage is deprecated on some platforms (notably macOS) but still used.
