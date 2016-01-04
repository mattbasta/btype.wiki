## Proposal

The keyword "extends" will be made available. It may be used in an object definition:

```btype
object Foo extends Bar {}
```

When an object is extended, it takes on all of the members and methods of the ancestor. Members and methods in the child shadow their counterparts in the ancestor if they given the same name.

The keyword "super" will be made available. In an object's constructor, `super()` can be used to call the parent constructor. If a parent class's constructor exists, this MUST be called in the constructor. In an object's method, `super` is a reference identical to the `self` parameter but with the parent class's type, allowing parent methods to be called with `super.foo()`.

`super` is available lexically within closures or lambdas.

Using `super` within a class without a parent will result in a compilation error.

### Abstract Objects

The `abstract` keyword will be added. This can be used instead of `object` to define an abstract object.

```btype
abstract Foo {
    int:member;
}
```

All of the semantics of a normal object are preserved:

- Abstract objects may inherit other objects.
- Abstract objects may be generic.
- Abstract objects may have constructors `new() {}`.
- etc.

Abstract objects cannot, however, be created directly (i.e., with `new`).

```btype
abstract Foo {}

var x = new Foo();  # Compile error!
```

#### Abstract methods

An abstract class may define abstract methods using the `abstract` keyword followed by the signature for a method definition. The signature must be followed by a semicolon.

```btype
abstract Foo {
    abstract int:myMethod(int:param);
}
```

Abstract methods **may not** be `private` or `final`.

When a class is constructed, each abstract method must be defined with an identical method signature.

```btype
# Invalid:
abstract Foo {
    abstract int:method();
}
object Bar1 extends Foo {} # Missing `method`
object Bar2 extends Foo {
    float:method() {} # Wrong signature
}

# Valid:
abstract Foo {
    abstract int:method();
}
object Bar extends Foo {
    int:method() {}
}

# Valid:
object Base {
    int:method() {}
}
abstract Foo extends Base {
    abstract int:method();
}
object Child extends Foo {} # Abstract method is satisfied by `Base`

# Valid:
abstract Parent<T> {
    abstract T:method();
}
object Child<T> extends Parent<T> {
    T:method() {}
}
object FixedChild extends Parent<int> {
    int:method() {}
}

```

### Generics

```btype
object Foo<X> {
    X:member;
}

# Invalid:
object Bar extends Foo {}
object Bar<X> extends Foo {}

# Valid:
object Bar<X> extends Foo<X> {}
```

### Typecasting/`as`

Any child object may be cast with `as` to its parent type. This creates a new reference to the object.


### Visibility

Members and methods marked as `private` may not be seen or accessed by child object types. There is no concept of "protected" members in this proposal.


### Multiple Inheritance

Multiple inheritance is not a concept that is provided by this proposal.