### TODOs:
 - Debug `ArrayBinarySearchProcedural.scala`
 - if statement inside assertion
````
bool __leon_ifelse0;
  assert((a78.length > 0) && sorted0(a78, 0, (a78.length - 1)) && (a78.length >= 0) && (low8 == 0) && (high7 == (a78.length - 1)) && (res248 == -1) && (res247 >= -1) && (res247 < a78.length) && (0 <= low7) && (low7 <= (high6 + 1)) && (high6 >= -1) && (high6 < a78.length) && if ((res247 >= 0))
  {
    assert((res247 >= 0) && (res247 < a78.length)); // Array index out of range
    __leon_ifelse0 = (a78.data[res247] == key3);
  }
  else
  {
    __leon_ifelse0 = (! occurs0(a78, 0, low7, key3)) && (! occurs0(a78, (high6 + 1), a78.length, key3));
  }); // precondition
```
 - `val` vs `var`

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