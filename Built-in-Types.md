## `int`

An `int` represents a signed 32-bit integer.

## `bool`

A `bool` represents a single bit, and is generally stored as a single byte. Classes containing multiple `bool`s may collapse those bytes.

## `float`

A `float` represents a 64-bit floating-point number.

## `str`

A `str` represents a fixed-size array of integers. Strings do not include encoding information or state. It is stored in the following form:

- 4 bytes: string length
- N*4 bytes: string data, where N is the length of the string.

A string requires `(N + 1) * 4` bytes to represent its contents.

### `asciistr`

This type extends `str`. Unlike `str`, `asciistr` stores each byte as an 8-bit unsigned integer rather than a 32-bit unsigned integer. This is useful for storing plain ascii data or data that has been encoded with, for instance, UTF-8. Decoding `asciistr` will always yield a `str`. `asciistr` cannot be encoded (since it is already ASCII).

## `func`

A `func` represents a piece of executable code. It is a complex data type, having the following structure:

- 4 bytes: Unique ID that corresponds with the executable function (function table index)
- 4 bytes: Pointer to `funcctx` object, or `null`

A `func` is expressed in the following form:

```btype
func<retType, param1Type, param2Type>
```

The `func` type has a number of uses:

- **Ensuring type safety when executing first class functions.** Functions may only be called with a parameter list and return type that corresponds with the function.
- **Managing references to the function context.** Keeping this reference prevents the context from being prematurely garbage collected while also ensuring that it is garbage collected appropriately.

Because every function that is accessed as an object is passed a context, a context is always used and is always necessary. Global functions are passed a null context since they can never access a lexical scope. Side effect-free functions should be passed a null context as well, since it will be unused (and only serves to prevent the object from being collected).

## Private Types

A number of private types are included in BType that allow the language to perform well while still offering a broad feature set.

### `staticstr`

A `staticstr` is an internal type that extends `str`. This type is returned by string literals and is used to allow the compiler to include a single copy of each string. The contents of a `staticstr` live outside the heap, meaning their data does not need to be copied for each instance. References to `staticstr`s are simple pointers, meaning they are represented as a 32-bit unsigned integer.

`staticstr`s cannot be dynamically created.

### `staticasciistr`

This type behaves identically to `staticstr` with the exception that it extends `asciistr`.

### `funcctx`

This data type is never exposed to the developer and is created at compile time. It can only be created by generated code. This type is used to store variables accessed lexically from nested scopes.