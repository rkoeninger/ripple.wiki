Some Fexpr notes:

```
; Fexpr style
(def defn (fn (&id &params &body)
  (def id (fn params body))))

; Macro style
(defmacro defn (fn (id params body)
  (cons (quote def) (cons id (cons
    (cons (quote fn) (cons params (cons body ()))) ())))))

(defn and (x &y)
  (if x (eval y) false))

(defn reduce (f acc list)
  (if (cons? list)
    (reduce f (f acc (head list)) (tail list))
    acc))

(reduce and true (quote (true false true true false)))

```

This can work if we capture the local state in `reduce`
including the value of `list`
with the expression `(head list)`
so when we `(eval (head list))`, we get the value
intended by `reduce`.

We might need several forms:

  - `(quote x)`             Just returns the ast `x as a value (the identity fexpr)
  - `(quote-capture x)`     Returns Quote object that also contains local state (should local state always be captured?)
  - `(eval x)`              Evals `x as if it were at the root/global scope (or with whatever captured state it had?)
  - `(eval-here x)`         Evals `x with the local variable stack (pushed on top of the captured local state?)

Fexprs are functions with implicit (quote ) around each argument