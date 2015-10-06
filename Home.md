### TODOs:
 - support `foo(if (c) a else b)` -> `decl tmp; if (c) tmp = a; else tmp = b; foo(tmp);`
 - support tuples -> custom struct for each type combination used (simulate templates)
 - for custom types, register them with a global variable (quickly implemented)
 - support for array type -> transform a.length and a(idx) at least
 - support for nested functions -> when parsing function body, return sequence of functions
 - for flexibility, create a class/object for convert -> split into convertFun, ...

### Arrays
 - impl depends on memory model
 - with companion variable `size`
 - probably `struct Array<T> { T* data; size_t size; };`

### Memory Model

#### Manual Allocation

We can use `malloc` and ignore `free` for simplicity, assuming that the system will clean up afterwards.
 
#### Memory Pool

In order to avoid `malloc` and similar, we can either use a big pool like that:

```c
// global
char* __leon_pool;
size_t __leon_pool_size;

int main(...) {
    __leon_pool_size = LEON_POOL_SIZE;
    char __leon_pool_vla[LEON_POOL_SIZE]; // memory will be available until main ends
    __leon_pool = __leon_pool_vla;

    // continue normal main function
}
```

But this includes other issues: how to allocate memory from the pool, what we do when no pool is empty, ...

#### VLA and restricted scopes

Instead of using `malloc` or memory pool, we can restrict functions to **not** return array created using this technique.