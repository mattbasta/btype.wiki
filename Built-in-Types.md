## `int`

An `int` represents a signed 32-bit integer.

## `bool`

A `bool` represents a single bit, and is generally stored as a single byte. Classes containing multiple `bool`s may collapse those bytes.

## `float`

A `float` represents a 64-bit floating-point number.

## `str`

A `str` represents a fixed-size array of integers. Strings do not include encoding information or state.

### `staticstr`

A `staticstr` is an internal type that extends `str`. This type is returned by string literals and is used to allow the compiler to include a single copy of each string. The contents of a `staticstr` live outside the heap, meaning their data does not need to be copied for each instance. References to `staticstr`s are simple pointers, meaning they are represented as a 32-bit unsigned integer.

`staticstr`s cannot be dynamically created.
