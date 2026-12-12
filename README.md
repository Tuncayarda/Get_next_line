# get_next_line

This 42 project implements `char *get_next_line(int fd)` in C to read one line of text per call from a file descriptor.

Each call returns a heap-allocated string that includes the newline if present. A final line without a newline is returned as-is. Free each line after use. The function returns `NULL` at end of input or on a read error.

## Build and run

Tested on macOS with a POSIX C toolchain (`cc`, `make`, `ar` and `ranlib`). From the repository root, build the static library `get_next_line.a` with `make`.

Create your own `main.c` alongside the Makefile to number lines from standard input. The repository contains only the library code and build files for this example.

```c
#include "get_next_line.h"
#include <stdio.h>

int main(void)
{
    char *line;
    int n = 0;

    while ((line = get_next_line(STDIN_FILENO)) != NULL)
    {
        printf("%d: %s", ++n, line);
        free(line);
    }
    return 0;
}
```

```console
$ make
$ cc -Wall -Wextra -Werror main.c get_next_line.a -o demo
$ printf 'first\nsecond\n' | ./demo
1: first
2: second
```

`make clean` removes the object files. `make fclean` also removes the archive. Neither removes `demo`.

## How buffering works

The standard implementation reads up to **100 bytes** at a time by default. It appends chunks until it finds a newline or reaches EOF. If one read contains both lines in the example, the first call returns `first\n` and saves `second\n` through a static pointer. The next call can return that line without another read.

The standard version shares one buffer across calls, so finish reading one descriptor before switching to another. To change the read size, rebuild the library and relink your program. For example, to read up to four bytes at a time, run these commands.

```console
$ make re CFLAGS="-Wall -Wextra -Werror -D BUFFER_SIZE=4"
$ cc -Wall -Wextra -Werror main.c get_next_line.a -o demo
```

## Bonus version

`get_next_line_bonus.c` keeps a separate static buffer for each descriptor from 0 to 1023 so interleaved reads can retain independent leftovers. Its header defaults to **1 byte** per read.

The Makefile builds only the standard version. **The bonus version currently fails to link.** It calls `ft_strchr_gnlb`, but `get_next_line_utils_bonus.c` defines `ft_strchr` instead.
