# get_next_line

*This project has been created as part of the 42 curriculum by jgjoka.*

## Description

The get_next_line project involves creating a function that reads and returns a single line from a file descriptor. This function is designed to be called repeatedly in a loop to read a text file line by line, making it an essential utility for file processing in C.

This project introduces the concept of **static variables** in C, which are crucial for maintaining state between function calls. The function must efficiently handle various buffer sizes and work with both regular files and standard input.

### Key Learning Objectives
- Understanding and implementing static variables in C
- Working with file descriptors and the `read()` system call
- Managing dynamic memory allocation and preventing memory leaks
- Handling edge cases (different buffer sizes, line lengths, EOF scenarios)
- Building efficient I/O operations without relying on external libraries

## Instructions

### Compilation

Since this project doesn't use a Makefile (no library is created), compile manually with:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c -o test_program
```

You can change the `BUFFER_SIZE` value to test different scenarios:

```bash
# Small buffer
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1 get_next_line.c get_next_line_utils.c -o test_program

# Large buffer
cc -Wall -Wextra -Werror -D BUFFER_SIZE=10000 get_next_line.c get_next_line_utils.c -o test_program

# Default compilation (without specifying BUFFER_SIZE)
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c -o test_program
```

### Compilation Flags

The project must be compiled with:
- `-Wall` - Enable all warnings
- `-Wextra` - Enable extra warnings
- `-Werror` - Treat warnings as errors
- `-D BUFFER_SIZE=n` - Define the buffer size for read() operations (optional)

### Using the Function

Include the header file in your program:

```c
#include "get_next_line.h"
```

Example usage:

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int main(void)
{
    int fd;
    char *line;

    fd = open("test.txt", O_RDONLY);
    if (fd == -1)
        return (1);
    
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

## Function Prototype

```c
char *get_next_line(int fd);
```

### Parameters
- `fd`: The file descriptor to read from

### Return Value
- **Success**: Returns the line read from the file descriptor (including the terminating `\n` if present)
- **End of file**: Returns `NULL` when there is nothing left to read
- **Error**: Returns `NULL` if an error occurred

### Behavior
- Each call returns one complete line from the file descriptor
- The returned line includes the terminating `\n` character (except at EOF if the file doesn't end with `\n`)
- Works with both regular files and standard input (stdin)
- Handles various buffer sizes efficiently

## Project Files

- `get_next_line.c` - Main function implementation
- `get_next_line_utils.c` - Helper functions
- `get_next_line.h` - Header file with function prototype and necessary includes

## Algorithm and Implementation Strategy

### Core Concept: Static Variables

The implementation relies on **static variables** to preserve data between function calls. A static variable maintains its value across multiple invocations of `get_next_line()`, which is essential for:
- Storing leftover data from previous `read()` calls
- Tracking the current position in the buffer
- Maintaining state for each unique file descriptor

### Algorithm Overview

**1. Buffer Management Strategy**

The function uses a static buffer to store data read from the file descriptor:
```
[First call]  Read BUFFER_SIZE bytes → Store in static buffer
              Extract first line → Return line
              Keep remaining data in static buffer

[Second call] Check static buffer for leftover data
              If line found → Return line, update buffer
              If incomplete → Read more data, append, repeat
```

**2. Line Extraction Process**

The algorithm follows these steps:
1. Check if static buffer contains leftover data from previous calls
2. Search for newline character (`\n`) in the buffer
3. If newline found:
   - Extract line up to and including `\n`
   - Save remaining data in static buffer for next call
   - Return the extracted line
4. If newline not found:
   - Read BUFFER_SIZE bytes from file descriptor
   - Append to existing buffer content
   - Repeat steps 2-4 until newline found or EOF reached

**3. Memory Management**

- Dynamic allocation for the return line using `malloc()`
- Static buffer persists between calls (not freed until EOF or error)
- Proper cleanup when reaching EOF or encountering errors
- Each returned line must be freed by the caller

**4. Edge Case Handling**

The implementation handles multiple challenging scenarios:

- **Variable buffer sizes**: Works correctly with BUFFER_SIZE of 1, 42, 10000, or any value
- **Lines longer than buffer**: Accumulates data across multiple `read()` calls
- **Lines shorter than buffer**: Stores excess data for subsequent calls
- **EOF without newline**: Returns the last line without `\n`
- **Empty lines**: Correctly returns "\n" for blank lines
- **Multiple file descriptors**: Static variable strategy maintains separate state per fd
- **Read errors**: Returns NULL and cleans up properly

### Justification

**Why Static Variables?**

Static variables are the optimal solution because:
- They persist between function calls without global variables (which are forbidden)
- They maintain separate state for each file descriptor
- They eliminate the need for external state management
- They provide efficient memory usage by avoiding repeated allocation/deallocation

**Why This Buffer Strategy?**

The chosen approach balances efficiency and simplicity:
- **Minimizes read() calls**: Only reads when necessary, not the entire file at once
- **Handles variable line lengths**: Works regardless of how line size compares to buffer size
- **Memory efficient**: Reuses the static buffer, only allocates memory for return values
- **Scalable**: Adapts to any BUFFER_SIZE without code changes

**Alternative Approaches Considered**

1. **Reading entire file**: Rejected - inefficient for large files, defeats the purpose
2. **Fixed-size line buffer**: Rejected - fails for lines longer than buffer
3. **Linked list of buffers**: Rejected - overly complex, harder to manage memory
4. **No static variable (external state)**: Rejected - requires global variables or additional parameters

The selected algorithm provides the best balance of:
- **Efficiency**: Minimal system calls and memory usage
- **Correctness**: Handles all edge cases properly
- **Simplicity**: Clean, maintainable code that follows 42 Norm
- **Flexibility**: Works with any buffer size or line length

### Performance Considerations

- **Small BUFFER_SIZE (e.g., 1)**: More `read()` system calls, slower but still functional
- **Large BUFFER_SIZE (e.g., 10000)**: Fewer system calls, faster, but more memory per fd
- **Optimal range**: Typically 32-1024 bytes for balanced performance
- The implementation remains correct regardless of buffer size

## Resources

### Documentation & References
- [Linux Man Page - read()](https://man7.org/linux/man-pages/man2/read.2.html)
- [Linux Man Page - open()](https://man7.org/linux/man-pages/man2/open.2.html)
- [C Standard Library Documentation](https://en.cppreference.com/w/c/)
- [File Descriptors Explained](https://en.wikipedia.org/wiki/File_descriptor)
- [42 Norm Documentation](https://github.com/42School/norminette)

### Learning Resources
- K&R "The C Programming Language" (2nd Edition) - Chapter 8 (UNIX System Interface)
- Understanding static variables in C
- File I/O operations and system calls
- Dynamic memory management
- Buffer management techniques

### AI Usage

AI tools were **not used** for implementing the core functionality of this project, in accordance with 42's educational philosophy emphasizing foundational learning through personal effort and peer collaboration.

The learning approach focused on:
- Manual implementation and debugging of the function logic
- Peer discussions to understand static variables and buffer management
- Reading documentation and man pages for `read()` and file descriptors
- Testing with various buffer sizes and edge cases
- Iterative problem-solving for memory management challenges
- Drawing diagrams to visualize buffer state across function calls

This hands-on approach ensured deep understanding of:
- Static variable behavior and lifetime
- File descriptor operations and the `read()` system call
- Dynamic memory allocation and leak prevention
- Buffer management strategies
- Edge case handling (EOF, errors, variable line lengths)

These concepts are fundamental to systems programming and essential for success in the 42 curriculum.

## Testing Recommendations

Test your implementation with:
- Various BUFFER_SIZE values (1, 10, 100, 1000, 10000)
- Files with different line lengths (short, long, longer than buffer)
- Empty files
- Files ending with/without newline
- Standard input (keyboard input)
- Multiple file descriptors simultaneously
- Very large files

## Author

**Jonalda Gjoka** (jgjoka)  
42 Network Student

---

*This function demonstrates proficiency in file I/O, static variables, memory management, and handling complex edge cases in C programming.*