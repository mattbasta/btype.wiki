The following is a list of items that will likely be developed in the future but currently do not have a planned start date.


## Self-Hosting

In it's current state (at the time of writing), BType doesn't have enough features to be close to self-hosting. This should be possible after a 2.0 release is available, though.


## Interpreter

Rather than compiling BType to a lower-level compile target, BType could be run in a VM. This would enable features like complex garbage collectors.


## `sfloat` Type

The `float` type is represented in memory as a 64-bit floating point number (essentially a "double" in most other languages). This was an intentional design decision to make BType as robust as possible by default and enable compatibility with a default JavaScript compile target. `sfloat` would be a 32-bit floating point number (`s` for "small").

This data type is useful for decreasing memory consumption of applications that contains very large numbers of floating point numbers, especially in applications where the precision of the numbers is not incredibly important.