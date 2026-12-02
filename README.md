# PseudoMalloc

A `malloc` replacement written in C, developed for the **Operating Systems** course (Computer Science and Engineering, Sapienza University of Rome, 2022–2023).

## How it works
- **Small requests** (≤ 1/4 of a page, i.e. 1 KB) are served by a **buddy allocator** that manages a 1 MB memory pool. Its tree of free and used blocks is stored in a **bitmap**, with 9 levels.
- **Large requests** are served directly by the operating system with **`mmap`**.
- Each block keeps a small header, so `pseudoMalloc_free(ptr)` does not need to be told the size of the block.

## Structure
| File | Content |
|---|---|
| `bit_map.c/.h` | Bitmap data structure |
| `buddy_allocator.c/.h` | Buddy allocator built on the bitmap |
| `pseudo_malloc.c/.h` | `pseudoMalloc_init`, `pseudoMalloc_alloc`, `pseudoMalloc_free` |
| `pseudo_malloc_test.c` | Allocation and deallocation tests |

## Build and run
```bash
cd "progetto SO"
make
./test
make clean
```

## Tech
C · Makefile · POSIX `mmap`
