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

## Boolean Values

Rusche doesn't have a dedicated data type for boolean values. Instead, everything that's not an empty list (`()`) is truthy.

## Special Forms and Built-in Procedures

### Primitives

Here’s the completion for the rest of the commands based on the style you used for `atom?`:

### Primitives

The following forms and procedures are implemented via native functions.

- `atom?`: Evaluates to true (`1`) if a given expression is an atom. Otherwise, false (`()`).
  ```scheme
  (atom? 123)      ; 1
  (atom? "str")    ; 1
  (atom? 'sym)     ; 1
  (atom? '())      ; 1
  (atom? '(1 2 3)) ; ()
  ```

- `car`: Returns the first element of a list.
  ```scheme
  (car '(1 2 3))   ; 1
  (car '((1 2) 3)) ; (1 2)
  (car '())        ; panic or error
  ```

- `cdr`: Returns the rest of a list, excluding the first element.
  ```scheme
  (cdr '(1 2 3))   ; (2 3)
  (cdr '((1 2) 3)) ; (3)
  (cdr '(1))       ; ()
  (cdr '())        ; panic or error
  ```

- `cons`: Creates a new pair by combining an element and a list (or another element).
  ```scheme
  (cons 1 '(2 3))  ; (1 2 3)
  (cons '(1 2) 3)  ; ((1 2) . 3)
  (cons 1 '())     ; (1)
  ```

- `lambda`: Creates an anonymous function or closure.
  ```scheme
  (define add (lambda (x y) (+ x y)))
  (add 2 3)        ; 5
  ```

- `define`: Binds a value to a symbol.
  ```scheme
  (define x 42)    ; Binds 42 to the symbol 'x'
  ```
  You can also create a named function or closure using define.
  ```scheme
  (define (add a b) (+ a b))
  ```

- `defmacro`: Defines a macro with custom behavior, evaluated in a delayed fashion.
  ```scheme
  (defmacro unless (cond expr)
    `(if ,cond () ,expr))
  
  (unless (= 1 2) (print "Not equal"))  ; Prints "Not equal"
  ```

- `eq?`: Compares two atoms for identity (returns true if they are the same atom).
  ```scheme
  (eq? 'a 'a)      ; 1
  (eq? 'a 'b)      ; ()
  (eq? '(1 2) '(1 2)) ; () ; List comparison not identity-based
  ```

- `eval`: Evaluates an expression in the current environment.
  ```scheme
  (eval '(+ 1 2))  ; 3
  (define x 10)
  (eval 'x)        ; 10
  ```

- `if`: Conditional form that selects between two branches based on a condition.
  ```scheme
  (if (= 1 1) 'true 'false)  ; true
  (if (= 1 2) 'true 'false)  ; false
  ```

- `set!`: Mutates the value of an already defined variable.
  ```scheme
  (define x 5)
  (set! x 10)
  x                ; 10
  ```

- `quote` (`'`): Prevents evaluation of the given expression.
  ```scheme
  (quote (1 2 3))  ; (1 2 3)
  '(1 2 3)         ; (1 2 3)
  ```

- `quasiquote` (`` ` ``): Partially prevents evaluation of an expression, but allows evaluation within it via unquote.
  ```scheme
  (define x 10)
  `(1 2 ,x)        ; (1 2 10)
  ```

- `unquote` (`,`): Evaluates an expression within a quasiquoted expression.
  ```scheme
  (define y 20)
  `(1 ,y 3)        ; (1 20 3)
  ```

- `unquote-splicing` (`,@`): Splices the result of evaluating a list within a quasiquoted list.
  ```scheme
  (define z '(4 5 6))
  `(1 2 ,@z)       ; (1 2 4 5 6)
  ```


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
