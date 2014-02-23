# Operator Precedence

The lower the value, the higher the precedence. A value of 0 will always
force the operator to terminate all other infix operators. Two operators of
the same precedence will terminate each other.

    x + y * z -> (+ x (* y z))
    x * y / z -> (* x (/ y z))
    x * y - z -> (- (* x y) z)
