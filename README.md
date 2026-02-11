# libft

My very first C library — a collection of re-coded standard C library functions and additional utility functions, built as part of the **42 School** curriculum.

## About

**libft** is the foundational project at 42. The goal is to re-implement a set of functions from the C standard library (`libc`), along with extra utility functions that will be used throughout the rest of the 42 cursus.

## Functions

### Part 1 — Libc Functions

| Function | Description |
|---|---|
| `ft_isalpha` | Checks if a character is alphabetic |
| `ft_isdigit` | Checks if a character is a digit |
| `ft_isalnum` | Checks if a character is alphanumeric |
| `ft_isascii` | Checks if a character is ASCII |
| `ft_isprint` | Checks if a character is printable |
| `ft_strlen` | Returns the length of a string |
| `ft_memset` | Fills memory with a constant byte |
| `ft_bzero` | Zeros out a block of memory |
| `ft_memcpy` | Copies memory area |
| `ft_memmove` | Copies memory area (handles overlap) |
| `ft_strlcpy` | Copies a string with size limit |
| `ft_strlcat` | Concatenates a string with size limit |
| `ft_toupper` | Converts a character to uppercase |
| `ft_tolower` | Converts a character to lowercase |
| `ft_strchr` | Locates first occurrence of a character in a string |
| `ft_strrchr` | Locates last occurrence of a character in a string |
| `ft_strncmp` | Compares two strings up to n characters |
| `ft_memchr` | Scans memory for a character |
| `ft_memcmp` | Compares two memory areas |
| `ft_strnstr` | Locates a substring in a string (size-limited) |
| `ft_atoi` | Converts a string to an integer |
| `ft_calloc` | Allocates and zeros memory |
| `ft_strdup` | Duplicates a string |

### Part 2 — Additional Functions

| Function | Description |
|---|---|
| `ft_substr` | Extracts a substring from a string |
| `ft_strjoin` | Concatenates two strings into a new one |
| `ft_strtrim` | Trims characters from start and end of a string |
| `ft_split` | Splits a string by a delimiter character |
| `ft_itoa` | Converts an integer to a string |
| `ft_strmapi` | Applies a function to each character (returns new string) |
| `ft_striteri` | Applies a function to each character (in-place) |
| `ft_putchar_fd` | Outputs a character to a file descriptor |
| `ft_putstr_fd` | Outputs a string to a file descriptor |
| `ft_putendl_fd` | Outputs a string followed by a newline to a file descriptor |
| `ft_putnbr_fd` | Outputs an integer to a file descriptor |

### Bonus — Linked List Functions

| Function | Description |
|---|---|
| `ft_lstnew` | Creates a new list node |
| `ft_lstadd_front` | Adds a node at the beginning of a list |
| `ft_lstsize` | Counts the number of nodes in a list |
| `ft_lstlast` | Returns the last node of a list |
| `ft_lstadd_back` | Adds a node at the end of a list |
| `ft_lstdelone` | Deletes a single node |
| `ft_lstclear` | Deletes and frees a list |
| `ft_lstiter` | Iterates a list and applies a function to each node |
| `ft_lstmap` | Iterates a list and creates a new one by applying a function |

## Getting Started

### Prerequisites

- **GCC** or **CC** compiler
- **Make**

### Installation

```bash
git clone https://github.com/forzen03/libft.git
cd libft
make
```

### Compile with Bonus

```bash
make bonus
```

### Usage

Include the header in your C files and link the library when compiling:

```c
#include "libft.h"
```

```bash
cc your_file.c -L. -lft -o your_program
```

### Clean Up

```bash
make clean    # Remove object files
make fclean   # Remove object files and the library
make re       # Rebuild everything
```

## Author

**njaradat** — [@noorjaradat](https://github.com/noorjaradat)
