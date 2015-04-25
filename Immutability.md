More than a few data structures in BType are immutable. This page explains these philosophies.

## `final` Members

Within an object declaration, members may be defined as `final`. The `final` keyword has a singular purpose: it raises an exception at compile-time if the member it is defined for is modified outside of the constructor.

```btype
object Foo {
    final int:bar;
    new() {
        self.bar = 123; # Just fine!
    }
    foo() {
        self.bar = 456; # Compile error!
    }
}
```

Unlike other languages like Java, `final` is not defined as "write once". Instead, `final` is defined as "write only within the constructor". Assuming the constructor does not expose a reference to the object outside of itself, objects with only `final` members are essentially immutable. Further syntax for guaranteeing immutability may be made available in the future.


## Strings

Any string is immutable. This includes the `str`, `asciistr`, `staticstr`, and `staticasciistr` types. There are a number of operations that you can perform on strings:

- *Concatenation:* Concatenating two strings returns a new string.
- *Substr:* Taking a substring from a string returns a new string object. The new object may simply be a mask of the original object, however.
- *Replace:* Running any replace operation returns a new string with the necessary replacements. Note that this operation may be performed lazily depending on the BType implementation, using a reference to the original string object as a source of data.
- *Trimming:* Trimming whitespace is accomplished by taking a substring of the original string, and thus follows all substring rules.

Other operations are available with the `strings` module. All functions in the `strings` module always return a new string object, though these may hold internal references to the original object, depending on the BType implementation.


## Tuples

Tuple contents cannot be changed after the tuple has been initialized. This does not mean, however, that objects whose references are held by one or more tuples are immutable. That is, primitives within a tuple cannot be modified at all without creating a new tuple. A tuple containing an object, however, does not contain the object itself, just a reference to the object. The object's contents may change completely, but the tuple may not change its reference to a different object.


## Functions

Functions are somewhat immutable, though if they are closures, the values within the closure may be modified after the function is bound.


## Arrays

Arrays are not immutable, though they are a fixed size. You cannot increase the size of an array after it has been initialized. If you wish to modify the size of an array, you should use a `slice` instead.