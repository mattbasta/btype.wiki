The original `malloc()` and `free()` functions provided by the BType `memory` module in the asmjs compile target used a unique means of allocating memory. They took advantage of a buddy system approach where the heap was successively divided in half until the requested size (or a minimum memory size) is reached. Already-allocated memory is avoided (and already-"split" buddies) are managed using a statically allocated block of memory at the start of the heap (starting with memory at the null pointer; pointer `0`). In this area of memory, two bits are designated for each potential block of memory; that is, for each block of memory that could possibly be allocated at the minimum size (blocks must start at `ptr % minimum == 0`).

Unfortunately, this approach is very slow for large numbers of memory allocations, especially in browsers that do not specifically optimize for the `"use asm"` pragma. The reason for this is the large number of recursive function calls that are made by the `malloc()` function. The approach also requires a significant number of memory lookups.

Additionally, the current approach has poor cache locality: the block of memory that stores allocation information is arranged in the actual order of memory in the heap. That is, the bit pairs are ordered in the following way, where each number represents the value of the corresponding possible pointer:

```
0 1 2 ... N
```

These bit pairs are accessed as 8-bit unsigned integers, meaning four are fetched at a time. The actual memory groupings look like this:

```
0-3 4-7 8-11 ... (N-4)-(N-1)
```

If there are 1024 possible pointers given a particular heap size, that means the lookups to this block of memory would work like this for an empty heap (the value representing the "Nth pointer" rather than 
"pointer N" for the sake of simplicity):

```
512 = position 64
256 = position 32
128 = position 16
64 = position 8
32 = position 4
16 = position 2
8 = position 1
4 = position 1
2 = position 1
1 = position 1
```

Notice how each lookup (which corresponds with a recursive call) hits a different byte in memory. The only time a memory lookup might be cached is at the end of the recursive chain, where all of the lookups hit a single byte of memory. Moreover, this particular example assumes that the minimum amount of memory is requested. If a larger block of memory is requested, it's even less likely that the same byte of memory will be requested, further decreasing cache efficiency.

A more appropriate approach for the future would be to instead organize these lookups such that the bit pairs favor cache locality:

```
512 = position 1
256 = position 1
128 = position 1
64 = position 2
32 = position 2
16 = position 4
...
```

This done by organizing the memory region logarithmically, so that the first bit pair is the middle-most, the second is the pointer at one quarter of the heap, the third is the pointer at three quarters of the heap, the fourth is the pointer at one eighth of the heap, etc. This approach ensures that the most commonly accessed bits are stored in the same byte of memory, which is a significant improvement for cache locality.


## New `malloc()` and `free()`

In the short term, the default memory management functions will be replaced with an alternative approach entirely. This new approach simply uses a more naive linked-list approach. This approach works in the following way:

- At the start of the application, the first four bytes of the heap are used as a pointer to point at the second four bytes of the heap.
- The second four bytes of the heap are set to an unsigned 32-bit integer representing the length of the heap in bytes. The third four bytes of the heap are set to a null pointer (zero).
- When `malloc()` is called, the pointer at the start of the heap is read. The unsigned integer at that pointer is compared to the requested amount of memory. If the requested amount of memory is less than or equal to the unsigned integer, the last accessed "free-pointer" (be it the first four bytes of the heap or the second four bytes of the previously iterated block of free memory) is set to one of the following:
  - If the requested amount of memory is greater than or equal to the size of the free block minus 32 bytes, the pointer is set to the value of the currently iterated free block's pointer (the first four bytes).
  - If the requested amount of memory is less than the size of the free block minus 32 bytes, the pointer is set to the byte following the last allocated byte of memory for the currently allocated block. Additionally, the first four bytes after the current block are set to point at the currently iterated free block's pointer (the first four bytes) and the second four bytes after the current block are set to the size of the currently iterated free block minus the size of the currently allocated block minus eight.
- If `malloc()` encounters a null pointer when attempting to access the next free block, it should return `null`, as there is no remaining unallocated memory that satisfies the requested number of bytes.
- When `free()` is called on a block of memory, the program should start at the first four bytes of the heap and iterate free blocks.
  - If the next pointer is greater than the current pointer, set the previously iterated pointer to the pointer being freed. If the currently freeing pointer plus the size of the currently freeing block is equal to the next free pointer, set the pointer of the currently freeing block to the value of the pointer of the next free block and combine the sizes to form a single large free block.
  - If a null pointer is encountered when accessing the next free block, create a new free block by setting the pointer of the currently iterating block to the freeing block, and set the free pointer of the freeing block to `null`.


## Execution

Both memory allocation methods have strengths and weaknesses, and both have room for substantial optimization. The use cases of each are valid for most code in general, but certain workloads may benefit from the properties of one allocator over another.

In order to satisfy these use cases, both allocators will be available. In order to expose this functionality, a command line argument to the `btype` script is available:

```bash
btype src/main.bt --target=asmjs --asmjs-memory=foo > target.js
```

The value of `asmjs-memory` may be either `buddy`, which uses the legacy memory allocator, or `chain` (the default) to use the new memory allocator. In the future, more memory allocators may be made available to satisfy additional use cases.