# Language Reference

This reference describes Bowie language behavior as implemented by the current interpreter.

## Lexical Rules

### Comments

- Line comments start with `#`
- Continue to end of line

```bowie
# this is a comment
let x = 1
```

### Tokens and Delimiters

- Grouping: `(` `)` `{` `}` `[` `]`
- Separators: `,` `:` `;` `.`
- Assignment: `=`
- Arithmetic: `+ - * / %`
- Comparison: `== != < <= > >=`
- Logic: `&& || !`
- Increment/decrement: `++ --`

### Keywords

`let`, `const`, `fn`, `return`, `if`, `else`, `while`, `for`, `in`, `true`, `false`, `null`, `import`, `export`, `as`, `use`, `break`, `continue`, `async`, `await`, `try`, `catch`, `finally`, `throw`

## Types

Runtime type names:

- `int`
- `float`
- `string`
- `bool`
- `null`
- `array`
- `hash`
- `function`
- `builtin`
- `error`
- `server`
- `pg_conn`
- `promise`

Use `type(value)` for runtime introspection.

## Variables and Binding

### `let`

Mutable binding:

```bowie
let count = 0
count = count + 1
```

### `const`

Immutable after definition:

```bowie
const pi = 3.14159
# pi = 4  -> ConstAssignmentError
```

### Assignment Rules

- Assignment targets:
  - variable names
  - array indices
  - hash keys (including dot syntax)
- Assigning to undefined variable raises `UndefinedVariableError`.
- Assigning to `const` raises `ConstAssignmentError`.

## Literals

### Number literals

- Integers: `1`, `-7` (minus is prefix operator)
- Floats: `3.14`, `0.5`

### String literals

Double-quoted strings:

```bowie
let s = "hello\nworld"
```

Supported escapes: `\n`, `\t`, `\r`, `\"`, `\\`

### Boolean and null

```bowie
true
false
null
```

### Array literals

```bowie
let xs = [1, 2, 3]
```

### Hash literals

```bowie
let user = {"name": "Ada", "age": 37}
```

Keys are evaluated and then stringified internally.

## Expressions and Operators

### Precedence (low to high)

1. assignment: `=`
2. logical OR: `||`
3. logical AND: `&&`
4. equality: `== !=`
5. comparison: `< <= > >=`
6. additive: `+ -`
7. multiplicative: `* / %`
8. prefix: `! - await`
9. call: `fn(...)`
10. index/member: `a[b]`, `a.b`

### Arithmetic

- `int` + `int` keeps `int`
- Any mixed numeric operation promotes to `float`
- Division by zero raises `ZeroDivisionError`

### String operations

- `+` concatenates strings
- String plus non-string uses stringified counterpart
- Comparison supports `==`, `!=`, `<`, `>`

### Logical operators

- `&&` and `||` short-circuit
- Return booleans (`true`/`false`)

### Prefix operators

- `!x` -> boolean negation of truthiness
- `-x` -> numeric negation (`int`/`float` only)

### Equality

- Numeric cross-type equality (`int` vs `float`) is supported
- For arrays/hashes/functions, equality is identity-based (same object), not deep structural

## Truthiness

Falsy:

- `null`
- `false`
- `0`
- `0.0`
- `""` (empty string)
- closed `pg_conn`

Truthy:

- everything else

## Control Flow

### `if / else if / else`

```bowie
if score >= 90 {
  println("A")
} else if score >= 80 {
  println("B")
} else {
  println("C")
}
```

### `while`

```bowie
let i = 0
while i < 3 {
  println(i)
  i = i + 1
}
```

### `for ... in`

```bowie
for item in [10, 20, 30] {
  println(item)
}
```

Important: `for ... in` currently requires an array; non-array iterables raise `TypeMismatchError`.

### `break` and `continue`

Supported inside loops.

### Increment/decrement

Both prefix and postfix forms are supported for identifiers:

```bowie
let i = 0
++i
i++
--i
i--
```

These are desugared to assignment expressions (`i = i +/- 1`).

## Functions

### Function literals

```bowie
let add = fn(a, b) {
  return a + b
}
```

### Named function declarations

At statement level:

```bowie
fn greet(name) {
  println("hi", name)
}
```

Implementation detail: top-level named `fn` statements are desugared to `let name = fn name(...) { ... }`.

### Closures

Functions capture lexical environment (`closure`) and support nested scope access.

### Return semantics

- `return expr` returns expression value
- `return` returns `null`

## Scope Model

- Lexical, chain-based environments
- Blocks (`if`, loops, explicit blocks, program) execute in nested scope
- Assignments walk outward to update existing bindings
- New `let/const` define in current scope

## Indexing and Member Access

### Array index

```bowie
let xs = [10, 20, 30]
println(xs[1])    # 20
println(xs[-1])   # 30 (negative index from end)
```

Out-of-range read returns `null`.

### String index

Returns one-character string, supports negative indexing.

### Hash access

```bowie
let u = {"name": "Ada"}
println(u["name"])
println(u.name)  # dot desugars to string-key index
```

Missing key returns `null`.

### Index assignment

```bowie
xs[0] = 99
u.name = "Grace"
u["role"] = "admin"
```

Array index assignment must be in bounds; otherwise `IndexError`.

## Modules

## Import forms

### Namespace import

```bowie
import "./math.bow" as math
println(math.PI)
```

### Named imports

```bowie
import "./math.bow" use square, cube
```

If a requested symbol is not exported, runtime raises `ImportError`.

### Star import into current scope

```bowie
import "./math.bow"
```

Imports all exported names into current environment.

## Export

```bowie
export let PI = 3.14159

export fn square(x) {
  return x * x
}
```

## Module Resolution

- Paths resolve relative to currently executing file.
- Absolute paths are supported.
- Alias paths starting with `@/` resolve from entry script directory (`project_root`).
- Modules are cached by resolved absolute path.

## Error Handling

### Runtime errors

Many invalid operations return typed errors (for example `TypeMismatchError`, `ArityError`, `ImportError`).

### `throw`

```bowie
throw "bad state"
```

`throw` converts thrown value into `ThrownError` with stringified message.

### `try / catch / finally`

```bowie
try {
  risky()
} catch (err) {
  println(err.type, err.message)
} finally {
  println("cleanup")
}
```

Behavior:

- `catch` receives a hash payload with fields:
  - `type`
  - `message`
- `finally` always runs
- Control flow/errors returned by `finally` override previous result

## Async and `await`

### `async fn`

```bowie
async fn work(x) {
  let r = await fetch("https://example.com")
  return r
}
```

Calling async functions returns a `promise`.

### `await`

- If value is non-promise: returned unchanged.
- If promise fulfilled: yields fulfillment value.
- If rejected: returns rejection value (error object if rejected with one).
- In coroutine context: awaiting pending promise yields and resumes later.
- At top level: interpreter drives event loop until promise settles.

## HTTP Server DSL

```bowie
let app = create_server(3000, fn(port) {
  println("listening on", port)
})

route(app, "GET", "/", fn(req) {
  return {"status": 200, "body": "ok"}
})

serve(app)
```

Route result can be:

- string -> response body, status 200
- hash -> expected fields:
  - `status` (int, optional; default `200`)
  - `body` (any; non-string values are stringified)
  - `headers` (hash, optional)
- error -> 500 response

Special route matching rule:

- Pattern `"/users:id"` means:
  - path must match `"/users"`
  - query parameter `id` must be present and non-empty

Request object fields passed to handlers:

- `method` (string)
- `path` (string, no query)
- `headers` (hash with lowercase keys)
- `query` (hash)
- `body` (raw string)

## Notable Current Constraints

- No class system or user-defined operators.
- `for ... in` over arrays only.
- No deep equality for arrays/hashes.
- Strings are byte-indexed.
- No regex literals in language syntax.
- Optional semicolons are accepted, but not required.
