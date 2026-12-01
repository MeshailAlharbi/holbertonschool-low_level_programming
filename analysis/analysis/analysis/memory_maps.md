# Memory Layout and Bug Analysis

## 1. Core Rules
- **Stack vs. Heap:** Stack holds function calls and local variables that end when the function exits. Heap holds `malloc` blocks that stay until `free` or the program ends.
- **Aliasing & Lifetimes:** When two pointers (`a` and `b`) hold the same address, freeing the memory makes both invalid (`dangling`), not just the pointer passed to `free`.

## 2. `stack_example.c` Memory Map
- **Stack (`enter` depth 0 → 3):** Each call adds a new frame at lower addresses (`&local_int` goes from `0x7ffdf3d18eb4` to `0x7ffdf3d18e24`). `p_local` stores `&local_int` in that same frame, and `local_buf` is a 16-byte stack array.
- **Heap:** None.
- **Lifetimes & `exit` (depth 3 → 0):** Frames leave last-in, first-out (LIFO). Values printed at `[exit]` are leftover stack bytes, not active variables.

## 3. `aliasing_example.c` Memory Map
- **Allocation & Aliasing:** `make_numbers(5)` allocates space for 5 ints on the heap (`0x55afa22406b0`) with `0, 11, 22, 33, 44`. In `main`, `a` gets this address and `b = a` points to the same place.
- **After `free(a)`:** The heap block is freed, so `a` and `b` are both dangling. Reading `b[2]` (`1504874194`) and writing `b[3] = 1234` are use-after-free bugs (undefined behavior), even if the program does not crash.

## 4. AI Critique & Correction
- **AI Error:** Saying `b` or `b[3] = 1234` is still valid after `free(a)` because `free` was called on `a` or index `3` is inside `0..4`.
- **Correction:** `free(a)` frees the shared heap block, not the pointer variable `a`. Both `a` and `b` become invalid, so using `b` after `free(a)` is undefined behavior even without a crash.
