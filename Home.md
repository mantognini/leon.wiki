### TODOs:
 - add signature requirement on main function
 - extract nested function
 - enforce subexpressions execution order: [Java](http://stackoverflow.com/a/6801431/520217) vs [C](http://stackoverflow.com/a/367663/520217)
 - flatten if-else(if-else) into if-elif-else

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


### Run script

```fish
fswatch (which leon) dummy.scala | while read event
                             clear; clear; clear;
                             begin
                                 echo "Running Leon..."
                                 rm -f dummy.c dummy
                                 leon --xlang --genc dummy.scala --o=dummy.c --debug=genc
                             end; and test -f dummy.c; and begin 
                                 echo "Produced code:"
                                 cat dummy.c
                             end; and begin
                                 echo "Compiling..."
                                 clang dummy.c -std=c99 -Weverything -o dummy
                             end; and begin
                                 echo "Analyzing..."
                                 clang -cc1 -std=c99 -analyze dummy.c
                             end; and begin
                                 echo "Executing..."
                                 ./dummy
                             end; and echo "Success"; or echo "FAILURE!!!"
                         end
```