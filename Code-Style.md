This document is intended as a guide and not a rule.


## Whitespace

Indentation should be four spaces, not tabs.

Add one space after `operator`, before and after binary operators (`x + y`).

Never add whitespace before a semicolon.

Never add whitespace before the opening `(` in a function call.

Never add whitespace before traits (`func<null>`).

All commas should be followed by exactly one space (`foo(x, y, z)`). The exception to this rule is for sequences that span multiple lines. In this case, each element of a sequence should be on its own line with the comma at the end of the line.


## Curly Braces

Opening curly braces should be on the same line as the declaration that opens them ([BSD KNF style](http://en.wikipedia.org/wiki/Indent_style#BSD_KNF_style)).


## Comments

Comments on the same line as code should be prefixed with two spaces:

```btype
foo();  # Two spaces go before a comment.
```


## Variables

Declarations should prefer the `var x` syntax. Typed declarations should be used to minimize confusion and help explain a piece of code.

```btype
var x = foo('x');
var y = foo('y');
var z = foo('z');
var a = bar('a');
var b = bar('b');
var c = bar('c');

# vs

float:x = foo('x');
float:y = foo('y');
float:z = foo('z');
int:a = bar('a');
int:b = bar('b');
int:c = bar('c');
```




## Symbols

Symbols (names) should always be written in camelCase, except for class names which should be written in PascalCase.