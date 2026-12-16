# C Utility Library

A static C library for memory, strings, conversion and linked-list operations.

## Architecture and features

`libft/libft.h` exposes the APIs. The primary build contains common memory and string utilities; the bonus includes linked-list operations.

## Build and use

Use a C compiler and Make. `demo.c` below is your own driver, not a bundled file.

```bash
make -C libft all
make -C libft bonus
cc -Ilibft demo.c libft/libft.a -o demo
```
