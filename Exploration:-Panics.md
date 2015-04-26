In order to facilitate the handling of critical exceptions, this exploration introduces the concept of a "panic". A panic is a hard exception that ends the execution of the current program. A panic cannot be cancelled as part of this proposal.


## Proposal

The keywords `raise`, `catch`, and `finally` are introduced.

`raise` can be used as a statement anywhere. It should be followed immediately by an expression that returns a string.

`finally` and `catch` are used to define blocks within any scope that are used to handle panics. They should be followed immediately by an identifier (to define the panic's name), and subsequently by a block that defines handling code for the panic:

```btype
func foo() {
    raise "oh no!";

    catch err {
        debug.printstr(err); # Prints the panic
        # do some cleanup
    }
}
```

There may be only one `finally` or `catch` block per scope. Variables defined inside the block are not available to the rest of the scope.

When a panic is raised, the string that's provided is stored globally. The identifier used in each block simply provides a reference to the string.

Using a `return` statement inside a block short-circuits the block. `return` statements must be bare.

If a panic is raised, function calls made from these blocks to functions that define a `finally` or `catch` block are disallowed. This check is implemented at runtime.

Blocks defined with `catch` will only execute when a panic is raised. Blocks defined with `finally` will always execute, regardless of whether a panic is raised or not.


```btype
func foo() {
    var file = open('foo.txt');
    processFile(file);
    finally err {
        # This will always execute.
        file.close();
    }
}
func bar() {
    var file = open('foo.txt');
    processFile(file);
    catch err {
        # This will execute only if there's a panic, meaning the file
        # may never be closed during normal execution! :(
        file.close();
    }
}
```

When a `finally` block executes when no panic has been raised, the identifier referencing the panic will be set to `null`.

Besides during the panic-handling case, `finally` blocks will execute in any of the following conditions:

- The last statement in the function has finished executing.
- `return` has been called.

Operator overloading functions may not contain `catch` or `finally` statements as a part of this proposal, though support may be added at a later date.


### Built-in panics

- **Accessing out-of-bounds array elements:** "index N is outside the bounds of the array"
- **Division by zero:** "divide by zero"
- **Out-of-memory:** "out of memory"
- **Null-dereferencing errors:** "accessing member 'X' on null object"
- **Null function call errors:** "call to function set to null"


### Nested Panics

If a panic is raised while another panic is being handled, the old panic is discarded and the new panic takes precedence. If a panic is raised within a `finally` statement, the block will terminate immediately and proceed to what would otherwise be the next `finally` block.


## Unanswered Questions

- Should line/column numbers be made available for the panic?
- Where should OOM errors be stored? Should they be created preemptively?
- 