Flattening is a step that's performed during the compilation process to reduce high-level concepts (like short-circuiting of `and` and `or`) to a lower-level set of commands. This results in the output AST tree containing only a subset of the possible nodes that could have been present originally in the tree.

The name "flattening" is given because the final AST tree is oftentimes much shallower than the input tree.


## Process

The flattener starts by iterating each function body in a tree. From there, each statement within each body is traversed (inclusive). If a block is encountered (`if`, `else`, `for`, etc.), it is ignored. When all statements have been traversed, the flattener visits each of the blocks, recursively applying the process until all statements have been visited.

When a statement is encountered, a series of rules are applied to decide whether to mark it or any of its sub-nodes for flattening. There are two types of flags that can be set:

- Flatten Node
- Flatten Node's Children

The first flag, when set, creates a declaration immediately before the current statement and assigns the node in question to the newly defined variable. The node is then replaced in the tree with a symbol lookup pointing at the defined variable. For instance:

```btype
test(foo and bar);

# becomes

var $temp = foo and bar;
test($temp);

# This final form facilitates the eventual transformation of
# the logical operator into the following:

var $temp = foo;
if (foo) {
    $temp = bar;
}
test($temp);
```

The second flag behaves in the opposite way: each sub-node is treated as if it should be flattened. This is done because uplifting a single sub-node within a statement may have unintended side-effects. For instance:

```btype
var i = 10;

func bool:divide() {
    i = i / 2;
    return true;
}

func bool:add() {
    i = i + 10;
    return true;
}

foo(divide(), doSomething() and add());

# When `foo()` is finally called, `i` equals 15

```

If the above was simply flattened using the first flag alone, the following code is produced:

```btype

var i = 10;

func bool:divide() {
    i = i / 2;
    return true;
}

func bool:add() {
    i = i + 10;
    return true;
}

# Yes, this would eventually be transformed further, but
# this is sufficient for the sake of example:
var $temp = doSomething() and add();
foo(divide(), $temp);

# When `foo()` is finally called, the value of `i` is 10
```

The value of `i` is different because the order in which `add()` and `divide()` are executed is different.

To avoid this, the second type of flag is used. This flag forces all sub-nodes of a node to be flattened:

```btype

var i = 10;

func bool:divide() {
    i = i / 2;
    return true;
}

func bool:add() {
    i = i + 10;
    return true;
}

var $temp1 = divide();
var $temp2 = doSomething() and add();
foo($temp1, $temp2);

# When `foo()` is finally called, the value of `i` is 15
```

The rules for this setting flags are as follows:

- Binary operator nodes receive flag 1 if any descendant node is a `LogicalBinop`.
- Function calls receive flag 2 if they are the ancestor of a `LogicalBinop`.
- Any child of `Return` that is not a `Literal` containing a primitive, is not a `Symbol`, and is not a `New` will receive flag 1.
- Any `Member` will receive flag 1 if the `Member` points to a method on the base and the node is not the callee of a `CallRef` (no other type of call node is possible at this point in compilation for a method).


## `LogicalBinop` Flattening

The final step of the process is to flatten `LogicalBinop`s as outlined above. After each block has been iterated in the previous section, it will be iterated a second time. At this point, all `LogicalBinop` nodes will only exist as the child of `Assignment` statements, so simply iterating the statements in each block is sufficient to find all applicable nodes.

When an `Assignment`/`LogicalBinop` combo is encountered, it will be replaced in one of the following ways:

```btype
$foo = x and y;

$bar = x or y;

# becomes

$foo = x;
if ($foo) {
    $foo = y;
}

$bar = x;
if (!$bar) {
    $bar = y;
}
```