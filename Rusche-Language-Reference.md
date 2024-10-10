# General

Even though Rusche has a humble beginning, i.e., teaching myself Rust by writing a scheme interpreter, it is a full-blown general purpose programming language. Rusche support the following constructs:

- Garbage collection
- Tail-call optimization
- Lambdas and closures
- Lexical scopes and binding
- Macros using special forms like qusiquote (`` ` ``), unquote (`,`), unquote-splicing (`,@`)

# Data Types

- `Number`: 64-bit floating point number
- `String`: 
- `Symbol`

# Special Forms and Built-in Procedures

## Primitives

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



## Extended primitives (Prelude)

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

##

## Numeric procedures

- `num?`
- `num-add`, `+`
- `num-subtract`, `-`
- `num-multiply`, `*`
- `num-divide`, `/`
- `num-modulo`, `%`
- `num-less`, `<`
- `num-greater`, `>`
- `num-parse`

## String procedures

- `str?`
- `str-compare`
- `str-concat`
- `str-length`
- `str-slice`
