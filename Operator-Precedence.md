# Operator Precedence

The lower the value, the lower the precedence. Two operators of the same
precedence will terminate each other.

    x + y * z -> (+ x (* y z))
    x * y / z -> (* x (/ y z))
    x * y - z -> (- (* x y) z)

The following is a complete list of precedences:

1. **Grouping - `,`:** Used inside function calls and certain literals.
2. **Assignment - `=`:** Declarations must be statements; this only applies to
   assignments used as expressions.
3. **Logical Or - `or`**
4. **Logical And - `and`**
5. **Equality Binop - `==`, `!=`**
6. **Relational Binop - `<`, `>`, `<=`, `>=`**
7. **Bitwise Operators - `&`, `|`, `^`**
8. **Bitshift Operators - `<<`, `>>`**
9. **Addition and Subtraction - `+`, `-`**
10. **Multiplication and Division - `*`, `/`, `%`**
11. **Members and Function Calls**


Some notes:

- Assignments are expressions and may be used where any expression would be
  used.