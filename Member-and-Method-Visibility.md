## Background

In many traditional object-oriented programming languages, objects can have many different types of visibility:

- Public
- Private
- Protected
- Friend
- Internal
- Public protected
- Private protected
- etc.

Many of these types are simply [syntactic saccharin](http://en.wikipedia.org/wiki/Syntactic_sugar#Syntactic_saccharin). They provide a tool that does not fundamentally add new features to the language (i.e., they do not make previously complex tasks simpler). Instead, they provide a way for developers to self-document code and prevent the use of methods by parts of the application that should not have access.

That is, a class may be created by one developer. Inside, it may contain many different properties and methods that should or should not be exposed to consumers or descendants of the class. Visibility serves as a tool that allows developers to disallow access to these members.

Visibility in this way (usually) has no impact on the compiled code. Except in the case of external interfaces (such as those exposed by a library) or reflection, visibility is enforced only at compile-time.

Other languages, like JavaScript (ES5) and Python, are public-only. That is, all methods and members are visible to all consumers. In most cases, these members are also mutable. This has the disadvantage of preventing others from modifying or abusing parts of the developer's codebase.

Some tricks can be employed to help mitigate this. Python developers can specify magic methods to simulate visibility, though in extreme cases these can be very easily circumvented with other magic methods or reflection. In some other cases, Python and JS can use closures (lexical scope) to hide methods or members that should not be publicly exposed. This has the disadvantage of being more difficult to maintain: data is not stored on `self` or `this` and instead lives in a local variable in an ancestor scope. This approach also makes it impossible to inspect or mock these members for testing purposes.

JavaScript in ES6 also supports the use of [Symbols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol), which help provide control over visibility. Symbols can be used by developers to assign members to *any* object, rather than just objects that the developer owns. Symbols can also be exposed for testing purposes, though this can cause maintainability issues in the long-term. Using symbols to create an air-tight "private" visibility has the same disadvantages of using lexical scope to hide members.

## Approach

BType has a slightly unique approach to visibility on members and methods of classes. At runtime, all members of all object types are public by default. This simulates the behavior of JavaScript and Python, and provides flexibility that developers are familiar with. The `private` keyword is available and allows the developer to mark a member or method as being invisible outside the host object.

```btype
object Foo {
    private int:myMember;
    int:getMyMember() {
        return self.myMember;
    }
}
```

Like most compiled languages, the use of `private` does not affect the compiled code. Visibility is checked solely at compile-time. Notably, however, BType allows any function nested within the object to access the member, not just methods. For instance:

```btype
object Foo {
    private int:myMember;
    processMyMember(func<null, int>:cb) {
        funcThatAcceptsCallback(func(int:processed) {
            # `self` comes from lexical scope from `processMyMember`
            # Even though this anonymous function is not a method on `Foo`,
            # it still has access to `self.myMember` because it is lexically
            # within the object declaration.
            cb(self.myMember + processed);
        });
    }
}
```

Additionally, all members of all objects (regardless of the use of `private`) are available to unit tests. This prevents testing woes surrounding visibility while also providing developers with a minimal means of protecting the contents of their class against abuse and helping to provide a tool for self-documentation.