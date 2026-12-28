*This project has been created as part of the 42 curriculum by anade-mo.*

# get_next_line

A C function that returns the next line of a file each time it is called,
whatever the length of the line and the size of the read buffer.

```c
char	*get_next_line(int fd);
```

![Lines typed in the terminal and read back one by one](docs/terminal.png)

## Instructions

Add the files to your project and compile them with it:

```bash
cc -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c
```

`BUFFER_SIZE` is the number of bytes each `read` asks for. It is 42 if you don't set it.

```c
int		fd = open("file.txt", O_RDONLY);
char	*line;

while ((line = get_next_line(fd)) != NULL)
{
	printf("%s", line);
	free(line);
}
close(fd);
```

- The line comes with its `\n`, except for a last line that has none.
- It returns `NULL` at the end of the file or on an error.
- The caller frees each line.

## How it works

1. `ft_read_line` reads into a static cache until the cache holds a `\n` or the file ends.
2. `ft_extract_line` copies the first line out of the cache.
3. `ft_update_cache` keeps what is left for the next call.

## Bonus

`get_next_line_bonus.c` keeps one cache per file descriptor, so several files can be read in turns.

## Try it

`tests/` has three small programs: a karaoke that shows one line per Enter, a
reader for what you type, and a quiz that reads two file descriptors at once.
They are described in [README_karaoke.md](README_karaoke.md). To build them from this folder:

```bash
cc -I. tests/main_karaoke.c get_next_line.c get_next_line_utils.c -o tests/karaoke
cc -I. tests/main_stdin.c get_next_line.c get_next_line_utils.c -o tests/stdin
cc -I. tests/main_quiz.c get_next_line_bonus.c get_next_line_utils_bonus.c -o tests/quiz
```
