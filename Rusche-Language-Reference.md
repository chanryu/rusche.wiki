## Overview

Rusche is a minimalist, zero-dependency language and library. This means that Rusche is not a “batteries-included” language; to make it truly useful as an embedded scripting language, you’ll need to add your own “batteries” (such as native functions and custom data types like vectors or hashmaps). However, Rusche is far from a toy language. It provides a robust foundation suitable for commercial-grade production environments. Rusche supports the following features and constructs:

- Garbage collection
- Tail-call optimization
- Lambdas and closures
- Lexical scoping and bindings
- Macros using special forms such as quasiquote (`` ` ``), unquote (`,`), and unquote-splicing (`,@`)


## Data Types

Rusche supports 4 data types.

- `Number`: 64-bit floating point number, e.g.) `1`, `-99.12`
- `String`: Text, e.g.) `"A quick brown fox"`
- `Symbol`: Name or identifier, e.g.) `car`, `num?`, `+`
- `Foreign`: A wrapper data type to support external object. See [this example](https://github.com/chanryu/rusche/blob/main/examples/rusche-cli/builtin/vec.rs) to learn more.

## Boolean Values

Rusche doesn't have a dedicated data type for boolean values. Instead, everything that's not an empty list (`()`) is truthy.

## Special Forms and Built-in Procedures

### Primitives

The following forms and procedures are implemented via native functions.

#### `atom?`
  Evaluates to true (`1`) if a given expression is an atom. Otherwise, false (`()`).
  ```scheme
  (atom? 123)      ; 1
  (atom? "str")    ; 1
  (atom? 'sym)     ; 1
  (atom? '())      ; 1
  (atom? '(1 2 3)) ; ()
  ```

#### `car`
  Returns the first element of a list.
  ```scheme
  (car '(1 2 3))   ; 1
  (car '((1 2) 3)) ; (1 2)
  (car '())        ; panic or error
  ```

#### `cdr`
  Returns the rest of a list, excluding the first element.
  ```scheme
  (cdr '(1 2 3))   ; (2 3)
  (cdr '((1 2) 3)) ; (3)
  (cdr '(1))       ; ()
  (cdr '())        ; panic or error
  ```

#### `cons`
  Creates a new pair by combining an element and a list (or another element).
  ```scheme
  (cons 1 '(2 3))  ; (1 2 3)
  (cons '(1 2) 3)  ; ((1 2) . 3)
  (cons 1 '())     ; (1)
  ```

#### `lambda`
  Creates an anonymous function or closure.
  ```scheme
  (define add (lambda (x y) (+ x y)))
  (add 2 3)        ; 5
  ```

#### `define`
  Binds a value to a symbol.
  ```scheme
  (define x 42)    ; Binds 42 to the symbol 'x'
  ```
  You can also create a named function or closure using define.
  ```scheme
  (define (add a b) (+ a b))
  ```

#### `defmacro`
  Defines a macro with custom behavior, evaluated in a delayed fashion.
  ```scheme
  (defmacro unless (cond expr)
    `(if ,cond () ,expr))
  
  (unless (= 1 2) (print "Not equal"))  ; Prints "Not equal"
  ```

#### `eq?`
  Compares two atoms for identity (returns true if they are the same atom).
  ```scheme
  (eq? 'a 'a)      ; 1
  (eq? 'a 'b)      ; ()
  (eq? '(1 2) '(1 2)) ; () ; List comparison not identity-based
  ```

#### `eval`
  Evaluates an expression in the current environment.
  ```scheme
  (eval '(+ 1 2))  ; 3
  (define x 10)
  (eval 'x)        ; 10
  ```

#### `if`
  Conditional form that selects between two branches based on a condition.
  ```scheme
  (if (= 1 1) 'true 'false)  ; true
  (if (= 1 2) 'true 'false)  ; false
  ```

#### `set!`
  Mutates the value of an already defined variable.
  ```scheme
  (define x 5)
  (set! x 10)
  x                ; 10
  ```

#### `quote` (`'`)
  Prevents evaluation of the given expression.
  ```scheme
  (quote (1 2 3))  ; (1 2 3)
  '(1 2 3)         ; (1 2 3)
  ```

#### `quasiquote` (`` ` ``)
  Partially prevents evaluation of an expression, but allows evaluation within it via unquote.
  ```scheme
  (define x 10)
  `(1 2 ,x)        ; (1 2 10)
  ```

#### `unquote` (`,`)
  Evaluates an expression within a quasiquoted expression.
  ```scheme
  (define y 20)
  `(1 ,y 3)        ; (1 20 3)
  ```

#### `unquote-splicing` (`,@`)
  Splices the result of evaluating a list within a quasiquoted list.
  ```scheme
  (define z '(4 5 6))
  `(1 2 ,@z)       ; (1 2 4 5 6)
  ```


### Extended primitives, a.k.a Prelude

The following extended primitives are implemented via Rusche itself. Please check [prelude.rs](https://github.com/chanryu/rusche/blob/main/src/prelude.rs) to see how they are actually implemented.

`append`, `apply`, `assoc`, `and`, `or`, `not`, `begin`, `caar`, `cadr`, `cdar`, `cdar`, `cond`, `let`, `list`, `map`, `null?`, `pair`, `while`

### Number functions

#### `num?`
  Evaluates to true (`1`) if the given expression is a number, otherwise false (`()`).
  ```scheme
  (num? 123)    ; 1
  (num? "123")  ; ()
  (num? 'sym)   ; ()
  ```

#### `num-add`, `+`
  Adds two or more numbers.
  ```scheme
  (num-add 1 2) ; 3
  (+ 1 2 3)     ; 6
  ```

#### `num-subtract`, `-`
  Subtracts two numbers (or more, in sequence).
  ```scheme
  (num-subtract 8 3) ; 5
  (- 5 2)            ; 3
  (- 10 4 2)         ; 4
  ```

#### `num-multiply`, `*`
  Multiplies two or more numbers.
  ```scheme
  (num-multiply 5 6) ; 30
  (* 2 3)            ; 6
  (* 2 3 4)          ; 24
  ```

#### `num-divide`, `/`
  Divides two numbers.
  ```scheme
  (num-divide 15 3) ; 5
  (/ 10 2).         ; 5
  ```

#### `num-modulo`, `%`
  Returns the remainder of dividing two numbers.
  ```scheme
  (num-modulo 25 7) ; 4
  (% 10 3)          ; 1
  ```

#### `num-less`, `<`
  Compares two numbers, returns true (`1`) if the first is less than the second, otherwise false (`()`).
  ```scheme
  (num-less 2 8) ; 1
  (< 3 5)        ; 1
  (< 10 5)       ; ()
  ```

#### `num-greater`, `>`
  Compares two numbers, returns true (`1`) if the first is greater than the second, otherwise false (`()`).
  ```scheme
  (num-greater 7 6) ; 1
  (> 5 3)           ; 1
  (> 2 4)           ; ()
  ```


#### `num-parse`
  Parses a string into a number if possible, otherwise returns false (`()`).
  ```scheme
  (num-parse "123")  ; 123
  (num-parse "abc")  ; ()
  ```

### String functions

#### `str?`
  Evaluates to true (`1`) if the given expression is a string, otherwise false (`()`).
  ```scheme
  (str? "hello")   ; 1
  (str? 123)       ; ()
  (str? 'sym)      ; ()
  ```

#### `str-compare`
  Compares two strings lexicographically, returns `1` if the first is greater, `-1` if the second is greater, and `0` if they are equal.
  ```scheme
  (str-compare "abc" "def")  ; -1
  (str-compare "xyz" "abc")  ; 1
  (str-compare "same" "same"); 0
  ```

#### `str-concat`
  Concatenates two or more strings.
  ```scheme
  (str-concat "hello" " " "world")  ; "hello world"
  ```

#### `str-length`
  Returns the length of a string.
  ```scheme
  (str-length "hello")   ; 5
  (str-length "")        ; 0
  ```

#### `str-slice`
  Extracts a substring from a string, given a start and end index.
  ```scheme
  (str-slice "hello" 1 4)    ; "ell"
  (str-slice "world" 0 3)    ; "wor"
  (str-slice "example" 1 -1) ; "xampl"
  ```