# C - File I/O

Working with files in C using the system calls `open`, `read`, `write` and `close`.

When you open a file, the system gives you a number called a **file descriptor**,
and you use it to read, write and close the file. Every program starts with three
already open: `0` (stdin), `1` (stdout) and `2` (stderr).

## Files

- `main.h` - function prototypes.
- `0-read_textfile.c` - reads a file and prints it.
- `1-create_file.c` - creates a file and writes text in it.
- `2-append_text_to_file.c` - adds text to the end of a file.
- `3-cp.c` - copies one file into another, like `cp`.
