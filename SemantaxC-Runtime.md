The SemantaxC runtime is written in C. As such, Semantax programs are compiled to C code and linked with the runtime. Here is a description of the runtime.

# Garbage collection

Semantax is a garbage collected language, this means that the runtime itself keeps track of all memory that has been allocated, and must have a way of determining what memory will no longer be used, and appropriately freeing unused memory. The SemantaxC runtime uses a mark-sweep approach to garbage collection. For this to work, all user memory must be allocated with the runtime's allocator, `gcalloc`. Additionally, all blocks of user memory must begin with a header with information for the garbage collector.

## Memory layout

Each block of memory (details described in later sections), must have the following format.
1. header
2. pointers
3. data

The header is an `unsigned int` indicating the number of pointers which follow, as well as a `bool` (the "marked" flag)
indicating whether the block of memory is reachable. The marked flag is only relevant during garbage collection.
The pointers section contains pointers to other data which must be kept alive if this data is alive.
The data section is for built in primitives as described in the section about [built-ins](#built-in-types), data in this
section is not pointers.

Data that is subject to garbage collection is said to be "Collectable". Specifically, any `struct` whose first member is a
`GcHeader` is collectable. Collectable objects can be cast to `Collectable`:
```
struct GcHeader {
    unsigned int poiners;
}

struct Collectable {
    GcHeader header;
}
```

## Allocation

When new memory is allocated, `gcalloc` should be used to ensure that the memory is tracked
properly and the header is set correctly.

There are three sets used in garbage collected allocations:
1. All allocations tracks every block of memory that has so far been allocated, but not freed
2. All root allocations, that is allocations that are kept alive becasaue they are direcly
    accessible. All other reachable memory is transitively reachable to the roots.
3. All marked allocations, this is used during grabage collection itself to maintain all
    reachable allocations.

A call to `gcalloc` first allocates memory using `malloc`, and tracks that memory as part of the allocations.


# Built-in types

```
struct Bool : Collectable {
    int value;
}
struct Int : Collectable{
    int value;
}
struct String : Collectable {
    char* value;
    unsigned int length;
}

struct Array : Collectable {
    void** array;
    unsigned int length;
}
struct Func : Collectable {
    void* closure;
    void* (*fun)(void* closure, void* arg);
}
```

# Records

# Closures

# Progcalls
