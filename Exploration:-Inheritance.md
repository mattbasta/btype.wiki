## Proposal

The keyword "extends" will be made available. It may be used in an object definition:

```btype
object Foo extends Bar {}
```

When an object is extended, it takes on all of the members and methods of the ancestor. Members and methods in the child shadow their counterparts in the ancestor if they given the same name.

The keyword "super" will be made available. It must be followed immediately by an opening paren `(`, an expression, and a closing paren `)`:

```btype
# ...
super(self).foo();
# ...
```

The output of such an expression is the up-cast version of the passed object. That is:

```btype
object Foo {
    str:method() {
        return "Foo";
    }
}

object Bar extends Foo {
    str:method() {
        return "Bar";
    }
}

var f = new Foo();
var b = new Bar();
f.method(); # "Foo"
b.method(); # "Bar"
super(b).method(); # "Foo"
super(f).method(); # Compile error!
```

Using `super()` on an object that does not have a parent will fail at compile time.

When calling `super()`, a new reference to the object will be created. It cannot, however, be down-cast back to the child object type. That is, you cannot write something like:

```btype
var b = new Bar();
var b2 = super(b) as Bar; # nope
```

When calling `super()` on an immutable type, a copy of the original object will be made, excluding any members from the child type.


### Generics

Generics are not implemented for inheritance. Objects that define generics will be banned from extension at compile time. Instead, the developer should include the parent object in the child:

```btype
object Foo {
    with X;
    X:member;
}

# Invalid:
object Bar extends Foo {}

# Valid:
object Bar {
    with X;
    private final Foo<X>:parent;
    final new() {
        self.parent = new Foo();
    }
}
```

Of course, `(new Bar()).member` will be absent, requiring getters/setters or making `parent` non-private. Simplifying this is an exercise for a future proposal.


### `as`

The `as` keyword is not changed as part of this proposal.


### Visibility

Members and methods marked as `private` may not be seen or accessed by child object types. There is no concept of "protected" members in this proposal.


### Multiple Inheritance

Multiple inheritance is not a concept that is provided by this proposal.