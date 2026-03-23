*This activity has been created as part of the 42 curriculum by ajrexha.*

# get_next_line

## Description

**get_next_line** is a mandatory project of the 42 Common Core curriculum.  
The goal of this activity is to implement a function that reads from a file descriptor and returns **one line at a time** on each call.

This project introduces fundamental concepts of low-level file handling in C, including:

- Reading from file descriptors using the `read` system call
- Managing memory dynamically
- Using static variables to preserve state between function calls
- Handling edge cases such as end-of-file and read errors

The function is designed to be reusable and can be integrated into future projects that require line-by-line input processing.

---

## Instructions

### Compilation

This project does not require a Makefile.  
To compile `get_next_line` with a test file, run:

```bash
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c main.c

You may define the buffer size at compile time:

cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c

Execution

After compilation, run the executable:

./a.out

The program will read from the file descriptor provided in your test file and print each line until the end of the file is reached.
Algorithm and Design Choices
Overall Algorithm

The algorithm used in get_next_line follows a buffered reading strategy combined with a static memory buffer:

    A static variable stores leftover characters between function calls.

    The function reads BUFFER_SIZE bytes from the file descriptor into a temporary buffer.

    The read data is appended to the static buffer.

    Reading continues until a newline character (\n) is found or the end of file is reached.

    The current line is extracted from the buffer and returned.

    Any remaining characters after the newline are kept for the next function call.

This approach ensures that no data is lost between calls and that each invocation returns exactly one line.
Justification

    Static variable usage is required to preserve unread data across calls without using global variables.

    Buffered reading minimizes the number of system calls and improves performance.

    Dynamic memory allocation allows the function to handle lines of any length.

    The algorithm runs in O(n) time per line, where n is the line length, making it efficient and scalable.

This design strictly follows the project constraints while ensuring correctness and clarity.
Behavior

    Each call to get_next_line returns a single line, including the newline character if present.

    When the end of file is reached, the function returns NULL.

    In case of a read error, the function returns NULL.

    The caller is responsible for freeing the returned line.

Files

Mandatory files only (no bonus):

    get_next_line.c

    get_next_line_utils.c

    get_next_line.h

Resources

    42 Subject PDF: get_next_line.pdf

    Linux manual page for read(2)

    C static variables documentation

AI Usage

AI tools were used only for documentation support, including:

    Structuring the README file

    Improving clarity and organization of explanations

No AI-generated code was used in the implementation of this project.
Author

Login: ajrexha
Name: Ajmen Rexha
Project: get_next_line
School: 42