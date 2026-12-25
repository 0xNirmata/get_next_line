# get_next_line

English | [Français](README.fr.md)

A C function that reads a file descriptor and returns it one line per call.

## Context

This is a solo project from the 42 school curriculum. The function is in `get_next_line.c` and its string helpers are in `get_next_line_utils.c`.

## How it works

`char *get_next_line(int fd)` returns the next line, including its `\n` when the line has one. It returns `NULL` when there is nothing left to read, when `read` fails, or when `fd` is negative. The caller frees the returned string.

`read` gives blocks of `BUFFER_SIZE` bytes, which do not match line boundaries. The function keeps the text not yet returned in a static variable:

1. Read `BUFFER_SIZE` bytes and append them to the stored text, until it contains a `\n` or `read` returns 0.
2. Copy the stored text up to and including the first `\n`. This is the returned line.
3. Keep what follows for the next call, or free the storage if nothing is left.

`BUFFER_SIZE` is set at compile time and is 10 if not given. Each append builds a new string, so a small value on a long line means many reads and many copies.

There is one static variable for all file descriptors. Alternating calls between two descriptors mixes their data.

## Dependencies

- A C compiler available as `cc`
- A POSIX system, for `read`

## Build and usage

The repository provides the function only, with no `main` and no Makefile. Save this program as `main.c` next to the sources. It prints each line of the file given as argument, or of standard input, between brackets.

```c
#include <stdio.h>
#include "get_next_line.h"

int	main(int argc, char **argv)
{
	char	*line;
	int		fd;

	fd = 0;
	if (argc > 1)
		fd = open(argv[1], O_RDONLY);
	line = get_next_line(fd);
	while (line)
	{
		printf("[%s]", line);
		free(line);
		line = get_next_line(fd);
	}
	if (fd > 0)
		close(fd);
	return (0);
}
```

Compile it with the two source files. `-D BUFFER_SIZE=42` sets the read size.

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c
```

Read a file. The closing bracket of each line that ends with `\n` appears at the start of the next output line, because the returned string keeps its `\n`.

```sh
./a.out get_next_line.h
```

Read standard input. The last line has no `\n`, and it is still returned.

```sh
printf 'first\nsecond' | ./a.out
```

This prints:

```text
[first
][second]
```
