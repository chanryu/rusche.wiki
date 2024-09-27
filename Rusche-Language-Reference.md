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

# Built-in Forms

## Lisp Primitives - General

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
- `set!`

## Lisp Primitives - Quotes

- `quote` (`'`)
- `quasiquote` (`` ` ``)
- `unquote` (`,`)
- `unquote-splicing` (`,@`)


## Number Functions

- `num?`
- `num-add`
- `num-subtract`
- `num-multiply`
- `num-divide`
- `num-modulo`
- `num-less`
- `num-greater`
- `num-parse`

## String Functions

- `str?`
- `str-compare`
- `str-concat`
- `str-length`
- `str-slice`
