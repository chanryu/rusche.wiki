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

# Forms and Procedures

## Standard Forms

| Purpose | Forms |
| -- | -- |
| Definition | `define` |
| Binding constructs | `let` |
| Conditional evaluation | `if` |
| Sequential evaluation | `begin` |
| Iteration | `lambda` |
| Quoting | `quote` (`'`), `quasiquote` (`` ` ``), `unquote` (`,`), `unquote-splicing` (`,@`) |
| Assignment | `set!` |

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
- `set!`

## Macro Forms

- `quasiquote` (`` ` ``)
- `unquote` (`,`)
- `unquote-splicing` (`,@`)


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
