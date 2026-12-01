# Memory Maps & Pointer Analysis

## 1. Stack vs. Heap Lifetimes (`stack_example.c`)
- **Stack frames:** Local variables and function parameters live in the current stack frame and are reclaimed automatically when the function returns.
- **Heap allocations:** Blocks allocated with `malloc` / `calloc` / `realloc` persist on the heap until explicitly released with `free`, regardless of function return.

## 2. Pointer Aliasing & Dangling Pointers (`aliasing_example.c`)
- **Aliasing:** Multiple pointer variables (`p` and `alias`) can store the exact same heap address, pointing to one shared underlying block.
- **Dangling pointers & Use-After-Free:** Calling `free(p)` releases the heap block back to the allocator. Both `p` and `alias` become dangling pointers; dereferencing or freeing either afterward causes undefined behavior (`Invalid read` / `Invalid write` / `Use after free` in Valgrind).

## 3. Correcting AI Misconceptions on `free` and Aliasing
- **Misconception:** Calling `free(p)` sets `p` (or any alias) to `NULL` automatically, or freeing only one alias leaves another alias safe to read/write.
- **Reality:** `free(p)` only marks the heap allocation as freed; pointer variables keep their old addresses unless explicitly set to `NULL`, and every alias pointing to that freed block is invalid to use
