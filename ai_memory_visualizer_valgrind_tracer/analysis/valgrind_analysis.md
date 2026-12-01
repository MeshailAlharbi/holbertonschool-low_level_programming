# Valgrind & AI Memory Analysis

## 1. `heap_example.c` Analysis
- **Error Type:** Memory leak (`definitely lost`).
- **Memory Object:** The heap string `alice->name` allocated inside `person_new` (`malloc(len + 1)`).
- **Cause (Lifetime / Misuse):** `person_free_partial(alice)` calls `free(p)` to free the `Person` struct without freeing `p->name` first. Once `alice` is freed, we lose the pointer to `alice->name`, causing a **leak due to lost ownership**.
- **Note on `bob`:** `bob` has no leak because `free(bob->name)` runs first, then `free(bob)`.

## 2. `aliasing_example.c` Analysis
- **Error Type:** `Invalid read` and `Invalid write` (**use-after-free**).
- **Memory Object:** The heap `int` array allocated in `make_numbers` and shared by pointers `a` and `b`.
- **Cause (Lifetime / Misuse):** `b = a` makes `b` an alias pointing to the same heap block as `a`. Calling `free(a)` ends the block's lifetime and leaves `b` as a dangling pointer. Reading `b[2]` and writing/reading `b[3]` after `free(a)` is **use-after-free**.

## 3. AI Explanation Critique
- **Incorrect AI Claim:** An AI may say that `free(p)` in `person_free_partial` frees both `p` and `p->name`, or that `b` in `aliasing_example.c` is still safe to read after `free(a)` because `b` itself was not passed to `free`.
- **Why It Is Incorrect:**
  - `free(p)` only frees the `Person` struct block, not nested heap pointers like `p->name`.
  - In `aliasing_example.c`, `a` and `b` point to the exact same heap memory; once `free(a)` runs, that memory is freed for all aliases, so using `b` is invalid.
