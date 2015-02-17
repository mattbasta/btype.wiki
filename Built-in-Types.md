## Primitives

### `int`

An `int` represents a signed 32-bit integer. `-0` is not considered a valid integer value.

### `bool`

A `bool` represents a single bit, and is generally stored as a single byte. Classes containing multiple `bool`s may collapse those bytes.

### `float`

A `float` represents a 64-bit floating-point number.

### `sfloat`

An `sfloat` has the exact semantics of `float`, except it represents a 32-bit floating point number.

### Casting Primitives

This section does not discuss the syntax of casting primitives, only the behavior involved. In each example, `float` can be substituted with `float`.

- `int` to `float`: The value will be converted to the nearest possible floating point number.
- `int` to `bool`: The `bool` will be `true` in all cases except when the value is exactly equal to zero.
- `float` to `bool`: The `bool` will be `true` in all cases except when the value is a representation of zero.
- `float` to `int`
  - `NaN` casts to `0`
  - Infinity and negative infinity cast to `0`
  - `0.0` and `-0.0` both cast to `0`
- `bool` to `int`: `true` casts to `1`, while `false` casts to `0`
- `bool` to `float`: `true` casts to `1.0`, while `false` casts to `0.0`

Private casts:
- `byte` to `int`: The value of the `byte` will be converted directly to its representation as an `int`.
- `byte` to `float`: The value of the `byte` will be converted directly to the nearest possible floating point number.
- `byte` to `bool`: The `bool` will be `true` in all cases except where the value is `0`.
- `uint` to `int`: This is currently not allowed, though it may be in the future.
- `uint` to `float`: The value of the `uint` will be converted directly to the nearest floating point number.
- `uint` to `bool`: The `bool` will be `true` in all cases except where the value is `0`.
- `uint` to `byte`: This is currently not allowed.
- `byte` to `uint`: The value of the `byte` will be converted directly to its representation as a `uint`.


## Composite Types

### `array`

An `array` is a fixed-length, homogeneous sequence of data. The type of content that is stored in the array is represented by the first type attribute (`attributes[0]`). It is represented in the following form:

- `uint`: A 32-bit unsigned integer to store the length of the array
- Contents: Each element (or in the case of composite/complex types, a reference to each element) is stored in sequence. The storage cost is `N * sizeof(attributes[0])`.

An `array` is expressed in the following form:

```btype
array<contentType>
```
### `str`

A `str` is an extension of `array` where the type of the data is fixed as `uint`. No attributes are accepted for a `str`.

All methods on this type return a new `str` instance. The type is immutable: modifying it in any way will return a new instance.

#### `asciistr`

This type extends `str`. Unlike `str`, `asciistr` stores each character as a `byte` rather than a `uint`.

This type exists purely for performance and optimization purposes. This is useful for storing encoded or plain ASCII data. Decoding `asciistr` will always yield a `str`. `asciistr` cannot be encoded (since it is already ASCII).

### `func`

A `func` represents a piece of executable code. It has the following structure:

- 4 bytes: Unique ID that corresponds with the executable function (function table index)
- 4 bytes: Pointer to `funcctx` object, or `null`

A `func` is expressed in the following form:

```btype
func<retType, param1Type, param2Type>
```

A `func` with a void return type is expressed in the following form:

```btype
func<null, param1Type, param2Type>
```

The `func` type has a number of uses:

- **Ensuring type safety when executing first class functions.** Functions may only be called with a parameter list and return type that corresponds with the function.
- **Managing references to the function context.** Keeping this reference prevents the context from being prematurely garbage collected while also ensuring that it is garbage collected appropriately.

Because every function that is accessed as an object is passed a context, a context is always used and is always necessary. Global functions are passed a null context since they can never access a lexical scope. Side effect-free functions should be passed a null context as well, since it will be unused (and only serves to prevent the object from being collected).

A `func` type is represented in the following way:

- `uint`: An unsigned integer representing a unique-by-shape\* identifier for the function that is referenced.
- `funcctx`: A pointer to a function context.

\* "Unique-by-shape" implies that the identifier is unique for all functions that have the same parameter types and return type.

## Private Types

A number of private types are included in BType that allow the language to perform well while still offering a broad feature set.

### `byte`

A `byte` is a primitive internal type used to optimize memory use. It is represented as an unsigned 8-bit integer.

This type is used as the storage medium for `asciistr` and `staticasciistr`.

### `uint`

A `uint` is an internal type used to optimize memory use. It is represented as an unsigned 32-bit integer.

This type is used as the storage medium for `str` and `staticstr`, as well as for storing length information for arrays.

### `staticstr`

A `staticstr` is an internal type that extends `str`. This type is returned by string literals and is used to allow the compiler to include a single copy of each string. The content of a `staticstr` is allocated statically at the initialization of the application with a reference count of 1, meaning the content will never be garbage collected.

`staticstr`s cannot be dynamically created.

Because they will never be garbage collected, `staticstr`s may be implemented without (or with noop) finalizers, though it may be impossible to eliminate finalizers in certain targets.

`staticstr`s are immutable. Modifying a `staticstr` will create a new `str` instance.

### `staticasciistr`

This type behaves identically to `staticstr` with the exception that it extends `asciistr`.

### `funcctx`

This data type is never exposed to the developer and is created at compile time. It can only be created by generated code. This type is used to store variables accessed lexically from nested scopes. The compiler will create this type at the start of a function whose variables are accessed lexically and store those variables within the object. All references to those variables will be transformed to member lookups on the `funcctx` object.

Each type attribute on the `funcctx` corresponds with a single referenced variable.

## Virtual Types

A virtual type is a type that is added for completeness but doesn't represent an actual object in memory.

### `module`

The `module` type represents the type of variable that is declared through an `import` statement. When an `import` statement exists, the internal representation of the current context binds the variable name that was imported (and potentially aliased) to a virtual object of type `module`. When the contents of a module are referenced, the target is linked directly. The final generated code will not contain any structures resembling or representing the module interface.

`module` variables currently cannot be created through any means other than importing them. `module`s do not have any attributes, and consequently, they cannot be written to (only read from) as they are unique.


### `foreign`

A foreign type is a representation of a function that does not existing with BType code. There are three associated virtual types. All three report as `foreign`, but have distinct purposes.


#### `stdlib`

The `stdlib` type is used to reference groups of related functions within a single standard library module outside BType code. At the time of writing, there is only one: `Math` exposed by the `foreign` special module.

In JavaScript and asm.js, these compile to `stdlib.StdlibTypeName`. Attempting to use this type in any context other than the base of a member expression will result in a type validation error.

Functions within a standard library are defined explicitly in the `foreign` module with a set of stubs. These enable type checking on the functions, as the type signature of these functions is known in advance.

#### `foreign`

The `foreign` type is used to reference a single external function within the global foreign namespace outside BType code. This type cannot be used directly; instead, it must be used in conjunction with the foreign curry types.

In JavaScript and asm.js, these compile to `foreign.ForeignName`. Attempting to use this type directly will always result in a validation error except in the case where it is the base of a member expression that is of the foreign curry type.

Foreign typed references are returned by accessing a member of `foreign.external` where the name of the member is the name of the foreign function.


#### `foreign_curry`

The `foreign_curry` type is defined as a means of typing foreign functions implicitly rather than explicitly. That is, there need not be a formal function definition in order to provide types.

A `foreign_curry` typed function reference is returned when accessing the member of a `foreign` typed reference. The name of the member relates to the type in the corresponding position in the function's attributes. That is, a function that would be represented by `func<int, float, bool>` would be accessed as `foreign.external.Foo.int.float.bool`. For example:

```btype
import foreign;

func float:getHypot(int:x, int:y) {
    return foreign.external.Hypot.float.int.int
}
export getHypot;
```

Because `null` is a keyword in BType, void functions (normally represented with `null` as the first type attribute) use `_null` as the return type: `foreign.external.Foo._null`. `_null` is not permitted in any other position.