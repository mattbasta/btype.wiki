In order to facilitate the handling of critical exceptions, this exploration introduces the concept of a "panic". A panic is a hard exception that ends the execution of the current program. A panic cannot be cancelled as part of this proposal.


## Proposal

### `error` type

A new built-in type `error` is introduced. It has a similar interface to the following (though it is not extensible as part of this proposal):

```btype
object error {
    final str:message;
    final int:line;
    final int:column;
    final str:sourceFuncName;

    constructor(str:message, int:line, int:column, str:sourceFuncName) {
        self.message = message;
        self.line = line;
        self.column = column;
        self.sourceFuncName = sourceFuncName;
    }
}
```


### Raising panics

The keywords `raise`, `catch`, and `finally` are introduced.

`raise` can be used as a statement anywhere. It should be followed immediately by an expression that returns a string.

`finally` and `catch` are used to define blocks within any scope that are used to handle panics (function declarations, function expressions, operator statements, methods, constructors, object operator statements, etc.). `catch` can be followed immediately by an identifier (to accept a reference to the panic), and should subsequently be followed by a block that defines handling code for a panic. `finally` should be followed immediately by a block that defines code for cleaning up at the end of the execution of the function.

```btype
func foo() {
    raise "oh no!";

    catch err {
        debug.printstr(err.message); # Prints the panic
    }
    finally {
        cleanup();
    }
}
func bar() {
    raise "yolo";
    catch {
        # Omitting the identifier simply doesn't create a copy of the
        # `error` object.
        debug.printstr("something broke");
    }
    finally {
        cleanup();
    }
}
```

There should be only one `catch` block per scope and there may only be one `finally` block per scope. If multiple `catch` blocks are defined, only the first will be triggered; additional `catch` blocks are available for future use. Variables defined inside the block are not available to the rest of the scope. If `finally` is defined, it must be the last statement in the scope. If `catch` is defined, it must be the last statement, or the second to last statement if a `finally` statement is present.

`return` is not allowed inside a `finally` block.

When a panic is raised, a copy of the string that's provided is inserted into the `message` field of a predefined global value of type `error`. The identifier used in each block simply provides a copy of this object (it is immutable).

`catch` blocks will only execute when a panic is raised. `finally` blocks will always execute, regardless of whether a panic is raised or not.


```btype
func foo() {
    var file = open('foo.txt');
    processFile(file);
    catch err {
        debug.printstr(err.message);
    }
    finally {
        # This will always execute.
        file.close();
    }
}
```

Besides during the panic-handling case, `finally` blocks will execute in any of the following conditions:

- The last statement in the function has finished executing.
- `return` has been called.

Operator overloading functions may not contain `catch` or `finally` statements as a part of this proposal, though support may be added at a later date.


### Built-in panics

- **Accessing out-of-bounds array elements:** "index N is outside the bounds of the array"
- **Null-dereferencing errors:** "accessing member 'X' on null object" (e.g., `(null as Foo?).bar`)
- **Null function call errors:** "call to function set to null" (e.g., `(null as func<>?)()`)
- **Cast from null:** "null value cast to non-nullable type" (e.g., `(null as Foo?) as Foo`)


#### Runtime errors that do not raise panics

- **Division by zero:** Dividing by zero yields the double-precision floating point representation of infinity or negative infinity.
- **Out-of-memory:** Memory-related exceptions are handled by the VM or runtime of the compile target. That is, the `js` compile target may choose to allow the browser or JavaScript runtime to crash, while the `asmjs` compile target may choose to resize the typed array heap. A compile target may choose to raise a panic (in the style of OOM errors on the JVM), but this is to be defined by the implementation.

### Nested Panics

If a panic is raised while another panic is being handled, the old panic is discarded and the new panic takes precedence. If a panic is raised within a `catch` or `finally` statement, the block will terminate immediately and proceed to what would otherwise be the next `finally` block in a parent in the call stack.

```btype
func foo() {
    debug.printstr('foo');
    bar();
    finally {
        debug.printstr('foo finally');
    }
}
func bar() {
    debug.printstr('bar');
    catch err {
        debug.printstr('bar catch'); # Does not catch the panic from below
    }
    finally {
        raise 'bar';
        debug.printstr('bar finally'); # Never executes
    }
}

foo();
# Output:
#  foo
#  bar
#  foo finally
```

```btype
func parent() {
    debug.printstr('parent');
    foo();
    catch {
        debug.printstr('parent catch');
    }
}
func foo() {
    debug.printstr('foo');
    raise 'foo';
    catch {
        debug.printstr('foo catch1');
        bar();
        debug.printstr('foo catch2');
    }
}
func bar() {
    debug.printstr('bar');
    raise 'bar';
}

parent();
# Output:
#  parent
#  foo
#  foo catch1
#  bar
#  parent catch
```


## Future Work

- Support for extending the `error` type and adding matching support to `catch` blocks to allow for handing different types of panics.
- Allow for `return` within `finally` to short-circuit a `finally` block.
- Consider `catch` and `finally` in the root of a module to globally handle uncaught exceptions and provide cleanup