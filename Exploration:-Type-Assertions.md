In a world with generic types, it may be desirable to have not only generic types (a la C++ templates), but also in other contexts, like functions. In an object with a type attribute, it may also be useful to vary functionality based on the attribute's type. In all of these cases, the type logic should be able to occur statically at compile time.

## Proposal

A new `switchtype` keyword is introduced. A type assertion block is declared in a manner similar to that of a `switch` statement:

```btype
switchtype x {
  case int:
    sum = sum + x;
    break;
  case float:
    sum = sum + math.floor(x);
    break;
}
```

When a generic type is introduced into a code path, its type is unknown at the point of declaration. This is because the type is only defined when the parent object's shape or parent function's signature is used in another piece of code. At the point where the object's shape or function's signature is defined, type validation will occur. At this point, type validation will attempt to match the predefined type for each `case` statement. If none of the types for any `case` matches, the block is ignored. If a case does match, only that block will be validated.

When the compiler is translating the code to the target, any code path with generic types will be reproduced once for each possible combination of types. In each version, the `switchtype` statement will be evaluated to match the provided types. Only matching `cases` will be present in the output.

### Fallthroughs

Fallthroughs are disallowed as part of this proposal. In the initial implementation, each `case` *must* end with either a `break`, `continue` (if the `switchtype` statement is within a loop), or `return` statement.


### `default`

This proposal does not provide a means of using a `default`.


### Constraints

- The compiler must already support generic types for the construct in which `switchtype` is used.


### Future Work

In the future, the following concepts are welcome for exploration:

- Fallthrough support
- Default case
- Tuple syntax (e.g., `switchtype x, y {case int, str: foo(x, y);break;}`)
- Support for interfaces, if interface support is added
