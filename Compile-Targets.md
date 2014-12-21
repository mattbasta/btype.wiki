There are a number of compile targets available for BType:

## JavaScript

Referenced as `"js"`. Compiling to JavaScript is the simplest way to use BType. It is one of the targets that is directly tested for parity as part of the test suite.

When using JavaScript as a compile target, non-primitive types are compiled to POJO objects. That is, a struct with the `int` members `foo` and `bar` would compile to something looking like this:

```js
function $type() {
    this.foo = 0;
    this.bar = 0;
}
```


## Asm.js

Referenced as `"asmjs"`. Most of the semantics of the vanilla JS compile target are shared with this one. There are a few major differences, though:

- **Use of the heap:** An `ArrayBuffer` is used to store non-primitive types in memory.
- **Type annotations:** Appropriate asm.js type annotations are added to the generated code.
- **Function tables:** First-class functions use asm.js function tables.


## Planned Targets

The following compile targets are planned for the future:

- Python
- LLVM IR