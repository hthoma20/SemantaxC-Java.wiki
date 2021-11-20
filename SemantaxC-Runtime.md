The SemantaxC runtime is written in C. As such, Semantax programs are compiled to C code and linked with the runtime. Here is a description of the runtime.

# Garbage collection

Semantax is a garbage collected language, this means that the runtime itself keeps track of all memory that has been allocated, and must have a way of determining what memory will no longer be used, and appropriately freeing unused memory. The SemantaxC runtime uses a mark-sweep approach to garbage collection. For this to work, all user memory must be allocated with the runtime's allocator, `gcalloc`. Additionally, all blocks of user memory must begin with a header with information for the garbage collector.

## Memory layout

Each block of memory (details described in later sections), must have the following format.
1. header
2. pointers
3. data

The header is simply a single `unsigned int` indicating the number of pointers which follow.
The pointers section contains pointers to other data which must be kept alive if this data is alive.
The data section is more built in primitives as described in the section about [built-ins](#built-in-types), data in this
section is not pointers.

Note the it is undecided whether the header will also include a "marked" flag, see below.

Data that is subject to garbage collection is said to be "Collectable". Specifically, any `struct` whose first member is a `GcHeader` is collectable. Collectable objects can be cast to `Collectable`:
```
struct GcHeader {
   unsigned int pointers;
}
```


## Allocation




## Header design

### Option 1: Include a `marked` flag in the header

### Option 2: Mark objects as reachable with a set (currently preferred approach)

### Option 3: Use no header


# Built-in types



# Records

# Closures

# Progcalls
