Objects on the heap all share common characteristics. Each allocated object--regardless of the type--will allocate the sum of its components' sizes plus eight bytes. The first four of those eight bytes are used for storing an identifier corresponding to the object's type. The second four bytes are used for storing the reference count of the object. Both are stored as 32-bit unsigned integers.

For each object, the shape is determined by a number of factors. Each object reorders its members using a stable sort by size, starting with the largest member and ending with the smallest. This is done to minimize waste caused by inefficient object shapes. For example, consider the following object:

- `int`: "i1"
- `float`: "f1"
- `bool`: `b1`
- `int`: "i2"

`int`s require four bytes, `float`s require eight bytes, and `bool`s require one byte. Because each member must be addressable by a pointer value that must divide evenly by the size of the sub-type, space is wasted between some of the members:

```
        012345678901234567890123456789
index:  0       8       16  20 23
member: i1      f1      b1  i2 ]

The position of the member's name represents the start
of the member in memory. "]" represents the end of the
object.
```

Notice that `b1` requires four bytes so that `i2` can start on an index that is a multiple of four (20). `i1` requires eight bytes instead of four so that `f1` can start on a multiple of eight (8).

Sorting the object's members by size descending eliminates this problem:

```
        01234567890123456789
index:  0       8   12  16
member: f1      i1  i2  b1
```

The object takes up 17 bytes instead of 23.

In this simple case, the object does not actually save space if the minimum object size is greater than 23 bytes, but it can help reduce significant amounts of space for larger objects.


## Tuples

Tuples must take great care to ensure that when members are compacted in this way, subscripts refer to the position of the sub-type within the tuple as it is declared and not as it is stored in memory. This can be done statically at compile time, but requires stringent testing to ensure that all lookups and declarations of the tuple properly retrieve values.


## Object Overhead and Shape

The overhead of the object (two 32-bit unsigned integers to store object type and reference count) may appear to be contrary to the above-mentioned concepts. Each number requires four bytes instead of eight, and this can occur before the start of the object. This is not a problem, however: the largest primitive is a `float`, clocking in at eight bytes. The sum of the size of two `uint`s is eight bytes, meaning that we can guarantee that there is no wasted space.

On some compile targets or platforms, it may be the case that different values are used for object type and reference count. In cases where this causes issues, padding will be added (and space wasted) to ensure that sub-types always line up with the appropriate numeric values.