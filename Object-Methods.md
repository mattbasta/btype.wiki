An object in BType is much like a `struct` in other languages. From the computer's standpoint, there is no code associated with a particular object. That is, methods associated with an object exist separately from the object itself.

In BType, methods are statically defined. You cannot assign a value to a method on an object:

```btype
object foo {
    myMethod() {}
}

var x = new foo();
x.myMethod = func() {}; // type error

var y = new foo();
x.myMethod = y.myMethod; // type error
```

This allows for a single version of each method to be stored for any particular object. Methods are rewritten and uplifted to the global scope so that they can be accessed directly and potentially inlined.

When a method is rewritten, an implicit parameter is added to the function:

```btype
object Point {
    int:value;
    setValue(int:x) {
        self.value = x;
    }
}

# rewritten as

object Point {
    int:value;
}

func setValue(Point:self, int:x) { # name would be rewritten, too
    self.value = x;
}
```

When a method is accessed with a member expression, a function reference should be created and a reference to the object instance should be bound to the first argument of the function. Consider the following:

```btype
# from the previous example:
Point:p = new Point();
p.setValue(10);
```
When compiled to JavaScript:
```js
var p = null;
p = new Point();
(setValue.bind(null, p))(10);
```

In simple cases like the example above, the compiler may choose a more optimal form that does not involve partial function application. For instance, when the member expression is the callee of a call expression, the bound reference may simply be passed directly:

```js
setValue(p, 10);
```

## Saving Method References

While methods cannot be modified on an object instance, they can be stored:

```btype
object Point {
    int:value;
    setValue(int:x) {
        self.value = x;
    }
}

var p = new Point();
var foo = p.setValue;

func doSet(int:newValue) {
    foo(newValue);
}
export doSet;
```

When `doSet` is called, the value of `value` on `p` will be modified. This is because of the above-explained behavior. The compiled version of this would look somewhat similar to the following:


```js
function Point() {
    this.value = 0;
}

function setValue(ptr, x) {
    ptr.value = x;
}

var p = null;
p = new Point();

var foo = p.setValue.bind(null, p);

function doSet(newValue) {
    foo(newValue);
}
```


## Mutable Methods

While methods cannot be modified, members of type `func` can.

```btype
object Foo {
    int:value;
    func<null, Foo, int>:setValue = func(Foo:self, int:x) {
        self.value = x;
    };
}

var x = new Foo();

x.setValue(123); # Partial function application still occurs
# x.value == 123

x.setValue = func(Foo:self, int:x) {
    self.value = x + 2;
};

x.setValue(10); # Partial function application still occurs
# x.value == 12
```

By only allowing the mutation of "methods" as members, a polymorphism implementation is greatly simplified. Memory usage of objects is also greatly reduced by default.


## `self` Reference

Many other languages provide a `this` pointer to methods. In BType, an implicit `self` parameter is made available to methods and the object constructor:

```btype
object Foo {
    int:x;
    new() {
        self.x = 123;
    }
    int:getX() {
        return self.x;
    }
}
```

There is nothing special about the `self` parameter, it simply holds a reference to the accessed object instance. The semantics are similar to that of a `self` parameter [in Python](https://docs.python.org/2/tutorial/classes.html#method-objects).

If you would like to change the name of the `self` parameter for any reason, you can use the following syntax:

```btype
object Foo {
    int:x;
    new([Foo:this]) {
        this.x = 123;
    }
    int:getX([Foo:that], bool:somethingElse) {
        return that.x;
    }
}
```

The type of the parameter that's defined must be the same as the object that the method is defined on.