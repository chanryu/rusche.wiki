## General

Even though Rusche has a humble beginning, i.e., teaching myself Rust by writing a scheme interpreter, it is a full-blown general purpose programming language. Rusche support the following constructs:

- Garbage collection
- Tail-call optimization
- Lambdas and closures
- Lexical scopes and binding
- Macros using special forms like qusiquote (`` ` ``), unquote (`,`), unquote-splicing (`,@`)

## Data Types

Rusche supports 4 data types.

- `Number`: 64-bit floating point number, e.g.) `1`, `-99.12`
- `String`: Text, e.g.) `"A quick brown fox"`
- `Symbol`: Name or identifier, e.g.) `car`, `num?`, `+`
- `Foreign`: A wrapper data type to support external object. See [this example](https://github.com/chanryu/rusche/blob/main/examples/rusche-cli/builtin/vec.rs) to learn more.

## Special Forms and Built-in Procedures

### Primitives

The following forms and procedures are implemented via native functions.

- `atom?`
- `car`
- `cdr`
- `cons`
- `define`
- `defmacro`
- `eq?`
- `eval`
- `if`
- `lambda`
- `quote` (`'`)
- `quasiquote` (`` ` ``)
- `set!`
- `unquote` (`,`)
- `unquote-splicing` (`,@`)


### Extended primitives (Prelude)

The following extended primitives are implemented via Rusche itself. Please check [prelude.rs](https://github.com/chanryu/rusche/blob/main/src/prelude.rs) to see how they are actually implemented.

- `append`
- `apply`
- `assoc`
- `and`, `or`, `not`
- `begin`
- `caar`, `cadr`, `cdar`, `cdar`
- `cond`
- `let`
- `list`
- `map`
- `null?`
- `pair`
- `while`

### Number functions

- `num?`
- `num-add`, `+`
- `num-subtract`, `-`
- `num-multiply`, `*`
- `num-divide`, `/`
- `num-modulo`, `%`
- `num-less`, `<`
- `num-greater`, `>`
- `num-parse`

### String functions

- `str?`
- `str-compare`
- `str-concat`
- `str-length`
- `str-slice`
